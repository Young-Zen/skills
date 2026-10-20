本页讲解 skills 仓库中两个按需介入的**旁路工作流**技能：`research` 与 `prototype`。它们不属于"从想法到发布"的主构建链，而是在主流程之外、当你被某个具体问题卡住时按需调用的工具。`research` 解决"我需要查证一个外部事实"，`prototype` 解决"我无法靠讨论判断这个设计是否成立"。理解它们的关键是同一句话：**先明确要回答的问题，再决定工具产出的形状**。

Sources: [README.md](skills/engineering/README.md#L21-L28), [research.md](docs/engineering/research.md#L71-L73), [prototype.md](docs/engineering/prototype.md#L61-L63)

## 共同基因：随时可取的独立技能

初学者最容易混淆的一点是这两个技能与主流程的关系。工程技能分为两类：一类是**用户调用**的（例如只有你输入 `/implement` 才会触发），另一类是**模型调用**的（模型根据任务的措辞自动匹配触发）。`research` 与 `prototype` 都属于后者，注册在 `Model-invoked` 分组下，frontmatter 中的 `description` 写得非常具体，就是为了让模型能在合适的时机自己够到它们。

Sources: [README.md](skills/engineering/README.md#L21-L28), [SKILL.md](skills/engineering/research/SKILL.md#L1-L4), [SKILL.md](skills/engineering/prototype/SKILL.md#L1-L4)

关于用户调用与模型调用的分界机制，本目录下另有专页详述：[调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。

两者还有一个共同的架构特征：**它们不是构建链的一步，而是喂料者**。官方文档的表述是 "`research` is a reach-for-it-anytime standalone... You take its file *into* the flow"，即它产出的文件会被带进 grilling、规划或设计环节；`prototype` 同样是独立技能，回答完一个问题后你就回到原来的工作。它们不推进工单状态、不产生 PR，只产出让你继续做决策的证据。

Sources: [research.md](docs/engineering/research.md#L71-L73), [prototype.md](docs/engineering/prototype.md#L61-L63)

两个技能的元数据也值得初学者注意：每个技能目录下都有一个 `agents/openai.yaml`，为 OpenAI 类代理环境提供显示名与一句话描述。这是技能可移植性设计的一部分。

Sources: [openai.yaml](skills/engineering/research/agents/openai.yaml#L1-L4), [openai.yaml](skills/engineering/prototype/agents/openai.yaml#L1-L4)

## research：委托出去的阅读跑腿

`research` 的一句话定义是：针对**高信任一手资料**调查一个问题，并把发现捕获为仓库里的一个 Markdown 文件。整个技能的 SKILL.md 只有 13 行，却定义了一个完整的三步契约：

1. **派发后台代理**执行调查，你自己的会话继续工作，不被阅读阻塞。
2. 调查只依据**一手资料**：官方文档、源代码、规范、第一方 API。每条主张都要追溯到拥有它的源头，而不是别人对这些源头的转述。
3. 把发现写进**单个 Markdown 文件**，每条主张附引用，存放在仓库已有的笔记惯例位置；没有惯例就选一个合理位置并告知。

Sources: [SKILL.md](skills/engineering/research/SKILL.md#L1-L13)

下面的时序图展示了后台派发的核心机制。主会话发出调查请求后立即恢复工作，后台代理独立完成"读一手资料、写引用文件、回报路径"的闭环：

```mermaid
sequenceDiagram
    participant U as 主会话（你）
    participant A as 后台调查代理
    participant S as 一手资料源
    U->>A: 派发调查问题（后台运行）
    U->>U: 继续手头工作（不等待）
    A->>S: 追溯每条主张到原始出处
    S-->>A: 官方文档 / 源码 / 规范 / 第一方 API
    A->>A: 写单个 Markdown 文件（每条主张附引用）
    A-->>U: 报告文件路径
    U->>U: 读文件、做决策
```

为什么产出是文件而不是对话里的回答？官方文档给出的理由值得细读：对话中的回答在会话结束后就消失了，而文件是**你可以反驳、可以交给另一个代理、也可以丢弃**的持久产物。`research.md` 中明确写道 "It does not answer you in the conversation. The output is a file"。

Sources: [research.md](docs/engineering/research.md#L3-L5), [research.md](docs/engineering/research.md#L23-L25)

## research 的边界：它与相邻技能的分界线

初学者面对"我想搞清楚一件事"时，仓库里有多个技能可选。`research.md` 提供了一张权威的分流表：

| 你需要什么 | 应该用哪个技能 |
| --- | --- |
| 某个决策正在等待的外部事实 | `research` |
| 通过访谈与你共同做出的决策 | grilling |
| 写入 `GLOSSARY.md` 和 ADR 的持久架构决策 | grill-with-docs |
| 验证某个方案在你的代码库里是否行得通 | `prototype` |
| 一个会话装不下的大计划 | wayfinder |

Sources: [research.md](docs/engineering/research.md#L11-L19)

其中最重要的一条分界线是 `research` 与 `grill-with-docs` 之间，判据是**产出的保质期**：research 产出短寿命的事实（例如"这个库的鉴权机制截至本周是这样的"），而 ADR 记录的是你长期保留的决策。如果你要产出的是决策而非事实，就走质询路线。这条"事实归 research、决策归质询"的原则同样解释了为什么 `prototype` 存在：它回答的是"在真实代码里试试才知道"的那类问题。质询相关内容见 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen) 与 [grill-me 与 grill-with-docs：无状态与有状态质询](10-grill-me-yu-grill-with-docs-wu-zhuang-tai-yu-you-zhuang-tai-zhi-xun)。

Sources: [research.md](docs/engineering/research.md#L21)

### research 的已知问题与常见疑问

诚实的文档必须记录设计缺陷。`research` 有几个被社区充分讨论过的问题，初学者应当知道：

- **代理嵌套派生（已知 bug #530）**。技能只告诉调用方启动后台代理，却未限制代理类型，于是调用方启动的 `general-purpose` 代理自带 Agent 工具与相同指令，会再派生第二个调查代理。文档明确回答"这是 bug，不是设计"。反向故障也存在：如果你的全局指令禁止代理再委托，后台代理会拒绝任务且不报错。
- **没有停止准则**。表现为两个看似相反的投诉：代理要么钻得过深，要么覆盖过广却漏掉真正要紧的细节。
- **文件不会自动复用**。后续会话不会自动加载过去的研究文件，文件静静留在仓库里，直到人或其他技能指向它。
- **"高信任"由模型判断**。技能只列举了合格来源的*种类*，没有白名单、域名门禁或验证环节，这是该技能发布时受到的最强烈质疑。

Sources: [research.md](docs/engineering/research.md#L27-L37), [research.md](docs/engineering/research.md#L43-L57)

判断一次 research 是否健康运转，官方给出五条检查：你的会话是否还在推进（如果你坐着看它读，说明委托没发生）；是否只出现恰好一个新后台任务（第二个近名任务是嵌套 bug 的信号）；是否只新增一个 Markdown 文件且代理告知了路径；文件中每条主张是否带链接且随机抽两条能落到官方文档或源码本身；你是否仅凭该文件就能做出卡住你的决策。

Sources: [research.md](docs/engineering/research.md#L63-L69)

## prototype：回答设计问题的一次性代码

`prototype` 的定义句是全仓库最凝练的工程哲学之一："A prototype is **throwaway code that answers a question**. The question decides the shape." 一次性代码回答一个问题，问题决定形状。这句话包含两个初学者必须内化的要点：第一，原型存在的唯一理由是回答一个**具体问题**，回答错问题的原型再好看也是纯浪费；第二，"一次性"是**写代码时的约束**，不是销毁代码的承诺。官方文档特意澄清：没有测试、没有超出可运行所需的错误处理、没有抽象、没有持久化，因为这些都无助于你学习唯一想学的东西。

Sources: [SKILL.md](skills/engineering/prototype/SKILL.md#L6-L8), [prototype.md](docs/engineering/prototype.md#L3-L5)

技能入口的第一件事是**分支判定**，因为两个分支产出的产物截然不同，选错分支会浪费整个原型：

```mermaid
flowchart TD
    A[收到原型请求] --> B{要回答的问题是什么？}
    B -->|这个逻辑或状态模型感觉对吗？| C[LOGIC 分支]
    B -->|这个东西应该长什么样？| D[UI 分支]
    B -->|问题模糊且用户不在| E{看周围代码}
    E -->|后端模块| C
    E -->|页面或组件| D
    C --> C1[单个自包含 HTML 文件]
    D --> D1[同一路由上的多个 UI 变体]
```

判定失败时的兜底规则也被写死：如果问题真正模糊且用户联系不上，按周围代码匹配分支（后端模块走逻辑，页面组件走 UI），并明确说明自己的假设。

Sources: [SKILL.md](skills/engineering/prototype/SKILL.md#L10-L17)

### LOGIC 分支：一个能寄给非开发者的 HTML 文件

逻辑原型回答的是**业务逻辑、状态迁移、数据形状**类问题：纸面上看着合理、推一遍才发现不对劲的东西。产物形态刻意选了"单个自包含 HTML 文件"，零安装、零构建、零服务器，双击即开，因此可以交给设计师、产品经理或领域专家，让他们亲手"按按钮、看状态变化"。

Sources: [LOGIC.md](skills/engineering/prototype/LOGIC.md#L1-L14)

LOGIC 分支有一个精妙的架构要求：**把真正的逻辑隔离在一个可移植的纯模块里**。页面外壳是一次性的，但回答问题的那个模块不是。模块形态按问题选择，且必须保持纯净（不碰 DOM、不被按钮处理器反向侵入）：

| 模块形态 | 适用的问题特征 |
| --- | --- |
| 纯 reducer：`(state, action) => state` | 动作是离散事件，状态是单一值 |
| 显式状态机 | "哪些动作此刻合法"本身就是问题的一部分 |
| 纯函数集合 | 没有隐式当前状态，只有变换 |
| 带清晰方法面的类或模块 | 逻辑确实拥有持续的内部状态 |

Sources: [LOGIC.md](skills/engineering/prototype/LOGIC.md#L22-L33)

页面的信息层级也有固定配方，自上而下四层：标题与一句话问题说明、完整状态的**可读面板**（每次点击后重渲染，标注字段而非原始 JSON）、每个动作一个按钮的**自由试玩区**、按标签页组织的**引导走查**（每个场景描述该注意什么，下面是按顺序可点的真实按钮）。场景要选纸面上难以推演的别扭案例：正常路径、刁钻边界、一次应当非法的操作尝试。

Sources: [LOGIC.md](skills/engineering/prototype/LOGIC.md#L41-L50)

值得一提的是历史演进：逻辑分支曾经构建终端应用，后来改为单个 HTML 文件。理由非常务实：终端应用要求对方克隆仓库并装好运行时，这排除了原型真正需要听取意见的人。

Sources: [prototype.md](docs/engineering/prototype.md#L37-L38)

### UI 分支：同一路由上"结构上互不相同"的变体

UI 原型回答"应该长什么样"。产物是在**同一条路由**上生成若干个截然不同的 UI 变体，通过 `?variant=` URL 参数与一个浮动底栏切换。核心纪律是：变体必须在**结构上互不相同**，不同的布局、不同的信息层级、不同的主要交互，而不是换个配色；文档的原话很尖锐："三张微调过的卡片网格不是 UI 原型，是壁纸。"变体数量默认 3 个，上限 5 个，超过就不再是"截然不同"而是噪音。

Sources: [UI.md](skills/engineering/prototype/UI.md#L1-L12), [UI.md](skills/engineering/prototype/UI.md#L36-L54)

UI 分支还有两个子形态，且强烈偏好其一：

| 子形态 | 触发条件 | 关键做法 |
| --- | --- | --- |
| A：改造已有页面（首选） | 变体自然属于某个已存在的页面 | 变体渲染在同一路由，用 `?variant=` 门控；真实的数据获取、参数、鉴权全部保留，只换渲染的子树 |
| B：全新页面（最后手段） | 被原型的东西确实没有任何宿主页面 | 按项目既有路由约定建一次性路由，路径或文件名必须含 `prototype` 字样 |

偏好 A 的原因很深刻：孤立的一次性路由是真空环境，每个变体在真空中看着都不错；只有顶着真实的头部、真实的侧栏、真实的数据密度，设计问题才会暴露。文档要求选择 B 前先自问"真的没有可以嵌入的页面吗"。

Sources: [UI.md](skills/engineering/prototype/UI.md#L14-L30)

浮动切换器本身也有完整的规格：固定在屏幕底部居中，左右箭头循环切换变体（点击与键盘 `←`/`→` 双通道，输入框聚焦时不拦截按键），中间显示当前变体键与名称（如 `B (Sidebar layout)`）；切换通过框架路由写 URL 参数，保证可分享且刷新稳定；视觉上与页面高对比区分，**并在生产构建中隐藏**（如 `process.env.NODE_ENV !== 'production'` 门控），防止原型意外合并后切换栏泄漏给用户。

Sources: [UI.md](skills/engineering/prototype/UI.md#L77-L92)

### 六条共同规则

两个分支共享六条硬规则，这是初学者判断"我还在做原型吗"的操作化标准：

| 规则 | 一句话要点 |
| --- | --- |
| 从第一天就一次性，且明确标记 | 代码放在将来的使用位置旁边，但命名让人一眼看出是原型 |
| 极易运行 | UI 原型一条命令启动，逻辑 demo 双击即开 |
| 默认不持久化 | 状态存内存；持久化恰恰是原型要*检验*的东西 |
| 跳过打磨 | 无测试、无多余错误处理、无抽象，目的是快速学到东西 |
| 呈现状态 | 每次动作或变体切换后，渲染完整相关状态 |
| 完成后捕获 | 验证过的决策折入真实代码；原型本身作为一手资料提交到一次性分支 |

Sources: [SKILL.md](skills/engineering/prototype/SKILL.md#L19-L26)

文档里有一句精辟的警告：当你发现自己正在给原型加固（加测试、接真实数据库、为"将来可能要支持"而泛化）的那一刻，你已经停止做原型了。

Sources: [prototype.md](docs/engineering/prototype.md#L22)

### 原型是一手资料：去与留的两分法

原型结束时的处置规则是本技能最容易误解的部分。历史上原型确实会被删除，但社区最强的一条反对意见改变了设计：*下一个会话接手的人，能从什么出发？* 对原型的文字摘要会丢失全部代码证据，所以现在的规则是**留下原型，但放在正确的地方**。

Sources: [prototype.md](docs/engineering/prototype.md#L34-L35)

结果是一份清晰的两分法，用一张图表达：

```mermaid
flowchart LR
    P[原型回答了问题] --> Q[答案：裁决 + 所回答的问题]
    P --> R[原型代码：可运行的证据]
    Q --> S[永久位置：真实代码 / 提交信息 / ADR / 实施工单]
    R --> T[一次性分支 prototype/name，永不合并进 main]
    T --> U[实施工单上留上下文指针指向该分支]
```

具体而言：**答案**进入永久位置，main 分支上保留的是决策本身（已折入真实代码）；**原型代码**则是"答案从何而来"的可运行证据，不删除但也不进 main（没人维护它，它腐坏得很快），而是提交到 `prototype/<name>` 一次性分支，在实施工单上留一个上下文指针。UI 分支的变体组件和切换器尤其如此：留在 main 里会迅速腐坏并迷惑下一个读代码的人。文档还警告"别把原型直接晋升为生产代码"，因为变体代码是在无测试、最少错误处理的约束下写的，折入时应当正经重写。

Sources: [prototype.md](docs/engineering/prototype.md#L24-L30), [UI.md](skills/engineering/prototype/UI.md#L98-L112)

### 反模式清单

两个分支各自维护了一份反模式清单，合并后的核心条目如下：

| 分支 | 反模式 | 为什么错 |
| --- | --- | --- |
| LOGIC | 加测试 | 需要测试的原型已不再是原型 |
| LOGIC | 接真实数据库 | 除非持久化本身是问题，否则用内存状态 |
| LOGIC | 泛化 | "万一以后要支持 X"不在本原型的射程内 |
| LOGIC | 逻辑与页面耦合 | 纯模块一旦引用 DOM 就无法抬升进真实代码库 |
| LOGIC | 上框架、打包器、服务器 | React 应用或 dev server 摧毁"可分享" |
| UI | 变体只差配色或文案 | 那是微调不是原型，真正的变体在结构上分歧 |
| UI | 变体间共享过多代码 | 共享 `<Layout>` 摧毁变体的自由度 |
| UI | 变体接真实写操作 | 问题 是"长什么样"而非"后端能不能跑" |
| 两者 | 整个应用先原型一遍再开发 | "整个应用是什么"不是单一问题，全应用原型没有自然终点，会漂移成生产应用 |

Sources: [LOGIC.md](skills/engineering/prototype/LOGIC.md#L60-L67), [UI.md](skills/engineering/prototype/UI.md#L107-L112), [prototype.md](docs/engineering/prototype.md#L43-L44)

关于"整个应用先原型"那条，文档的解释对初学者尤其有价值：那是与该技能重名的另一种产物。这里的原型限定于一个问题，而全应用演示没有停止点，清理环节永远不会发生。

Sources: [prototype.md](docs/engineering/prototype.md#L43-L44)

### prototype 的健康检查与运行建议

官方"运转正常"的信号包括：你能用一句话说出原型要回答的问题，且它写在 demo 顶部而不是你脑子里；不读代码的人能驱动逻辑 demo 并用自己的话描述所见；有人说出"等等，这不该是可能的"（那正是原型要抓的*想法层面的 bug*）；UI 变体在布局与信息层级上分歧，收到的反馈是"要 B 的头部配 C 的侧栏"；**一次会话内答完**，如果第二天还在建，说明问题太大，该拆分；结束时 main 里只有决策没有原型，实施工单指向仍持有原型的分支。

Sources: [prototype.md](docs/engineering/prototype.md#L52-L59)

运行方式上，文档建议原型在**独立会话**中运行，因为它产生大量你不希望污染提问线程的上下文，跑完只带回答案回来，转移工作区可用 handoff 技能（见 [handoff 与阶段边界：五选项上下文卫生决策](22-handoff-yu-jie-duan-bian-jie-wu-xuan-xiang-shang-xia-wen-wei-sheng-jue-ce)）。关于 token 成本的质疑，文档的回答是：比较对象不是"token 对零"，而是"token 对构建一个错误的状态模型然后才发现"。

Sources: [prototype.md](docs/engineering/prototype.md#L46-L50)

## 生态集成：wayfinder 如何驱动这两个技能

初学者还需要知道：这两个技能不只由人触发，**wayfinder 会自动派发它们**。wayfinder 的地图由决策工单组成，而 `prototype` 是工单的四种类型之一，专用于"该长什么样 / 该怎么表现"这类无法靠访谈回答的阻塞问题。较新版本中，wayfinder 制图会话会为每个 research 类工单派生一个 `/research` 子代理并行执行，发现记录在一次性 `research/<name>` 分支上，并且这些研究分支不再自动开 PR（changeset #576 明确修复了这一点）。

Sources: [prototype.md](docs/engineering/prototype.md#L61-L65), [research.md](docs/engineering/research.md#L59-L61), [wayfinder-labels-refs-research-prs.md](.changeset/wayfinder-labels-refs-research-prs.md#L5)

上游与下游关系可总结为一张表：

| 邻居技能 | 与本页技能的关系 |
| --- | --- |
| wayfinder | 最主要的自动调用方：地图上的工单按类型派发 prototype 或 research |
| grill-me / grill-with-docs | 上游：可质询的问题走访谈，无法质询的问题落到 prototype，一行答案回填访谈 |
| grilling / grill-with-docs | research 的下游消费者：带着研究文件提出更锋利的问题 |
| implement | prototype 的命名混淆对象：已经知道要建什么时，下一步是 implement 而非 prototype |

Sources: [prototype.md](docs/engineering/prototype.md#L65-L68), [research.md](docs/engineering/research.md#L71-L73), [prototype.md](docs/engineering/prototype.md#L40-L41)

最后澄清那个"已知命名问题"：有用户报告代理在应当进入实现阶段时却推荐 `/prototype`。原因是不了解流程的代理把"prototype"这个泛化而诱人的词读成了"工单存在之后的显而易见下一步"。初学者请记住固定口诀：**设计已通过讨论定案时，下一步是 implement；只有需要写代码才能回答的问题，才轮到 prototype**。单工单实现的细节见 [implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-ji-xu-qian-yan-bing-xing-bian-pai)。

Sources: [prototype.md](docs/engineering/prototype.md#L40-L41)

## 下一步阅读

掌握本页后，建议按以下路径继续：想理解谁在自动派发这两个技能，读 [wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin)；想理解它们如何接入完整工程流程，读 [to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu)；想理解原型折入代码后的质量保障，读 [code-review 与 pr：双轴审查（标准 + 规格）与 PR 形态](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai)；想理解另一个同样按需介入的旁路技能，读 [diagnosing-bugs：紧反馈环驱动的诊断纪律](17-diagnosing-bugs-jin-fan-kui-huan-qu-dong-de-zhen-duan-ji-lu)。