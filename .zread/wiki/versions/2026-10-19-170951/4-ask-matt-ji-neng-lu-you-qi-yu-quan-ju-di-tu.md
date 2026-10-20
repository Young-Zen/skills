当你面对几十个技能不知道从哪个开始时，`ask-matt` 就是那张「先问路」的地图。本页面向初学者解释：它是什么、如何触发、它绘制的五类路由、主流程的完整路径、阶段边界的五种上下文决策，以及使用时的先决条件与已知边界。

## ask-matt 解决什么问题：推荐，然后停下

`ask-matt` 是本仓库所有技能的**路由器**。你描述自己当前的处境（一个不知从何下手的主意、一堆涌进来的 bug 报告、一段跑得太长的会话），它回答你该用哪个技能、或该按什么顺序用哪几个技能。关键在于：它**只推荐，不执行**。它不会替你质询需求、不会写规格、不会打开文件、也不会替你触发它刚点名的技能；它给你的就是「接下来该输入什么」，然后由你来输入。[官方文档](docs/engineering/ask-matt.md#L1-L5)

它还有一条重要的自保规则：在陈述某个技能的行为、或建议跳过某个步骤之前，必须先读那个技能自己的 `SKILL.md`，因为它内置的摘要只用于快速定位，不是权威描述。这条规则来自 issue #614 的修复，对应的 changeset 明确记录了这次行为变更。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L7-L11)、[ask-matt-read-skill-first.md](.changeset/ask-matt-read-skill-first.md#L1-L5)

## 触发方式：只在你主动输入时出现

`ask-matt` 属于**用户调用**技能：你必须在会话里输入 `/ask-matt` 才能用它，代理不会自作主张地调用它。这在仓库的调用约定里有统一解释：用户调用技能在 Claude Code 中通过 frontmatter 的 `disable-model-invocation: true` 声明，在 Codex 中通过 `agents/openai.yaml` 里的 `policy.allow_implicit_invocation: false` 声明，代理的技能列表会因此把它排除在外。这一点也带来了一个副作用：路由器描述的一批技能同样是用户调用的，代理有时会误以为它们「没安装」（这是文档中记录的已知问题，后文详述）。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L1-L5)、[openai.yaml](skills/engineering/ask-matt/agents/openai.yaml#L1-L6)、[invocation.md](.agents/invocation.md#L1-L8)、[ask-matt.md](docs/engineering/ask-matt.md#L7-L9)

## 全局地图：以「流程」为单位，而不是「技能」为单位

理解 `ask-matt` 的钥匙是它的核心词 **flow（流程）**：一条*穿过*多个技能的路径，而不是某一个技能。你描述处境后，路由器把你放在流程上的某一步；这和「关键词匹配出一个技能」是完全不同的回答。文档特别指出，一张静态的固定顺序表（比如 `wayfinder → to-spec → to-tickets → implement → code-review → retro`）对大多数情况都是错的，因为真正重要的是分支：有没有代码库、构建是否跨会话、任务能否并行。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L13)、[ask-matt.md](docs/engineering/ask-matt.md#L25-L27)、[ask-matt.md](docs/engineering/ask-matt.md#L51-L53)

路由器把整个技能集组织成五类路由，下面的架构图是它的全局鸟瞰：

```mermaid
flowchart TD
    AM["/ask-matt<br>技能路由器：描述处境，得到路径"]

    subgraph FLOW["主流程：想法 → 发布"]
        GWD["/grill-with-docs"] --> PB{"问题需要<br>可运行的答案吗？"}
        PB -->|"是"| P["/handoff 出 → /prototype → /handoff 回"]
        P --> MS
        PB -->|"否"| MS{"跨多个会话吗？"}
        MS -->|"是"| SPEC["/to-spec → /to-tickets"]
        MS -->|"否"| IMP["/implement"]
        SPEC --> IMP2["/implement 逐工单<br>或 /implement-spec 并行"]
        IMP2 --> TAIL
        IMP --> TAIL["/tdd + /code-review + /pr"]
        TAIL --> RETRO["/retro"]
    end

    subgraph ONRAMP["岔路入口：生成工作，再汇入主流程"]
        TRI["/triage"]
        DBG["/diagnosing-bugs"]
        WF["/wayfinder"]
    end

    subgraph HEALTH["代码库健康：日常保养"]
        ICA["/improve-codebase-architecture"]
    end

    subgraph STAND["独立技能：脱离所有流程单独用"]
        ST["/grill-me · /grilling · /prototype · /research<br>/to-questionnaire · /wizard · /wait-what<br>/teach · /writing-for-agents"]
    end

    subgraph VOCAB["词汇层：被其他技能调用"]
        DM["/domain-modeling"]
        CD["/codebase-design"]
    end

    AM --> FLOW
    AM --> ONRAMP
    AM --> HEALTH
    AM --> STAND
    AM --> VOCAB
    TRI -->|"产出 agent-ready issue"| IMP
    WF -->|"地图清晰后合并"| SPEC
    ICA -->|"产生新想法"| GWD
```

五类路由各自的定位如下表：

| 路由类型 | 回答的问题 | 代表技能 |
| --- | --- | --- |
| **主流程** | 我有一个想法，想把它做成 | `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement`（或 `/implement-spec`）→ `/code-review` → `/retro` |
| **岔路入口** | 一种不断产生工作的处境 | `/triage`（bug 与需求堆积）、`/diagnosing-bugs`（东西坏了）、`/wayfinder`（巨大而模糊的工程） |
| **代码库健康** | 不是功能开发，是日常保养 | `/improve-codebase-architecture` |
| **独立技能** | 不属于任何流程，单独使用 | `/grill-me`、`/prototype`、`/research`、`/to-questionnaire`、`/wizard`、`/wait-what`、`/teach`、`/writing-for-agents` |
| **词汇层** | 问题出在「词」而不是「流程」 | `/domain-modeling`、`/codebase-design` |

Sources: [ask-matt.md](docs/engineering/ask-matt.md#L27-L33)、[SKILL.md](skills/engineering/ask-matt/SKILL.md#L15-L67)

## 主流程：从想法到发布的完整路径

主流程是大多数工作走的路线。第一步是 `/grill-with-docs`：通过访谈把想法磨尖。只要你在**有工作目录的仓库里**就从这里开始，因为它是有状态的，会把学到的东西沉淀进 `GLOSSARY.md` 和 ADR；没有工作目录则换用 `/grill-me`（独立技能一节详述），两者跑的是同一套 `/grilling` 原语。接下来路由器会替你判断两个分支：

**分支一：每个问题都能靠对话敲定吗？** 如果某个问题必须靠可运行的代码来回答（状态建模、业务逻辑、必须亲眼看才放心的 UI），就绕道原型：先用 `/handoff` 把上下文写成可移植文件带出去，在原型目录里开新会话用 `/prototype` 回答问题，再把学到的东西用 `/handoff` 带回来，并在原始想法线索里引用它。

**分支二：这是跨会话的构建吗？** 如果是，先 `/to-spec` 把对话凝成规格，再 `/to-tickets` 拆成声明了阻塞边的「曳光弹」工单；之后两条路任选：`/implement` 逐工单实现、每张工单之间 `/clear` 清空上下文，或者 `/implement-spec` 把工单读成任务图、跨就绪前沿并行跑实现子代理、最后落在一条集成分支上。如果整个构建一个会话装得下，就直接原地 `/implement`。

无论走哪条路，代码都靠 `/tdd`（一次一片红绿循环）驱动构建，用 `/code-review`（标准轴 + 规格轴的双轴审查）收尾；代码成为 PR 时，`/pr` 是模型调用的，代理会自动按它的形态写 PR 正文。最后 `/retro` 闭环：回顾整个会话，建议改进的是代理的**环境**（导航指针、自动检查、编码标准、转向文件、工具链）而不是代码本身。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L19-L34)

主流程还有一条**上下文卫生**纪律：第 1 到 3 步要保持在**一个不间断的上下文窗口**里（在 `/to-tickets` 完成之前不要 compact 或 clear），让质询、规格、工单建立在同一条思考线上；之后每张 `/implement` 从干净窗口开始，只依赖工单本身。约束这一切的是 **smart zone**（前沿模型上约 15 万 token），这是模型仍能敏锐推理的窗口范围；如果会话在 `/to-tickets` 之前就逼近它，不要在退化状态下硬撑，而是在最近的阶段边界 `/compact`。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L36-L40)

## 三条岔路入口：把麻烦汇入主干

岔路入口对应「处境产生工作、随后汇入主流程」的三种局面：

| 你的处境 | 入口技能 | 汇入点 |
| --- | --- | --- |
| Bug 报告和别人的需求不断堆积 | `/triage`：把 issue 推过分诊角色状态机，产出 agent-ready 的 issue | `/implement` 接手实现 |
| 有东西坏了（难缠的 bug、间歇性 flake、两个已知好版本之间混进来的回归） | `/diagnosing-bugs`：拒绝先验，坚持先建一条**紧反馈环**（一条已经会对这个 bug 变红的命令） | 修复后回归主流程 |
| 巨大而模糊的工程（绿地项目或超大特性，一个会话装不下） | `/wayfinder`：在追踪器上绘制**决策工单**共享地图，逐个驱散迷雾 | 地图清晰后合并到 `/to-spec` |

三个入口各有精确的适用边界。`/triage` 只处理**你不是自己创建的** issue：`/to-tickets` 产出的工单已经是 agent-ready 状态，再拿去分诊就错了。`/wayfinder` 明确**只规划不建造**：地图清晰后交给 `/to-spec`，把地图上相互链接的决策收拢成可构建的计划；直接把地图灌进 `/implement` 会跳过这步收拢，把依赖关系全部丢掉。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L42-L54)

代码库健康层的 `/improve-codebase-architecture` 则是随时可以做的保养：它扫描代码库寻找**深化机会**（deepening opportunities），而你选中的每一个机会都会**生成一个新想法**，可以带着它从 `/grill-with-docs` 重新进入主流程。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L56-L60)

词汇层是两张被其他技能调用的参考：`/domain-modeling` 负责领域语言（挑战模糊术语、解决一词多义、把难以逆转的决定记成 ADR），`/codebase-design` 负责深模块词汇（module、interface、depth、seam、adapter、leverage、locality）。官方的建议是：当问题出在**词**而不是**流程**上时直接调用它们，否则让上层的技能在需要时自行拉取。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L62-L67)

## 阶段边界：五种上下文选项的有序决策树

**phase（阶段）**是会话内部的一段工作（质询、实现、QA），定义刻意保持模糊：一段工作在你想「好，这块完成了」的时候结束。**phase boundary（阶段边界）**就是两段之间的缝隙，也是唯一适合回答「这些上下文怎么办」的地方；阶段进行到一半时没有决策可做，只有继续，或者把剩余工作拆给子代理。Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L69-L71)、[PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L1-L8)

| 选项 | 做什么 | 适用场景 |
| --- | --- | --- |
| **Continue** | 留在会话里，零切换成本 | 下一阶段需要本阶段作为**一手来源**，或 smart zone 还有余量 |
| **`/clear`** | 清空窗口，从零开始 | 当前会话的一切（探索、决定、死胡同）对后面都没用；最便宜，但错了无法撤销 |
| **`/handoff`** | 写出可移植的 markdown 文件 | 仅限四种情形：换新**工具**（harness）、换**目录**或仓库、发给**同事**、阶段中途分叉支线 |
| **子代理** | 独立窗口执行任务并汇报 | 任务足够紧、可以**离开键盘**运行（典型：自动审查 diff） |
| **`/compact`** | 压缩当前上下文并生成新会话摘要 | 以上都不符合时的**默认**，但放在树的底部而不是第一个伸手去够 |

关键在于**顺序**。`PHASE-BOUNDARIES.md` 把五个选项排成一棵「第一个 yes 获胜」的决策树，从上到下依次问五个问题：

```mermaid
flowchart TD
    S["站在阶段边界"] --> Q1{"下一阶段需要本阶段作为一手来源，<br>或 smart zone 还有余量？"}
    Q1 -->|"是"| A["Continue<br>留下，保住一手来源"]
    Q1 -->|"否"| Q2{"本会话的一切对后面<br>毫无用处？"}
    Q2 -->|"是"| B["/clear<br>最便宜的一步"]
    Q2 -->|"否"| Q3{"需要迁移到新工具、新目录、<br>同事，或中途分叉支线？"}
    Q3 -->|"是"| C["/handoff<br>买的只是可移植性"]
    Q3 -->|"否"| Q4{"任务够紧，<br>能离开键盘跑完？"}
    Q4 -->|"是"| D["子代理<br>本会话保持不动"]
    Q4 -->|"否"| E["/compact<br>默认落点，附上指令让摘要保住下阶段所需"]
```

为什么 `Continue` 要第一个问、`/compact` 要放在最后？因为除 `Continue` 之外的每个动作，都会把**一手来源**（会话原貌）换成**二手来源**（有损摘要）：一手来源信息全、噪音多、腾挪空间小，二手来源正好相反。这个换算永远成立，所以只有当「留下」的代价比损失更高时才付这笔有损的账。文档还提醒，新人最常见的两个错误是：把 `/handoff` 当成万能的换窗口工具（它只买到可移植性），以及从 `/compact` 开始而不是把它当兜底（过早压缩会产出一份对被抹平的决策「自信却错误」的新会话）。Sources: [PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L11-L42)、[PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L45-L56)

## 使用须知：先决条件、能力边界与已知问题

在依赖路由器给出的路径之前，有三层事实需要知道。第一，**路由器只点名、不安装**：它推荐的一切都必须真的安装了才有意义，而它认识的只有本仓库 promoted 集合里的技能。第二，依赖追踪器的路线（`triage`、`to-spec`、`to-tickets`、`implement`）假设你已经运行过 `/setup-matt-pocock-skills` 配置了 issue 追踪器；即使还没配置，路由器照样会推荐它们。Sources: [ask-matt.md](docs/engineering/ask-matt.md#L19-L23)、[SKILL.md](skills/engineering/ask-matt/SKILL.md#L95-L97)

第三，它有几条明确的能力边界和已知问题，初学者尤其要记住：

| 边界 / 问题 | 具体表现 |
| --- | --- |
| **不是通用路由器** | 三次独立提案都要求它读取本地 `skills/` 目录来推荐任何已安装技能，答案是拒绝：它是**手绘的、只属于这一套技能的**地图 |
| **「一半技能没安装」是已知 bug** | 路由器经过的用户调用技能被代理的技能列表排除在外，代理把这份列表当成穷尽的，于是误报缺失 |
| **描述与技能实际行为不符也是已知 bug** | 路由器有时会根据自己的一行摘要作答，包括仅凭摘要建议跳过 `/to-spec` 这类错误 |
| **「去改 SKILL.md」的建议通常不持久** | `npx skills update` 会覆盖文件，插件安装是只读的；想定制应放在自己的配置层 |
| **技能改名没有别名** | `writing-great-skills` 改名为 `writing-for-agents`、`to-prd` 改名为 `to-spec`、`pathfinder` 改名为 `wayfinder`，找不到技能先查 CHANGELOG |

最后一条总纲：`ask-matt` 对它描述的技能来说是**二手来源**。当路由器和某个 `SKILL.md` 说法冲突时，`SKILL.md` 是对的。Sources: [ask-matt.md](docs/engineering/ask-matt.md#L55-L77)、[ask-matt.md](docs/engineering/ask-matt.md#L89-L91)

## 如何判断它工作正常

官方文档给了五条可观察的验收标准，实际使用时逐条对照即可：

| 观察点 | 合格表现 |
| --- | --- |
| 结束方式 | 点名「接下来输入什么」就停住，不自己开工 |
| 路线内容 | 提到该在哪里 `/clear` 或 `/compact`、该在哪里做审查，而不只是一串技能名 |
| 相近技能 | 明确说选哪个、为什么不选另一个 |
| 行为引用 | 它对其他技能行为的每个断言，都能在 trace 里看到它读过那个技能的 `SKILL.md` |
| 命中程度 | 你能在它的回答里认出自己的处境，而不是一个最接近的通用模板 |

如果担心它的叙述太长，文档明确说过：直接要压缩形式（「只给我顺序」）就能拿到顺序；散文承载的是分支部分，也就是人类判断最有价值的那部分。Sources: [ask-matt.md](docs/engineering/ask-matt.md#L63-L65)、[ask-matt.md](docs/engineering/ask-matt.md#L79-L85)

## 接下来读什么

`ask-matt` 是一个**独立路由器**：它悬在整个技能集之上，永远不是链条中的一步，而是指向每一条链条；其他文档页反过来链接它，所以谁都不必重画这张图。从这里出发，你最常落到 `/grill-with-docs`（主流程第一站）。建议的阅读顺序：

- 想补齐技能分类与 promoted 概念，回到 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he)
- 想搞清「用户调用 / 模型调用」这条分界的细节，读 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)
- 想深入主流程的质询起点，读 [grill-me 与 grill-with-docs：无状态与有状态质询](10-grill-me-yu-grill-with-docs-wu-zhuang-tai-yu-you-zhuang-tai-zhi-xun)
- 想深入规格与工单环节，读 [to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu)
- 想深入实现环节的并行编排，读 [implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-ji-xu-qian-yan-bing-xing-bian-pai)
- 想深入岔路入口 `/wayfinder`，读 [wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin)