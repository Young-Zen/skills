本页是"对齐层"三部曲的第二站：上一页讲了共享的 grilling 原语本身，本页聚焦两个建立在它之上的入口技能，以及它们之间唯一的本质差异，**无状态**与**有状态**。`grill-me` 做完质询后什么都不留下，结果只存在于你的头脑里；`grill-with-docs` 做同样的质询，却会把学到的词汇和艰难决定写进仓库文件。面向初学者，本页会先解释"状态"在这里的含义，再逐一拆解两个技能的实现、调用方式、产出物与适用场景，最后给出选择指南和它们在整个工作流中的位置。

## 一行实现：两个薄封装

先建立一个对初学者很有用的预期：这两个技能的实现都短到令人意外。`grill-me` 的 `SKILL.md` 是一份只有 8 行的文件，frontmatter 里声明名称、一句人类可读的描述和 `disable-model-invocation: true`，正文只有一句话：调用 Skill 工具运行 "grilling"。换句话说，`grill-me` 自己不做任何质询，它只是一个"转发按钮"，真正的质询逻辑全部住在共享的 grilling 技能里。

Sources: [SKILL.md](skills/productivity/grill-me/SKILL.md#L1-L7)

`grill-with-docs` 的 `SKILL.md` 结构完全相同，唯一的区别是正文那句话要求调用 Skill 工具**两次**，分别运行 "grilling" 和 "domain-modeling"。也就是说，它等于 `grill-me` 加上一个负责"写文档"的伙伴：grilling 负责问，domain-modeling 负责把结论落到磁盘。两个技能的差异不在提问方式，而在质询之后"是否留下痕迹"。

Sources: [SKILL.md](skills/engineering/grill-with-docs/SKILL.md#L1-L7)

这个"薄封装委托"模式是仓库的刻意设计。依赖关系必须表达为对 Skill 工具的显式指令（例如 `Call the Skill tool with "grilling"`），而不是深层文件路径引用，也不是留给模型自行解读的 `/skill` 式提及；并且 Skill 工具一次只接受一个技能，所以需要两个技能时要写成"调用两次"，这正是 `grill-with-docs` 那一行指令的确切由来。

Sources: [invocation.md](.agents/invocation.md#L16-L20)

下面的概念图展示了三者的组合关系：两个用户调用的一行封装，各自委托给模型调用的底层技能，而状态差异体现在最右侧的输出上。

```mermaid
graph TB
    U["你（用户）"]
    GM["grill-me<br/>用户调用，1 行指令"]
    GWD["grill-with-docs<br/>用户调用，1 行指令"]
    GR["grilling<br/>模型调用，负责提问"]
    DM["domain-modeling<br/>模型调用，负责写文档"]
    U -->|"输入 /grill-me"| GM
    U -->|"输入 /grill-with-docs"| GWD
    GM -->|"Skill 工具调用 1 次"| GR
    GWD -->|"Skill 工具调用 2 次"| GR
    GWD -->|"Skill 工具调用 2 次"| DM
    GR -->|"质询结果只留在对话里"| C["对话记忆"]
    DM -->|"术语写入 GLOSSARY.md<br/>硬决定写入 docs/adr/"| D["仓库文件"]
```

## 调用边界：为什么只有你能启动它们

两个封装技能的 frontmatter 都带有 `disable-model-invocation: true`，配套的 `agents/openai.yaml` 里也写着 `policy.allow_implicit_invocation: false`。这组标记的含义是：只有人类亲自输入技能名（`/grill-me` 或 `/grill-with-docs`）才能触发它们，模型无法自行决定调用。文档也反复强调了这一点："the agent won't reach for it on its own"。

Sources: [invocation.md](.agents/invocation.md#L3-L10)

仓库约定把每个技能分成两类：**用户调用**（user-invoked）的技能只有人能触发，描述文字面向人类浏览者；**模型调用**（model-invoked）的技能模型和用户都能触达，描述里带丰富的触发短语。被委托的 grilling 和 domain-modeling 都属于后者，因此一行封装才能通过 Skill 工具调到它们。不变式是：用户调用技能可以调用模型调用技能，但任何技能都无法调用另一个用户调用技能。

Sources: [README.md](skills/productivity/README.md#L15-L21)

从桶归属也能看出定位差异：`grill-me` 在 productivity 桶（通用工作流，不限于代码），`grill-with-docs` 在 engineering 桶（日常代码工作）。两者的 `openai.yaml` 只提供界面元数据：display_name 分别是 "Grill Me" 和 "Grill with Docs"，短描述分别强调"通过访谈打磨计划"与"质询设计并写出文档"。

Sources: [README.md](skills/engineering/README.md#L3-L16)

## 共享引擎速览：grilling 的设计树与前沿

由于两个技能都委托给同一个引擎，这里只做最简回顾（深入解析见下一站链接）。grilling 把你的想法映射成一棵**设计树**：每个决定向下分叉出挂在它之上的其他决定，然后按**轮次**（rounds）推进。每轮的提问集合叫**前沿**（frontier），即所有前提条件已经敲定、现在就能问而不用瞎猜的问题。

Sources: [SKILL.md](skills/productivity/grilling/SKILL.md#L6-L8)

每轮以固定格式呈现：编号的 `❓ Q1 / Q2` 问题块，每个问题附一条 `➡️` 推荐答案，并且措辞保证"回答 yes 就等于接受推荐答案"。你答完一轮，树被重塑：已定的决定把前沿向外推，解锁原本被阻塞的问题；会话在前沿清空时结束，即每个分支都被访问过，没有留下任何默认假设。

Sources: [SKILL.md](skills/productivity/grilling/SKILL.md#L10-L30)

对初学者最重要的一点：这个引擎的产出天然只存在于**对话上下文**中。grilling 本身没有任何写文件的动作，"会话结束"意味着你们达成了共识，仅此而已。这正是"无状态/有状态"分野的起点。

Sources: [SKILL.md](skills/productivity/grilling/SKILL.md#L30)

## 无状态一侧：grill-me

**无状态**在这里的含义非常具体：不写任何文件，不留任何工作区，会话的唯一结果是"你脑子里那版更清晰的想法"。它不需要仓库、不需要工作目录，主题也不必和软件有关。官方文档这样定义它的可移植性：一台可以随时随地跑在任何事情上的独立工具，人们用它磨商业决策、写作方向、"接下来该做什么"。

Sources: [grill-me.md](docs/productivity/grill-me.md#L1-L5)

使用方式上，输入 `/grill-me` 启动，并建议在**全新会话**里开始，不要叠加在一个代理已经写好的计划之上；另外把 plan mode 关掉，因为 plan mode 会让代理急着产出计划，而你要的是它持续提问。它适合在"你有一个值得认真对待的想法，但还远没想清楚细节"的时刻尽早启动：模糊不是等待的理由，会话的存在就是为了消除模糊。

Sources: [grill-me.md](docs/productivity/grill-me.md#L9-L19)

初学者还需要知道一个心智模型：技能负责提问，但**范围由你掌管**。最常见的失败模式是被动，连答四十个"同意"，最后得到一份代理写的、你只是点头的计划；它看起来很长很产出，但你其实什么都没决定。正确姿势是主动掌舵：推回不够细的问题，在范围漂移时喊停，真心不知道就答"我不知道"。判断会话是否有效的信号包括：你至少反驳过一次、问题分几轮到达且后轮明显建立在你先前的回答之上、结束时你能向不在场的人辩护每个选择。

Sources: [grill-me.md](docs/productivity/grill-me.md#L23-L27)

## 有状态一侧：grill-with-docs 的两条持久化通道

**有状态**的含义同样具体：其他质询技能把会话留在你脑中，这一种把文件留在磁盘上。术语一旦敲定，立刻写进 `GLOSSARY.md`，不顺延、不攒批；艰难决定则在通过门槛后落成 ADR。它正是靠第二次 Skill 工具调用把 domain-modeling 拉进会话来做到这一点的。

Sources: [grill-with-docs.md](docs/engineering/grill-with-docs.md#L3-L5)

domain-modeling 在会话中的行为是"主动纪律"：挑战与词汇表冲突的用词、把模糊措辞磨成精确的规范术语、用具体的边界场景做压力测试、用代码交叉验证你的口头描述。一旦一个术语被敲定，就地更新 `GLOSSARY.md`；而 `GLOSSARY.md` 被严格限定为纯词汇表，不装实现细节、不当规格、不当草稿纸。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L44-L64)

文件落点是惰性创建的：没有 `GLOSSARY.md` 就在第一个术语敲定时创建，没有 `docs/adr/` 就在第一个 ADR 需要出现时创建；若仓库根有 `GLOSSARY-MAP.md` 则按多上下文结构把内容写进对应上下文自己的词汇表。这些布局细节本页不展开，留给 domain-modeling 的专页。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L40)

ADR 的门槛是"三重门"，三项必须**同时**满足才会被提议：难以逆转（回头成本可观）、没有上下文会令人困惑（未来的读者会问"为什么当初这样做"）、真实取舍的结果（确有备选项而你因具体理由选了一个）。缺任何一项就跳过，所以大多数会话产出的 ADR 是零或接近零。

Sources: [ADR-FORMAT.md](skills/engineering/domain-modeling/ADR-FORMAT.md#L29-L37)

下面的流程图总结了一次 grill-with-docs 会话中，每个结论的"去向判定"。这是理解它有状态行为的最小模型。

```mermaid
flowchart TD
    A["会话中一个结论定型"] --> B{"这是什么类型的结论？"}
    B -->|"一个术语被敲定"| C["立刻更新 GLOSSARY.md<br/>不顺延、不攒批"]
    B -->|"一个决定被做出"| D{"三重门槛：<br/>难以逆转？<br/>无上下文会令人困惑？<br/>真实取舍的结果？"}
    D -->|"三项全部满足"| E["在 docs/adr/ 新建编号 ADR"]
    D -->|"缺任何一项"| F["只留在对话中"]
    B -->|"其余一切结论"| F
```

## 纸面痕迹：什么会留下来，什么不会

把上一节压缩成一张"纸面痕迹"表。注意第三行，它是最容易让人意外的：除术语和硬决定之外的一切，都只活在对话里，`GLOSSARY.md` 不会变成规格，也不该变成规格。这也是该技能目前最常被提起的公开抱怨：精确的答案（排序保证、否定式需求等）没有记录锚点，后续步骤可能将其软化。

Sources: [grill-with-docs.md](docs/engineering/grill-with-docs.md#L29-L41)

| 会话中敲定的东西 | 落点 |
| --- | --- |
| 一个术语：项目对某事物的专属叫法 | `GLOSSARY.md`，敲定的那一刻就地写入 |
| 一个同时满足三重门槛的决定 | `docs/adr/` 下的一个 ADR |
| 其余所有决定 | 只在对话里，别无其他 |

判断一次 grill-with-docs 会话是否在正确工作的检查清单：`GLOSSARY.md` 在会话**过程中**逐词增长而不是结尾一次性冒出；词汇表读起来是纯词汇，无实现细节；代码库能回答的问题由读代码回答而不是问你；ADR 很少甚至没有，但出现的每一个都是你不想再争论第二次的决定；它会因为你现有词汇表的定义不同而挑战你用过的词。

Sources: [grill-with-docs.md](docs/engineering/grill-with-docs.md#L66-L72)

一个初学者常见故障值得提前认识：如果会话一次性问完所有问题、没有任何推荐答案、也从不提 `GLOSSARY.md`，那是两个依赖技能没被加载。因为 `SKILL.md` 只有一行委托，代理若没有真正调起 grilling 和 domain-modeling，就只能凭对"质询"的字面理解瞎猜。前置条件是仓库处于可安全写入的状态，且两个依赖技能都已安装。

Sources: [grill-with-docs.md](docs/engineering/grill-with-docs.md#L23-L27)

## 逐项对比：一张表看清差异

把本页全部结论收进一张多维对比表。核心记忆点只有一行：**两者跑的是同一场访谈，可移植性是唯一的差别**。

Sources: [grill-me.md](docs/productivity/grill-me.md#L72-L74)

| 维度 | grill-me | grill-with-docs |
| --- | --- | --- |
| 所在桶 | productivity（不限代码） | engineering（代码工作） |
| 触发方式 | 仅限你输入 `/grill-me` | 仅限你输入 `/grill-with-docs` |
| SKILL.md 正文 | 调用 Skill 工具 1 次：grilling | 调用 Skill 工具 2 次：grilling 与 domain-modeling |
| 状态 | 无状态：零文件、零工作区 | 有状态：`GLOSSARY.md` 与 `docs/adr/` |
| 前置条件 | 无，任何目录甚至无目录 | 可安全写入的仓库，且两个依赖技能在场 |
| 持久产出 | 无，更清晰的想法留在你脑中 | 术语表（主要产出）加少量 ADR，其余留在对话 |
| 链条位置 | 独立旁路，事后可选接入 to-spec | 主构建链的头部 |
| 精神口号 | Anything, anywhere | Same interview, stateful |

## 如何选择：五种情境

官方文档给出了按情境路由的选择表，本页原样转述如下。其中没有一种情境需要你记住技术细节，只需要回答"我面前有什么"。

Sources: [grill-with-docs.md](docs/engineering/grill-with-docs.md#L11-L21)

| 你面前的情形 | 用哪个 |
| --- | --- |
| 完全不在工作目录里（任何想法，不限代码） | grill-me |
| 在仓库里，且一个会话能敲定的变更 | grill-with-docs |
| 工作量大到单个会话装不下（绿地项目、大特性） | wayfinder |
| 仓库里毫无领域文档，手头也没有特定特性 | grill-with-docs，把目标对准仓库本身 |
| 决定卡在别人脑子里的知识上 | to-questionnaire |

wayfinder 与本页两个技能的分界线是**会话数**：单会话规划用 `/grill-with-docs`，多会话规划用 `/wayfinder`，后者先把工作画成决策工单地图，再在地图内部运行质询会话。grill-me 的文档则用一句话概括三分法：随处可用的任何事用 grill-me；有代码库要对齐用 grill-with-docs；大到装不进一个会话用 wayfinder。

Sources: [grill-me.md](docs/productivity/grill-me.md#L13-L17)

## 在主流程中的位置

`grill-with-docs` 是主构建链的第一环，链条依次是 to-spec、to-tickets、implement、code-review、retro。它先于一切被写成规格的东西：产出的共识与敲定的词汇让 to-spec 可以不再访谈你、直接综合出规格。会话结束后最常见的走向是：在**同一个对话**里继续交给 to-spec；如果变更小到可以直接动手，就跳过规格直接 implement。

Sources: [grill-with-docs.md](docs/engineering/grill-with-docs.md#L74-L82)

`grill-me` 则刻意置身链条之外。如果质询的对象最后发现确实是软件，你可以把同一段对话交给 to-spec 顺势进入构建流，但文档明说这只是"一个选项，不是这个技能的目的"；拿不准哪种流程合适时，问 ask-matt 路由。

Sources: [grill-me.md](docs/productivity/grill-me.md#L64-L76)

```mermaid
flowchart LR
    GM["/grill-me<br/>独立旁路"] -. "同一对话可选交给 to-spec" .-> TS["/to-spec"]
    GWD["/grill-with-docs<br/>主链头部"] --> TS
    TS --> TT["/to-tickets"]
    TT --> IM["/implement"]
    IM --> CR["/code-review"]
    CR --> RE["/retro"]
```

## 下一步

到这里，你已经掌握了两个入口技能的全部行为差异。建议按以下顺序继续深入：先读 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen) 看懂共享引擎的提问机制；再读 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr) 理解有状态一侧写入的文件格式与门槛细节；然后顺着主链进入 [to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu)。若你面临的规划超出单会话容量，请转 [wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin)；想复习"用户调用与模型调用"的分界，回到 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。