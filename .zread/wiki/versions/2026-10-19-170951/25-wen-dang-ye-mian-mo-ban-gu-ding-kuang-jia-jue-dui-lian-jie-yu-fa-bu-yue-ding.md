本页解释这个仓库如何用一份固定模板治理「人文文档页」：每个 promoted 技能在 `docs/<bucket>/<skill-name>.md` 有一篇面向人类读者的页面，发布到 `aihero.dev`，并受一套严格的骨架、链接与发布约定约束。模板的权威定义在 `.agents/writing-docs.md`，安装措辞的权威定义在 `.agents/install-block.md`。本页只覆盖这一模板体系；`SKILL.md` 自身的元数据剖析见 [技能剖析：SKILL.md、frontmatter 与 openai.yaml 元数据](5-ji-neng-pou-xi-skill-md-frontmatter-yu-openai-yaml-yuan-shu-ju)，技能版本的 changesets 与 CI 发布机制见 [范围治理与发布流程](8-fan-wei-zhi-li-yu-fa-bu-liu-cheng-scope-men-jian-out-of-scope-changesets-yu-ci)。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L1-L11)

## 模板治理什么：从 skills/ 到发布 URL 的镜像链

模板的适用范围由「桶」决定：只有 `engineering/` 与 `productivity/` 这两个 promoted 桶中的技能拥有文档页，`docs/` 目录树逐文件镜像这两个桶；`misc/`、`in-progress/`、`deprecated/` 一概没有页面。每篇页面发布到 `https://aihero.dev/skills-<skill-name>`，URL 永远只含技能名、不含桶名，因此桶只是仓库内的组织手段。模板同时划清边界：文档页**不是技能本身，也不是 `SKILL.md` 的副本**。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L3)
Sources: [CLAUDE.md](CLAUDE.md#L13)

下面这张图描述整条链路。读法：左列是 `skills/` 下的源头（promoted 与非 promoted 两类），中列是 `docs/` 镜像树，右侧是发布端；实线是同步与发布动作，虚线是「不发生」或「间接」的关系。

```mermaid
flowchart LR
    subgraph SRC["skills/（技能源码树）"]
        P["engineering/ 与 productivity/<br/>（promoted 两桶）"]
        N["misc/、in-progress/、deprecated/<br/>（不 promoted）"]
    end
    subgraph DOC["docs/（镜像树，仅 promoted）"]
        D["docs/&lt;bucket&gt;/&lt;skill-name&gt;.md"]
    end
    S["发布页<br/>aihero.dev/skills-&lt;skill-name&gt;"]
    G["仓库深链<br/>github.com/mattpocock/skills/..."]
    P -->|"新增 / 改名 / 行为变化时同步"| D
    N -.->|"不生成页面"| D
    D -->|"发布，标题取自 slug"| S
    S -.->|"页面内链接一律绝对"| G
```

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L3)

## 设计动机：人即索引，页面是分布式路由器的节点

模板的一切设计决策都源于同一个事实：promoted 技能大多是**用户调用**的，代理永远不会替你触发它们，所以「记住有哪些技能、何时用哪个」这件事只能由你自己的记忆承担。这份记忆就是**认知负担**，而文档页的存在意义就是替读者卸下它：让一个读者围绕一个技能建立完整的心智模型，知道何时伸手、它位于系统何处。整个 `docs/` 树因此被定位成一台**分布式路由器**：每一页是一个节点，[ask-matt](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu) 是覆盖全局的那一页。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L5)

## 固定框架：三节恒在，四节撑起可读性

模板用一个字面的 `<page-template>` 块（`.agents/writing-docs.md` 第 21 至 70 行）规定了节序，填写时保持顺序不变。其中**固定框架**三节（`## What it does`、`## When to reach for it`、`## Where it fits`）在每一页都必须出现；`## Prerequisites` 与自由中段只承载该技能真正需要的内容，没有就整节删除。模板还点名了**让一页值得读的四节**：`What it does` 与 `When to reach for it` 负责定向；`Common questions` 与 `It's working if` 是页面从「概括技能」转向「回答读者自身处境」的地方，各有明确门槛。一个关键判定：**两节都没有达标的页面是未完成，而不是「短但完整」**。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L15-L19)

下图画出完整节序及各节的取舍分支。读法：矩形是页面节，菱形是「该节是否保留」的判定；三条竖向支线对应三个可整节省略的部分。

```mermaid
flowchart TD
    A["页面起点：无 H1，标题取自 slug"] --> B["## What it does<br/>固定：一句话职责 + 定义性约束"]
    B --> C["## When to reach for it<br/>固定：调用模式 + 触发边界"]
    C --> D{"存在前置条件？"}
    D -->|"是"| E["## Prerequisites<br/>可选：工作区 / 前置安装 / 工具链"]
    D -->|"否"| F
    E --> F["## 自由中段（1 至 3 节）<br/>可选：技能自己的词汇，必须亮出主导词"]
    F --> G{"有值得回答的真实问题？"}
    G -->|"是"| H["## Common questions<br/>可选：数量诚实于证据"]
    G -->|"否"| I
    H --> I{"成功信号清晰可查？"}
    I -->|"是"| J["## It's working if<br/>可选：无需打开 SKILL.md 即可验证"]
    I -->|"否"| K
    J --> K["## Where it fits<br/>固定：角色 + 邻居 + ask-matt"]
```

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L21-L70)

### What it does：定义性约束是全页最值钱的一句

开头一两段平实散文：先给技能的一句话职责，然后立刻给出**定义性约束**，即让这个技能与「显而易见的默认做法」区分开的那一个事实。它必须写成普通陈述句，禁止写成标签式引子（如「定义性约束是：」），因为公式化的标签读起来像凑数。两个活样本各给出了教科书式的约束句：`handoff` 的约束是「它给你的是可移植性，不是压缩，所以它比听上去窄得多」；`diagnosing-bugs` 的约束是「在紧反馈环存在之前，它不许代理形成任何理论」。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L23-L25)
Sources: [docs/productivity/handoff.md](docs/productivity/handoff.md#L5)
Sources: [docs/engineering/diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L5)

### When to reach for it：两个固定节拍

这一节固定包含两个节拍。第一拍是**调用模式**，模板为两种调用方式规定了确切句式；第二拍是**触发边界**，即索引条目式的「何时用它」。当技能与兄弟技能易混淆时，补上另一半：「做 X 请改用 [兄弟技能]，链接为绝对链接」。下表是两种调用措辞的模板句式与真实落实：

| 调用模式 | 模板规定句式 | 实际样本 |
| --- | --- | --- |
| 用户调用 | 「你输入 `/<名称>` 来调用它，代理不会自行触发」 | [handoff.md](docs/productivity/handoff.md#L9)：`You invoke this by typing /handoff; the agent won't reach for it on its own.` |
| 模型调用 | 「输入 `/<名称>`，或代理在任务匹配时自动触发」 | [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L9)：`Type /diagnosing-bugs, or the agent reaches for it on its own when a task fits.` |

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L27-L32)

### Where it fits：一套四值的角色分类学

结尾节永远存在，用一两句话把技能放进系统坐标。**角色**从四个值中取名：链式步骤（如 `grill-with-docs → to-spec → to-tickets → implement → code-review`）、一次性安装（`setup-matt-pocock-skills`）、周期性维护（`improve-codebase-architecture`，「每隔几天」）、随取随用独立件（`diagnosing-bugs`、`prototype`、`handoff`）。独立件的一句话定位「诚实即可」，远好于整节省略。**邻居**给出一两个真正相关的兄弟技能，各带一个因果从句并以绝对链接指向；**地图**则指向 [ask-matt](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu) 的发布页，让每页保持为节点而不必重画全局关系图。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L62-L68)
Sources: [docs/engineering/diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L90-L94)

## 可选部分：按需取舍的质量门槛

`Prerequisites` 只覆盖三类前置：技能**要写入的工作区**（有状态技能如 `grill-with-docs` 写 `GLOSSARY.md` 与 ADR，`teach` 会建整个目录，必须说清写什么、写到哪）、**先前安装**（`triage`、`to-spec`、`to-tickets` 依赖 `setup-matt-pocock-skills` 配置好的 issue 追踪器）、以及**仓库特定工具链**。无状态、随处可跑的技能没有前置，整节删掉。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L34-L36)

自由中段由一到三个短节组成，标题完全自由（技能运行的循环、产出的工件、做出的分叉、它杀死的那个反模式），但必须使用技能**自己的词汇**。唯一的硬性要求是：**亮出技能的主导词**（紧反馈环的 `tight`、深度模块的 `deep module`、红绿循环的 `red-green`）。这个词一鱼两吃：读者既知道技能是什么，也获得了日后伸手时的那个心理钩子。`diagnosing-bugs.md` 的中段标题「The tight loop is the skill」就是这一要求的标准落实。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L38-L42)
Sources: [docs/engineering/diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L24-L26)

`Common questions` 收录读者真实提出的问题，每条以粗体提问加答案正文构成，禁止子标题。模板把「先猎取、再写作」定为纪律，猎取有三个来源：本机的个人 wiki（其 `wiki/audience/` 区域按受众想要什么、讨论什么、**困惑于什么**组织，wiki 属二手来源，引用提问者的原话而非 wiki 的转述）、本仓库 issues（`gh issue list --repo mattpocock/skills --search "<技能名>" --state all`，同一问题被提两次，页面就欠一个答案）、以及 `CHANGELOG.md`（任何改名、移动、行为变化都会产生一个页面必须回答的「它去哪了」）。数量**诚实于证据**：讨论充分的技能配得上六个问题，冷门技能一两个甚至零个；把薄技能撑到厚技能的篇幅，只会填满没人真正有的问题，而一个编造的问题什么也教不会读者。排序按出现频率、最尖锐的在前，并且**该说不中听的话就说不中听的**（旷日持久的 grilling 会话通常意味着范围太大）；无话可答时整节省略。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L44-L56)

`It's working if` 用几条 bullet 告诉读者技能正常运转时能看到什么，每条的门槛是：**不打开 `SKILL.md` 就能验证**，信号必须出现在读者自己的工作或眼前的代理轨迹里。「文档越改越短」能通过；「library 段与 `template.sh` 逐字节一致」是穿着这节外衣的合规检查，不合格。信号清晰就写，始终含糊就省略标题。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L58-L60)

## 绝对链接与无 H1：发布端约束反向塑造仓库文件

因为页面发布在 `aihero.dev` 上，**所有链接一律绝对**，永远不用仓库相对路径。合法去向只有两类：指向其他技能页用 `https://aihero.dev/skills-<名称>`，指向仓库内文件用完整的 `https://github.com/mattpocock/skills/...` URL。理由是单向的：相对链接在仓库里能点通，一旦发布即断裂。配套约束是**没有 H1**，发布页的标题取自 slug；同一逻辑还延伸为页面**不携带源链接**，每条论断自立于页面之内。

| 链接目标 | 规定形式 | 禁止形式 |
| --- | --- | --- |
| 另一个技能的文档页 | `https://aihero.dev/skills-<名称>` | `../skills/tdd/SKILL.md` 等仓库相对路径 |
| 仓库内文件 | `https://github.com/mattpocock/skills/...` 完整 URL | 相对路径、裸仓库名 |
| 页面标题 | 由 slug 提供，页面不写 H1 | `# 技能名` 开头 |
| 论断出处 | 不携带源链接，论断自立 | 页尾参考资料列表 |

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L9-L11)
Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L84)

## 发布约定：同步触发、生命周期与归档页

同步的触发条件与技能生命周期绑定：**每当 promoted 技能被新增、改名或行为发生变化，就创建或重新同步它的文档页**。改名会连带移动文件（`docs/<bucket>/<旧名>.md` → `docs/<bucket>/<新名>.md`），因为发布 URL 跟随名字；技能在 `engineering/` 与 `productivity/` 之间迁移时，页面文件随之移动到对应桶目录。从非 promoted 桶升入 promoted 桶的技能获得页面，反向迁移则失去页面。下表汇总全部生命周期事件：

| 生命周期事件 | docs/ 中的动作 | 依据 |
| --- | --- | --- |
| 新增 promoted 技能 | 新建 `docs/<bucket>/<名称>.md` | promoted 集合必有页面 |
| 技能重命名 | 移动页面文件，使文件名跟随新名 | 发布 URL 跟随名字 |
| 在两桶之间迁移 | 页面文件移入目标桶目录 | 镜像树须与 skills/ 一致 |
| 从非 promoted 升入 | 获得页面 | 只有 promoted 有页面 |
| 从 promoted 降出 | 页面随之删除 | 非 promoted 桶没有页面 |
| promoted 技能被彻底移除 | 正文原样保留，开头加归档通知 | 发布 URL 继续可解析 |
| 行为变化 | 重新同步页面内容 | 页面承诺与技能行为一致 |

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L7)

归档页约定有一个已在仓库中真实落地的样本：`resolving-merge-conflicts` 技能被移除后，其页面正文一字未动，仅在开头加了一条引用块通知，写明「本技能已在 v1.3.0 从插件中移除、不再维护、无替代品，页面保留以供参考」，随后正文仍以固定框架的 `## What it does` 起始。这正是「发布 URL 继续可解析」的代价与收益：旧链接不死，但读者第一眼就知道自己在看历史。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L7)
Sources: [docs/engineering/resolving-merge-conflicts.md](docs/engineering/resolving-merge-conflicts.md#L1-L3)

发布约定的最后一条是**页面不携带安装命令**。安装组件由 ai-hero 站点模板自行渲染在正文上方（复制按钮、单技能命令、全量命令与更新行）；页面若再手写一遍，读者会看到同一命令的两份拷贝，而手写的那份注定相对组件过时。安装措辞因此是**站点的属性而非页面的属性**，权威措辞集中存放在 `.agents/install-block.md`（「一个安装故事，一套措辞」，改动先改这里再传播），该文件同样明确注明 docs 页面不使用安装块。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L19)
Sources: [.agents/install-block.md](.agents/install-block.md#L1-L3)
Sources: [.agents/install-block.md](.agents/install-block.md#L103)

## 横切写作约定：为何不写过程、不署名、分支必须成表

第一条约定是**解释为什么，不复述过程**：页面负责定向与定位，永远不重现 `SKILL.md` 的步骤或模板转储，因为正在挑选工具的人类不需要操作手册。第二条是**永不点名作者**：页面是技术文档，不是言论记录，「Matt 说」、引述回复之类一律删除；猎取到的发现值得保留，署名不值得。论断以对技能的普通陈述呈现，因为读者在决定是否使用工具时，一条观点无论是否署名分量相同，而署名观点会随立场变动立刻过时。引用**用户**仍然合法：「一位用户报告……」是关于技能在野表现的证据，且保持匿名。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L74-L75)

词汇层面有三条。其一，使用技能的**主导词**（seam、deep module、tracer bullet），让页面与技能说同一种语言。其二，凡 [AI Coding Dictionary](https://www.aihero.dev/ai-coding-dictionary) 收录的术语（context window、subagent、harness、primary source、agent mode）一律采用词典拼写，并且**仅首次出现时链接**到 `https://www.aihero.dev/ai-coding-dictionary/<slug>`（slug 为小写、非字母数字转连字符，如 context window → `context-window`）；标题、代码片段、既有链接内不链接，指代本仓库技能名而非概念的同形词也不链接。`handoff.md` 开篇的 `agent` 与 `harness` 各链接一次、后文不复链，即是该规则的实际执行。其三，**多路分支必须写成表格或列表，禁止写成段落**：读者是在扫描与自己处境匹配的那一行（左侧条件、右侧动作），段落强迫他读完全文才知道答案。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L76-L78)
Sources: [docs/productivity/handoff.md](docs/productivity/handoff.md#L3-L5)

贯穿一切的最后一条是**页面自身保持低负担**：这些文档讨论的正是低认知负担的技能，多余的标题、重复的链接这类「家具」恰恰是模板反对的东西。分支成表的规则也因此有两个高频落点：`When to reach for it` 与自由中段，前者如 `diagnosing-bugs.md` 的八行路由表（症状与去向各一列），后者如 `handoff.md` 的四触发表。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L78-L79)
Sources: [docs/engineering/diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L13-L22)

## 验收清单：Done when

模板以十五项「Done when」收尾，构成页面的完成定义。按检查对象分为四组：

| 检查组 | 条目 |
| --- | --- |
| 文件与链接 | 页面存在于 `docs/<bucket>/<名称>.md`；改名与迁移后无陈旧页残留；页面不带源链接；所有链接绝对且全部可解析 |
| 固定框架 | `What it does` 含定义性约束（纯散文而非标签引子）；`When to reach for it` 含调用模式与触发边界；`Where it fits` 含角色与 ask-matt 链接；各节按模板顺序出现 |
| 内容质量 | 中段亮出主导词；有多路分支处必为表格或列表；`Common questions` 数量诚实于猎取结果（wiki、issues、CHANGELOG 三处都查过）；`It's working if` 每条无需打开 `SKILL.md` 即可验证；存在前置条件时写明，无则整节缺席 |
| 署名与词汇 | 页面不点名、不引用作者；词典术语按词典拼写，首次出现（且仅首次）链接词典条目；无自写安装命令 |

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L81-L96)

## 同一框架的两种落实：样本对照与延伸阅读

两个 promoted 样本展示同一骨架如何容纳异质内容：`handoff.md` 是用户调用技能的页面，以「四触发表」画触发边界，问答多达九条（临时目录去向是被报告最多的问题，页面直接承认）；`diagnosing-bugs.md` 是模型调用技能的页面，以八行路由表把易混淆情形分流给 triage、prototype、tdd 等兄弟技能，问答七条，其中既有对用户原话的匿名引用，也有「Snyk 误报为高危」这类不中听但真实的内容，还回答了 `/diagnose` 在 v1.0.0 改名后的去向，即 CHANGELOG 猎取的直接产物。

| 维度 | [handoff.md](docs/productivity/handoff.md) | [diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md) |
| --- | --- | --- |
| 调用措辞 | 用户调用 | 模型调用 |
| 触发边界形态 | 四触发情形表 | 八行症状路由表 |
| 自由中段 | 「分支是被跳过的用法」「什么随行、什么不随行」 | 「紧反馈环即技能」「阶段之间的闸门」 |
| 问答数量 | 9 条 | 7 条 |
| `Where it fits` 角色 | 随取随用独立件 | 随取随用独立件 |
| 开头 | 无 H1，定义性约束：可移植性而非压缩 | 无 H1，定义性约束：无紧环不成理论 |

Sources: [docs/productivity/handoff.md](docs/productivity/handoff.md#L36-L63)
Sources: [docs/engineering/diagnosing-bugs.md](docs/engineering/diagnosing-bugs.md#L57-L78)

若要沿目录继续深入，建议的路线是：先回看 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie) 理解「When to reach for it」中两种措辞背后的调用分界；再读 [writing-for-agents：为代理而写的文档规范](24-writing-for-agents-wei-dai-li-er-xie-de-wen-dang-gui-fan) 区分「为人类写技能页」与本模板、「为代理写文档」那项技能的分工；随后进入 [仓库自身的共享语言实践：GLOSSARY.md 与无破折号写作规范](26-cang-ku-zi-shen-de-gong-xiang-yu-yan-shi-jian-glossary-md-yu-wu-po-zhe-hao-xie-zuo-gui-fan) 看共享语言在仓库本体层面的另一处落地；若关心页面同步所依附的版本与发布机器，则转到 [范围治理与发布流程：SCOPE 门槛、.out-of-scope、changesets 与 CI](8-fan-wei-zhi-li-yu-fa-bu-liu-cheng-scope-men-jian-out-of-scope-changesets-yu-ci)。