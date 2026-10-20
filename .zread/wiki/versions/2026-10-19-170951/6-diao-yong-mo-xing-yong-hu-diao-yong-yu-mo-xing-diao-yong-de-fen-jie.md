在这个仓库里，每个 `SKILL.md` 都是一个技能，而把这些技能一分为二的只有一条轴：**调用**，即"谁能触达它"。本页解释这条轴的两侧语义（用户调用与模型调用）、承载分界的成对开关、各夹具如何执行排除、不可逾越的可达性不变量，以及仓库如何用 README 分组把这条边界记成公开账本。规则的本体维护在 `.agents/invocation.md`，由仓库根部的 `CLAUDE.md` 以一句话指向它。

Sources: [.agents/invocation.md](.agents/invocation.md#L1-L8), [CLAUDE.md](CLAUDE.md#L19)

## 一条轴：谁能触达这个技能

分类学上的第一性事实是：这个仓库不存在第三种技能。`CLAUDE.md` 明确规定，每个 `SKILL.md` 要么是 user-invoked（用户调用），要么是 model-invoked（模型调用），二选一，没有中间态。判据不是技能的功能域、桶归属或复杂度，而是唯一的可达性问题：除了人类键入技能名之外，模型是否也能触达它。

Sources: [CLAUDE.md](CLAUDE.md#L19), [.agents/invocation.md](.agents/invocation.md#L3)

两类技能构成的可达性关系如下图所示。注意图中的两种箭头：实线代表真实可发生的触达路径，虚线代表被夹具排除或被不变量禁止的路径。

```mermaid
flowchart LR
    Human["人类用户"]
    Model["模型"]
    UI["user-invoked 技能<br>（如 ask-matt）"]
    UI2["user-invoked 技能<br>（如 to-spec）"]
    MI["model-invoked 技能<br>（如 grilling）"]
    MI2["model-invoked 技能<br>（如 tdd）"]
    Human -->|"键入 /技能名"| UI
    Human -->|"键入 /技能名"| UI2
    Human -->|"键入 /技能名"| MI
    Human -->|"键入 /技能名"| MI2
    Model -->|"读到触发语后自动调用"| MI
    Model -->|"自动调用"| MI2
    Model -.->|"被夹具排除，无法触达"| UI
    Model -.->|"被夹具排除，无法触达"| UI2
    UI -->|"Skill tool 显式调用"| MI
    MI -->|"Skill tool 显式调用"| MI2
    UI -.->|"不可调用"| UI2
    MI -.->|"不可调用"| UI2
```

Sources: [.agents/invocation.md](.agents/invocation.md#L5-L8)

## 两类技能的完整语义

**用户调用** 技能只能被人类键入其名字而触达。它的存在意义是**编排**：顶层 README 的 Reference 一节把 user-invoked 技能描述为"你键入时才可达（如 `/grill-me`），它们的职责是编排"。也就是说，主流程的主导权，包括何时开始质询、何时切规格、何时实现，始终握在人手里。

Sources: [.agents/invocation.md](.agents/invocation.md#L5), [README.md](README.md#L209-L211)

**模型调用** 技能是默认形态：模型或用户都可以触达。README 把它们定义为"持有可复用纪律"，即 `tdd`、`grilling`、`code-review` 这类可被任何编排流程反复驱动的底层能力。是否保持模型调用有一条判定问题：**模型能否在任务契合时有用自主地够到它？** 注意这句话的限定：复用是把一段指令提取成技能的理由，但不是让它保持模型调用的测试标准。

Sources: [.agents/invocation.md](.agents/invocation.md#L6), [README.md](README.md#L211)

两类技能在各维度上的差异汇总如下：

| 维度 | user-invoked（用户调用） | model-invoked（模型调用） |
|---|---|---|
| 可达者 | 仅人类键入技能名 | 模型或用户 |
| 仓库默认 | 非默认，需显式声明 | 默认，不写任何标记即为它 |
| Claude Code 开关 | frontmatter 中 `disable-model-invocation: true` | 缺省该字段 |
| Codex 开关 | `agents/openai.yaml` 中 `policy.allow_implicit_invocation: false` | 省略整个 `policy` 块 |
| description 受众 | 面向人：浏览斜杠命令列表时读的一句话摘要 | 面向模型：保留丰富触发语以便自动调用命中 |
| 典型职责 | 编排流程 | 可复用纪律 |
| 能否被其他技能调用 | 不能（不变量，见下文） | 能（Skill tool 显式命名） |

Sources: [.agents/invocation.md](.agents/invocation.md#L5-L6), [README.md](README.md#L211)

## 边界的物理载体：一对跨夹具的开关

分界不是文档里的口号，而是落在每个技能目录的两份文件上。仓库约定每个技能必须在 `SKILL.md` 旁边带一份 `agents/openai.yaml`：它存放 Codex 技能选择器的 UI 元数据（`interface.display_name` 与 `interface.short_description`），并且对用户调用技能额外持有与 `disable-model-invocation` 配对的 `policy.allow_implicit_invocation: false`。两侧开关必须成对出现，因为"每个夹具用自己的方式把用户调用技能挡在模型可达范围之外"，单独声明任何一个都只关上一扇门。

Sources: [.agents/invocation.md](.agents/invocation.md#L5, L10)

排除机制在两个夹具中的落点如下图所示：

```mermaid
flowchart TB
    subgraph SkillDir["单个技能目录"]
        F["SKILL.md<br>（frontmatter）"]
        Y["agents/openai.yaml"]
    end
    F -->|"disable-model-invocation: true"| CC["Claude Code：<br>把技能移出模型可见集合"]
    F -->|"字段缺省"| CC2["Claude Code：<br>模型可依据 description 自动调用"]
    Y -->|"policy.allow_implicit_invocation: false"| CX["Codex：<br>关闭隐式调用"]
    Y -->|"policy 块缺省"| CX2["Codex：<br>隐式调用保持开启"]
    Y -->|"interface.display_name<br>interface.short_description"| P["Codex 技能选择器 UI"]
```

Sources: [.agents/invocation.md](.agents/invocation.md#L5, L10)

拿仓库里一对真实技能做对照，两侧的文件形态差异一目了然。`setup-matt-pocock-skills` 是用户调用侧的标本，`grilling` 是模型调用侧的标本；`ask-matt`（路由器）与前者同构：

| 文件与关注点 | setup-matt-pocock-skills（user-invoked） | grilling（model-invoked） |
|---|---|---|
| SKILL.md 禁用标记 | 有：`disable-model-invocation: true` | 无：frontmatter 只有 `name` 与 `description` |
| description 写法 | "Configure this repo... Run once before first use of the other engineering skills"（给人读的动作摘要） | "Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases"（含触发语的模型钩子） |
| openai.yaml policy 块 | 有：`allow_implicit_invocation: false` | 无：整个 `policy` 块省略 |
| openai.yaml interface 块 | 有（display_name + short_description） | 有（display_name + short_description） |

Sources: [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L1-L5), [skills/engineering/setup-matt-pocock-skills/agents/openai.yaml](skills/engineering/setup-matt-pocock-skills/agents/openai.yaml#L1-L6), [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L1-L4), [skills/productivity/grilling/agents/openai.yaml](skills/productivity/grilling/agents/openai.yaml#L1-L4), [skills/engineering/ask-matt/SKILL.md](skills/engineering/ask-matt/SKILL.md#L1-L5)

## 不变量：用户调用技能只属于人类

整个调用模型最关键的一条不变量是：每个夹具都会以自己的方式把用户调用技能挡在模型可达范围之外，因此**除了人类，没有任何东西能触发它，其他技能也不行**。由此推出单向的可达规则：用户调用技能可以调用模型调用技能，但它永远触达不了另一个用户调用技能。这条规则同样是双向封闭的：模型调用技能同样无法越过边界去调用用户调用技能。

Sources: [.agents/invocation.md](.agents/invocation.md#L8)

不变量有一个直接的写作推论：当某个技能的步骤以前置条件的方式依赖一个用户调用技能（例如 `setup-matt-pocock-skills`），作者必须把它措辞成给人执行的指令，即"告诉用户运行 `/setup-matt-pocock-skills`"，而不能写成一次 Skill tool 调用。用序列图表达这个边界处的协议：

```mermaid
sequenceDiagram
    participant H as 用户
    participant A as 代理（执行某技能的步骤）
    Note over A: 该步骤的前置条件是一个<br>user-invoked 技能
    A->>H: 转述成人读指令："告诉用户运行 /setup-matt-pocock-skills"
    H->>H: 键入斜杠命令，由用户亲手触发
    Note over A: 代理始终不把该技能<br>当作 Skill tool 的调用目标
```

Sources: [.agents/invocation.md](.agents/invocation.md#L22)

顺带一提边界的另一侧：模型调用技能之间的依赖，是通过显式命名调用 Skill tool 来表达的，而不是深层相对路径引用或裸的 `/skill` 提法；这套措辞约定的完整规则属于技能间调用的主题，本页只需记住它与不变量的关系：**这套约定只在被点名技能是模型调用时成立**。

Sources: [.agents/invocation.md](.agents/invocation.md#L16-L22)

## 账本：README 中的公开分组

这条边界不只是每个技能目录里的私有标记，仓库还把它升级为公开的分类账本：顶层 `README.md` 与两个 promoted 桶（`engineering/`、`productivity/`）的 `README.md` 都把条目分成 **User-invoked** 与 **Model-invoked** 两组；非 promoted 桶（如 `misc/`）则不分组，维持扁平列表。桶级 README 甚至在分组标题下重述了各自的开关写法，让浏览者不用打开文件就能判断一个技能的调用形态。

Sources: [.agents/invocation.md](.agents/invocation.md#L12), [CLAUDE.md](CLAUDE.md#L15), [skills/engineering/README.md](skills/engineering/README.md#L5-L7), [skills/misc/README.md](skills/misc/README.md#L1-L8)

按账本统计，promoted 集合共 27 个技能，分布如下：

| 桶 | User-invoked（11 + 5 = 16 个） | Model-invoked（9 + 2 = 11 个） |
|---|---|---|
| engineering | ask-matt、grill-with-docs、triage、improve-codebase-architecture、setup-matt-pocock-skills、to-spec、to-tickets、implement、implement-spec、wayfinder、retro | prototype、diagnosing-bugs、research、tdd、domain-modeling、codebase-design、code-review、pr、wizard |
| productivity | grill-me、handoff、teach、to-questionnaire、wait-what | grilling、writing-for-agents |

Sources: [README.md](README.md#L217-L241), [README.md](README.md#L247-L258)

账本本身就揭示了设计意图的分布规律：编排类、入口类、一次性配置类技能全部落在用户调用侧（例如 `implement`、`implement-spec`、`wayfinder`、`retro` 这类驱动完整流程的技能），而可复用纪律类技能全部落在模型调用侧（例如 `tdd` 被 `implement` 在预定接缝处驱动、`code-review` 作为两个实现技能的收尾步骤、`grilling` 是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder`、`improve-codebase-architecture` 共享的质询原语）。入口被人把守，纪律供机器复用，两边各司其职。

Sources: [README.md](README.md#L226-L228), [README.md](README.md#L257)

## description 的双面受众

这条轴还决定了 `description` 字段的写法分裂：同一字段在两类技能里面对不同读者。用户调用技能的 description 是**面向人的**：一个供人浏览斜杠命令列表时阅读的一句话摘要，并且要剥掉触发语列表（"Use when the user says..."）；`setup-matt-pocock-skills` 的 "Run once before first use of the other engineering skills" 就是典型的人读摘要。

Sources: [.agents/invocation.md](.agents/invocation.md#L5), [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L3)

模型调用技能的 description 则是**面向模型的**：保留丰富触发语句式（"Use when the user wants..., mentions..., asks for..."），让自动调用得以命中；`grilling` 的 "Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases" 是标准范例。写作者在两侧之间迁移一个技能时，必须同步改写 description 的受众与句式，否则要么模型拿到一段没有钩子的摘要，要么人读到一个塞满触发语的条目。

Sources: [.agents/invocation.md](.agents/invocation.md#L6), [skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L3)

## 被动引用与主动调用的分界

调用模型还有一条容易误判的次级边界：引用一个领域词汇表不等于调用一个技能。仅仅为了词汇而*阅读* `GLOSSARY.md`，是一行散文指针，不是 `domain-modeling` 技能；只有主动的构建与磨砺纪律（挑战术语、做边界场景推演、写 ADR、就地更新 `GLOSSARY.md`）才算调用 `domain-modeling`。换句话说，分界不只存在于"谁触发"之间，也存在于"读一份文件"与"执行一门纪律"之间。

Sources: [.agents/invocation.md](.agents/invocation.md#L26)

## 延伸阅读

调用模型是理解本仓库其余机制的底座。建议按以下顺序继续：

- 想看 `SKILL.md` frontmatter 与 `agents/openai.yaml` 的完整字段解剖（本页只展开了与调用相关的字段），请读 [技能剖析：SKILL.md、frontmatter 与 openai.yaml 元数据](5-ji-neng-pou-xi-skill-md-frontmatter-yu-openai-yaml-yuan-shu-ju)。
- 想掌握模型调用技能之间"显式命名调用 Skill tool"的完整措辞规则（一次一个技能、两次调用怎么说、路由散文为何豁免），请读 [技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze)。
- 想看用户调用技能组成的全景路由图（`ask-matt` 如何把人导向正确的入口），请读 [ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu)。
- 想理解五个桶与 promoted 集合如何框定这份账本的范围，请读 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he)。