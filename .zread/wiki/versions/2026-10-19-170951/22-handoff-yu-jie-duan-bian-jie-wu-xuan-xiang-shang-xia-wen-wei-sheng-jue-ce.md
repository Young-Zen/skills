本页解释 `handoff` 技能的设计意图，以及它所服务的更大决策：在一个会话的两个阶段之间，你面对五个上下文卫生选项（继续、`/clear`、`/handoff`、子代理、`/compact`），按什么顺序、凭什么理由做选择。阅读本页前，建议先了解仓库的技能结构（见 [技能剖析：SKILL.md、frontmatter 与 openai.yaml 元数据](5-ji-neng-pou-xi-skill-md-frontmatter-yu-openai-yaml-yuan-shu-ju)）；`handoff` 本身属于生产力桶，与工程主流程解耦。

## 定位：一次为"旅行"而设计的压缩

`handoff` 的官方描述是"把当前对话压缩成一份交接文档，供另一个代理接手"。它把对话压成一个 markdown 文件，写入操作系统的临时目录而非工作区，让一个全新代理可以读它继续工作。这个技能真正提供的是**可移植性（portability）**，而不是压缩本身，所以它比名字听起来要窄得多：只有当工作必须"旅行"时（换 harness、换目录、交给同事、分叉旁支任务），你才需要一份文件。如果没有任何东西在移动，你根本不需要 handoff。

Sources: [SKILL.md](skills/productivity/handoff/SKILL.md#L1-L6)，[handoff.md](docs/productivity/handoff.md#L3-L5)

调用入口的约束是刻意设计的一部分：在 Claude Code 侧，frontmatter 里的 `disable-model-invocation: true` 禁止模型自主触发；在 Codex 侧，`agents/openai.yaml` 里的 `policy.allow_implicit_invocation: false` 做同样的限制。你只能亲自输入 `/handoff`，且可以附一句话参数（"下一个会话用来干什么"），技能会据此为那个目的定制文档。frontmatter 的 `argument-hint` 正是在提示这件事。

Sources: [SKILL.md](skills/productivity/handoff/SKILL.md#L4-L5)，[openai.yaml](skills/productivity/handoff/agents/openai.yaml#L1-L6)，[README.md](skills/productivity/README.md#L5-L12)，[handoff.md](docs/productivity/handoff.md#L9-L9)

这个调用模型上的分界（用户调用 vs 模型调用）在仓库层面有系统讨论，本页不展开，详见 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。

## 阶段与阶段边界：决策的合法时点

**阶段（phase）**定义为会话内部的一块工作：质询（grilling）、实现、QA 都是一个阶段。定义刻意保持模糊：当你心里冒出"这块做完了"的感觉，阶段就结束了。**阶段边界（phase boundary）**是两个阶段之间的空隙，而它是这五选项决策唯一合法的发生地。中途没有决策可做：要么继续，要么把剩余工作拆给子代理；在阶段中途压缩（compact）会让代理丢掉正在进行的推理线程。

Sources: [PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L3-L5)

主流程对上下文卫生有明确的纪律约束，这解释了为什么边界决策如此重要：质询、规格、工单（步骤 1 到 3）应保持在**一个不中断的上下文窗口**里，不要在 `/to-tickets` 之前压缩或清空，这样三者才建立在同一段思考之上；之后每个 `/implement` 都从工单出发、以全新窗口开始；`/retro` 要在它所回顾的那个会话里、清空之前运行。这道纪律的上限是 **smart zone（智能区）**：约 150k token，是前沿模型仍能敏锐推理的窗口大小。如果会话在 `/to-tickets` 之前就逼近智能区，不要带着降级状态硬推，而是在最近的阶段边界做 `/compact`。

Sources: [SKILL.md](skills/engineering/ask-matt/SKILL.md#L36-L40)

多工单构建流程中"每个工单之间 `/clear`"正是边界决策落地后的结果，其工程语境见 [implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai)。

## 五选项：一张表与一棵有序决策树

阶段边界上的五个选项如下。ask-matt 称这个选择是"整张地图上最模糊的决策"，所以它把选择逻辑固化为一棵**有序决策树**：从上往下逐题作答，第一个"是"胜出。

| 选项 | 机制 | 保留什么 | 核心代价 |
| --- | --- | --- | --- |
| **Continue（继续）** | 停在原会话，零切换 | 完整一手上下文 | 占用智能区余量 |
| **`/clear`** | 清空窗口，从零开始 | 什么都不保留 | 不可逆：丢了 why 无法找回 |
| **`/handoff`** | 写可移植 markdown 文件，任意处播种新会话 | 工作的"可移动性" | 有损：依赖参数保住针对性 |
| **Subagent（子代理）** | 任务进独立窗口，报告回传 | 原会话完全不受打扰 | 只适合收窄的 AFK 任务 |
| **`/compact`** | 压缩本上下文，播种新会话 | 会话意图 | 有损压缩，易抹平关键决策 |

Sources: [PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L7-L19)，[SKILL.md](skills/engineering/ask-matt/SKILL.md#L69-L79)

```mermaid
flowchart TD
    B(["到达阶段边界"]) --> Q1{"1 能留在本会话继续吗<br/>下一阶段需要本阶段作为一手来源<br/>或智能区余量足以容纳下一阶段"}
    Q1 -->|"是"| R1["继续 Continue<br/>零成本 零损失"]
    Q1 -->|"否"| Q2{"2 本会话上下文对下一步<br/>是否完全无关紧要"}
    Q2 -->|"是"| R2["/clear<br/>清空窗口 从零开始"]
    Q2 -->|"否"| Q3{"3 是否有东西必须旅行<br/>换代理 / 换目录 / 给同事 / 中途分叉旁支"}
    Q3 -->|"是"| R3["/handoff<br/>写一份可移植的 markdown 文档"]
    Q3 -->|"否"| Q4{"4 任务能否离开键盘完成<br/>范围收紧 无需人工操控"}
    Q4 -->|"是"| R4["子代理<br/>独立窗口执行 回传报告"]
    Q4 -->|"否"| R5["/compact<br/>压缩并播种新会话<br/>默认项 而非首选"]
```

上图是 ask-matt 中 PHASE-BOUNDARIES.md 决策树的可视化，阅读顺序即从顶部判断节点到底部落点。五道题的完整原文依据如下：第一题的"是"由两个条件构成，下一阶段需要本阶段作**一手来源（primary source）**，或智能区余量足够；第二题问会话里的探索、决策、死胡同是否全部可弃，若是则 `/clear`，它是棋盘上最便宜的一步，且不可逆，清掉相关上下文会永久丢失构建背后的 why；第三题是 `/handoff` 的窄触发器（下节展开）；第四题问任务能否收紧到 AFK（离开键盘）运行，自动化代码审查是标准案例；第五题兜底，`/compact` 是**默认项而非首选**，它坐在树底是因为上面四道题的答案都更便宜或更精确。直接从 `/compact` 起步的失败模式是：新会话对一份被摘要抹平的决策"自信地错误"。

Sources: [PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L21-L40)

这棵树的理论支点是**一手来源与二手来源**的转换：除"继续"之外的每个动作，都把"会话本身"这个一手来源替换成了"会话的摘要"这个二手来源。这笔交易的形状恒定：信息从完整变为有损，噪音变少，回旋余地变大。这正是第一题排在首位的原因，只有当"留下"的代价高于"留下"的收益时，才值得支付这份有损性。

| 来源 | 信息 | 噪音 | 回旋余地 |
| --- | --- | --- | --- |
| 一手来源（Continue） | 完整 | 多 | 小 |
| 二手来源（`/compact`、`/handoff`） | 有损 | 少 | 大 |

Sources: [PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L42-L51)

最后要接受的是：这五道题是**判断题而非客观题**，每道都掺着品味，同一条边界在不同日子可能走向不同方向。价值不在答案，而在于**按顺序**、**在边界上**（而非工作正酣时）提问。

Sources: [PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L53-L55)

## `/handoff` 的四个触发器与最容易被跳过的用法

树中第三题给 `/handoff` 划定了窄边界：只有四种情况需要它，且"这份清单就是全部条款"。

| 触发器 | 为什么必须是文件 |
| --- | --- |
| 换 harness（Claude 转 Codex） | 新 harness 看不见旧上下文 |
| 换目录或仓库 | 原型目录是典型场景 |
| 交给同事 | 对方需要一份能读的东西 |
| 中途分叉旁支任务 | 你继续主线，第二个代理接走分叉 |

Sources: [PHASE-BOUNDARIES.md](skills/engineering/ask-matt/PHASE-BOUNDARIES.md#L27-L34)，[handoff.md](docs/productivity/handoff.md#L11-L20)

第四个触发器（分叉）是文档作者明言"人们会跳过"的用法。技能描述读起来像"会话续命"：写摘要、在此结束、去那边恢复，按这个读法它就是更差的 `/compact`，所以容易被跳过。分叉的正确姿势是：**你留在自己的会话里**，把累积上下文的一份拷贝交给在旁边工作的第二个代理。主流程中的原型绕行正是这样运作的：设计对话进行到深处，遇到一个只有跑代码才能回答的问题，又不想把整条推理线程耗在找答案上，于是 `/handoff` 出去开一个原型会话，拿到答案后 `/handoff` 回来，在原线程里引用它。工作跨越两次，原对话保持活跃，什么都不用重新解释。

Sources: [handoff.md](docs/productivity/handoff.md#L22-L28)，[SKILL.md](skills/engineering/ask-matt/SKILL.md#L20-L23)

```mermaid
flowchart LR
    A["设计会话<br/>grilling 深入进行中"] -->|"1. /handoff 出"| P["原型会话<br/>独立目录中运行 /prototype"]
    P -->|"2. /handoff 回<br/>只携带答案"| A
    A -.->|"原会话全程保持活跃<br/>分叉场景同理"| A
```

上图的往返桥接是 `/handoff` 与 [prototype](20-research-yu-prototype-hou-tai-diao-cha-dai-li-yu-ci-xing-yuan-xing) 的组合拳：原型住在自己的目录里，恰好就是 `/handoff` 为之设计的场景。原型细节与后台调查代理（research）归相邻页面讨论，本页只关注交接文件的往返路径。

## 文档构成纪律：什么进文件，什么永不进

交接文档携带**活线程**（什么在进行、为什么、下一步是什么）外加一个 **suggested skills** 清单，指名下一个代理应当用 Skill tool 调用哪些技能。写盘前技能会做**脱敏**：API key、密码、个人身份信息一律移除。

Sources: [SKILL.md](skills/productivity/handoff/SKILL.md#L10-L14)，[handoff.md](docs/productivity/handoff.md#L32-L32)

同样重要的是反面清单：文档**刻意不携带**任何已经写下来的东西。规格、计划、ADR、issue、提交、diff 一律以路径或 URL 引用，从不复制。这既让文件保持小巧，也让已定案的细节只存在一份，避免两份会漂移的副本。

Sources: [SKILL.md](skills/productivity/handoff/SKILL.md#L12-L12)，[handoff.md](docs/productivity/handoff.md#L34-L34)

落地位置也有讲究。文件写到 OS 临时目录，技能文本现在明确写出了各平台的解析规则：`$TMPDIR`，否则 `/tmp`（Windows 上是 `%TEMP%`）。这条精确措辞来自一次真实修复：changeset 记录显示，早期版本会让代理自己猜临时目录，后来改为点名路径（issue #272）。

Sources: [SKILL.md](skills/productivity/handoff/SKILL.md#L8-L8)，[handoff-temp-dir.md](.changeset/handoff-temp-dir.md#L1-L6)

三个使用层面的注意事项来自常见问题记录。其一，临时路径很长，这是该技能被报告最多的问题，拿到文件后让代理回报路径并记下来；temp 是刻意的，因为交接文档是**在途文件**，不是你要维护的工件。其二，temp 不可持久：有的环境（Codex 是已报告案例）在会话间清空 temp，重启会清空 `/private/tmp`，若下一个会话不会在一小时内启动、或将在不同 harness 下启动，请自行把文件拷到持久位置。其三，交接方式上，打开新会话后**指向文件路径**（"读这个文件然后继续"），不要把摘要粘贴进 shell 命令：含反引号或 `$(...)` 的摘要在 `claude "<summary>"` 插值时会被 shell 篡改，典型结果是静默截断而非报错，新代理拿着残缺的简报开工而无人察觉。

Sources: [handoff.md](docs/productivity/handoff.md#L44-L54)

## 与近邻的辨析：compact、clear、fork 与 CLAUDE.md

五选项的记忆锚点是一句三分法：`/compact` 保留你的**意图**，`/clear` 什么都不保留，`/handoff` 保留工作的**移动能力**。三者都把一手来源转成二手来源，所以"继续"才要在树顶先被排除。落到实操上：同代理、同目录、且你需要留在环内时，阶段边界树大多数日子终止于 `/compact`；`/handoff` 并不比 `/compact` 摘要得更好，它的优势只在于产出物是一份能去到 `/compact` 到不了之处的文件。

Sources: [handoff.md](docs/productivity/handoff.md#L28-L42)

与"分叉"类机制的区分同样关键。`/branch` 不是本仓库发布的技能，`/handoff` 才是规范名；fork 继承上下文的**精确副本**，而本技能产出的是**面向声明目标的定向压缩**并落在文件里。同一台机器、同一 harness、同一目录时，fork 是更省事的选择；只有当目的地是 fork 去不了的地方，文件才是更好的选择。此外还有一条边界检验：事实"下个月仍然为真"吗？`CLAUDE.md` 是常驻项目上下文，每个会话都加载；handoff 只关于一件在途工作，工作落地即失效。反复需要重新解释的事实属于 `CLAUDE.md`，做到一半的任务属于 handoff。

Sources: [handoff.md](docs/productivity/handoff.md#L53-L60)

针对常见批评"它记录了 what，没记录 why"，文档给出两个缓解：一是传递参数，让技能围绕"下一个会话干什么"保留相关推理而非全面摊平；二是人工复核，警惕会话从未验证过的自信断言（如"X 还没建"），因为下一个代理会信任文档而不复核，一条写成事实的猜测会成为后续一切的错误前提。

仓库里还有一个实验性变体 `claude-handoff`，位于 in-progress 桶：它在写完摘要后直接用 `claude --bg` 拉起一个以后续任务为种子的后台代理，而不是只留下文件。in-progress 桶的技能不随插件分发、没有文档页、随时可能变动，本页仅作边界说明，不展开。

Sources: [handoff.md](docs/productivity/handoff.md#L60-L60)，[SKILL.md](skills/in-progress/claude-handoff/SKILL.md#L1-L19)，[README.md](skills/in-progress/README.md#L1-L5)

## 效果自检：六个信号

交接是否成功，用这份清单验证，全部来自仓库文档的"它运作良好时"一节：

| 信号 | 判据 |
| --- | --- |
| 文件足够小 | 文档只是对话的一小部分，规格、issue、diff 以路径和 URL 出现而非被复制 |
| 可冷读 | 不开原会话，只读文档就知道下一步做什么 |
| 新代理即插即用 | 新代理直接开工，而不是要求你重新解释配置 |
| 原会话无损 | 分叉场景下，回来时原会话保持原样 |
| suggested skills 准确 | 清单里点名的正是你自己也会伸手去拿的技能 |
| 无泄密 | 文档里没有任何 key、token 或密码 |

Sources: [handoff.md](docs/productivity/handoff.md#L65-L72)

## 导航

`handoff` 是一个**随手可用的独立技能**：它在会话之间工作，而不在构建链内部。它很窄，你会比边界上的另外四个选项更少用到它；最近的邻居是 prototype，因为原型住在自己的目录里，一来一回的往返正是这个技能的主场。当你站在边界上不确定该继续、清空、交接、委派还是压缩时，ask-matt 的决策树给出了五者的排序。

Sources: [handoff.md](docs/productivity/handoff.md#L74-L76)

建议的下一步阅读：想看五选项决策树所在的完整路由地图，前往 [ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu)；想深入分叉场景的另一半（原型会话与后台调查代理），前往 [research 与 prototype：后台调查代理与一次性原型](20-research-yu-prototype-hou-tai-diao-cha-dai-li-yu-ci-xing-yuan-xing)；本桶内同组的日常非编码工作流（teach、to-questionnaire、wait-what）见下一页 [teach、to-questionnaire 与 wait-what：日常非编码工作流](23-teach-to-questionnaire-yu-wait-what-ri-chang-fei-bian-ma-gong-zuo-liu)。