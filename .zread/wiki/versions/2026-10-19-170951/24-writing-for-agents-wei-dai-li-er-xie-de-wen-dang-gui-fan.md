`writing-for-agents` 是 `skills/productivity/` 桶下一个模型可调用（model-invoked）的技能，定位是"写给代理读的文档"的通用参考：技能本身、`AGENTS.md` / `CLAUDE.md`、被指针引用的文档、spec、ticket、运行时提示、README，凡是代理会读的东西都适用同一套写作杠杆。它不是某条工作流的步骤手册，而是一份全参考型文档：默认的修复动作是删除，而不是解释，因为代理写给代理的指令大多在解释模型早已知道的事，每一行这样的句子都是**空转**，只付上下文成本，不改变行为。本页拆解它的核心坐标系（两种负载）、五大写作杠杆、技能专属分支、演进史与它在整个技能集中的位置。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L6-L6), [writing-for-agents.md](docs/productivity/writing-for-agents.md#L3-L7)

## 技能形态：用自身原则写成的参考文档

这个技能由三个文件构成，每个文件的角色本身就是其教义的应用。`SKILL.md` 是通用参考，开篇一段就声明：包装形式可以不同，写法不变，因为代理每一次运行走的是同一个**过程**，而非产出同一个输出。它的 frontmatter 只有两个字段，其中 `description` 就是它自己所说的上下文指针，携带两个触发分支：创建或编辑技能、修改 `AGENTS.md` 或 `CLAUDE.md`。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L1-L8)

`SKILL-MECHANICS.md` 是挂在正文里的**披露式参考**：只在"你写的文档恰好是一个技能"时才需要读，于是 frontmatter、模型调用与用户调用的取舍、路由技能这些技能专属机制被推出主文件，主参考因此对任何代理可读的文档保持通用。这正是该技能在 1.2.0 重构时完成的一次自我应用：把几乎不存在的"技能专属内容"下沉到独立文件，让改名后的参考名副其实。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L8-L8), [SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L1-L3), [CHANGELOG.md](CHANGELOG.md#L148-L152)

理解这个技能的文件结构，最好的方式是看一次阅读路径如何被一个上下文指针调度。前置说明：下图中的实线是"读者（人或代理）的读取流"，虚线是"指针的触发条件"，`SKILL-MECHANICS.md` 不会在写作通用文档时装入，只在条件命中时被读到：

```mermaid
flowchart TD
    A["作者：要写一份代理会读的文档"] -->|"模型触发<br/>或输入 /writing-for-agents"| S["SKILL.md<br/>通用参考：两种负载 + 五大杠杆"]
    S --> T["AGENTS.md / CLAUDE.md<br/>spec / ticket / 运行时提示 / README"]
    S -->|"指针命中：<br/>这份文档是技能"| M["SKILL-MECHANICS.md<br/>frontmatter · 调用选择 · 路由技能"]
    T -.->|"代理读取文档"| U["代理按文档执行"]
    M -.->|"产出或修改技能"| U
```

第三个文件是 `agents/openai.yaml`，Codex 侧的界面元数据。它的现状是一段修复史的落点：1.2.2 之前，这个文件带着 `policy.allow_implicit_invocation: false`，导致 Codex 把技能从模型可见列表中过滤掉，`description` 永远无法触发它，只剩显式 `$writing-for-agents` 可用；同时 `display_name` 与 `short_description` 还残留着旧名 `writing-great-skills`。修复后，该技能在两个桶 README 中都被归入 **Model-invoked** 列表。

Sources: [openai.yaml](skills/productivity/writing-for-agents/agents/openai.yaml#L1-L4), [CHANGELOG.md](CHANGELOG.md#L81-L85), [README.md](skills/productivity/README.md#L15-L20)

## 核心坐标系：两种负载

整个参考的中央思想是两本账。**上下文负载**是常驻材料在代理窗口上的成本：`AGENTS.md` 的一行、一个技能的 `description`，无论当轮是否触发都在消耗 token 与注意力。**认知负载**是落在人身上的成本：记住哪些文档存在、何时取用哪一个。参考对这个成本的态度是反直觉的：不要试图最小化它，因为它是人类能动性的代价，应该把它花在需要人的判断的地方。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L20-L27), [writing-for-agents.md](docs/productivity/writing-for-agents.md#L15-L22)

| 维度 | 上下文负载 | 认知负载 |
| --- | --- | --- |
| 承担者 | 代理的上下文窗口 | 人类作者 |
| 典型物 | `AGENTS.md` 行、技能 `description`、每轮常驻材料 | 文档清单、"什么情况用哪个"的记忆 |
| 何时付出 | 每一轮对话，无论是否触发 | 每次取用决策时 |
| 调优方向 | 推到指针背后，只在触发时装载 | 有意花费在人的判断上，而非一律压缩 |

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L22-L27)

一旦用这两本账思考，多数写作决策（拆或不拆、内联或披露、指过去还是推下去）就成了同一笔交易在不同位置的重演。指针是两本账之间的兑换器：只通过指针触达的材料逃掉了上下文负载，代价是指针自身那一行的常驻成本；完全没有指针的材料则全部记在认知负载上。下图展示这个兑换关系，前置说明：实线是"指针的调度作用"，虚线是"各类材料对两本账的记账方式"：

```mermaid
flowchart LR
    subgraph H["人类侧"]
        COG["认知负载<br/>记住哪些文档存在、<br/>何时取用"]
    end
    subgraph AG["代理侧"]
        CL["上下文负载<br/>每轮常驻：AGENTS.md 行、<br/>技能 description、指针本身"]
        OUT["指针背后的材料<br/>触发前完全不在场"]
    end
    P["上下文指针"] -->|"调度：命中才装载"| OUT
    P -.->|"自身仅一行，常驻"| CL
    OUT -.->|"触发前零上下文成本"| CL
    P -->|"人必须记得它存在"| COG
```

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L27-L27)

## 五大写作杠杆

文档页把全部方法论压缩为五个杠杆，每个杠杆都有明确的失败模式与检验方法。前置说明：下表是导航索引，各杠杆的细节见随后小节：

| 杠杆 | 调节什么 | 失败模式 | 检验方法 |
| --- | --- | --- | --- |
| 上下文指针 | 常驻引用的措辞如何编码"何时取用" | 措辞弱导致触达不可靠 | 措辞先行锐化，锐化失败才内联 |
| 信息层级 | 每块材料坐在梯子的哪一层 | 过度披露（杂乱 sprawl）或披露不足 | 分支测试：所有分支需要的内联 |
| 完成标准 | 每一步的"完成"边界 | 过早完成 | 边界清晰且要求充分 |
| 先导词 | 用预训练概念锚定行为 | 否定式（越禁越想） | 一个词在多处改变行为 |
| 修剪 | 每一行是否还值得付费 | 重复、沉积、空转 | 逐句做无操作测试 |

Sources: [writing-for-agents.md](docs/productivity/writing-for-agents.md#L24-L30), [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L6-L81)

### 上下文指针：措辞决定触达

**上下文指针**是持在代理上下文里的一处引用，它指名某份不在上下文中的材料，并编码触发取用的条件。技能的 `description` 是一个，`AGENTS.md` 里指名某文档的一行是同一个对象。关键命题是指针的**措辞**而非指向的目标决定代理何时取材、以及取材有多可靠：一个必备材料配一个弱措辞指针是方差缺陷，正确动作是先锐化措辞，锐化失败才把材料内联。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L10-L12)

指针承担两件事：说明材料是什么，以及列出应当触发取用的**分支**（分支是文档处理的一个独立情形，不同运行走文档内不同路径）。由于常驻指针的每个词每轮都在计费，它要接受比正文更狠的修剪，规则有三条：**把先导词放在最前面**（指针是它做触发工作的地方）；**每个分支一个触发词**（给同一个分支换名字的同义词等于一个分支写了两遍，合并后只留真正不同的分支）；**砍掉正文已承载的身份信息**。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L14-L18)

### 信息层级与渐进披露

文档由两种内容类型构成：**步骤**（代理按序执行的动作）与**参考**（按需查阅的定义、规则、事实），两者可以自由混合：全是步骤（菜谱）、全是参考（评审规则、这个技能本身），或两者兼有。核心决策是每块材料坐在**信息层级**的哪一层。前置说明：下图是这个三层梯子，箭头方向即"渐进披露"把材料往下推的方向：

```mermaid
flowchart TD
    L1["第 1 层：文内步骤<br/>主干：代理按序执行的动作"] --> L2["第 2 层：文内参考<br/>按需查阅；扁平的平级集合<br/>（如一份评审的全部规则）是合理形态"]
    L2 --> L3["第 3 层：披露的参考<br/>独立文件 + 上下文指针<br/>指针触发才装载"]
    L3 --> D["分支测试：所有分支都需要的内联，<br/>只有部分分支会走到推到指针后"]
```

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L29-L39)

往下推太少，顶层臃肿；推太多，代理真正需要的材料被藏起来。这个张力就是全部决策。**渐进披露**是把材料沿梯子下移（移出主文件、放到指针背后）以保持顶层可读，它首先不是 token 优化，而是对层级的保护：当文档含有步骤时，本应披露的文内参考会把步骤埋进去，让"是否照步骤办"变成掷硬币，这是方差杠杆而不只是可读性问题。**就地聚合**是文件内的伴生原则：梯子决定一块材料坐多低，聚合决定它坐下后**旁边是谁**，一个概念的定义、规则、注意事项放在同一个标题下，读一处就带走邻居。这里还有一个必须记住的失败模式：**杂乱**是"每一行都活着且唯一、但文档就是太长"的状态，注意力在过量材料上变薄，药方仍然是梯子：披露参考、按分支或顺序拆分。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L37-L43)

### 完成标准：清晰度与要求度

每一步都结束于一个**完成标准**，即告诉代理工作已经做完的条件。让标准成为杠杆的两个属性是**清晰度**（代理能否分辨做完与没做完）与**要求度**（它强制多少工作量）。模糊的边界（"理解达成"）会招来**过早完成**：还没真正做完就收工，注意力滑向"把状态做成完成"。防线的顺序是固定的：先锐化边界（局部且便宜），只有当边界不可再锐化且观察到赶工行为时，才通过拆分序列把后续步骤藏出视野；而"藏"只有跨过真实的上下文边界（一次交接或一次子代理派发）才有效，内联调用会把后续步骤留在上下文里，什么都清不掉。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L45-L50)

要求度驱动**隐性工作**（legwork）：代理在执行中自行挖掘的工作量，它潜藏于措辞而非写成独立步骤。"每个被修改的模型都有交代"比"产出一份变更清单"强制更彻底的工作。要求度不绑定于步骤："每条规则都应用了"约束一批扁平参考，正如"每步都做完"约束一个序列，这就是全参考型文档也能携带穷尽性标准的方式。最强的标准同时可检验且穷尽。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L50-L52)

### 先导词：借用预训练里的概念

**先导词**是已经活在模型预训练里的紧凑概念（lesson、fog of war、tracer bullets），代理在执行文档时用它来思考。它以 token 的形式重复，从不以句子的形式重复，靠征用模型已有的先验，用最少的 token 在一片行为区域上累积起分布式定义。自造词也可以，但自造词征不到先验：你要用定义 token 付出预训练词免费给你的东西，所以先找现成的词。它锚定两次：在正文中锚**执行**（词每次出现，代理取用同一行为，在扁平参考中把注意力聚焦到一类要找的东西）；在指针中锚**调用**（同一个词活在你的提示词、文档与代码库里时，代理把这门共享语言与材料关联起来，取材更可靠）。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L61-L65)

主动寻找用先导词重构的机会：在三处分别展开的三元组、为示意一个想法而花掉一整句的指针，都是 begging 被折叠成单个 token 的段落。文中的两个例子值得记住："fast, deterministic, low-overhead" 折叠为 tight（一个 tight 循环）；"a loop you believe in" 折叠为 red（把一个模糊的门槛变成二元可观察状态：循环在该缺陷下变红，或者不变）。你赢两次：token 更少，代理思考的挂点更锋利。这套语言在技能集里处处可见：grilling 的 description 征用预训练词 grill，tdd 以 red 为门槛词，wait-what 整个技能就是一个单一先导词（治理啰嗦）的极端案例。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L67-L72), [CHANGELOG.md](CHANGELOG.md#L229-L229), [CHANGELOG.md](CHANGELOG.md#L136-L140)

先导词旁边的失败模式是**否定式**：靠禁止来引导，会把被禁的行为拖进上下文，让它更可得而不是更不可得。别想大象，满脑子就都是大象；否定是一个弱修饰语，会被强激活的概念碾过去，禁令被半读成"去做那件事"的指令。正确做法是**正向提示**：陈述目标行为（"写单行注释"），被禁的行为根本不出口。禁令只有在无法正向表述的硬护栏处才配存在，即便如此也要与正向目标配对，让注意力落在该做什么上。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L74-L74)

### 修剪：逐句执行无操作检验

修剪是四条检查的循环。第一，每个含义保留在**单一事实来源**：改动行为时只改一处；**重复**（同一含义出现在多处）既花维护与 token，又把含义在层级上的显著度抬到真实排名之上，注意它与先导词的精确区别：先导词故意重复的是 token，从来不是含义。第二，**环境本身也是事实来源**（`package.json` 脚本、配置文件、目录结构、`--help` 输出），复述环境的文档是一个**缓存**：一份查询结果的拷贝，只有当查询本身昂贵时才配付它的负载。要缓存的是代理查不到的东西：没写下来的约定、选择背后的原因、任何配置都不会坦白的坑；一次文件、一条命令就能查到的，留给环境，让它永不失真。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L76-L80)

第三，逐行检查**相关性**：这一行还对文档要做的事起作用吗？一行失去相关性的方式有两种：从不与任务相关（纯铺陈，或本应披露的分支），或随着它描述的行为与世界变化而过时。没有修剪纪律时的默认命运是**沉积**：过时的层一层层沉下来，因为新增显得安全而删除显得危险，直到你必须挖穿它们才能找到还活着的内容。第四，逐句猎杀**空转**（no-op）：模型默认就会遵守的指令是在付费说废话。无操作检验是"删掉这行，代理的行为是否与默认不同"，这个检验是**相对于模型**而非相对于读者的：两个人为一句空转争执，争的其实是对默认行为的不同认知，裁决方式是运行文档，不是辩论。句子不及格就整句删除，而不是修字。这个检验同样给先导词评分：一个弱到打不赢默认的词（在代理本就相当彻底时说 be thorough）是空转，修法是换更强的词（relentless），不是换技术。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L80-L81), [writing-for-agents.md](docs/productivity/writing-for-agents.md#L43-L47)

## 技能特有分支：SKILL-MECHANICS.md

当文档是一个技能时，额外要做的决定只有一个主题：**调用方式**。这是对两本负载的直接交易，两种选择的机制与代价对比如下：

| 维度 | 模型可调用 | 用户调用 |
| --- | --- | --- |
| `description` | 保留：技能的顶层常驻指针 | 从代理的可达范围中剥离 |
| 谁能触发 | 代理自主触发、其他技能调用、人输入名字 | 只有人输入名字 |
| 上下文负载 | 常驻付费 | 零 |
| 认知负载 | 低（代理会替你想起它） | 高：人就是必须记住它的索引 |
| 机制 | 不设 `disable-model-invocation`，description 按指针规则写触发分支 | 设 `disable-model-invocation: true`，description 变成面向人的一句话摘要（Codex 侧对应 `policy.allow_implicit_invocation: false`） |

Sources: [SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L5-L10), [README.md](skills/productivity/README.md#L7-L7)

决策规则只有一句话：只有当代理必须能自主触达这个技能、或另一个技能必须能调用它时，才选模型调用；如果它只会被手动触发，就做用户调用，不付任何上下文负载。模型调用只会增加人的可达性，从不削减：你随时仍可以输入名字。另有一条容易被忽视的推论：两个用户调用技能都需要的共享参考，谁也住不进去，因为双方都没有 `description`，谁也无法触发对方；正解是把它推到技能体系之外的一个普通文件，成为任何技能都能指向的外部参考。

Sources: [SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L12-L14)

拆分在这一层多了一个切法。`SKILL.md` 里的通用切法是**按序列拆**（后置步骤会诱使代理赶工时，把后面的步骤拆出视野）；技能专属的切法是**按调用拆**：当你有一个独立的先导词应当在你的提示词里独立触发一个技能，或另一个技能必须调用它时，才拆出一个模型调用技能，因为你要为新的常驻 `description` 付上下文负载，这份独立可达性必须值回票价。当用户调用技能多到记不住时，认知负载的解药是**路由技能**：一个用户调用技能，指名其余技能各自的取用时机，让人只需要记住一个；它能提示但永远无法触发它们，因为用户调用技能没有 `description`，除了人没人能到达。

Sources: [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L54-L59), [SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L16-L23)

关于 frontmatter 字段与双代理（Claude Code / Codex）元数据的完整机制，见 [技能剖析：SKILL.md、frontmatter 与 openai.yaml 元数据](5-ji-neng-pou-xi-skill-md-frontmatter-yu-openai-yaml-yuan-shu-ju)；调用模型的通用分界见 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)；技能间的 Skill tool 显式调用约定见 [技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze)。

Sources: [SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L9-L10)

## 演进史：一个名字的三次更替

这个技能的历史本身就是其教义的案例库。它经历了三次身份变化，每次都有可验证的仓库证据：

| 版本 | 变化 | 实质 |
| --- | --- | --- |
| 1.0.0 | `write-a-skill` 被 `writing-great-skills` 取代 | 定位为"写好技能"的参考：词汇表与原则，句级猎杀空转，附带独立 `GLOSSARY.md` |
| 1.1.0 | 新增两个相邻的 Steering 失败模式 | 聚焦"语言如何行为"（否定式等） |
| 1.2.0 | **破坏性**更名为 `writing-for-agents` 并重构 | 覆盖面扩到任何代理消费的文档；`GLOSSARY.md`（201 行）并入 `SKILL.md`；修剪新增 cache 杠杆；技能机制拆为 `SKILL-MECHANICS.md` |
| 1.2.2 | 恢复 Codex 侧模型调用 | 删除 `policy.allow_implicit_invocation: false`；修正残留旧名的 `openai.yaml` 元数据；README 归位 Model-invoked |

Sources: [CHANGELOG.md](CHANGELOG.md#L314-L318), [CHANGELOG.md](CHANGELOG.md#L233-L233), [CHANGELOG.md](CHANGELOG.md#L148-L152), [CHANGELOG.md](CHANGELOG.md#L81-L85)

1.2.0 的重命名提交（`1fc6573`）最能说明这次重构的取舍：`docs/productivity/writing-great-skills.md` 删除并换成新名页面，`skills/productivity/writing-great-skills/GLOSSARY.md` 的 201 行全部删除，`SKILL.md` 以 80 行重写并新增 22 行的 `SKILL-MECHANICS.md`。合并词汇表的依据是"每个术语一份权威论述"：旧 `GLOSSARY.md` 里的 `_Avoid_` 同义词清单等内容并入正文后，同一个概念不再需要在两个文件之间维持同步。文档页同时明确：旧名没有任何别名，重装即用新名。

Sources: [CHANGELOG.md](CHANGELOG.md#L148-L152), [writing-for-agents.md](docs/productivity/writing-for-agents.md#L7-L7), [writing-for-agents.md](docs/productivity/writing-for-agents.md#L34-L35)

## 在技能集中的位置

这是一个随取随用的独立参考，作用域是整个技能集而非某一个技能：这里每个技能都是用它写成的，它同时覆盖其他技能产出的文档（`GLOSSARY.md` 与 ADR、spec、ticket），条件只有一个：代理要读它。它在全集中只有一个直接调用方：**retro** 在提出任何 steering 文件或技能之前加载它，用它的定义评判将要写入的每一行。

Sources: [writing-for-agents.md](docs/productivity/writing-for-agents.md#L68-L70), [retro.md](docs/engineering/retro.md#L79-L79)

retro 与它的绑定强到出现了一条**范围外裁定**：有请求希望 retro 推迟到"真正要写文件时"再加载本参考，被明确拒绝。理由是 `writing-for-agents` 不止是文风指南，它定义了什么是空转指令、什么是一个好技能，retro 用这些定义在动笔之前评判它读到的 steering 文件；只读不写的 retro 同样需要它，懒惰加载会让空转检测失去依据（关联议题 #1238，已关闭）。

Sources: [lazy-load-writing-for-agents.md](.out-of-scope/lazy-load-writing-for-agents.md#L3-L11)

它的原则也渗透在仓库自身的约定里：`.agents/writing-docs.md` 要求每个文档页"浮出技能的先导词"并"保持页面自身低负载"，让页面与技能说同一门语言。当你不确定某个任务该用哪个技能或流程时，ask-matt 路由器负责在全集中指路。

Sources: [writing-docs.md](.agents/writing-docs.md#L76-L79), [writing-for-agents.md](docs/productivity/writing-for-agents.md#L70-L70)

### 生效信号

文档页给出了四个无需打开 `SKILL.md` 就能在自己工作中核验的信号：文档随质量提升而变短，短到让你惊讶；你能指着一个先导词看到它在不止一处改变代理行为；任何形式的"同一件事说两遍"都不存在（重复是文档从未被检验过的最可靠标志）；只有部分分支需要的参考坐在指针背后而不是主文件里。判断"写完了"没有自动化评测，方法就是动手运行文档，并用失败模式词汇（重复、沉积、杂乱、空转、过早完成、否定式）做诊断：先命名失败模式，再修它。

Sources: [writing-for-agents.md](docs/productivity/writing-for-agents.md#L61-L66)

如果要继续深入两条相邻线索：本参考的原则如何具体化为仓库的发布文档框架，见 [文档页面模板：固定框架、绝对链接与发布约定](25-wen-dang-ye-mian-mo-ban-gu-ding-kuang-jia-jue-dui-lian-jie-yu-fa-bu-yue-ding)；仓库级共享语言（GLOSSARY.md 与无破折号写作）的实践见 [仓库自身的共享语言实践：GLOSSARY.md 与无破折号写作规范](26-cang-ku-zi-shen-de-gong-xiang-yu-yan-shi-jian-glossary-md-yu-wu-po-zhe-hao-xie-zuo-gui-fan)；它的唯一直接调用方的完整工作方式见 [retro 与 wizard：环境复盘改进与人工步骤向导](16-retro-yu-wizard-huan-jing-fu-pan-gai-jin-yu-ren-gong-bu-zou-xiang-dao)。