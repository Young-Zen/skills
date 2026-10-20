本页拆解 `grilling` 技能的运行机制：它如何把一次质询会话建模为**设计树**（design tree），如何以**前沿**（frontier）决定"现在能问什么"，以及如何用**轮次**（round）组织提问节奏。这是对齐层的机制核心，grill-me、grill-with-docs 等包装技能的会话行为差异不在本页展开。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L1-L5)

## 为什么称它为"原语"

`grilling` 的定位是**原语**（primitive）：质询技术的唯一事实来源，集中保存在一处，让任何需要访谈环节的技能直接复用，而不是各自发明一套。仓库文档明确写道："grilling is a primitive, not a step you schedule: the single source of truth for the interview technique"。

它的物理形态印证了这一极简定位：`skills/productivity/grilling/` 目录下只有 `SKILL.md` 和 `agents/openai.yaml` 两个文件，没有状态文件、脚本或模板。全部可操作指令只有五个段落，外加一段格式模板，整个机制浓缩在约 25 行英文散文里。机制越纯，依赖它的技能就越不容易与它产生实现漂移。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L85-L87)

整个仓库有五个技能通过显式 Skill tool 调用到达这个原语。其中 `grill-me` 的完整函数体只有一行指令"Call the Skill tool with \"grilling\""，是"薄包装复用原语"最极端的样本；`grill-with-docs` 则按仓库的两调用约定，一次步骤里点名两个技能。

| 调用方 | 调用方式 | 证据位置 |
| --- | --- | --- |
| grill-me | 单次调用 `"grilling"` | [grill-me/SKILL.md](skills/productivity/grill-me/SKILL.md#L1-L8) |
| grill-with-docs | 两次调用：`"grilling"` 与 `"domain-modeling"` | [grill-with-docs/SKILL.md](skills/engineering/grill-with-docs/SKILL.md#L1-L8) |
| triage | 请求需要补全时，两调用 `"grilling"` 与 `"domain-modeling"` | [triage/SKILL.md](skills/engineering/triage/SKILL.md#L76) |
| wayfinder | 决策工单的默认解决路径与地图定界，两调用 | [wayfinder/SKILL.md](skills/engineering/wayfinder/SKILL.md#L79) |
| improve-codebase-architecture | 用户选定候选后，调用 `"grilling"` 走查决策树 | [improve-codebase-architecture/SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L64) |

依赖的表述方式本身也是仓库约定的一部分：依赖必须写成对 Skill tool 的显式指令（`Call the Skill tool with "grilling"`），而不是深层文件交叉引用，也不是留给模型自行解读的 `/skill` 式提法；且 Skill tool 每次只接受一个技能，需要两个技能的步骤必须写成两次调用。

Sources: [.agents/invocation.md](.agents/invocation.md#L14-L22)

```mermaid
graph TD
    subgraph 用户输入触发的包装
        GM["grill-me<br/>user-invoked"]
        GWD["grill-with-docs<br/>user-invoked"]
    end
    subgraph 流程中途调用 grilling 的技能
        TR["triage"]
        WF["wayfinder"]
        ICA["improve-codebase-architecture"]
    end
    GR["grilling<br/>model-invoked 原语"]
    DM["domain-modeling"]
    GM -- "Skill tool ×1" --> GR
    GWD -- "Skill tool ×2" --> GR
    GWD -- "Skill tool ×2" --> DM
    TR -- "需要补全时" --> GR
    TR --> DM
    WF -- "决策工单默认路径" --> GR
    ICA -- "选定候选后" --> GR
```

## 触发机制：全家唯一可被模型调用的技能

仓库把技能分成两个调用轴：**user-invoked** 只能由人打字触发（frontmatter 写 `disable-model-invocation: true`），**model-invoked** 则模型与用户都可到达，是默认形态，其 `description` 面向模型并保留丰富的触发短语（"Use when the user wants…, mentions…"）以便自动调用命中。

Sources: [.agents/invocation.md](.agents/invocation.md#L3-L8)

`grilling` 走的是默认形态：它的 frontmatter 没有 `disable-model-invocation` 字段，description 里写着 "Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases"，正是模型侧的触发短语风格。官方文档特别强调：它是质询家族里唯一 model-invoked 的技能，"所以你很少需要手动输入它"。对比之下，`grill-me` 的 frontmatter 明确带 `disable-model-invocation: true`，二者构成了调用轴的两端。

| 对比项 | grilling | grill-me |
| --- | --- | --- |
| frontmatter 限制字段 | 无（默认模型可调） | `disable-model-invocation: true` |
| description 面向 | 模型（含触发短语） | 人（一行摘要） |
| 功能范围 | 完整质询机制本体 | 一行委托调用 |
| 仓库分组 | Model-invoked | User-invoked |

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L1-L4), [skills/productivity/grill-me/SKILL.md](skills/productivity/grill-me/SKILL.md#L1-L4), [skills/productivity/README.md](skills/productivity/README.md#L12-L15)

`grilling` 旁边同样挂着一个 `agents/openai.yaml`，但内容只有 Codex 选择器用的 UI 元数据：`display_name: "Grilling"` 与一句短描述 "Stress-test thinking a round of questions at a time"，没有 policy 块，这与"无限制、默认模型可调"的 frontmatter 完全一致。

Sources: [agents/openai.yaml](skills/productivity/grilling/agents/openai.yaml#L1-L4)

## 三个概念：设计树、前沿、轮次

机制建立在三个概念上，官方文档称之为 "The skill rests on three ideas"：**设计树**是主题的模型，决策挂着决策；**前沿**是所有前置条件均已落定的决策集合，是代理此刻唯一被允许提出的问题范围；**轮次**则是一次前沿，整组提出、整组回答。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L21-L25), [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L6-L8)

SKILL.md 对这三者的指令化表述非常紧凑：把访谈建模为设计树，"every decision branches into the decisions that hang off it"；以轮次驱动树的遍历，前沿定义为"every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet"，并且明确"Ask the whole frontier in one round"，随后必须等用户整轮作答才能继续。

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L6-L8)

轮次之间靠一条依赖规则衔接：用户每轮的回答会重塑树形，已落定的决策把前沿向外推，解锁原本被阻塞的问题；代理重算前沿再问下一轮。关键约束是"一个问题若依赖本轮仍开放的其他问题，就属于**更晚的**轮次，不属于本轮"。这条规则直接回应了"一次问一整轮会不会丢掉早期答案本可引出的问题"这一最常见质疑：同一轮内的问题彼此不依赖，因此本轮任何一个回答都不可能使本轮另一个问题失效；而下一轮问什么，是代理根据你的回答重算出来的。

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L26), [docs/productivity/grilling.md](docs/productivity/grilling.md#L57-L58)

```mermaid
flowchart TD
    A[会话开始] --> B[构建设计树<br/>决策挂决策]
    B --> C[计算前沿<br/>前置全部落定的决策]
    C --> D[整轮提出<br/>每题编号 + 推荐答案]
    D --> E[等待用户整轮作答]
    E --> F{本轮回答<br/>是否推翻本轮其他假设?}
    F -- 是 --> G[告知代理<br/>下一轮重开受影响分支]
    G --> C
    F -- 否 --> H[前沿外扩<br/>被解锁的问题进入下一轮]
    H --> I{前沿为空?}
    I -- 否 --> C
    I -- 是 --> J[请求用户确认共识达成]
    J --> K[确认后才可行动]
```

**提问节奏**因此处在一个刻意的中间态：既不是一次只问一个问题，也不是把所有问题一次性倒出来。官方文档的表述是 "It does not ask one question at a time, and it does not ask everything at once"，理想状态的量化特征是"问题数保持高，轮次数保持低"。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L5), [docs/productivity/grilling.md](docs/productivity/grilling.md#L77-L83)

对默认节奏不满意是受支持的配置而非权宜之计：在全局 `CLAUDE.md` 加一句 `When grilling, ask one question at a time.` 即可退回串行模式。文档记录了部分用户（阅读较慢者、第二语言使用者、借串行格式帮助专注者）确实更偏好逐题模式。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L45-L52)

## 轮次内的问题格式：编号、标题与推荐答案

每轮内的问题有固定版式：`❓` 后跟编号与标题，随后是可含多段、多选项的题干，推荐答案单独占一行 `➡️`。这个版式的目的在文档里说得很直白：让你可以按编号作答（"1 yes, 2 the second option, 3 no, here's why"），而不必把问题原文引回来。

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L10-L22), [docs/productivity/grilling.md](docs/productivity/grilling.md#L27)

版式中还有一条精微的措辞规则："Word each question so \"yes\" accepts your recommended answer"，即每个问题都要措辞成"回答 yes 等于接受推荐答案"。这条规则来自一次独立变更（changeset 标记为 patch，关联 issue #706），动机是"让表示同意永远不意味着回答 no"。它把回答的认知负担压到最低：确认型回答统一为 yes，分歧才需要展开说明。

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L24), [.changeset/grilling-yes-accepts-recommendation.md](.changeset/grilling-yes-accepts-recommendation.md#L1-L6)

## 事实与决策的分工

机制另一半是**事实**与**决策**的严格分家。找事实是代理自己的职责，永远不该转嫁给用户："Finding _facts_ is your job, never the user's"。当前沿问题需要环境事实（文件系统、工具等）时，代理应派发 sub-agent 去查明，而不是反问用户任何自己能查到的东西。

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L28), [docs/productivity/grilling.md](docs/productivity/grilling.md#L29)

关键的并发语义是**不阻塞**："Don't block on it: a running exploration is an unsettled prerequisite"。一条正在运行的调查只是一个未落定的前置条件，只有位于它下游的问题才需要等待 sub-agent 回报，前沿的其余部分照常发问。与之对偶的句子划定了决策的归属："The _decisions_ are the user's: put each to them and wait"，决策必须摆到用户面前并等待。

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L28)

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as 代理
    participant S as 子代理(查事实)
    A->>U: 第 N 轮: 前沿全部问题 + ➡️推荐答案
    A->>S: 派发环境事实调查 (不阻塞本轮)
    S-->>A: 事实回报
    U->>A: 按编号作答整轮
    Note over A: 事实未回报时仅其下游问题等待<br/>其余前沿照常提问
    A->>A: 重算前沿
    A->>U: 第 N+1 轮
```

"代理自问自答、跳过用户"被文档定性为运行期 bug 而非特性，而技能文本把事实与决策分开写，正是针对这一失败模式的防御。它最常见的发作场景是：另一个技能（如 triage 解决工单时）调用 grilling，代理把那个任务误当作继续推进的许可。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L63-L64)

## 终局：空前沿与确认门

会话的完成条件由前沿状态定义："The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed"，即设计树每个分支都被走过，没有任何东西被默认假设。但空前沿并不等于行动许可：下一句是硬约束 "Do not act on it until the user confirms you have reached a shared understanding"。**确认门**（confirmation gate）把"理解对齐"的判定权留给用户，防止代理在前沿清空后径直开工。

Sources: [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L30)

确认门在实际运行中有一个已知弱点："It ran out of questions and started building" 是用户报告的真实症状。文档对此的诊断是：技能的完成以用户确认共识为准，而非前沿清空，但更弱、更快的模型仍会跳过这扇门，低算力或非前沿模型上报告最集中。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L60-L61)

## 设计边界：前沿的已知局限与刻意的"不作为"

前沿机制自身有一条被文档坦然承认的边界：**前沿靠判断力选择，不是从图上算出来的**（"The agent chooses it by judgement; it does not compute it from a graph"）。因此代理可能把两个问题放进同一轮，事后才发现其中一个答案本应改变另一个。唯一的护栏是用户开口指出，这会让受影响的分支在下一轮重开。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L31)

围绕这个原语，仓库有两份 out-of-scope 决议界定了它"刻意不做"的事，理解这两条边界与理解机制本身同样重要：

| 拒绝的需求 | 理由 | 替代控制 |
| --- | --- | --- |
| 给问题数加硬上限 | 质询刻意开放：有的方案三问即透，有的要五十问；固定上限要么截断难题要么在易题上显得武断 | 自然语言：让代理收尾，或随时停下并接受当前方案 |
| 走 harness 原生提问 UI | 技能须保持 harness 中立的纯文本；结构化选择器会把模型推向"预烤答案的多选题"，与质询的开放题本质相反 | 在自己的 `CLAUDE.md` 写偏好（如"grilling 时用 AskUserQuestion"） |

Sources: [.out-of-scope/question-limits.md](.out-of-scope/question-limits.md#L1-L19), [.out-of-scope/native-question-tool.md](.out-of-scope/native-question-tool.md#L1-L20)

轮次式提问本身也有沿革可考：它曾以独立技能 `/batch-grill-me` 的形态短暂发布，随后并入 `grilling` 本体，使所有构建于原语之上的技能（grill-me、grill-with-docs、triage、wayfinder）一次性同时获得该能力；因此现在既没有 `batch-grill-me` 可装，也没有独立的串行版技能。这是"原语收拢机制、包装只做委托"架构的直接收益：机制升级一次，全家生效。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L54-L55)

## 验证清单：会话正常工作的七个信号

官方文档给出了一张可操作的验证清单，逐条对应上文拆解过的机制部件：

- 轮次以编号列表到达，每题推荐答案单独占 `➡️` 行，整轮可按编号作答（对应问题格式）。
- 同一轮内没有任何问题依赖同轮另一问题先作答（对应前沿依赖规则）。
- 后续轮次会提出第一轮不可能提出的问题（对应前沿外扩）。
- 它自己去查事实（读文件、派 sub-agent）而不是问你它能查到的东西（对应事实/决策分工）。
- 后台运行的调查不卡住整轮，只有依赖它的问题在等（对应不阻塞语义）。
- 结束时请你确认理解已对齐，而不是径直开工（对应确认门）。
- 问题数保持高而轮次数保持低（对应轮次设计目标）。

Sources: [docs/productivity/grilling.md](docs/productivity/grilling.md#L75-L83)

## 衔接阅读

机制之上是两种典型包装形态：不带状态的入口与边问边写文档的入口，详见 [grill-me 与 grill-with-docs：无状态与有状态质询](10-grill-me-yu-grill-with-docs-wu-zhuang-tai-yu-you-zhuang-tai-zhi-xun)；与 grilling 成对出现的词汇表与 ADR 沉淀机制见 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr)。调用轴与 Skill tool 显式调用约定的完整规则见 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie) 与 [技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze)。若想看这个原语在更大流程中的嵌用法，可继续阅读 [wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin) 与 [triage：分诊角色状态机与标签映射](18-triage-fen-zhen-jiao-se-zhuang-tai-ji-yu-biao-qian-ying-she)。