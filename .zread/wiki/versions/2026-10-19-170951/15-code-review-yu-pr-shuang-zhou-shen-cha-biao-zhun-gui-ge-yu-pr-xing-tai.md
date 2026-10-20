本页解析工程技能集中两个收尾角色：`code-review` 以"标准 + 规格"双轴并行子代理审查一段 diff，`pr` 则定义 PR 正文的三段形态（Summary、Evidence、Merge Danger）。二者都位于工程主流程的尾部：前者判断代码"是否做对、是否做的是对的事"，后者把已审查的变更塑造成评审者能快速扫描的正文。

## 流水线上的两个收尾角色

在从想法到发布的链条中，两个技能一前一后衔接：`to-spec → to-tickets → implement → code-review → pr → retro`。`code-review` 审查 diff 本身，`pr` 在审查通过后撰写拉取请求正文，且它是 model-invoked 的，即使不在链条内，代理写 PR 正文时也会自动触发。两者都不越界：`code-review` 不合并分支，`pr` 不推送分支、不打开 PR、不决定装进 PR 的内容。

```mermaid
flowchart LR
    A["grill-with-docs"] --> B["to-spec"]
    B --> C["to-tickets"]
    C --> D["implement"]
    D --> E["code-review<br/>双轴审查 diff"]
    E --> F["pr<br/>塑造 PR 正文"]
    F --> G["retro<br/>环境复盘"]
```

职责分界很清晰：`code-review` 回答"这段代码行不行"，`pr` 回答"怎么向评审者陈述这段代码"。`pr` 的文档明确要求它排在 `code-review` 之后运行，因为 PR 正文应当描述一段已经审查过的 diff。

Sources: [code-review.md](docs/engineering/code-review.md#L91-L99)
Sources: [pr.md](docs/engineering/pr.md#L72-L80)
Sources: [README.md](skills/engineering/README.md#L32-L33)

## code-review：双轴审查架构

`code-review` 审查 `HEAD` 与用户指定固定点（commit、分支、tag、`main`、`HEAD~5`）之间的 diff，沿两条独立轴进行：**Standards** 问"代码是否符合本仓库成文的标准"，**Spec** 问"代码是否忠实实现了原始 issue 或规格"。每条轴在各自的子代理中运行，互不污染对方上下文，主代理随后聚合两份报告。

双轴分离的核心理由是**一条轴的通过不能掩盖另一条轴的失败**。完全遵守每条编码标准却实现了错误功能的代码，Standards 通过而 Spec 失败；精确实现了 issue 要求却破坏项目约定的代码则相反。混合式的总体结论会让通过的轴隐藏失败的轴，因此报告从合并或重排。

```mermaid
flowchart TB
    IN["输入：固定点 + diff<br/>git diff fixed-point...HEAD"] --> M["code-review 主代理"]
    M --> V["前置校验：ref 可解析、diff 非空"]
    V --> S1["Standards 子代理<br/>仓库标准文件 + 十二种坏味基线"]
    V --> S2["Spec 子代理<br/>issue / 规格文件"]
    S1 --> AGG["聚合报告<br/>## Standards 与 ## Spec 分列"]
    S2 --> AGG
    AGG --> OUT["各轴最严重问题<br/>拒绝跨轴选单一赢家"]
```

| 维度 | Standards（标准轴） | Spec（规格轴） |
| --- | --- | --- |
| 核心问题 | 代码写得对吗？ | 做的是对的事吗？ |
| 读取材料 | 仓库成文标准 + 十二种坏味基线 | 原始 issue 或规格 |
| 报告内容 | 成文标准违规（可判硬伤）与坏味（永远属判断题） | 缺失或不完整的需求、范围蔓延（scope creep）、实现错误的需求 |
| 每条发现的引用 | 标准文件与具体规则，或具名坏味加代码块 | 规格中的具体行 |
| 依赖 | 无前置要求，仓库无文档时回退到内置基线 | 必须能找到规格，找不到则报告 no spec available |

Sources: [code-review.md](docs/engineering/code-review.md#L1-L8)
Sources: [code-review.md](docs/engineering/code-review.md#L35-L44)
Sources: [SKILL.md](skills/engineering/code-review/SKILL.md#L6-L11)
Sources: [SKILL.md](skills/engineering/code-review/SKILL.md#L82-L89)

### 五步流程：钉住固定点、定位规格、并行子代理

主代理的执行顺序是五步。第一步**钉住固定点**：用户未指定就主动询问而不猜测，捕获一次 `git diff <fixed-point>...HEAD`（三点语法，从 merge-base 起算）与提交列表，并在派发任何子代理前校验 ref 可解析且 diff 非空，让拼错的分支名当场失败而非死在两个并行子代理内部。第二、三步分别收集规格来源与标准来源清单。第四步**在前台同时发出两个子代理调用**并聚合返回的报告。第五步呈现结果。

规格（Spec）来源按四级优先级解析，找不到时子代理跳过并在报告中如实说明，而不是从代码反推需求：

| 优先级 | 规格来源 | 说明 |
| --- | --- | --- |
| 1 | 提交消息中的 issue 引用（`#123`、`Closes #45`、GitLab `!67`） | 通过 tracker 文档记录的工作流拉取 |
| 2 | 用户作为参数传入的路径 | 手动指定规格文件 |
| 3 | `docs/`、`specs/`、`.scratch/` 下匹配分支名或功能名的规格文件 | 常规落盘位置 |
| 4 | 询问用户 | 用户确认没有规格则跳过 Spec 子代理 |

Standards 轴的输入来自全仓库扫描：凡是记录"代码该怎么写"的文件都进入清单，`CODING_STANDARDS.md` 与 `CONTRIBUTING.md` 存在时必须入选。子代理没有独立访问气味基线的能力，因此主代理必须把基线全文粘贴进子代理提示词。

Sources: [SKILL.md](skills/engineering/code-review/SKILL.md#L15-L41)
Sources: [SKILL.md](skills/engineering/code-review/SKILL.md#L58-L74)
Sources: [code-review.md](docs/engineering/code-review.md#L24-L33)

### Fowler 气味基线：十二种坏味

标准轴在仓库文档之上永远叠加一个**气味基线**：来自 Fowler《Refactoring》第三章的十二种代码坏味，即使仓库什么都没写也生效。基线受两条规则约束：其一，**仓库永远优先**，成文标准认可的写法压制对应坏味；其二，每条坏味都是具名启发式判断（"可能的 Feature Envy"），永远不是硬性违规，工具链已强制的检查一律跳过。

| 坏味 | 信号 | 修复方向 |
| --- | --- | --- |
| Mysterious Name | 名称无法揭示函数、变量或类型做什么 | 重命名；起不出诚实的名字说明设计混乱 |
| Duplicated Code | 同一逻辑形状出现在多个 hunk 或文件 | 提取共享形状供两处调用 |
| Feature Envy | 方法访问他人数据多于自己的数据 | 把方法搬到它艳羡的数据上 |
| Data Clumps | 同几个字段或参数总是结伴出现 | 捆成一个类型再传递 |
| Primitive Obsession | 原始类型冒充应有的领域概念 | 给概念一个自己的小类型 |
| Repeated Switches | 同一类型上的 switch 级联反复出现 | 多态化，或共享一张映射表 |
| Shotgun Surgery | 一个逻辑变更迫使 diff 内多处散点修改 | 把一起变的代码聚进一个模块 |
| Divergent Change | 一个文件因多个不相关原因被改 | 拆分让每个模块只因一个原因变化 |
| Speculative Generality | 规格没要求的抽象、参数、钩子 | 删除，内联回去等真实需求出现 |
| Message Chains | 调用方依赖 `a.b().c().d()` 长链导航 | 在首对象上用一个方法藏起这条链 |
| Middle Man | 类或函数几乎只做转发 | 砍掉它，直接调用真正目标 |
| Refused Bequest | 子类忽略或覆盖了大部分继承内容 | 放弃继承改用组合 |

这一设计的动机是避免"通用审查技能"的陷阱：不了解你仓库标准的审查者，会把你的刻意设计标记为问题，同时漏掉你的代码库真正依赖的不变量。所以仓库自己的文档才是标准轴的第一手来源。

Sources: [SKILL.md](skills/engineering/code-review/SKILL.md#L34-L56)
Sources: [code-review.md](docs/engineering/code-review.md#L45-L47)

### 聚合纪律：分列呈现，不选单一赢家

聚合阶段的规则非常严格：两份报告逐字（或轻度清理后）放在 `## Standards` 与 `## Spec` 两个独立标题下，**不合并、不重排**。结尾附一行总结：每条轴的发现总数与该轴内最严重的问题，明确拒绝跨轴选出"全局最严重"，因为跨轴重排正是双轴分离要防止的事。这对应一条可验收标准：报告到达时必须是两个分立块，而非一个混合清单；每条 Standards 发现引用仓库文件中的规则或十二种坏味之一并附代码块，每条 Spec 发现引用规格原文。

Sources: [SKILL.md](skills/engineering/code-review/SKILL.md#L76-L80)
Sources: [code-review.md](docs/engineering/code-review.md#L83-L89)

## pr：PR 正文的三段模板

`pr` 是一份格式参照而非工作流，frontmatter 的描述只有一句"Use when writing a PR body"。它规定 PR 正文三段结构：**Summary** 用视觉展示变更，**Evidence** 用前后对照证明可用，**Merge Danger** 说明落地风险。全文跳过一切开场白，行文从 Summary 标题直接开始，并使用 `GLOSSARY.md` 中用户的领域语言。

```markdown
## Summary
<diagram, diff-sketch, or tree>

## Evidence
- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger
**Door:** <one-way or two-way>
**Blast Radius:** <one-word description>
```

| 段落 | 回答的问题 | 关键要求 |
| --- | --- | --- |
| Summary | 变更了什么 | 选最小的能说明关键点的视图，视觉紧邻其支撑的短文本 |
| Evidence | 怎么证明它有效 | 必须有 Before 与 After，不接受"测试全绿"式断言 |
| Merge Danger | 合并风险多大 | 声明门型（单向门或双向门）与爆炸半径 |

Sources: [SKILL.md](skills/engineering/pr/SKILL.md#L1-L33)
Sources: [SKILL.md](skills/engineering/pr/SKILL.md#L35-L37)
Sources: [pr.md](docs/engineering/pr.md#L1-L8)
Sources: [pr.md](docs/engineering/pr.md#L19-L23)

### Summary：最小视觉菜单

Summary 是视觉而非段落。默认 PR 正文用散文描述 diff，评审者早已打开 diff，正文应当先给他们形状。技能提供一个视觉菜单，规则是选**最小的**能让关键点清楚的视图：用其中一个，偶尔用几个，极少数情况下才会全用上。

| 视觉类型 | 适用场景 | 示例载体 |
| --- | --- | --- |
| 伪代码 | 逻辑或算法 | `on(save)` 的缓存判断流程 |
| 调用树 | 运行时控制流 | `submitForm → createSession → persistPrompt` |
| 组件树 | UI 结构，含关键状态与模块边界 | `<SessionPage>` 下的子组件层级 |
| 浅层文件树 | 文件职责或大范围重构 | `src/` 下三大目录各配一句职责注释 |
| Mermaid 图 | 组件交互、控制流、数据流 | sequenceDiagram 展示 User/UI/Daemon 往返 |
| 形状化 diff | 关键点是"什么变了"且周边形状已存在 | 组件树、文件树、调用树或控制流的 diff 变体 |
| 完整代码块 | 大部分是新增内容、省略上下文会隐藏归属或顺序、或需要可复制的目标形状 | 一小段 TypeScript 函数 |

形状化 diff 进一步按主题匹配 diff 的形状：组件变更 diff 组件树，文件布局变更 diff 文件树，调用栈变更 diff 调用树，状态或控制流变更 diff 伪代码块。放置原则是每个视觉紧邻它所支撑的短文本，只保留评审者当前问题所需的调用、文件、props、状态与边界。

Sources: [SKILL.md](skills/engineering/pr/SKILL.md#L39-L141)
Sources: [SKILL.md](skills/engineering/pr/SKILL.md#L152-L156)
Sources: [pr.md](docs/engineering/pr.md#L3-L6)

### Evidence 与 Merge Danger：证据分级与门型声明

Evidence 要求具体的前后对照，并带有明确的分级：**截图是 S 级**，前提是环境支持截图且变更是可视的；**执行证据是 A 级**，即测试结果与控制台输出，展示那条修复前失败、修复后通过的精确测试（写成伪代码）。迁移、后台任务或重构没有 UI，此时证据就是那条前后翻转的测试或发生变化的控制台输出，"测试是绿的"单独出现只是断言，不是前后对照。

Merge Danger 的主导思想是**门型声明**：双向门走回去就行（回滚便宜），单向门（破坏性迁移、公共 API 移除、难以逆转的决策）则不能。门型声明把"这个改动安全吗"从直觉问题变成评审者可以反驳的明确主张，同时指明人类评审火力该投向哪里：小爆炸半径的双向门快速扫过，单向门逐行慢读。爆炸半径（blast radius）命名改动出错时可能破坏的东西：布局位移、API 消费方、移动端响应等。

值得警惕的是：写变更的代理正是给自己打分的代理，所以它说"双向门、小爆炸半径"时最该起疑；diff 也常常藏不住一个改动是否可逆。有用户的原话是"回滚一个 commit 并不能撤回已发出的一批邮件"。

Sources: [SKILL.md](skills/engineering/pr/SKILL.md#L158-L170)
Sources: [pr.md](docs/engineering/pr.md#L21-L31)
Sources: [pr.md](docs/engineering/pr.md#L27-L45)
Sources: [pr.md](docs/engineering/pr.md#L57-L59)

## 调用模型与技能间衔接

两个技能都是 **model-invoked**：既可被用户点名字唤起，也会被模型自动触发。`code-review` 的描述保留了丰富的触发短语（"review a branch, a PR, work-in-progress changes, or asks to review since X"），`pr` 的触发条件是"代理正在写 PR 正文"这件事本身。两者的 `agents/openai.yaml` 都只承载 Codex 选择器所需的界面元数据，不含 user-invoked 技能特有的 `policy` 禁用块。

```mermaid
flowchart TB
    subgraph 上游 ["上游生产者"]
        IMP["implement<br/>单工单实现"]
        IMPS["implement-spec<br/>整规格集成分支"]
    end
    IMP -->|"显式调用 Skill tool"| CR["code-review"]
    IMPS -->|"收尾调用"| CR
    CR -->|"已审查的 diff"| PR["pr"]
    PR -->|"正文"| REV["人类评审"]
```

衔接通过**显式 Skill tool 调用**达成：`implement` 在完工时执行 `call the Skill tool with "code-review"`，在其提交前完成收尾审查；`implement-spec` 在整个集成分支上做同样的事。`retro` 在链条中位于 `code-review` 之后并反过来调校它：当会话显示审查漏掉某类错误时，retro 提出新的检查项或 `CODING_STANDARDS.md` 规则，供下一轮标准轴读取。规格链路同样反哺 Spec 轴：`to-spec` 与 `to-tickets` 产出的文档就是被对照的规格，规格含糊则该轴随之含糊。

Sources: [.agents/invocation.md](.agents/invocation.md#L1-L20)
Sources: [SKILL.md](skills/engineering/code-review/SKILL.md#L1-L4)
Sources: [SKILL.md](skills/engineering/pr/SKILL.md#L1-L10)
Sources: [SKILL.md](skills/engineering/implement/SKILL.md#L15)
Sources: [README.md](skills/engineering/README.md#L17-L18)
Sources: [code-review.md](docs/engineering/code-review.md#L93-L99)

## 实践纪律与已知边界

使用这两个技能需要掌握一组来自真实使用的纪律。首先是**新鲜会话审查**：在同一场会话里审查自己写的代码不是 review，是带着斜杠命令的确认偏差，写作会话中的所有假设都在审查者的上下文里。其次是**审查的是已提交内容**：diff 采用三点语法从 merge-base 起算，不含暂存与工作区变更，若 `implement` 未做中途提交，审查就看不到即将进入下个提交的工作，正确顺序是先提交、再审查、后 amend 或 fixup。第三是**发现需人工核实**：子代理输出是假设而非证据，技能按原样合并两份报告，不逐条对照文件复核，曾有团队靠它找出散文式评审漏掉的十几个破坏性变更，但发现也可能引错行。

| 边界或陷阱 | 现状 | 应对 |
| --- | --- | --- |
| 与 Claude Code 内置 `/code-review` 撞名 | 未修复，最常被报告的问题 | 插件市场安装会加前缀使内置难触达；本地安装则本技能遮蔽内置；也有用户直接移除内置技能 |
| 子代理递归派生（可能超 50 个代理） | 已知开放 bug，多个 harness 可复现 | 社区修法是在两个子代理提示词后追加"勿调用 /code-review 或派生代理，直接审查"一行 |
| 每次运行都找出新问题 | 无收敛保证，坏味的判断题部分导致结果漂移 | 把通过当作线索清单，处理有引用规则支撑的项后停止，不要循环跑到全绿 |
| 每工单审还是攒到最后审 | 技能不做规定 | 每工单审让 Spec 轴有单一明确规格（implement 采用的模式），攒批则能捕捉工单间交互 |
| PR 模板冲突 | `pr` 不读 `.github/pull_request_template.md` | 在仓库的代理文档中裁决两个竞争指令 |
| 正文随评审演进而过时 | 技能只在写作时点输出一次 | 大改之后重新让代理写正文，它会沿用同一形状 |

`pr` 侧还有两条功能边界：它不打开 PR（`/to-pr` 类提案仍是开放议题），也不整理评审意见回流的分诊。对"全文墙"的防御内建在指令中：跳过开场白、行文精短、选最小视图，通常一个视觉而几乎不会全用；若正文巨大是因为 diff 巨大，问题在 PR 尺寸本身，`pr` 不会替你拆分。

Sources: [code-review.md](docs/engineering/code-review.md#L49-L77)
Sources: [code-review.md](docs/engineering/code-review.md#L79-L81)
Sources: [pr.md](docs/engineering/pr.md#L27-L45)
Sources: [pr.md](docs/engineering/pr.md#L35-L71)

## 验收清单

两个技能各有一份"It's working if"自检清单，可直接用于验证安装与运行质量。`code-review` 的合格线：坏 ref 或空 diff 在派发任何子代理前拒绝启动；报告以 `## Standards` 与 `## Spec` 两个分立块到达；每条 Standards 发现引用仓库规则或十二坏味之一并附代码块，每条 Spec 发现引用规格原文；结尾给出各轴最严重问题且不选全局赢家；无规格时 Spec 块如实说明而非从代码反推。`pr` 的合格线：不看 diff 只看 Summary 视觉就能说出 PR 改了什么；正文无开场白、直接从 Summary 标题开始；Evidence 展示真实的前后对照而非"测试通过"的声明；每个 PR 都声明门型与爆炸半径，且单向门会让你放慢速度。

Sources: [code-review.md](docs/engineering/code-review.md#L83-L89)
Sources: [pr.md](docs/engineering/pr.md#L65-L70)

## 延伸阅读

理解本页后，建议按以下顺序继续：[implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai) 展示上游如何显式调用本页的审查技能；[retro 与 wizard：环境复盘改进与人工步骤向导](16-retro-yu-wizard-huan-jing-fu-pan-gai-jin-yu-ren-gong-bu-zou-xiang-dao) 解释链条中如何反哺审查标准；[to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu) 说明 Spec 轴所对照文档的生产方式；若想了解技能调用与依赖的通用约定，见 [技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze)。