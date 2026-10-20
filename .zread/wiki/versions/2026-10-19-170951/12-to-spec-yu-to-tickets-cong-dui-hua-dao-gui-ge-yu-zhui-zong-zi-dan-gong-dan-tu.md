本页解析工程主链中"决定之后、动手之前"的两个发布步骤：**to-spec** 把刚结束的对话合成为一份规格（spec）并发布到项目的 issue tracker；**to-tickets** 把规格、计划或对话本身切成一组**追踪子弹（tracer bullet）**工单，每张工单声明自己的**阻塞边（blocking edges）**。两者都只被用户调用、都依赖 setup 配置的 tracker，且共同构成从"已决定"到"可并行执行"的转换层。理解这一页，是从单会话实现（implement）跨入多会话编排（implement-spec）的前提。

Sources: [SKILL.md](skills/engineering/to-spec/SKILL.md#L1-L5), [SKILL.md](skills/engineering/to-tickets/SKILL.md#L1-L5)

## 主链上的两个发布步骤：定位与调用契约

两个技能在构建主链上占据同一区段，但只在**多会话分支**上才值得启用。主链全貌是 `grill-with-docs → to-spec → to-tickets → implement → code-review → retro`：上游的质询（grilling）产生决定，to-spec 把决定**记录**下来，to-tickets 把记录**切片**成可执行图，implement 按图施工。如果整个改动塞得进一个上下文窗口，两个技能都应跳过，直接 `/implement`。

Sources: [to-spec.md](docs/engineering/to-spec.md#L73-L82), [to-tickets.md](docs/engineering/to-tickets.md#L91-L99)

先看一张定位图。前置于阅读：图中每个节点是一个用户调用的斜杠命令，箭头表示工件流向——对话上下文和代码库理解从左侧进入，经 to-spec 变成 tracker 上的一条 spec issue，经 to-tickets 变成一组带阻塞边的工单，最后由 implement 系列消费：

```mermaid
flowchart LR
    A["/grill-with-docs<br/>做出决定"] --> B["/to-spec<br/>合成 spec 并发布"]
    B --> C["/to-tickets<br/>切出追踪子弹工单图"]
    C --> D["/implement<br/>单工单实现"]
    C --> E["/implement-spec<br/>沿就绪前沿并行"]
    A -.->|"单会话改动可直通"| F["/implement"]
    D --> G["/code-review"]
    E --> G
```

调用契约上有两个共同点。其一，两者都是**仅限用户调用**：Claude Code 侧的 frontmatter 写明 `disable-model-invocation: true`，Codex 侧的 `agents/openai.yaml` 写明 `allow_implicit_invocation: false`，代理绝不会自作主张地触发它们，必须由你键入 `/to-spec` 或 `/to-tickets`。其二，两者都要求 `/setup-matt-pocock-skills` 先为当前仓库配置好 issue tracker 与分诊标签词汇，否则技能会直接提示你去跑 setup——tracker 是它们唯一的发布目标，没有配置就没有输出落点。

Sources: [SKILL.md](skills/engineering/to-spec/SKILL.md#L1-L9), [openai.yaml](skills/engineering/to-spec/agents/openai.yaml#L5), [openai.yaml](skills/engineering/to-tickets/agents/openai.yaml#L5), [SKILL.md](skills/engineering/to-tickets/SKILL.md#L11), [README.md](skills/engineering/README.md#L5-L7)

何时用哪一个、还是都不用？两份文档各给出一张决策表，合并后的完整判据如下。核心变量只有一个：**决定是否已做出、改动是否跨会话**。

| 你所处状态 | 应当执行 | 背后逻辑 |
| --- | --- | --- |
| 什么都还没决定 | `/grill-with-docs` 先质询 | to-spec 不做新决定，无决定可记时无意义 |
| 已决定，改动塞得进一个上下文窗口 | 直接 `/implement`，跳过 spec | 多一次合成步骤只是给模型多一次漂移机会 |
| 已决定，改动需跨多个会话 | `/to-spec` → `/to-tickets` | 规格留档、工单切片，是本页的主场景 |
| 规格已在 tracker 上 | `/to-tickets #<spec_issue>` | 传引用即可，无需同窗口 |
| 计划只在对话里，从未落档 | 直接 `/to-tickets`，读线程 | 工单不强制以 spec 为上游 |
| wayfinder 地图刚走完 | 先 `/to-spec #<map_issue>` 收拢，再 `/to-tickets` | 地图产出的是散布的决定，不是可建工件 |

Sources: [to-spec.md](docs/engineering/to-spec.md#L11-L18), [to-tickets.md](docs/engineering/to-tickets.md#L11-L17)

## to-spec：一次性的决策记录，而非新的决策场

to-spec 的第一条纪律是**不采访**。frontmatter 的 description 和正文首句都写死了：拿到当前对话上下文与代码库理解后直接合成 spec，不要开启新一轮提问。设计动机写在文档里——规格存在的原因是**上下文窗口会结束**：你在质询中敲定的方案形状、争出来的取舍、刻意拒绝的东西，全都悬在一条即将被清空的对话里，spec 就是把这些钉到 tracker 上的那根钉子。因此 spec 的角色是**决策记录**：它验证不了、也决定不了任何事；如果 spec 里出现了你从未说过的话，那是一个缺陷（defect）。

Sources: [SKILL.md](skills/engineering/to-spec/SKILL.md#L3-L7), [to-spec.md](docs/engineering/to-spec.md#L24-L28)

它的执行过程只有三步，每一步都改变产物性质。第一步**探索代码库**：全程使用项目的领域词汇表（GLOSSARY），尊重所触区域内的 ADR。第二步**先画接缝再写散文**：勾出将来测试该特性要用的**接缝（seam）**，优先复用已有接缝、能高则高、理想数量是一，并且必须与你确认。第三步**按模板写 spec 并发布**，直接打上 `ready-for-agent` 分诊标签，无需再走 triage。

Sources: [SKILL.md](skills/engineering/to-spec/SKILL.md#L11-L19)

接缝这一步不是走形式，它是下游两个技能的合同锚点：tdd 只在你预先同意的接缝上工作，code-review 会拿 spec 对照 diff 审查——一条没人同意过的接缝会直接变成一条审查发现。这就是为什么文档强调要在这一步认真对待接缝对话，而不是留到实现时再说。

Sources: [to-spec.md](docs/engineering/to-spec.md#L30-L34)

spec 模板的六个区块各有明确职责，值得逐项对照。注意两条硬规则：实现决定里**禁止出现具体文件路径和代码片段**（它们过时得极快），唯一例外是原型（prototype）产出的、比散文更精确地编码了某个决定的片段（状态机、reducer、schema、类型形状），可以内联并注明出处，但只留决策密集的部分。

| 模板区块 | 写什么 | 关键约束 |
| --- | --- | --- |
| Problem Statement | 用户视角的问题 | 从用户出发，不是技术债清单 |
| Solution | 用户视角的解决方案 | 同上 |
| User Stories | 一份**很长**的编号清单，格式 `As an <actor>, I want <feature>, so that <benefit>` | 覆盖特性的所有方面，宁长勿缺 |
| Implementation Decisions | 将建/改的模块、接口变更、技术澄清、架构决定、schema、API 契约 | 禁文件路径与代码片段；原型片段例外 |
| Testing Decisions | 好测试的定义（只测外部行为）、测哪些模块、测试先例 | 为 tdd 预埋判断基准 |
| Out of Scope | 明确不做什么 | 文档称"被拒绝的东西往往是全页最有用的行" |

Sources: [SKILL.md](skills/engineering/to-spec/SKILL.md#L21-L75), [SKILL.md](skills/engineering/to-spec/SKILL.md#L55-L57), [to-spec.md](docs/engineering/to-spec.md#L65-L71)

关于 `ready-for-agent` 标签的语义需要专门澄清，因为它是全技能**被报告最多的问题**来源。标签的含义是"无需再分诊"——文档完整到代理可以照着干活，它标记的是一个**输入**，不是一张**工单**。但轮询 `ready-for-agent` 的 AFK 代理看不出这个差别，会试图一口气把整份 spec 建完而不是拾取工单切片。目前的缓解手段是显式在 AFK 代理提示词里排除父 spec，或在 `/to-tickets` 跑完后手动摘掉标签。

Sources: [to-spec.md](docs/engineering/to-spec.md#L41-L42), [SKILL.md](skills/engineering/to-spec/SKILL.md#L19)

## to-tickets：追踪子弹工单图

to-tickets 的产物是**工单图**：每张工单是一次**追踪子弹**式的垂直切片，并声明哪些工单必须先完成（阻塞边）。这里有一个必须先建立的对照，因为它是该技能全部规则的地基——**垂直切片**与**水平切片**：

| 维度 | 水平切片（反模式） | 垂直切片 / 追踪子弹（目标形态） |
| --- | --- | --- |
| 切法 | 按层切：schema 一刀、API 一刀、UI 一刀 | 一刀切穿所有层的**窄而完整**路径 |
| 完成后 | 什么都不能用，等所有层落地 | **单独可演示、可验证** |
| 验收标准 | 不得不伸进别的工单拥有的工作 | 工单**拥有它所考核的一切** |
| 上下文占用 | 常超过一个窗口 | 明确按**单个全新上下文窗口**定尺寸 |
| 失败回声 | 实测案例：26 张按层切的工单，每张关单约 20 次代理运行、约四分之三是返工 | 垂直切片在基线提交上天然失败，验收标准"先红后绿" |

Sources: [SKILL.md](skills/engineering/to-tickets/SKILL.md#L29-L36), [to-tickets.md](docs/engineering/to-tickets.md#L25-L31), [to-tickets.md](docs/engineering/to-tickets.md#L76-L77)

流程共五步，其中两处是人工闸门。步骤一是**收集上下文**：以对话中已有内容为基础，若传入了引用（spec 路径、issue 号或 URL）则拉取全文与评论。步骤二是**可选探索代码库**，同时寻找**预重构**机会——"先让改动变容易，再做容易的改动"，预重构排在最前。步骤三是**起草垂直切片**并给每张工单标阻塞边。步骤四是**质询用户**：以编号清单呈现（标题、被谁阻塞、交付什么端到端行为），追问三个问题——粒度对不对、阻塞边是否真实门控、该合并还是该拆——**迭代到你批准为止，未批准前不碰 tracker**。步骤五才是发布。

Sources: [SKILL.md](skills/engineering/to-tickets/SKILL.md#L15-L56), [to-tickets.md](docs/engineering/to-tickets.md#L31)

有一类工作天然违反追踪子弹规则，技能为此内置了第二套编排。**宽重构（wide refactor）**指单一机械改动（重命名一列、改一个共享符号的类型）的**爆炸半径**横跨全库，一改就碎几千个调用点，任何垂直切片都无法落地变绿。此时改用**扩张—收缩**序列：先**扩张**——在旧形式旁加新形式，什么都不破坏；再**迁移**——按爆炸半径分批（按包、按目录）搬调用点，每批一张工单、全部被扩张工单阻塞，旧形式还在所以 CI 批批绿；最后**收缩**——无人调用后删除旧形式，一张被所有迁移批次阻塞的收尾工单。若连分批都无法独立保持绿色，则共享一条集成分支，全部阻塞到最终的集成验证工单，CI 只需在那一张上变绿。

Sources: [SKILL.md](skills/engineering/to-tickets/SKILL.md#L40), [to-tickets.md](docs/engineering/to-tickets.md#L44-L54)

前置阅读：下图展示的是**产物形态**而非流程——一个典型的追踪子弹工单图。节点是工单，箭头是阻塞边，`01` 无阻塞可立即开工，`04` 要等三个批次全部完成（对应扩张—收缩里的收缩票）：

```mermaid
flowchart TD
    T01["01 预重构/扩张<br/>无阻塞，可立即开始"]
    T02["02 追踪子弹切片 A<br/>schema+API+UI+测试"]
    T03["03 追踪子弹切片 B<br/>schema+API+UI+测试"]
    T04["04 收缩/集成验证"]
    T01 --> T02
    T01 --> T03
    T02 --> T04
    T03 --> T04
    style T01 fill:#2d5,stroke:#333
```

## 阻塞边：同一工件，两种形状

阻塞边是工单图之所以成为"图"的原因，也是 to-tickets 与纯文本计划工具的分界线。技能的措辞很精确：工单本身在两种 tracker 下**完全相同**，变的只是阻塞边的**形状**。

| Tracker | 边存在哪里 | 如何消费边 |
| --- | --- | --- |
| 本地 markdown | 每张工单一个文件：`.scratch/<feature-slug>/issues/<NN>-<slug>.md`，按依赖顺序从 `01` 编号（被依赖者在前），`Blocked by:` 写依赖的编号/标题 | 自上而下、手工推进 |
| 真实 tracker（GitHub、Linear 等） | 平台**原生阻塞关系**；无原生边时退化为正文 `Blocked by` 行；源是已有 issue 时每张票建成其**子 issue** | 任何阻塞者全部完成的工单即处于**就绪前沿（frontier）**，可被拾取 |

Sources: [SKILL.md](skills/engineering/to-tickets/SKILL.md#L58-L67), [to-tickets.md](docs/engineering/to-tickets.md#L33-L42)

本地轨道的文件布局由 setup 生成的 tracker 约定固化：`.scratch/<feature-slug>/spec.md` 放规格，`issues/<NN>-<slug>.md` 一票一文件（**绝不允许**合并成单个 tickets 文件），文件顶部 `Status:` 行记录分诊状态。`NN` 前缀是真实的工单 ID，所以 `/implement 03` 直接可用，不必重打长标题。历史上这里出过一个已修复的 bug：v1.1 曾写根级 `tickets.md`，单文件在并行代理写入时还会产生竞态。

Sources: [issue-tracker-local.md](skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md#L3-L11), [to-tickets.md](docs/engineering/to-tickets.md#L70-L71)

GitHub 轨道则把边落到平台原生机制上。tracker 模板钉死了两条命令路径：建子 issue 用 `gh issue create --parent <parent>`（`gh` 2.94+，旧版走 sub_issues API）；建原生阻塞依赖用 `gh api --method POST .../issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，其中要的是数据库 id 而非 `#number`。由于技能**先发布被依赖者**，创建每张票时阻塞者的编号总是已知的。这两个行为都是事后修复的：#554 修复了工单未建成子 issue 的问题，#513 修复了把 `Blocked by` 写进正文而不用原生链接的问题（当时的代理甚至断言 GitHub 没有原生阻塞关系）。修复落地后，issue 模板规定：边已用原生机制时，正文省略 `## Blocked by` 区块。

Sources: [issue-tracker-github.md](skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md#L10), [issue-tracker-github.md](skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md#L43-L44), [to-tickets.md](docs/engineering/to-tickets.md#L64-L68), [to-tickets-sub-issues.md](.changeset/to-tickets-sub-issues.md#L1-L7)

发布阶段还有两条边界纪律：技能明确**不得关闭或修改任何父 issue**（父 spec 或来源 issue 是输入，不是待办），且 to-tickets 产出的工单**构造上即代理可拾取**，不要再对它们跑 triage——triage 是为"从别人那里到达的工作"准备的。

Sources: [SKILL.md](skills/engineering/to-tickets/SKILL.md#L67), [to-tickets.md](docs/engineering/to-tickets.md#L19)

## 与下游的衔接契约：implement 与 implement-spec

to-spec 与 to-tickets 之间有一条容易踩断的暗线：**不要在两者之间清空或压缩上下文**。超大的 spec 可能超出 tracker issue 能完整回传的体量，代理没有本地副本可退，只能反复拉分块直到耗尽工具调用也到不了文件尾。两个技能在同一个窗口里连跑，代理就永远不需要重新取回 spec。

Sources: [to-spec.md](docs/engineering/to-spec.md#L62-L63), [to-tickets.md](docs/engineering/to-tickets.md#L73-L74)

下游有两条消费路径，读的是同一份工单图。**implement** 走单工单轨道：接受工单引用，从 tracker 拉取工单全文并在开工前复述标题（引用有歧义时会询问），在预约定接缝上驱动 tdd，收尾接 code-review。**implement-spec** 走图轨道：把同一批阻塞边当作**任务图**读入，在一条集成分支上横跨就绪前沿并行跑多个实现子代理，最后统一 code-review。注意一个责任边界：技能止步于产出工件，**没有自动派发模式**——看板上有几张无开放阻塞者的票、就开几个新会话，票完成后 implement 并不可靠地关票或勾选验收项，状态更新是你自己的事。

Sources: [README.md](skills/engineering/README.md#L16-L17), [implement-ticket-reference.md](.changeset/implement-ticket-reference.md#L1-L7), [to-tickets.md](docs/engineering/to-tickets.md#L79-L80), [to-tickets.md](docs/engineering/to-tickets.md#L99)

最后是 spec 的生命周期定位：**没有任何机制保持它与实现同步**。实践中的 spec 是"你在那一刻所知"的快照，实现教会你新东西的第一刻它就开始过时，工作上线后应视作可丢弃。真正要长期维护的是 `GLOSSARY.md` 和 ADR——实现中学到的东西应该沉淀到那里，而不是回头编辑 spec。工单则相反，每张按单个上下文窗口定尺寸，做完即关即弃。**工单是一次性的，spec 是留档的**，这个不对称正是多会话分支上多花一次合成步骤的全部理由。

Sources: [to-spec.md](docs/engineering/to-spec.md#L44-L45), [to-spec.md](docs/engineering/to-spec.md#L53-L54)

## 已知失效模式与防御点

两份文档的"常见问题"区实际上是一张经过实战校准的失效模式清单。合并整理如下，全部附技能内置或社区验证的防御手段：

| 失效模式 | 根因 | 防御点 |
| --- | --- | --- |
| 三行改动切出十二张票（被报告最多） | 模型默认原子化、丢失有意义的分组 | 在**质询步骤**要求合并；能进一个窗口就别用本技能 |
| 票按层切：schema 一张、API 一张 | 垂直切片规则正是为此而写，但仍会发生 | 质询时逐票追问"这张票做完我能演示什么？"；无答案即水平切片 |
| GitHub 上票没建成 spec 的子 issue | 已修复（#554） | 重跑 `/setup-matt-pocock-skills` 刷新 `docs/agents/issue-tracker.md` |
| `Blocked by` 写进正文而非原生链接 | 已修复（#513） | 同上；正文行仅是无原生边 tracker 的退化形态 |
| 本地票挤进根级 `tickets.md` | 已修复；单文件还有并行写入竞态 | 现为一票一文件于 `.scratch/<feature-slug>/issues/` |
| 验收标准"先绿"：开工前就通过 | 模板未要求标准**可失败**；三种复发形态：基线提交上已真、只属于别票的工作、复述请求而非源自工件 | 垂直切片预防大半；手工兜底：为每条标准指名"什么观察能证伪它"，并确认它在起点提交上确实为假 |
| `/to-tickets` 读 spec 反复截断 | tracker 回传大 issue 不完整且无本地副本 | `/to-spec` 与 `/to-tickets` 同窗口连跑，中间不 clear/compact |
| AFK 代理拿父 spec 当工单建 | `ready-for-agent` 标签语义对轮询代理不可见 | 提示词里显式排除父 spec，或 `/to-tickets` 后摘标签 |
| 期待它搜索 tracker 去重、引用所遵 ADR | 两者都不做：会照 ADR 行事但不链接，也不查重 | 区域繁忙时自己先搜一遍 tracker |

Sources: [to-tickets.md](docs/engineering/to-tickets.md#L56-L80), [to-spec.md](docs/engineering/to-spec.md#L36-L63)

技能文档同时给出了"它工作正常时"的正向信号清单，可用于验收每次运行：to-spec 侧——开口就写而不是开新一轮提问、先展示接缝且数量尽量少、用项目的名词而非通用产品管理套话、你记得其中每一个决定、out-of-scope 列的是真东西；to-tickets 侧——每张票答得出"做完能演示什么"且答案是行为不是层、清单编号带 Blocked by 且发布前回到你面前、顶部票无阻塞可立即开工、票正文无文件路径行号（原型片段除外）、每张票读起来像新会话不需要你在场也能完成、预重构排在最前。

Sources: [to-spec.md](docs/engineering/to-spec.md#L65-L71), [to-tickets.md](docs/engineering/to-tickets.md#L82-L89)

## 小结与下一步

to-spec 与 to-tickets 是同一根链条上的两次**形式转换**：to-spec 把易逝的对话凝固为 tracker 上的决策记录（含预先同意的测试接缝），to-tickets 把决策记录重排为带阻塞边的追踪子弹工单图。两者的质量都不在写作本身，而在它们分别为下游锚定的契约——spec 锚定接缝与审查基准，工单图锚定并行度与验收语义。

继续沿目录深入，建议顺序：

- 理解被两者共同依赖的调用约束与显式依赖规则：[调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)、[技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze)
- 消费工单图的两种下游编排：[implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai)
- 工单内实现的纪律与双轴审查：[tdd：红绿循环、接缝约定与测试反模式](14-tdd-hong-lu-xun-huan-jie-feng-yue-ding-yu-ce-shi-fan-mo-shi)、[code-review 与 pr：双轴审查（标准 + 规格）与 PR 形态](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai)
- 另一条进入点：wayfinder 地图收拢后经 `/to-spec #<map_issue>` 汇入本链：[wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin)
- 不确定走哪条路时的路由器：[ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu)