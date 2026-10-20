本页解析两个位于“代理与人”边界上的工程技能。`retro` 是工程主链的最后一环，它回顾一次编码会话，向**环境**提出改进候选，让下一次运行更顺畅；`wizard` 则站在自动化停止、人类必须亲手点击的那条线上，生成一个可执行的 bash 脚本，引导人逐步完成只有人能做的操作。两者共享同一设计立场：代理负责**编写**，人类负责**决策与运行**。

## 一对镜像：为何这两个技能并列一页

retro 与 wizard 在技能集中处于相反但对称的位置。retro 是主链 `grill-with-docs → to-spec → to-tickets → implement → code-review → retro` 的终点，作用于**代理的未来会话**；wizard 不属于任何链，是随叫随到的独立工具，作用于**人类的当下操作**。它们都不直接修改业务代码：retro 只提出候选，wizard 只产出脚本。

```mermaid
flowchart LR
    subgraph MAIN[工程主链]
        A[grill-with-docs] --> B[to-spec] --> C[to-tickets] --> D[implement] --> E[code-review] --> F[retro]
    end
    D -. 撞上只有人能做的步骤 .-> W[wizard 独立旁路]
```

上图中，主链终点是 retro（在构建值得复盘之后运行），wizard 则从 implement 等任意节点旁路伸出：当构建中途遇到无法铸造的密钥、无法点击的仪表盘时，代理不再把六条编号步骤倒进聊天窗口，而是生成一个 wizard。两个技能最根本的分野在于**调用模型**：retro 只能被用户显式调用，wizard 可以被模型自主调用。

| 维度 | retro | wizard |
| --- | --- | --- |
| 调用方式 | 仅用户 `/retro`，代理不会自行触发 | 用户 `/wizard`，或模型自主调用 |
| frontmatter 约束 | `disable-model-invocation: true` | 无此约束，description 声明适用与不适用场景 |
| openai.yaml 策略 | `allow_implicit_invocation: false` | 未设 policy，隐式调用开放 |
| 产物 | 按严重度排序的改进候选清单 | 一个交互式 bash 脚本 |
| 改动仓库吗 | 不改，仅提议，等用户挑选 | 脚本默认临时：跑完即删，仅可重复路径才提交 |
| 作用对象 | 代理的**环境**（检查、指针、标准） | 人类的**手工流程**（仪表盘、密钥、迁移） |

Sources: [SKILL.md](skills/engineering/retro/SKILL.md#L1-L5), [openai.yaml](skills/engineering/retro/agents/openai.yaml#L1-L6), [SKILL.md](skills/engineering/wizard/SKILL.md#L1-L4), [openai.yaml](skills/engineering/wizard/agents/openai.yaml#L1-L4), [retro.md](docs/engineering/retro.md#L9-L11), [wizard.md](docs/engineering/wizard.md#L9-L20), [retro.md](docs/engineering/retro.md#L70-L76)

调用模型的分界原理详见[调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。wizard 的 description 末尾写明“不要为代理自己能做的步骤调用”，这行负面约束就是它从用户调用改为模型调用后防止滥用的护栏。

Sources: [SKILL.md](skills/engineering/wizard/SKILL.md#L1-L4)

## retro：面向环境的复盘

### 心智模型：改环境，不改代码，更不记仇

retro 回顾一次会话的记录（默认当前会话，也可指向会话日志里的历史会话），找出代理挣扎的时刻，产出候选修复清单。关键在于它的作用对象是**环境**而非代码：代理发布的 bug、它找了二十次工具调用才找到的文件、审查者漏掉的规则，retro 都不直接修，而是问“仓库里的什么让这些得以发生”，然后提议能防止复发的检查、指针或标准。

Sources: [retro.md](docs/engineering/retro.md#L3-L5)

它也不是记忆系统。它不存储“发生了什么”，而是改变环境使错误无法再发生。正因如此，往 `CLAUDE.md` 加一行“不要再犯 X”通常是被它明确反对的做法：那一行会加载进每一个会话、稀释文件里其他内容的权重，还会随代码演化而过时。

Sources: [retro.md](docs/engineering/retro.md#L49-L51)

### 四步流程与七个改进类别

技能的执行结构是固定的四步：先加载 `writing-for-agents` 写作规范（它提出的每个 steering 文件与技能都要遵守该规范），再读取会话的一手记录，然后按七个类别扫描改进候选，最后**按严重程度**把候选呈现给用户。

```mermaid
flowchart TD
    S[用户 /retro 触发] --> L[1 加载 writing-for-agents 写作规范]
    L --> R[2 读取会话记录 默认当前会话]
    R --> C[3 按七个类别扫描候选]
    C --> P[4 按严重程度呈现候选]
    P --> H{用户挑选}
    H -->|接受| F[落地为检查/指针/标准]
    H -->|不选| N[环境分毫不变]
```

Sources: [SKILL.md](skills/engineering/retro/SKILL.md#L7-L25)

七个类别各有一个 "_Use when_" 触发条件，类别决定了修复落在哪个文件：

| 类别 | 会话中的症状 | 修复落点 |
| --- | --- | --- |
| Navigation | 代理花了很久才找到某文件或信息 | 从它已在读的文件加**导航指针** |
| Automated checks | 代理犯了工具本可抓住的错；或仓库**毫无护栏**（无 pre-commit hook、无 CI 跑 lint/typecheck/test）本身即发现 | 先读仓库现有检查命令，接通**已存在但未接线**的检查优先于新造 |
| Coding standards | 审查代理没抓住一个判断型错误 | 机械违例造确定性检查，判断违例进 `CODING_STANDARDS.md` |
| Global AGENTS.md | steering 指令应该下沉到标准或检查 | 移出 `AGENTS.md`/`CLAUDE.md` |
| Tool economy | 代理做了昂贵的工具调用，或某 CLI/MCP 特别耗 token | 精简或替换工具 |
| No-ops | steering 文件里满是改变不了任何行为的指令 | 删除 |
| Information access | 关键信息代理拿不到 | 扩大访问：tee 开发服务器日志、只读接入第三方服务 |

Sources: [SKILL.md](skills/engineering/retro/SKILL.md#L17-L23), [retro.md](docs/engineering/retro.md#L15-L25)

Automated checks 类别里有一条容易被忽略的纪律：必须先读仓库自己的检查命令（`package.json`、构建工具的 lint/check 脚本、CI workflow），因为“已存在但未接线或静默失效的检查”本身就是发现，而不是再造一个。

Sources: [SKILL.md](skills/engineering/retro/SKILL.md#L18)

### 核心原则：标准属于审查者，而非实现者

这是 retro 全部提议背后的支点。所有工作经过两个阶段：实现与审查。实现代理承受最大的**上下文压力**，它要探索、写代码、调试失败；审查代理拿到的是一份 diff，无需探索，通常也不写代码不调试。所以强加编码标准的责任应放在审查者身上，新规则永远不进 `AGENTS.md`，因为后者无论相关与否都会加载进每个会话的上下文窗口。

Sources: [SKILL.md](skills/engineering/retro/SKILL.md#L29-L35), [retro.md](docs/engineering/retro.md#L27)

写规则之前还有一道**分类**工序：**机械性**违例（固定句法模式、被禁 API、import 形态、文件位置规则）一律得到确定性检查，因为检查会失败而标准文件里的一句话不会；只有真正无法被护栏替代的**判断题**（跨文件一致性、“贴合周围风格”）才配成为文字。优先建检查，其次才写规则。

Sources: [SKILL.md](skills/engineering/retro/SKILL.md#L19), [retro.md](docs/engineering/retro.md#L29)

### 落点文件的地形图

retro 提议的每个修复都有明确归宿，技能内置了一张文件职责表：`CLAUDE.md`/`AGENTS.md` 极度节制，通常只放导航指针；`CODING_STANDARDS.md` 只在审查时读取，超过一千行就加指向 docs 的导航指针；docs 作被指向的参考文件，先找已有的再写新的；技能则用于“描述要进代理上下文”的文档或用户调用命令。

Sources: [SKILL.md](skills/engineering/retro/SKILL.md#L37-L45)

`CODING_STANDARDS.md` 没有任何一个技能随包提供：第一次会话发现审查者的判断型规则时，由 retro 提议创建，用户接受后，[code-review](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai) 会读取它。

Sources: [retro.md](docs/engineering/retro.md#L53-L55)

### 边界、失败模式与自检

retro 最常被质疑的三个点在文档里有明确回答。其一，它**只提议不执行**，不自动装 hook、不改文件，这是刻意设计：有用户曾被“自动 hook 拦掉好改动”灼伤，判断什么值得成为永久检查需要人的裁量。其二，它的**最弱项**是不会审计自己上个月提议的检查，它只看一次会话，无法告诉你某条规则现在误报太频繁，修剪检查仍需你自己做。其三，最尖锐的批评是“会编造泛泛建议来填满类别”，对策是每个候选必须能追溯到会话记录里的具体时刻，无法追溯的一律丢弃。

Sources: [retro.md](docs/engineering/retro.md#L33-L43)

有效运转的判据同样来自会话本身：每个候选指向会话中的具体时刻而非通用最佳实践；重复错误变成会失败的检查；`AGENTS.md` 随时间变短而非变长；已存在但未接线的检查，发现是“接通它”而非“新造一个”。时机上，默认复盘当前会话（挣扎还在上下文窗口里是最好的情况）；会话若已滑出 smart zone，就清除后把新的 `/retro` 指向会话日志里的上一次会话。

Sources: [retro.md](docs/engineering/retro.md#L45-L47), [retro.md](docs/engineering/retro.md#L61-L66)

retro 与 `improve-codebase-architecture` 的区分只在输入：后者只需要代码，找结构性改进；retro 需要会话历史，改的是代理工作的环境。两者并用，互不替代。

Sources: [retro.md](docs/engineering/retro.md#L57-L59)

## wizard：人工步骤的执行脚本

### 心智模型：程序，而非说明清单

wizard 是一个 bash 脚本，一步步引导人类走完手工流程：打开每个 URL、说清点哪复制什么、捕获值、写入归宿（`.env`、GitHub secrets）、每阶段确认、显示剩余阶段数。它与“把步骤写进 README 或聊天”的本质区别是：**它是程序不是清单**。脚本按序执行并保存你输入的值，你的部分只是点击、粘贴、回车；README 过时了不会报错，脚本过时了会可见地失败。

Sources: [SKILL.md](skills/engineering/wizard/SKILL.md#L8), [wizard.md](docs/engineering/wizard.md#L3-L5), [wizard.md](docs/engineering/wizard.md#L11-L18)

一条铁律划定了代理与人的分工：**代理写脚本，绝不运行它**。脚本会开浏览器、会阻塞等人类输入，所以你在自己的机器上运行它。这也顺带回答了密钥安全问题：运行时捕获的密钥经隐藏输入直写 `.env` 或 `gh secret`，不经过模型上下文（但若你在界定流程时把密钥贴进聊天，它就和其他粘贴内容一样进了上下文）。

Sources: [wizard.md](docs/engineering/wizard.md#L5), [wizard.md](docs/engineering/wizard.md#L46), [wizard.md](docs/engineering/wizard.md#L57-L59)

wizard 默认**临时**：为一次运行而建，存到 scratch 或 `scripts/` 路径，跑完即删。只有当下一个人也需要这条可重复的安装路径时才提交进仓库，并从 README 链接它，让后者跑脚本而不是重新问一遍 AI。

Sources: [SKILL.md](skills/engineering/wizard/SKILL.md#L12), [wizard.md](docs/engineering/wizard.md#L48-L53)

### 四阶段编写流程

技能的工作流是四阶段，前两阶段是**界定**（agent 的真正工作），后两阶段才是**写脚本**：

```mermaid
flowchart TD
    A[触发 撞上只有人能做的步骤] --> B[阶段1 界定流程 读仓库列值清单]
    B --> C{向用户确认阶段顺序}
    C -->|增删重排| B
    C -->|确认| D[阶段2 映射每个阶段的操作路径]
    D --> E[阶段3 复制 template.sh 编写各 stage]
    E --> F[阶段4 静态验证 bash -n shellcheck 值追踪]
    F --> G[交付 用户亲自运行]
```

Sources: [SKILL.md](skills/engineering/wizard/SKILL.md#L14-L44)

**阶段 1 界定流程**的纪律是“先读仓库，不要冷问”：对安装类流程，读 `.env*`、`README`、`docker-compose*`、框架配置，以及 `.github/workflows/*` 里每一处 `secrets.*` / `vars.*` 引用，每处引用都是 wizard 必须产出的值；对迁移类流程，界定当前态、目标态与其间不可逆动作。完成判据是：每个阶段有序命名，且每个捕获值都明确三点：人从哪拿到、写到哪（`.env`、GitHub secret、两者或 nowhere，有些阶段是纯动作）、是否保密（隐藏输入）。

Sources: [SKILL.md](skills/engineering/wizard/SKILL.md#L16-L25)

**阶段 2 映射旅程**要求为每个阶段写出陌生人能照做的精确路径，如 “Dashboard → Developers → API keys → Reveal test key → copy”；不知道当前 UI 或确切命令时，问用户或查文档，**绝不编造可能不存在的步骤**。**阶段 3 编写**：复制 `template.sh`，按依赖序每步一个 `stage`，设 `TOTAL_STAGES`；守住模板定下的质量线：先开 URL 再要值、密钥用 `ask_secret`、持久值都 `write_env`、只有 CI 真正需要的才 `set_secret`、不可逆动作前必须 `confirm`。**阶段 4 验证**：`bash -n`、有则 `shellcheck`、`chmod +x`，然后静态追踪每个值落在阶段 1 说的地方、每个 `set_secret` 名与 CI 中的 `secrets.*` 引用精确匹配。

Sources: [SKILL.md](skills/engineering/wizard/SKILL.md#L27-L44)

对每个捕获值，界定阶段决定其归宿，这就是第五张去向表：

| 去向 | 何时选它 |
| --- | --- |
| 仅 `.env` | 本地开发需要，CI 不需要 |
| GitHub secret | CI 读取且敏感 |
| GitHub variable | CI 读取且公开 |
| `.env` + secret 双写 | 本地与 CI 都需要 |
| 不落盘 | 纯动作阶段：拨开关、升级套餐 |

Sources: [wizard.md](docs/engineering/wizard.md#L32-L40)

### template.sh：固定库与可变舞台的分离

wizard 愉快的终端体验不靠每次现写，而由仓库内的 [template.sh](skills/engineering/wizard/template.sh) 一次性解决。文件被 `STAGES` 标记切成两个世界：标记之上是**固定库**，每个 wizard 里逐字节相同、永不手改；标记之下是**可变舞台**，唯一被编写的地方。一致性本身是目的：库不变化，所以每个 wizard 行为一致，单个 wizard 的全部工作量只剩界定流程与编写舞台。

```mermaid
flowchart TB
    subgraph LIB[固定库区 STAGES 标记之前]
        U[_clear 与终端色彩] --- S1[banner/stage/say/step/note/warn]
        S1 --- IO[open_url/pause/confirm]
        IO --- IN[ask/ask_secret/_existing]
        IN --- W[write_env/set_secret/set_var]
        W --- F[finish 收尾汇总]
    end
    subgraph STG[可变舞台区 STAGES 标记之后]
        E[示例 stage 一个聚焦任务一屏]
    end
    STG -->|只调用库函数 不触碰库| LIB
```

Sources: [SKILL.md](skills/engineering/wizard/SKILL.md#L10), [template.sh](skills/engineering/wizard/template.sh#L1-L7), [wizard.md](docs/engineering/wizard.md#L42-L44)

库函数一览及其行为保证：

| 库函数 | 行号 | 行为要点 |
| --- | --- | --- |
| `stage` / `banner` | L40-L57 | 清屏后显示 “Stage N/M” 进度，当前步骤独占屏幕 |
| `open_url` | L67-L76 | 跨平台开浏览器：`wslview` → `explorer.exe`（WSL）→ `xdg-open` → `open`，全部失败则警告用户手开 |
| `pause` / `confirm` | L79-L90 | 人工确认暂停；`confirm` 是 y/N 门，不可逆动作前必须过门 |
| `ask` | L109-L119 | 可见输入，走 Readline（方向键可移动光标）；已有值时 “Enter 保留现值” |
| `ask_secret` | L122-L135 | 隐藏输入，密钥不进回滚缓冲区；同样支持 Enter 保留现值 |
| `write_env` | L140-L151 | 幂等 upsert，值用单引号包裹（空格、`#`、`$`、引号都能在 `source` 后存活）；新建文件权限 0600，穿透符号链接写入并保留原权限 |
| `set_secret` / `set_var` | L155-L179 | 经 `gh` 写 GitHub Actions secret/variable；`gh` 缺失或未认证**不失败**，记入 SKIPPED 并警告稍后手设 |
| `finish` | L182-L192 | 收尾汇总：写了多少 `.env` 值、设了多少 secret，以及**仍需手工完成**的清单 |

Sources: [template.sh](skills/engineering/wizard/template.sh#L40-L192)

支持“中断重跑”的是 `_existing` 与状态数组的组合：脚本记录本次写过的 ENV 键与 secret 名，重跑时任何已写入 `.env` 的值会作为默认值回显，答对的阶段一路按 Enter，只需重打答错的那个。没有中途后退按钮：阶段 3 填错意味着 Ctrl-C 重跑，但重跑很便宜。

Sources: [template.sh](skills/engineering/wizard/template.sh#L26-L29), [template.sh](skills/engineering/wizard/template.sh#L94-L135), [wizard.md](docs/engineering/wizard.md#L61-L67)

舞台区的组织也有一个容易忽略的工程细节：所有 stage 必须包在 `run_wizard` 函数内、末行保持 `run_wizard "$@"; exit`。bash 在第一个提示符出现前就解析整个文件，因此**运行中途编辑脚本不会杀掉正在跑的实例**。

Sources: [template.sh](skills/engineering/wizard/template.sh#L194-L223)

### 静态验证边界：“第一次运行就是测试”

因为代理永不端到端运行 wizard，它的验证全部是静态的：语法检查、shellcheck、值落点追踪。真正的运行时测试由用户完成，且这个设计被明说出来：第一次运行就是测试。wizard 的前置条件极轻：生成无前置；生成的脚本要 bash，`gh` 仅在设 GitHub secret/variable 时用到且可降级。

Sources: [wizard.md](docs/engineering/wizard.md#L22-L24), [wizard.md](docs/engineering/wizard.md#L46)

有效运转的判据：任何脚本存在之前，先看到有序阶段清单与各阶段产出的值并被要求确认；每个 URL 都在索要其页面上的值之前打开；密钥盲打；每阶段一屏；Ctrl-C 重跑能从已保存值续起；结束屏分列“写了什么”与“没能做什么需手工补”。

Sources: [wizard.md](docs/engineering/wizard.md#L85-L92)

## 对比总结与协作位置

| 问题 | retro 的回答 | wizard 的回答 |
| --- | --- | --- |
| 什么时候用 | 一次比预期艰难的会话结束时 | 下一步阻塞你的是一趟仪表盘之旅时 |
| 在工作流的哪 | 主链最后一环，可跳过 | 不占位，随时旁路介入 |
| 相邻技能 | code-review 是它最常调校的审查者 | implement 撞上密钥墙时由它接手 |
| 学习反馈回路 | 会话失败 → 环境改进 → 下次更快 | 无回路：一次性程序，跑完即弃 |
| 人的角色 | 挑选候选、做裁量的守门人 | 点击、粘贴、按回车的执行者 |

Sources: [retro.md](docs/engineering/retro.md#L7-L11), [retro.md](docs/engineering/retro.md#L68-L82), [wizard.md](docs/engineering/wizard.md#L7-L20), [wizard.md](docs/engineering/wizard.md#L94-L97)

两者在实践中的配合路径很直接：implement 阶段构建出一个需要凭证或人工切换的功能时，wizard 接手只有人能做的那部分；构建结束、会话值得复盘时，retro 回头改善让这次艰难发生的环境。想决定“该建什么”不是它们的工作，那是 [grilling](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen) 与 [to-spec](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu) 的领地。

Sources: [wizard.md](docs/engineering/wizard.md#L69-L71), [wizard.md](docs/engineering/wizard.md#L20)

## 可验证的演进轨迹

wizard 有两段有据可查的变迁。其一，它原是**用户调用**技能，现改为**模型调用**：改变前，撞上凭证墙的代理会把六条编号步骤倒进聊天任其滚走；改变后它直接写一个 wizard。`/wizard` 的原有用法完全保留。其二，它原在 `in-progress/` 桶，v1.2 起毕业进入 `engineering/` 并随插件分发，行为在毕业时未变。

Sources: [wizard.md](docs/engineering/wizard.md#L73-L83)

template 库本身也在持续修补，changeset 记录了两组可核验的修复：第一组包括 `ask` 改用 Readline 使方向键可移光标（#741）、`write_env` 单引号包裹值使特殊字符在 `source` 后存活（#770）、`open_url` 无浏览器时打印自助打开警告（#774）；第二组包括 `_existing` 解码双引号 `.env` 值使 Enter 保留现值不再存入引号（#1220）、stage 移入 `run_wizard` 函数使运行中编辑不中断脚本（#1142）、`_clear` 在 `tput clear` 失败时回退 ANSI 序列（#1081）。

Sources: [wizard-template-fixes.md](.changeset/wizard-template-fixes.md#L1-L6), [wizard-template-fixes-2.md](.changeset/wizard-template-fixes-2.md#L1-L6)

## 阅读延伸

- 回到主链上游：[implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai) 展示 wizard 通常在哪个节点被触发。
- retro 最常调校的消费者：[code-review 与 pr：双轴审查（标准 + 规格）与 PR 形态](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai)。
- retro 提议的所有文件写法遵循：[writing-for-agents：为代理而写的文档规范](24-writing-for-agents-wei-dai-li-er-xie-de-wen-dang-gui-ge)。
- 与 retro 输入互补的结构体检：[improve-codebase-architecture 与 codebase-design：深度模块体检](21-improve-codebase-architecture-yu-codebase-design-shen-du-mo-kuai-ti-jian)。
- 两个 frontmatter 标志的完整机制：[调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。