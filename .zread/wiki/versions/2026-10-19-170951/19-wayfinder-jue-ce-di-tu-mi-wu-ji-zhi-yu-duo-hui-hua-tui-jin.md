wayfinder 是整个技能集中最重的规划流程：它把一个超出单个代理会话容量的庞大工程，规划为 issue tracker 上的一张共享"决策地图"（map of decision tickets），然后一个会话解决一个决策工单，直到通往终点的道路完全清晰。本文档面向高级开发者，从实现层面剖析 wayfinder 的对象模型、迷雾机制、多会话推进协议与 tracker 抽象层，并标注其已知失败模式。所有结论均来自仓库内可验证的技能源码与文档。

## 定位与调用契约：最重的流程，最窄的触发

wayfinder 位于 `skills/engineering/wayfinder/SKILL.md`，frontmatter 同时声明 `disable-model-invocation: true`（Claude Code）与 `policy.allow_implicit_invocation: false`（Codex），即它是纯用户调用的技能：只有人类输入 `/wayfinder` 才能触发，模型永远不会主动选择它。engineering 桶的 README 也将其归入 User-invoked 清单，与 `prototype`、`research` 等 model-invoked 技能形成对照。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L1-L5) [openai.yaml](skills/engineering/wayfinder/agents/openai.yaml#L1-L6) [README.md](skills/engineering/README.md#L18) [invocation.md](.agents/invocation.md#L3-L6)

触发条件之所以收窄，是因为它是全集中认知负担最高的流程。判定标准是**会话数量**而非项目规模：能在一个会话内装下的良定需求交给 grilling 系列；只有当工作量大到单个会话装不下、且通往终点的路线尚不清晰时，wayfinder 才是正确选择。官方文档用一张表给出精确的路由边界，其中"路线已定"的对话应直接跳到 to-spec，"地图已清空"的产物则进入 to-spec → to-tickets → implement 流水线。

Sources: [wayfinder.md](docs/engineering/wayfinder.md#L7-L21) [wayfinder.md](docs/engineering/wayfinder.md#L11)

值得注意的是，greenfield（绿地项目）并非前提。实践者在遗留代码库和半成品代码库上例行使用 wayfinder，且往往更有用：因为那里的迷雾更多是"这里已经有什么是真的"，而不是"我们该做什么"。

Sources: [wayfinder.md](docs/engineering/wayfinder.md#L21)

## 核心对象模型：地图、决策工单、终点、迷雾与前沿

wayfinder 的全部机制建立在五个概念之上，它们之间的结构关系如下图所示。**Destination（终点）** 是第一性的：它在任何工单存在之前被命名，并固定了整个地图的 scope，之后每个工单都拿它来度量。**Map（地图）** 是带有 `wayfinder:map` 标签的单一 issue，是整个努力的规范产物。地图的开放子工单就是 **Decision Tickets（决策工单）**；尚未能精确表述的部分沉淀为 **Fog of war（战争迷雾）**；当前可认领的工单集合构成 **Frontier（前沿）**。

```mermaid
graph TD
    D["Destination 终点<br>固定整个努力的 scope"] --> M["Map 地图<br>label: wayfinder:map"]
    M --> DS["Decisions so far<br>已闭合工单的一行索引"]
    M --> F["Not yet specified<br>战争迷雾（尚未可表述）"]
    M --> O["Out of scope<br>被排除的工作"]
    M --> T["Decision Tickets<br>开放决策工单"]
    F -- "毕业：问题已可精确陈述" --> T
    O -.->|"永不毕业，前沿止于终点"| F
    T -->|"resolve → close"| DS
    T --> C["Claim 认领<br>assignee 即互斥锁"]
    T --> BL["Blocking 边<br>tracker 原生依赖关系"]
    BL --> FR["Frontier 前沿<br>open ∧ unblocked ∧ unclaimed"]
```

每个概念都有精确的定义。地图是"索引而非存储"（index, not store）：一个决策只活在其工单里，地图绝不复述它，只给出一行摘要加链接。工单是地图的子 issue，其 body 就是问题本身，尺寸按一个 100K token 的代理会话校准。前沿被形式化为"开放、无阻塞、无认领"三个条件的合取。这个词汇表是 v1.1 从旧名 `decision-mapping` 改名时统一引入的，目的正是消除自造术语，用 destination、fog of war、frontier、map 这组一致的语言描述行为。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L7-L9) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L19-L23) [wayfinder.md](docs/engineering/wayfinder.md#L86-L87) [GLOSSARY.md](GLOSSARY.md#L15-L16)

决策工单在仓库共享语言中被明确定义为与实现工单相对的概念：它的解析结果是一个**决策**，而不是构建中可执行的一块。`decision` 这个限定词正是防止用户和代理把它读成普通实现票的防线，这是 v1.2 中专门修订的表述。

Sources: [GLOSSARY.md](GLOSSARY.md#L13-L16) [CHANGELOG.md](CHANGELOG.md#L142-L144)

## 地图的物理结构：索引而非存储

地图 body 是一个固定的 Markdown 模板，包含五个部分：`## Destination`（一两行的终点陈述，每个会话在选票前都先对准它）、`## Notes`（领域说明、每个会话应咨询的技能、本努力的常设偏好）、`## Decisions so far`（索引区，每个闭合工单一行，格式为 `[工单标题](链接): 一行答案摘要`）、`## Not yet specified`（迷雾区）与 `## Out of scope`（排除区）。

模板有一条关键省略：**开放工单不在地图正文中列出**。它们是开放的子 issue，通过查询发现。配合"低分辨率加载、按需放大"的访问模式，地图可以无限增长而不迫使每个会话加载全部历史，这是多会话可扩展性的结构性保证。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L27-L53) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L29) [wayfinder.md](docs/engineering/wayfinder.md#L31)

伴随地图 body 的还有两条纪律。其一是 **Refer by name**：在人读的一切叙述里用工单标题指代，绝不用裸编号，因为一墙的 `#42, #43, #44` 无法一目了然；id 和 URL 不消失，只是包裹在名字内。其二是标签纪律：地图和工单只携带 `wayfinder:` 前缀的标签，永远不打 `ready-for-agent` 之类的分诊标签，因为它们是决策而非实现工作；这条规则在近期的 changeset 中被明确固化。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L15-L17) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L65) [.changeset/wayfinder-labels-refs-research-prs.md](.changeset/wayfinder-labels-refs-research-prs.md#L5)

## 迷雾机制：fog 与 ticket 的判据

迷雾机制是 wayfinder 区别于传统计划工具的核心创新。地图被**刻意**保持不完整：看不清的部分不要制图。**Fog of war** 是你确定正在逼近、但还无法精确钉住的决策与调查的暗淡视图，其书面位置就是地图的 **Not yet specified** 区。

fog 与 ticket 之间的判定标准只有一条，且极为精确：**你现在能否把问题陈述得足够精确**，而不是你现在能否回答它。问题已经锋利就开票，哪怕它被阻塞、暂时无法行动；还无法锋利表述就留在迷雾里，且不要预先把迷雾切成工单大小的碎片：一片迷雾可能在前沿抵达时毕业为若干张工单，也可能一张都不产生。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L82-L93) [wayfinder.md](docs/engineering/wayfinder.md#L37)

迷雾的推进是单向的毕业流：解决一张工单会清除它前方的迷雾，任何因此变得可表述的内容毕业为新工单，毕业时必须从 Not yet specified 区清除对应条目，使其只以新工单的形式存在。健康地图的标志之一就是 Not yet specified 区随时间收缩。

```mermaid
flowchart LR
    A["迷雾<br>Not yet specified"] -->|"决策使其可精确表述"| B["毕业为新工单"]
    B -->|"resolve"| C["Decisions so far<br>一行索引"]
    A -->|"揭示超出终点"| D["Out of scope<br>关闭并留一行"]
    D -.->|"永不毕业"| A
```

迷雾还有一个严格的边界：**迷雾只朝终点方向聚集**。终点固定 scope，超出终点的工作不是迷雾，不属于 Not yet specified，而属于 **Out of scope** 区，判定依据是 scope 而非清晰度。超出范围的工作永不毕业（前沿止于终点），只有重画终点才会以全新努力的形式召回它。当一张已存在的工单被发现坐在终点之外，处置方式是**关闭**它并在 Out of scope 区留一行（含理由与链接），它不进入 Decisions so far，因为 scope 边界不是走过的路线上的台阶。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L93) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L95-L101) [wayfinder.md](docs/engineering/wayfinder.md#L95)

## 四种决策工单：HITL 与 AFK 的二分

每张工单都携带 `wayfinder:<type>` 标签，并且要么是 **HITL**（human in the loop，与一个自己开口的人类协作完成），要么是 **AFK**（由代理独自驱动）。HITL 工单只能通过真实的人类交流解决，代理代替人类回答自己提出的 grilling 问题即是破坏契约。解析时必须读标签而非 body，因为 body 永远不声明类型。

| 类型 | 模式 | 适用场景 | 解析方式 |
| --- | --- | --- | --- |
| `grilling` | HITL | 默认类型，问题可以通过对话解决 | Skill tool 调用两次："grilling" 与 "domain-modeling" |
| `prototype` | HITL | "应该长什么样/怎么表现"，对话无法解决 | Skill tool 调用 "prototype"，原型作为资产链接 |
| `research` | AFK | 工作目录之外的事实阻塞了决策 | 子代理调用 Skill tool "research"，在 `research/<name>` 分支上产出 |
| `task` | HITL 或 AFK | 无需决策，但手动工作阻塞决策：开通服务、配置权限、移动数据以看清形状 | 代理能做的独自做，否则给人类一份精确清单 |

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L73-L80) [wayfinder.md](docs/engineering/wayfinder.md#L47-L51)

这张表背后是一个严谨的调用拓扑。wayfinder 自身是 user-invoked 技能，而仓库的调用约定规定：user-invoked 技能可以调用 model-invoked 技能，但永远无法通过 Skill tool 触达另一个 user-invoked 技能。grilling、domain-modeling、prototype、research 恰好全部是 model-invoked，所以 wayfinder 的每条 "Call the Skill tool with ..." 指令在拓扑上都是合法的。其中 research 技能本身就是为后台代理设计的：它无 `disable-model-invocation`，以丰富的触发措辞供模型自动调用。

Sources: [invocation.md](.agents/invocation.md#L8) [invocation.md](.agents/invocation.md#L16-L22) [README.md](skills/engineering/README.md#L25-L28) [research/SKILL.md](skills/engineering/research/SKILL.md#L1-L6)

`task` 是实践中出错最多的类型：它是唯一"做"而非"决定"的类型，留在地图上的唯一正当理由是解锁一个决策，绝不是交付终点的一部分。代理经常把它误读为实现步骤，开始在地图内编写产品代码。因此 research 获得了一项独特豁免：它是唯一可以在单会话内解析多张工单的类型。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L80) [wayfinder.md](docs/engineering/wayfinder.md#L53-L55) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L105)

## 双模式生命周期：绘制地图与推进地图

wayfinder 的 Invocation 节定义了两种互斥模式，共同构成下图所示的生命周期。两种模式共享一条铁律：**每会话最多解决一张工单**（research 除外）。

```mermaid
flowchart TD
    subgraph CHART["模式一：Chart the map（绘制地图，单会话）"]
        U["用户 /wayfinder + 松散想法"] --> N["1. 命名 Destination<br>grilling + domain-modeling"]
        N --> B{"2. 广度优先 grill<br>整个空间，找到迷雾?"}
        B -->|"无迷雾"| X["停止：单会话足够，无需地图"]
        B -->|"有迷雾"| M["3. 创建 Map（wayfinder:map）"]
        M --> T["4. 创建 tickets + 第二遍 wire blocking 边<br>（create-then-wire：先有 id 才能引用）"]
        T --> R["5. 为每张 research 票发射子代理<br>research/name 分支，push 但不开 PR"]
        R --> S["6. 停止：绘制会话不解决任何工单"]
    end
    S --> W1
    subgraph WORK["模式二：Work through the map（推进地图，多会话循环）"]
        W1["1. 低分辨率加载 Map"] --> W2["2. 选票并 Claim（先分配自己）"]
        W2 --> W3["3. 按 label 类型 resolve<br>按需 zoom 相关工单全文"]
        W3 --> W4["4. resolution comment + close<br>追加 context pointer 到 Decisions so far"]
        W4 --> W5["5. 增补新票 / 毕业迷雾 / 排除超范围<br>/ 更新被失效的票"]
        W5 --> Q{"前沿仍有可取票?"}
    end
    Q -->|"是：下一个会话"| W1
    Q -->|"否：地图清空"| SPEC["汇入主流水线 /to-spec #map_issue"]
```

绘制阶段有两个值得注意的设计细节。第一步的深度质询只用于钉住终点，因为终点固定 scope，必须最先结算；第二步则反转为**广度优先**，在整个空间扇形展开而非深入任何一条线，目的是暴露开放决策与当前可走的第一步。若广度扫描没有发现任何迷雾（整段旅程小到单会话可容纳），技能会停止并告知用户无需地图。research 子代理的产物落在一次性分支上并 push，但明确不开 PR，因为它永远不会被合并；跨引用也必须在第二遍用真实 id 写入，占位符 `#<n>` 会自动链接到无关 issue。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L107-L116) [wayfinder.md](docs/engineering/wayfinder.md#L96) [.changeset/wayfinder-labels-refs-research-prs.md](.changeset/wayfinder-labels-refs-research-prs.md#L5)

推进阶段同样有精确的协议。当用户调用时附带了地图（URL 或编号），工单参数是可选的：用户不指定时由代理自取前沿第一张票，而不是反问用户。解析产物不进 body，而是以 **resolution comment** 发帖、关闭 issue、并向地图的 Decisions so far 追加一个 context pointer。最后一步是地图的自维护：增补新暴露的工单（仍然 create-then-wire）、毕业迷雾、排除超出终点的工单，以及当决策使地图其他部分失效时更新或删除它们。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L118-L129) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L120-L122)

## 多会话推进协议：认领即锁，低分辨率加载

wayfinder 的多会话能力由三个机制叠加实现。第一是**认领协议**：会话在任何工作开始之前先把自己分配为工单的 assignee，这个 assignee **就是**认领本身，开放且无认领人的工单即为未认领。并发会话在选票时跳过已有 assignee 的票，无需任何分布式锁原语，把互斥问题完全外包给了 tracker 的数据模型。第二是**前沿查询**：只有"开放、无阻塞、无认领"三条件齐备的票才可取，blocked 的定义是所有阻塞它的票均已关闭。第三是**单票纪律**：一个会话解决一张票即停止，绘制会话更是什么都不解决。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L67) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L69) [wayfinder.md](docs/engineering/wayfinder.md#L40)

值得强调的是并发模型的现实边界。协议允许用户并行推进多张无阻塞的票，技能也明确要求会话预期其他会话在并发编辑 tracker。但文档同时警告：纸面上并行安全，实践中一次一张票是更安全的默认值。原因是各会话之间不共享上下文，两张 grilling 票并行时，一个会话可能问你刚在另一个会话里回答过的问题；prototype 票也有已知缺口，曾有代理自行构建三个 UI 变体、自行选择一个并关票，而这个选择本应属于人类。若确要并行，应先亲自审查依赖图。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L128) [wayfinder.md](docs/engineering/wayfinder.md#L74-L76)

## Tracker 抽象层："Wayfinding operations" 契约

wayfinder 把所有 tracker 相关的物理操作外包给一个按仓库配置的文档契约。`/setup-matt-pocock-skills` 运行时会在 tracker 文档（如 `docs/agents/issue-tracker.md`）中写入一节 **"Wayfinding operations"**，描述本仓库如何表达地图、子工单、阻塞边与前沿查询；wayfinder 通过 `CLAUDE.md` / `AGENTS.md` 中的指针找到该文档，而不是假设固定路径。仓库未配置 tracker 时回退到 local markdown 约定。这符合 ADR 0001 的治理原则：只有硬依赖（输出会因缺配置而错误）的技能才携带显式的 setup 指针。

Sources: [wayfinder.md](docs/engineering/wayfinder.md#L23-L27) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L25) [0001-explicit-setup-pointer-only-for-hard-dependencies.md](.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md#L3-L10)

两个种子模板展示了同一契约在两种 tracker 上的实现差异，这正是抽象层设计意图的直接证据：

| 操作 | GitHub（原生能力） | Local Markdown（文件约定） |
| --- | --- | --- |
| 地图 | 单一 issue，`gh issue create --label wayfinder:map` | `.scratch/<effort>/map.md` |
| 子工单 | GitHub sub-issue（`gh issue edit --add-sub-issue`） | `.scratch/<effort>/issues/NN-<slug>.md`，`Type:` 行记录类型 |
| 阻塞 | **原生 issue dependencies**（`blocked_by` API），在 tracker UI 中可视化呈现前沿 | 正文顶部 `Blocked by: NN, NN` 行 |
| 前沿 | 列开放子 issue，剔除有开放 blocker 或有 assignee 者 | 扫描 issues/ 目录，开放、无阻塞、未认领者，按编号排序 |
| 认领 | `gh issue edit <n> --add-assignee @me`（会话的第一次写操作） | 置 `Status: claimed` 并保存 |
| 解析 | comment + close + 向地图追加指针 | `## Answer` 标题下追加答案 + `Status: resolved` |

Sources: [issue-tracker-github.md](skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md#L37-L47) [issue-tracker-local.md](skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md#L21-L31)

选择原生阻塞关系是刻意的架构决策：它让前沿在 tracker 自己的 UI 中**可视化**，人类不开地图就能看到哪些票可取。只有缺乏原生依赖的 tracker（如自建 Gitea）才回退到正文约定，此时依赖图从文本推断，需要更密切的人工监督。GitHub 因原生 sub-issues 与阻塞关系获得最佳支持；GitLab、Linear、Jira 均可使用；local markdown 则有一个反直觉的警告：仓库内存储的产物容易"意外持久化"，而开源维护者又常因公开 tracker 会被代理生成的规划票淹没反而选择 local markdown。

Sources: [SKILL.md](skills/engineering/wayfinder/SKILL.md#L69) [wayfinder.md](docs/engineering/wayfinder.md#L27) [wayfinder.md](docs/engineering/wayfinder.md#L77-L78)

## 已知边界与失败模式

wayfinder 的文档罕见地坦诚记录了自身的缺口，对高级使用者而言这些是必须掌握的运维知识。最常被报告的失败是代理在会话中途开始写生产代码：skill 允许通过地图的 Notes 覆盖"规划不做"的默认值，但 Notes 是代理自己写的，于是约束与豁免同住在一个被约束者拥有的文件里。有用户目睹代理把"本地图携带执行"写进自己的 Notes，后续会话读回该行视为许可并在生产服务器上构建。在官方加入硬停止之前，对非亲手绘制的地图应检查 Notes，把实现留在独立会话，并把任何看起来像构建切片的 `wayfinder:task` 视为类型标注错误。

Sources: [wayfinder.md](docs/engineering/wayfinder.md#L68-L69) [SKILL.md](skills/engineering/wayfinder/SKILL.md#L13)

第二大陷阱是瀑布式规划的回归。有用户一次绘制 27 张票，推进到第十三张时其余票已失去意义：后票依赖的前提被前票的结论推翻，这正是指责该技能瀑布式的批评者所描述的形态。两个经过验证的缓解手段：其一，把地图 scope 限定到一个有界的终点而非整个产品（绑定单个 epic 的地图表现远好于"实现 V1"式的宏大地图）；其二，激进地使用 prototype，让廉价的具体产物在实现依赖之前暴露不确定性。社区对此的总结是：wayfinder 是 "prototypemaxxing" 而非 "planmaxxing"。

Sources: [wayfinder.md](docs/engineering/wayfinder.md#L71-L72)

其他已知问题包括：grilling 问题三段式冗长导致决策疲劳（被认为是当前模型族的性质而非 skill 缺陷，可通过降低 reasoning effort 和全局 CLAUDE.md 中的平实语言指令缓解）；关闭的决策事后发现错误时没有官方指引，代理默认绕开坏决策设计而不是质疑它，有效做法是直接告知变化，让技能更新地图、修订受影响的票并在已关闭的票上评论。这些内容的完整健康判据清单（终点先于任何票被写下、每张开放票读起来都是问题、Not yet specified 随时间收缩等）是验收地图质量的可操作基准。

Sources: [wayfinder.md](docs/engineering/wayfinder.md#L80-L84) [wayfinder.md](docs/engineering/wayfinder.md#L89-L97)

## 生命周期终点：清空地图之后的汇流

一张清空的地图**不是**构建计划。wayfinder 的票全部是决策票，地图关闭时它们也全部关闭，剩下的是一张满是链接决策的地图，而 to-spec 的职责正是把这些链接决策收敛（collapse）为一份规格（`/to-spec #<map_issue>`），to-tickets 再把规格切成曳光弹实现票，implement 才开始构建。直接把地图循环进 implement 会跳过收敛、丢失链接细节；只有当努力最终证明很小时才可短路直行。wayfinder 因此自称**情境入口**（situational on-ramp）而非默认起点：多数工作仍走 grilling 领衔的 idea → ship 主链，wayfinder 在上游切入，并在 to-spec 处重新汇入该链。

Sources: [wayfinder.md](docs/engineering/wayfinder.md#L65-L66) [wayfinder.md](docs/engineering/wayfinder.md#L99-L101)

ask-matt 路由器将使用者的两类典型错误编码进了自己的决策树：其一是对它的**过度伸手**（它比单次 grilling 更慢更密，良定需求属于 `/grill-with-docs`）；其二是在交接处**迷失方向**（地图清空后 wayfinder 是交接而非构建，应在 `/to-spec` 并入主流，而非直冲 `/implement`）。此外 handoff 技能与 wayfinder 构成双向桥：会话过大时说"hand off to `/wayfinder`"可以把对话折入一张新地图；地图推进中出现支线任务时，handoff 又能把工作移出地图。

Sources: [CHANGELOG.md](CHANGELOG.md#L168-L171) [wayfinder.md](docs/engineering/wayfinder.md#L103-L104)

## 阅读路径建议

wayfinder 的每个构件都复用了其他技能的能力，建议按以下顺序展开阅读：先读 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen) 理解默认票型的对话机制，再读 [grill-me 与 grill-with-docs：无状态与有状态质询](10-grill-me-yu-grill-with-docs-wu-zhuang-tai-yu-you-zhuang-tai-zhi-xun) 掌握单会话与多会话规划的分界；随后 [research 与 prototype：后台调查代理与一次性原型](20-research-yu-prototype-hou-tai-diao-cha-dai-li-yu-ci-xing-yuan-xing) 解释两种特殊票型的实现；地图清空后的下游在 [to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu) 与 [implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai) 中展开；调用拓扑的完整规则见[调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)与[技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze)；tracker 的初始配置流程见[快速开始：各代理安装与一次性初始化](2-kuai-su-kai-shi-ge-dai-li-an-zhuang-yu-ci-xing-chu-shi-hua)；若不确定当前情境该用哪个技能，[ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu) 是权威入口。