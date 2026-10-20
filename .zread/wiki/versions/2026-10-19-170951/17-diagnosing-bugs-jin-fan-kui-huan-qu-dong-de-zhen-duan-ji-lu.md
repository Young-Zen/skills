`diagnosing-bugs` 是技能集中专为难缠缺陷与性能回归设计的诊断工作流技能。它位于 `skills/engineering/diagnosing-bugs/`，配套文档在 `docs/engineering/diagnosing-bugs.md`。它的核心主张只有一条：在存在一条**紧**反馈环（一条已运行过、能在当前缺陷上变红、修复后变绿的命名命令）之前，代理不得形成任何理论。六个阶段（构建反馈环、复现并最小化、假设、插桩、修复加回归测试、清理）之间的推进靠门禁条件而非清单勾选，而 Phase 1 拿走了不成比例的精力投入，因为它几乎是唯一"难"的阶段。

## 技能定位与文件构成

这个技能由三个文件组成，各自承担明确的角色。`SKILL.md` 是全部行为纪律的载体，frontmatter 中的 description 定义了触发词（"diagnose"、"debug this"，或报告某物 broken/throwing/failing/slow）；`agents/openai.yaml` 提供跨代理的展示元数据；`scripts/hitl-loop.template.sh` 是整个技能集中唯一随技能附带的可执行脚本，作为"人必须在环上"时的最后手段。

| 文件 | 角色 | 规模 |
| --- | --- | --- |
| `skills/engineering/diagnosing-bugs/SKILL.md` | 六阶段纪律、门禁条件、脱敏规则的唯一来源 | 139 行 |
| `skills/engineering/diagnosing-bugs/agents/openai.yaml` | 代理接口元数据（display_name 与 short_description） | 4 行 |
| `skills/engineering/diagnosing-bugs/scripts/hitl-loop.template.sh` | 人在环（HITL）复现循环模板，可复制后编辑步骤 | 45 行 |

调用方式是双通道的：用户可以直接输入 `/diagnosing-bugs`，代理也会在任务匹配时自行触发。它在 `ask-matt` 路由表中有专属条目：路由键是 "Something's broken"，指向本技能，并注明它"在拥有紧反馈环之前拒绝理论化"。定位上是**随取随用的独立技能**：不保存状态、不需要前置设置，从"某物坏了"开始，到修复与回归测试落地为止。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L1-L4), [openai.yaml](skills/engineering/diagnosing-bugs/agents/openai.yaml#L1-L4), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L7-L11), [SKILL.md](skills/engineering/ask-matt/SKILL.md#L50), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L90-L92)

## 第一性原理：为什么是"紧反馈环"

技能对默认行为的诊断非常明确：面对一份 bug 报告，编码代理的默认反应是**读代码然后猜**。本技能存在的意义就是堵死这条路径。它的机制表述为一条单向门：不存在能变红的命令，就不存在 Phase 2；而环一旦存在，后续的一切（二分、假设检验、插桩）都只是机械地消费这个环。这正是"紧反馈环驱动的诊断纪律"这个标题的含义：纪律的对象不是诊断步骤本身，而是诊断的前提条件。

```mermaid
flowchart LR
    Loop["紧反馈环<br/>一条红变绿命令"]
    Loop -->|"反复运行"| P2["Phase 2<br/>复现 + 最小化"]
    Loop -->|"缩小假设空间"| P3["Phase 3<br/>3–5 条可证伪假设"]
    Loop -->|"一次一个变量"| P4["Phase 4<br/>插桩验证"]
    Loop -->|"repro 转化为测试"| P5["Phase 5<br/>修复 + 回归测试"]
    Loop -->|"重跑原始场景"| P6["Phase 6<br/>清理收尾"]
    style Loop fill:#f9f,stroke:#333
```

"紧"被拆解为四个可检验的判据，缺一不可。注意第四条：环必须能被代理**无人值守地运行**，人的参与只允许通过 `scripts/hitl-loop.template.sh` 这一个受控通道。

| 判据 | 要求 |
| --- | --- |
| 可变红（Red-capable） | 驱动真正的缺陷代码路径，断言**用户的原始症状**，而非"没崩溃" |
| 确定性 | 每次运行给出相同判定（flaky 缺陷：钉住一个高复现率） |
| 快 | 以秒计，而非以分钟计 |
| 代理可运行 | 可无人值守执行；人仅在环上时走 HITL 脚本 |

技能甚至预设了失败模式的自查：如果你发现自己在该命令存在之前就开始读代码构造理论，应当立刻停下，因为"直接跳到假设正是本技能要防止的那个失败"。

Sources: [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L3-L5), [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L18-L22), [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L57-L66)

## Phase 1 深入：构建、收紧与失败协议

### 十种构建手段的偏好序

`SKILL.md` 列出十种构建反馈环的手段，按偏好大致排序。排序逻辑是自治程度递减：越靠前越接近"纯代理可运行"，越靠后越多人的介入。

| 序 | 手段 | 适用场景 |
| --- | --- | --- |
| 1 | 在能触达缺陷的接缝处写失败测试 | 单元 / 集成 / e2e 皆可 |
| 2 | 对运行中的开发服务器发起 curl / HTTP 脚本 | 服务端缺陷 |
| 3 | 带夹具输入的 CLI 调用，stdout 对比已知良好快照 | 命令行工具 |
| 4 | 无头浏览器脚本（Playwright / Puppeteer）断言 DOM / console / 网络 | UI 缺陷 |
| 5 | 重放捕获的追踪（真实请求 / 载荷 / 事件日志落盘后隔离重放） | 难以现场复现的线上缺陷 |
| 6 | 一次性线束（最小系统子集，单函数调用） | 局部逻辑缺陷 |
| 7 | 属性 / 模糊循环（1000 个随机输入找失败模式） | "有时输出错误"类缺陷 |
| 8 | 二分线束（可交给 `git bisect run`） | 缺陷出现在两个已知良好状态之间 |
| 9 | 差分循环（同一输入跑新旧版本，diff 输出） | 回归类缺陷 |
| 10 | HITL bash 脚本（附带模板） | 人必须点击操作的场景，最后手段 |

技能对这一步的态度写在明面上："投入不成比例的精力。激进、有创造力、拒绝放弃"，并给出一个朴素的断言：构建对了反馈环，缺陷等于修好了九成。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L24-L37), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L24-L37)

### 收紧：把环当产品迭代

拿到"一个"环只是起点，技能要求继续收紧，沿三个维度迭代：更快（缓存环境搭建、跳过无关初始化、缩小测试范围）、更锐（断言具体症状而非"没崩溃"）、更确定（钉住时间、播种随机数、隔离文件系统、冻结网络）。它给出的量化基准是："一个 30 秒的 flaky 环几乎等于没有环；一个 2 秒的确定性环才叫紧，那是调试超能力。"

对非确定性缺陷，目标被显式重定义：不是追求干净复现，而是**提高复现率**。把触发器循环 100 次、并行化、加压、缩窄时间窗口、注入 sleep。50% 概率的 flake 是可调试的，1% 不是，所以持续抬高复现率直到可调试为止。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L39-L47), [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L49-L51), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L39-L41)

### 失败协议：构建不出环时必须停下

这是本技能纪律性最强的条款。当代理真的无法构建反馈环时，它被要求：显式停下并说明；列出已尝试的手段；然后向用户索取三选一的资源：(a) 能复现缺陷的环境访问权，(b) 脱敏后的捕获工件（HAR 文件、日志转储、core dump、带时间戳的录屏），(c) 添加临时生产环境插桩的授权。协议的收尾是硬约束：**不得在没有环的情况下继续形成假设**。这条退出路径在下文的状态机图中以独立的分支呈现。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L53-L55), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L41-L43)

## 六阶段流水线与门禁体系

六个阶段之间的关系是**门禁**而非清单：代理不能进入下一阶段，直到特定条件为真。完整的推进结构如下：

```mermaid
flowchart TD
    Start(["收到缺陷/性能回归"]) --> Redact["Redact 纪律<br/>所有输出先脱敏"]
    Redact --> P1["Phase 1 构建反馈环<br/>十种手段按偏好序尝试"]
    P1 -->|"环建成且四判据达标"| P2["Phase 2 复现 + 最小化"]
    P1 -->|"无法构建"| Fail["停下：列出尝试<br/>索取环境/工件/插桩授权"]
    Fail -.->|"禁止"| P3
    P2 -->|"复现且最小化"| P3["Phase 3 假设<br/>3–5 条排序的可证伪假设"]
    P3 --> Check{"展示排序列表给用户"}
    Check -->|"用户 AFK 不阻塞"| P4["Phase 4 插桩<br/>一次一个变量，日志带标签"]
    Check -->|"领域知识重排序"| P4
    P4 --> P5["Phase 5 修复 + 回归测试"]
    P5 --> Seam{"存在正确接缝?"}
    Seam -->|"是"| Fix["repro 转失败测试 → 证明突变落地<br/>→ 修复 → 转绿 → 重跑原始场景"]
    Seam -->|"否"| Finding["记录发现：<br/>架构阻碍缺陷锁定"]
    Fix --> P6["Phase 6 清理<br/>grep 标签、删原型、提交信息署名假设"]
    Finding --> P6
    P6 --> Done(["完成"])
    style P1 fill:#ffd,stroke:#333
    style Fail fill:#fdd,stroke:#333
```

每个门禁的通过条件可以精确表述：

| 门禁 | 必须为真的条件 |
| --- | --- |
| 进入 Phase 2 | 一条已命名、已运行并粘贴过输出的命令，能在该缺陷上变红 |
| 进入 Phase 3 | repro 已复现**且**已最小化：剩余每个元素都是缺陷所必需的 |
| 进入 Phase 4 | 存在 3–5 条排序、可证伪、各带预测的假设，且展示给用户后才测试 |
| 进入 Phase 5 | 探针映射到具体预测，一次只改一个变量，每条调试日志带 `[DEBUG-a4f2]` 式标签 |
| 宣告完成 | 原始 repro 不再复现，插桩已清除，提交信息写明哪个假设成立 |

Sources: [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L43-L53), [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L8)

## Phase 2：复现 + 最小化，缩小假设空间

Phase 2 的第一个确认项针对一个隐蔽的错误：环变红了，但红的是**旁边的缺陷**而非用户报告的那个。技能的判词是"错 bug = 错修复"，要求环产生的正是用户描述的失败模式，并捕获确切症状（错误消息、错误输出、慢的计时数据）供后续阶段验证修复。最小化环节的算法是逐个删除：对输入、调用方、配置、数据、步骤**一次删一个**，每删一次重跑环，只保留对失败"承重"的元素。完成的判定同样精确：再删掉任何一个剩余元素环都会变绿。

最小化的双重回报写在理由栏里：更小的 repro 在 Phase 3 缩小假设空间（需要怀疑的活动部件更少），并在 Phase 5 直接转化为干净的回归测试。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L68-L86), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L49-L50)

## Phase 3：可证伪假设与唯一的人工检查点

Phase 3 要求在测试**任何一条**假设之前生成 3–5 条**排序**的假设，理由是单假设生成会锚定在第一个看似合理的想法上。每条假设必须可证伪，且有一个固定句式："若 X 是原因，则改变 Y 会使缺陷消失 / 改变 Z 会使缺陷恶化。"如果写不出预测，这条假设就是一个"vibe"，要么丢弃要么磨尖。

值得注意的是整个六阶段中**唯一**的人工检查点就在这里：排序清单在测试前展示给用户，因为用户常有一条领域知识就能瞬间重排序（"我们刚部署了改动到第 3 条"）。但检查点不阻塞：用户离开时代理按自己的排序继续。这意味着不存在"插桩与修复之间"的门禁，代理可能在用户尚未认同根因前就开始写代码；文档记录了对这个门的增补请求（issue #124）仍处于开放状态，并给出对策：需要的话在调用技能时明说。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L88-L98), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L65-L66)

## Phase 4：带标签的插桩与性能分支

插桩阶段的约束是每条探针必须映射到 Phase 3 的某条具体预测，且一次只改一个变量。工具偏好序为：环境支持时用调试器 / REPL（"一个断点胜过十条日志"），其次在能区分各假设的边界上打定向日志，永远不做"全部记录然后 grep"。

纪律的精妙处在于日志的**命名约定**：每条调试日志带唯一前缀如 `[DEBUG-a4f2]`，于是结束时的清理退化为一次 grep。"未打标签的日志会幸存，打标签的日志会死掉"，这句话反向说明了为什么这个约定有效。性能回归有独立分支：日志通常是错的工具，正确路径是先建立基线测量（计时线束、`performance.now()`、profiler、查询计划），再二分，先测量后修复。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L100-L112)

## Phase 5：正确接缝、突变证明与架构发现

Phase 5 要求回归测试**写在修复之前**，但附带一个关键限定：仅当存在**正确接缝**时。正确接缝指测试能像调用点实际发生的那样 exercising 真实缺陷模式的接缝；若唯一可用的接缝太浅（缺陷需要多个调用方而测试只有单个调用方、单元测试无法复制触发缺陷的调用链），在那里写回归测试只会给出虚假信心。

更深的推论是："**不存在正确接缝这件事本身就是发现**。"代码库架构正在阻止缺陷被锁定，这一发现要被记录并在下一阶段浮现，而不是被一张浅测试掩盖。这是本技能与架构改进技能之间的天然接口：接缝缺失的诊断结论，正是接缝改造工作的输入。

对"红"本身的信任也有最近新增的证明步骤：如果是通过突变代码或夹具强行制造的失败，必须对原始副本做 `diff` 以**证明突变真的落地**，然后才允许相信这个红。这条规则来自 changeset 中的补丁记录：防止一次静默无效的编辑冒充失败测试。

修复落地的完整序列是五步闭环：把最小化 repro 转化为该接缝上的失败测试、看着它失败（必要时证明突变）、应用修复、看着它通过、用 Phase 1 的反馈环对**原始未最小化**场景重跑一次。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L114-L128), [diagnosing-bugs-prove-mutation.md](.changeset/diagnosing-bugs-prove-mutation.md#L1-L6), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L55)

## Phase 6：可 grep 的清理与知识沉淀

完成前的五项检查把整个会话的痕迹收敛干净：重跑 Phase 1 环确认原始 repro 不再复现；回归测试通过（或接缝缺失已被记录）；所有 `[DEBUG-...]` 插桩通过 grep 前缀移除；一次性原型删除或移入明确标记的调试位置；最后，**被证实为正确的假设要写进提交 / PR 信息**，让下一个调试者学到东西。最后一条是整个流程的知识出口：诊断过程最贵的产出（哪个假设为真）不随会话消失，而是沉淀进版本历史。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L130-L138), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L53)

## HITL 逃生舱：hitl-loop.template.sh 的机制

当缺陷只有人在真实终端里操作才能触发时，技能仍拒绝放弃结构化：代理复制模板脚本、编辑其中的步骤、然后**由代理运行脚本**，用户在终端里跟随提示操作，答案以可解析的格式流回代理。脚本提供两个辅助函数：`step` 显示指令并等待回车（用于登录等不应代理化的操作），`capture` 显示问题并把回答读入变量（用于观察结果）。脚本头部有一条使用要领：`capture` 的值会回显到代理能读到的终端，所以**观察结果用 capture，而登录这类操作留给 step**。结尾统一以 `KEY=VALUE` 格式打印所有捕获值，代理据此解析并继续诊断循环。

```mermaid
sequenceDiagram
    participant A as 代理
    participant S as hitl-loop.template.sh
    participant U as 用户终端
    A->>S: 复制模板并编辑步骤后运行
    S->>U: step "打开应用并登录"（等待 Enter）
    U->>S: 按 Enter 确认
    S->>U: capture "点击 Export 是否报错?"
    U->>S: 输入 y / 粘贴错误消息
    S-->>A: 打印 ERRORED=... ERROR_MSG=...（KEY=VALUE）
    A->>A: 解析输出，回到诊断循环
```

模板自带的示例恰好演示了这套分工：`step` 负责打开应用并登录，`capture ERRORED` 询问点击 Export 按钮是否抛错，`capture ERROR_MSG` 收集错误消息文本。

Sources: [hitl-loop.template.sh](skills/engineering/diagnosing-bugs/scripts/hitl-loop.template.sh#L1-L16), [hitl-loop.template.sh](skills/engineering/diagnosing-bugs/scripts/hitl-loop.template.sh#L20-L30), [hitl-loop.template.sh](skills/engineering/diagnosing-bugs/scripts/hitl-loop.template.sh#L34-L44), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L37)

## Redact：贯穿全程的脱敏纪律

诊断流程天然要求展示命令、输出和捕获工件，而这正是秘密泄露的高危通道。`SKILL.md` 为此设了独立章节，规则有三层：每个秘密先替换为 `<REDACTED>`；反馈环针对环境变量构建，让凭证留在环境而非展示内容里；捕获工件携带认证头，只引用携带信号的那几行。若脱敏后的输出不足以诊断缺陷，代理被要求明说并向用户索要。

Sources: [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L12-L16)

## 边界判断：什么时候不该用它

技能的适用边界在文档中有明确锚点：它诊断**一个你已能命名**的失败，不做主动审查；它慢而彻底是设计使然，因此不适合想一条消息内得到答案的快速问题。

| 你的处境 | 去处 |
| --- | --- |
| 能描述为症状的具体缺陷 | 本技能 |
| 有前后对比的慢接口或计时回归 | 本技能（性能分支：先测基线再二分） |
| "这代码库哪里有瓶颈？"，无具体症状 | 不是本技能，它不审计 |
| 他人提交的原始 bug 报告，未确认 | 先走 triage |
| 为设计问题写一次性代码 | prototype |
| 按计划测试先行地构建行为 | tdd |
| 修复完成后追问"什么能预防它" | retro，同会话运行 |
| 没有好接缝能锁定缺陷 | improve-codebase-architecture，需自己启动 |

与上游的 triage 存在一处文档明言的重叠：triage 的第 3 步本质上是本技能 Phase 1–2 的浅层有界实例，但两个技能文件互未提及对方。先跑 triage 不浪费，因为它的验证常常给出 Phase 1 的大部分原料；但要预期本技能会把那部分工作完整重做一遍。

Sources: [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L13-L22), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L63), [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L68-L69)

## 已知张力与安全事项

| 事项 | 现象 | 来源与状态 |
| --- | --- | --- |
| 过度触发 | 在只想快速提问时也构建复现场景，回复延迟显著；在激活阈值更低的模型上更频繁 | issue #578，四人独立报告，缓解方案未发布 |
| 缺修复前的确认门 | 插桩与修复之间无门禁，代理可在用户认同根因前写代码 | issue #124，开放中，对策是调用时明说 |
| 泄密风险 | 文档 FAQ 记录 issue #674（凭证、令牌、cookie 进入聊天 / issue / PR），称脱敏护栏提案"开放且未实现" | `SKILL.md` 已含 Redact 章节（要求 `<REDACTED>` 占位），文档 FAQ 仍按缺口描述，两者存在时间差 |
| 安全扫描误报 | Snyk 将本技能标为高风险 | 误报：它是技能集中唯一附带可执行 `.sh` 并指示运行加 curl 的技能，静态扫描器按"能做什么"而非"做了什么"评级 |

对泄密一项，两个信源值得并排陈述：技能文件层面已经存在强制的 Redact 纪律（每个秘密写 `<REDACTED>`、环针对环境变量构建、工件只引用带信号的行）；而文档页的 FAQ 仍记录着 issue #674 的原始缺口并建议用户在输出到达公开场合前把脱敏当作自己的事。安全的读法是：纪律已写入技能，但外部工件的脱敏责任尚未完全自动化。另外，`/diagnose` 这个旧名在 v1.0.0 已更名为 `/diagnosing-bugs`，任何链式引用旧名的包装技能或保存的提示词需要更新。

Sources: [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L57-L78), [SKILL.md](skills/engineering/diagnosing-bugs/SKILL.md#L12-L16)

## 验收信号：怎么确认技能在正确运行

文档给出一份可观察的行为清单，核心信号按因果顺序排列：

- 先展示命令和它的红输出，然后才给出**任何**理论；理论先行即技能未生效。
- 复现的失败是你报告的那个，不是顺路发现的邻近失败。
- 开始猜测之前先收缩 repro，并能说明为何需要每个剩余元素。
- 测试之前展示 3–5 条带可证伪预测的排序假设。
- 每条调试日志带 `[DEBUG-a4f2]` 式标签，宣告完成时 grep 该标签结果为空。
- 提交或 PR 信息写明哪个假设正确。
- 无法用测试锁定缺陷时明说，而不是写一个浅测试。

这七条信号实质上是六个门禁的用户侧镜像：用户不需要读 `SKILL.md`，只需要观察代理是否按这个顺序产出。

Sources: [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L80-L88)

## 与邻居技能的接缝及延伸阅读

`diagnosing-bugs` 的邻接关系构成一条清晰的缺陷生命周期线：上游是 triage，处理来自他人的原始报告，做同前两阶段的浅层版本；本技能做彻底版；下游是 retro，在修复落地后的**同一会话**中追问预防措施（此时会话掌握的信息多于开局）。有一个不对称值得注意：本技能从不调用 retro，因为 retro 是用户调用的技能；接缝缺失的发现则指向 improve-codebase-architecture，同样需要用户自己启动。

```mermaid
flowchart LR
    Triage["triage<br/>上游：浅层有界验证<br/>（本技能 Phase 1–2 的缩影）"] --> DB["diagnosing-bugs<br/>六阶段彻底诊断"]
    DB --> Retro["retro<br/>下游：同会话追问预防<br/>（仅用户调用，不被本技能触发）"]
    DB -->|"接缝缺失 = 发现"| ICA["improve-codebase-architecture<br/>接缝改造（用户自己启动）"]
    style DB fill:#ffd,stroke:#333
```

继续深入可沿以下路径：

- 上游与相邻的旁路工作流：[triage：分诊角色状态机与标签映射](18-triage-fen-zhen-jiao-se-zhuang-tai-ji-yu-biao-qian-ying-she)、[wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin)、[research 与 prototype：后台调查代理与一次性原型](20-research-yu-prototype-hou-tai-diao-cha-dai-li-yu-ci-xing-yuan-xing)
- 下游与接缝改造：[retro 与 wizard：环境复盘改进与人工步骤向导](16-retro-yu-wizard-huan-jing-fu-pan-gai-jin-yu-ren-gong-bu-zou-xiang-dao)、[improve-codebase-architecture 与 codebase-design：深度模块体检](21-improve-codebase-architecture-yu-codebase-design-shen-du-mo-kuai-ti-jian)
- 回归测试写法与接缝约定的细节：[tdd：红绿循环、接缝约定与测试反模式](14-tdd-hong-lu-xun-huan-jie-feng-yue-ding-yu-ce-shi-fan-mo-shi)
- 回到主流程视图：[implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai)