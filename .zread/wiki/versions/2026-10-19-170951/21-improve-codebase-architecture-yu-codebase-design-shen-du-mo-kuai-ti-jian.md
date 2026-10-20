在"旁路工作流"这一组按需介入的入口中，本页覆盖的是一对分工极为清晰的搭档：`improve-codebase-architecture` 是一个有明确流程的"体检驱动器"，负责扫描代码库、找出把浅模块变成深模块的机会，并以 HTML 报告呈现；`codebase-design` 则是整个工程技能集共享的"深度模块设计词汇"，本身不驱动任何流程。理解这两个技能的关键，是先分清"谁负责找模块、谁负责定义什么叫好模块"，再看它们如何在一次体检运行中咬合。

## 一对搭档：驱动器与词汇层

`improve-codebase-architecture` 的自我描述是"扫描代码库寻找深化机会，以可视化 HTML 报告呈现，然后对你选中的那个进行质询"，并且在前言中明确声明：本命令**受**项目的领域模型**启发**，**构建在**共享设计词汇**之上**——它要求通过 Skill 工具调用 `codebase-design` 获取词汇（**module**、**interface**、**depth**、**seam**、**adapter**、**leverage**、**locality**）及其原则，同时读取 `GLOSSARY.md` 的领域名词与 `docs/adr/` 中的决策记录，避免重新争论已有决议。`codebase-design` 则自我定位为"设计深度模块的共享词汇"，目标是**调用方的杠杆**（leverage）、**维护者的局部性**（locality）与所有人的可测试性。这一显式借用关系正是第 7 页所述 Skill 工具显式调用规则的典型用例。

| 维度 | improve-codebase-architecture | codebase-design |
| --- | --- | --- |
| 本质 | 会话驱动器：三阶段流程，会停下来提问 | 纯参考：无循环、无产物、从不提问 |
| 产物 | 系统临时目录下的自包含 HTML 报告；质询中更新 `GLOSSARY.md` 与 ADR | 无任何产物 |
| 触发方式 | 仅用户显式调用，模型不会主动使用 | 用户输入 `/codebase-design`，或模型在任务需要时自动调用 |
| 角色定位 | 周期性维护工具，为主流程排队改进想法 | 工程技能下层的共享词汇层 |

Sources: [SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L1-L14)、[SKILL.md](skills/engineering/codebase-design/SKILL.md#L1-L8)

两个技能的协作全景如下：驱动器的每个阶段都从词汇层取词，质询阶段还会进一步调用 grilling 与 domain-modeling，并通过 codebase-design 附带的深化手册探索备选接口。

```mermaid
flowchart TB
    subgraph ICA["improve-codebase-architecture：流程驱动器"]
        direction TB
        E["① Explore<br/>git log 热点 + 删除测试筛选"] --> R["② HTML 报告<br/>候选卡片，写入系统临时目录"] --> Q["③ Grilling loop<br/>就选定候选质询"]
    end
    subgraph CD["codebase-design：词汇参考"]
        direction TB
        V["词汇表与四条原则"] --- F["DEEPENING.md<br/>依赖四分类 + 接缝纪律"]
        V --- D["DESIGN-IT-TWICE.md<br/>并行子代理设计接口"]
    end
    E -. "借用词汇" .-> V
    R -. "借用词汇" .-> V
    Q --> G["grilling 技能"]
    Q --> M["domain-modeling 技能<br/>GLOSSARY.md 与 ADR"]
    Q -. "备选接口探索" .-> D
```

Sources: [SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L62-L72)、[SKILL.md](skills/engineering/codebase-design/SKILL.md#L111-L114)

## codebase-design：一套被精确固定的设计词汇

`codebase-design` 的词汇表部分以一条元规则开场："精确使用这些术语：不要用 component、service、API、boundary 替代。一致的语言才是全部意义所在。" 词汇刻意做到**尺度无关**——Module 可以是一个函数、一个类、一个包，甚至一个横跨层级的切片。其中两个定义最值得注意：Interface 不只是类型签名，而是"调用方正确使用模块所必须知道的一切"，包括不变式、顺序约束、错误模式、所需配置与性能特征；Seam 则借自 Michael Feathers，指"不编辑该处即可改变行为的位置"，且接缝放在哪里本身就是独立的设计决策。

| 术语 | 含义 | 禁用词 |
| --- | --- | --- |
| **Module** | 任何有接口与实现的东西，尺度无关：函数、类、包、跨层切片 | unit、component、service |
| **Interface** | 调用方必须知道的一切：类型签名，加上不变式、顺序约束、错误模式、配置与性能特征 | API、signature |
| **Depth** | 接口处的杠杆：调用方或测试每学习一单位接口能驱动多少行为 | 无 |
| **Seam** | Feathers 术语：不编辑该处即可改变行为的位置；接口的所在 | boundary |
| **Adapter** | 在接缝处满足接口的具体物；描述角色而非内部实质 | 无 |
| **Leverage** | 调用方从深度获得的：每单位接口学习换来更多能力 | 无 |
| **Locality** | 维护者从深度获得的：变更、缺陷、验证集中一处，修一次即处处修复 | 无 |

Sources: [SKILL.md](skills/engineering/codebase-design/SKILL.md#L10-L28)

Implementation 与 Adapter 的区分也值得单独一提：一个小适配器可以有大实现（Postgres 仓库），一个大适配器也可以有小实现（内存假件）。当话题是接缝时用 adapter，否则用 implementation。技能还用两组 ASCII 图示直观对比：深模块是"小接口 + 厚实现"，浅模块是"宽接口 + 薄透传"，并给出设计接口时的三问——能否减少方法数、能否简化参数、能否把更多复杂度藏进去。

Sources: [SKILL.md](skills/engineering/codebase-design/SKILL.md#L18-L20)、[SKILL.md](skills/engineering/codebase-design/SKILL.md#L30-L58)

## 深与浅：四条原则与被明确拒绝的表述

词汇表之后是四条原则，它们同时构成 improve-codebase-architecture 筛选候选的标准。第一，**深度是接口的属性，不是实现的属性**：深模块内部可以由小的、可替换的部件组成，只是调用方看不见它们；模块可以有自身测试使用的**内部接缝**，以及接口处唯一的**外部接缝**。第二，**删除测试**：想象删掉这个模块——如果复杂度随之消失，它就是个透传；如果复杂度在 N 个调用方处重新出现，它才真正在隐藏复杂度。第三，**接口即测试面**：调用方与测试穿越同一条接缝；如果你想测到接口"后面"去，说明模块形状不对。第四，**一个适配器是假想接缝，两个适配器才是真接缝**：除非确有东西跨越接缝变化，否则不要引入接缝。

Sources: [SKILL.md](skills/engineering/codebase-design/SKILL.md#L60-L65)

技能还专门列出**被拒绝的表述**：Ousterhout 把深度定义为"实现行数与接口行数之比"被明确拒绝，因为该度量奖励给实现注水，本技能改用"深度即杠杆"；把 interface 等同于 TypeScript 的 `interface` 关键字或类的公有方法被拒，因为太窄；boundary 被拒，因为它与 DDD 的限界上下文过载。在可测试性方面，技能给出三条具体规则并配 TypeScript 对比例子：接受依赖而非创建依赖（`processOrder(order, paymentGateway)` 优于内部 `new StripeGateway()`）、返回结果而非制造副作用（返回 `Discount` 优于直接改 `cart.total`）、小表面积（更少方法等于更少测试）。

Sources: [SKILL.md](skills/engineering/codebase-design/SKILL.md#L105-L109)、[SKILL.md](skills/engineering/codebase-design/SKILL.md#L71-L95)

## 按需加载的两本深化手册

`codebase-design` 附带两个支持文件，技能按需读取而非开场加载。**DEEPENING.md** 解决"如何安全地深化一簇浅模块"：先对候选的依赖做四分类，因为类别决定了深化后的模块如何跨越接缝被测试。接缝纪律重申"两个适配器"规则，并补充：单一适配器的接缝只是间接层；内部接缝不应仅仅因为测试在用就暴露到接口上。测试策略则是"**替换而非分层**"：浅模块上的旧单元测试在接口测试就位后即为废料，应删除；新测试写在深化后模块的接口上，断言通过接口可观察的结果而非内部状态，这样才能在内部重构后存活。

| 依赖类别 | 定义 | 深化后的测试方式 |
| --- | --- | --- |
| in-process | 纯计算、内存状态、无 I/O | 直接通过新接口测试，无需适配器 |
| local-substitutable | 有本地替身（如 PGLite、内存文件系统） | 用替身跑在测试套件中；接缝在模块内部 |
| remote-but-owned | 跨网络的自有服务（微服务、内部 API） | 在接缝定义 port，测试用内存适配器，生产用 HTTP/gRPC/队列适配器 |
| true-external | 不受控的第三方服务（Stripe、Twilio 等） | 注入 port，测试提供 mock 适配器 |

Sources: [DEEPENING.md](skills/engineering/codebase-design/DEEPENING.md#L5-L37)

**DESIGN-IT-TWICE.md** 把 Ousterhout 的同名思想操作化："你的第一个想法不太可能是最好的。" 当用户想为某个深化候选探索备选接口时，先写一份面向用户的问题空间说明（约束、依赖及其类别、一个示意性代码草图），然后**并行派生 3 个以上子代理**，每个拿到独立的技术简报和一条不同的设计约束，各自输出接口定义、调用示例、接缝后隐藏的实现、依赖策略与权衡。最后按顺序呈现各方案，在**深度**、**局部性**与**接缝位置**三个维度上对比，并给出明确推荐——文档特别强调要有立场："用户要的是强有力的判断，不是一份菜单。"

| 子代理 | 设计约束 |
| --- | --- |
| Agent 1 | 最小化接口：目标 1 至 3 个入口点，最大化每入口杠杆 |
| Agent 2 | 最大化灵活性：支持多用例与扩展 |
| Agent 3 | 优化最常见调用方：让默认情况变得极其简单 |
| Agent 4（如适用） | 围绕端口与适配器设计跨接缝依赖 |

Sources: [DESIGN-IT-TWICE.md](skills/engineering/codebase-design/DESIGN-IT-TWICE.md#L1-L45)

## improve-codebase-architecture：三阶段体检流程

驱动器的流程分三阶段。**第一阶段 Explore** 的开场白是"先定范围再扫描：YAGNI"——深化模块的收益在于让未来对它的修改更容易，所以要给最近变更过的部分加权重。若用户指定了方向（模块、子系统、痛点）就照办；否则用 `git log --oneline` 回溯一段提交历史找"热点"，让反复出现的路径牵引注意力。动手前先读 `GLOSSARY.md` 与相关 ADR，然后派子代理有机地走查代码，寻找五类摩擦信号：理解一个概念要在多个小模块间跳转、接口复杂度逼近实现的浅模块、纯函数为可测试性而抽取但真正的缺陷藏在调用方式里（没有 locality）、紧耦合模块跨越接缝泄漏、以及难以通过现有接口测试的部分。任何疑似浅模块都要过一遍**删除测试**："删除后复杂度会集中吗？"答案是"会集中"才是想要的信号。

Sources: [SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L16-L35)

**第二阶段是 HTML 报告**。技能写一个自包含的 HTML 文件到操作系统临时目录（`$TMPDIR`，回退 `/tmp`，Windows 用 `%TEMP%`），路径为 `<tmpdir>/architecture-review-<timestamp>.html` 保证每次运行文件新鲜，然后用平台对应的命令打开并告知绝对路径——因此**没有任何东西落入仓库**。每个候选拉成一张卡片：涉及文件、问题、纯英语的方案、以 locality 与 leverage 表述的收益并说明测试如何改善、并排的前后图示、以及三档推荐强度徽章。报告以"Top recommendation"收尾，然后停下来问用户想探索哪一个——此刻**尚不提出任何接口设计**，也没有任何代码被改动。

| 徽章 | 含义 |
| --- | --- |
| `Strong` | 删除测试清晰通过且摩擦真实，值得认真对待 |
| `Worth exploring` | 合理的深化，但收益取决于代码接下来的走向 |
| `Speculative` | 出于完整性收录，多数可以忽略 |

Sources: [SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L37-L60)

**第三阶段是 Grilling loop**。用户选定候选后，技能调用 grilling 技能带用户走决策树：约束、依赖、深化后模块的形状、接缝后面放什么、哪些测试存活。副作用在决策成形时内联发生，通过 domain-modeling 技能保持领域模型同步：深化模块以 `GLOSSARY.md` 中不存在的概念命名就补词条；对话中磨锐了模糊术语就当场更新；用户以"承重理由"否决候选，就提议记录一条 ADR（"要我把这个记成 ADR，让未来的架构评审不再重提吗？"），但只在这条理由是未来探索者真正需要时才提议，跳过"现在不值得"之类 ephemeral 理由。若想探索备选接口，则调用 codebase-design 并使用其 design-it-twice 并行子代理模式。整个阶段的关键产出是**决策而非 diff**——重构本身留给后续的正常构建流程（to-spec、to-tickets、implement）。

```mermaid
flowchart LR
    A["HTML 报告<br/>若干候选"] --> B["用户选定 1 个"] --> C["grilling 质询<br/>产出决策而非 diff"] --> D["to-spec"] --> E["to-tickets"] --> F["implement"]
```

Sources: [SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L62-L72)、[improve-codebase-architecture.md](docs/engineering/improve-codebase-architecture.md#L54-L56)

还有一个容易被忽略的细节：报告中的候选若与现有 ADR 冲突，只有在摩擦真实到值得重开 ADR 时才呈现，并在卡片上用醒目的警告标注（例如"与 ADR-0007 冲突，但值得重开，因为……"），而不是罗列每一条 ADR 禁止的理论重构。词汇纪律同样贯穿始终：领域词汇用 `GLOSSARY.md`，架构词汇用 codebase-design——如果词汇表定义了 Order，就要说"Order 接单模块"，而不是"FooBarHandler"或"Order service"。

Sources: [SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L54-L56)

## HTML 报告的编辑规范：图表承载论述

`HTML-REPORT.md` 规定了报告的完整形态。技术栈刻意极简：Tailwind 与 Mermaid 均来自 CDN，Mermaid 负责图形状的关系（调用图、依赖、时序），手搭的 div 与内联 SVG 负责更具编辑感的视觉（质量图、剖面图），页面唯一的脚本就是这两个 CDN 引用。头部是仓库名、日期与紧凑图例（实线框为模块、虚线为接缝、红箭头为泄漏、深色厚框为深模块），没有介绍段落，直接进入候选。卡片内部"段落式解释"被明文禁止："如果一张图需要一段话才能被理解，就重画那张图。"收益 bullet 也必须用词汇表术语书写，例如"locality：缺陷集中到一个模块"，而不允许写"更容易维护"或"代码更干净"这类词汇表之外的措辞。

Sources: [HTML-REPORT.md](skills/engineering/improve-codebase-architecture/HTML-REPORT.md#L1-L55)、[HTML-REPORT.md](skills/engineering/improve-codebase-architecture/HTML-REPORT.md#L94-L123)

前后图示有五种可选模式，且要求"多样性本身就是要点"，不许每张图长得一样：Mermaid flowchart 是依赖与调用流的主力（用 classDef 把泄漏边标红、深模块标深）；当 Mermaid 的布局与需求打架时改用手搭的盒子加 SVG 箭头，尤其适合让"after"图呈现一个厚边框深模块、内部调用灰化淡出的效果；剖面图用横向色带堆叠表现分层浅薄——before 是 6 条各做一事的细层，after 是 1 条标注合并职责的厚带；质量图用两个矩形对比接口面积与实现面积，浅模块的接口矩形几乎与实现矩形等高，深化后接口矩形变矮、实现矩形变高；调用图折叠则把 before 的函数调用树在 after 中折叠进一个盒子。

Sources: [HTML-REPORT.md](skills/engineering/improve-codebase-architecture/HTML-REPORT.md#L57-L92)

## 调用模型：谁在什么情况下触发

两个技能的触发边界是刻意不对称的。`improve-codebase-architecture` 的 frontmatter 写有 `disable-model-invocation: true`，其 openai.yaml 也设置 `allow_implicit_invocation: false`，文档直说：输入 `/improve-codebase-architecture` 才会调用，代理不会自己伸手拿它。`codebase-design` 则没有此限制，用户可以输入 `/codebase-design`，代理也会在设计类任务契合时自动取用。这个不对称对应一个已知故障模式（issue #449）：有用户把会话指到 `/codebase-design` 说"继续，把开放的决策推进下去"，结果代理烧掉 10 万 token 重新探索早已 mapped 过的代码——因为参考型技能没有驱动型技能的护栏（检查点、一次一问、不自动前进），代理会自己发明一个流程。文档给出的应对是：调用驱动器技能，把 codebase-design 当作它的词汇层使用。

Sources: [SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L1-L5)、[openai.yaml](skills/engineering/improve-codebase-architecture/agents/openai.yaml#L1-L6)、[codebase-design.md](docs/engineering/codebase-design.md#L54-L56)、[improve-codebase-architecture.md](docs/engineering/improve-codebase-architecture.md#L80-L82)

文档为驱动器列出了四种典型使用场景，并强调它不是主构建循环中的一步，而是周期性运行、为代码库排队改进工作的工具。

| 场景 | 用法 |
| --- | --- |
| 日常维护 | 每隔几天或有空时跑一次，防止结构在特性之间腐化 |
| 大型构建前 | 指向 spec 并问"我们如何让这次变更变得容易？"——这是对它最有效的提示 |
| 棕地审计 | 在大型、无结构或 vibe-coded 的仓库上运行，摸清现状 |
| 遗留测试工作 | 在为不可测代码写测试之前，用它找到缺失的接缝 |

Sources: [improve-codebase-architecture.md](docs/engineering/improve-codebase-architecture.md#L9-L20)

与兄弟技能的分工也有明确口径：要设计一个已经选定的模块，用 codebase-design（本技能找模块，那边设计模块）；整个工程大到一场会话装不下，用 wayfinder；"这个具体的东西坏了"用 diagnosing-bugs——当真正的发现是"没有好接缝可以锁定缺陷"时，diagnosing-bugs 会把你送回这里。

Sources: [improve-codebase-architecture.md](docs/engineering/improve-codebase-architecture.md#L22-L26)

## 已知边界与常见问题

这对技能的文档对自身局限相当坦诚。以下是已验证的主要边界与应对方式。

| 问题 | 现状与应对 |
| --- | --- |
| 质询环节过长 | 最常见抱怨：弱模型会跳过报告直接对第一个想法发起"几十个问题"的访谈。调用时说明"don't grill me, just show the report"；无质询模式尚是开放问题 |
| 报告打开无样式无图 | 报告依赖 CDN 加载 Tailwind 与 Mermaid，离线或强制 SRI 的安全钩子会让页面静默破损；代理无法看见，因为它从不渲染页面。可要求改用内联 CSS 与手绘 SVG |
| 多候选同会话 | 报告、质询、领域模型编辑与代码改动会同时挤爆上下文窗口。一候选一会话；报告只是临时文件，带走的是候选而非文件 |
| 遗留代码库 | 部分有效：有人报告八年遗留库上模型原地打转。先跑 grill-with-docs 建立共享词汇，通常能显著改善产出 |
| TypeScript 落地缺口 | 技能不提供 `TYPESCRIPT.md`，只告诉你深化属于哪里、接缝后放什么，包与目录结构要自己转译 |
| 跨 harness 支持 | 探索步骤直接点名 Claude Code 的 `Agent` 工具（`subagent_type=Explore`），缺失该工具的 harness 可能跳过并行探索，扫描深度打折 |
| 报喜倾向 | 技能存在的意义就是输出发现，很少得出"代码库没问题"的结论；用徽章校准——若全部候选都是 Speculative，等于什么都没找到 |

Sources: [improve-codebase-architecture.md](docs/engineering/improve-codebase-architecture.md#L58-L94)

codebase-design 一侧同样有明确的"不做什么"：被问得最多的问题是"TypeScript 里到底怎么落地深模块"（issue #458），技能不回答；它定义深模块是什么，不提供防止杂散 import 越过接口的机制。社区多次提议把它变成文件结构约定（如分形树目录、barrel 文件，issue #95），官方立场是两者独立：深模块是设计属性，不是文件夹布局。它也取代了旧的 `design-an-interface` 技能并继承其"design it twice"技术；另有人提议给它增补 connascence、模块秘密等概念（issue #180、#303），尚未合入。

Sources: [codebase-design.md](docs/engineering/codebase-design.md#L50-L76)

## 健康信号与上下游

如何判断这套体检在正常工作？驱动器一侧的信号是：候选用你领域的概念命名而非发明的类名；候选出现在你最近编辑过的文件里；整个运行期间没有代码变更，唯一新文件是临时目录里的 HTML 报告；报告结束后它停下来问你选哪个，而不是自行继续；每张卡片的收益以 locality 或 leverage 解释，并说明哪些测试会变简单；你以持久理由否决候选时，它提议记录 ADR。参考层一侧的信号则是：设计对话里不再出现 component、service、boundary，开始出现 module、interface、seam；有人能不带迟疑地判断一个抽取是否通过删除测试；提议的接缝会附上第二个适配器的名字；接口讨论覆盖不变式、顺序与错误模式，而不只是类型签名；以及——调用它不会启动一场会话。

Sources: [improve-codebase-architecture.md](docs/engineering/improve-codebase-architecture.md#L96-L103)、[codebase-design.md](docs/engineering/codebase-design.md#L78-L84)

在整张技能地图上，codebase-design 是"随手可取的独立参考"，是工程技能下面的词汇层，最近的邻居是 domain-modeling——后者是问题域词汇的平行参考，两者通常同时需要，因为给深模块命名得好需要两者齐备。improve-codebase-architecture 则是**周期性维护**：定期运行、在任何链之外，产出的是想法而非代码；它的输出回流到主构建流程的 grill-with-docs 或 to-spec（见第 10 页与第 12 页），在主流程末端的对应物是 retro——本技能改进代理工作的代码，retro 改进代码周围的环境。质询环节的完整机制见 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen)，GLOSSARY 与 ADR 的维护机制见 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr)，接口测试如何落地可延伸阅读 [tdd：红绿循环、接缝约定与测试反模式](14-tdd-hong-lu-xun-huan-jie-feng-yue-ding-yu-ce-shi-fan-mo-shi)，环境侧的对应复盘见 [retro 与 wizard：环境复盘改进与人工步骤向导](16-retro-yu-wizard-huan-jing-fu-pan-gai-jin-yu-ren-gong-bu-zou-xiang-dao)。