`domain-modeling` 是工程技能桶中的领域建模技能：它在设计对话进行时主动构建并打磨项目的统一语言（ubiquitous language），把敲定的术语即时写入 `GLOSSARY.md`，并在决策通过三重门槛时提供 ADR（架构决策记录）。本页属于"质询与共享语言（对齐层）"章节，聚焦该技能的产物规范、会话行为、调用生态与已知边界；质询原语本身见 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen)，无状态/有状态质询变体见 [grill-me 与 grill-with-docs：无状态与有状态质询](10-grill-me-yu-grill-with-docs-wu-zhuang-tai-yu-you-zhuang-tai-zhi-xun)。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L1-L8)

## 定位：主动的建模纪律，而非被动的词汇查询

理解这个技能的第一原则是区分**主动**与**被动**两种纪律。任何技能都可以读 `GLOSSARY.md` 来借用其中的词汇——那是被动行为，不属于本技能。`domain-modeling` 的职责是在你**改变**模型时介入：质疑与既有词汇表冲突的术语、为模糊用词索要精确的规范词、用具体场景压力测试概念边界，并在术语敲定的那一刻当场写入 `GLOSSARY.md`——不是会话结束时批量补写，而是打断你、当机立断。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L8)，[domain-modeling.md](docs/engineering/domain-modeling.md#L3-L5)

技能在 frontmatter 的 description 中声明了自己的触发面："讨论代码库术语、编写或编辑 GLOSSARY.md、记录或编辑 ADR"时使用。它的前身 `/ubiquitous-language` 已被移除（注意：是移除而非废弃），职责整体并入本技能——由"一次性导出一份词汇表"变为"持续维护整个模型"，词汇执行的重心反而提升了。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L1-L4)，[domain-modeling.md](docs/engineering/domain-modeling.md#L60-L61)

## 产物形态：技能目录的四个文件

技能本体极简，由一个入口文件加两份格式规范构成，另有一份面向其他代理生态的元数据：

| 文件 | 职责 |
| --- | --- |
| `SKILL.md` | 技能入口：frontmatter 触发声明 + 会话中的五项行为 + 文件布局约定 |
| `GLOSSARY-FORMAT.md` | `GLOSSARY.md` 的结构模板与四条写作规则 |
| `ADR-FORMAT.md` | ADR 的极简模板、可选段落、编号规则与资格清单 |
| `agents/openai.yaml` | 面向非 Claude Code 代理的显示名与一句话描述 |

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L1-L8)，[GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L1-L5)，[ADR-FORMAT.md](skills/engineering/domain-modeling/ADR-FORMAT.md#L1-L5)，[openai.yaml](skills/engineering/domain-modeling/agents/openai.yaml#L1-L4)

## 文件布局：单上下文与多上下文仓库，以及惰性创建

技能预设了两种仓库形态。**单上下文**（多数仓库）只在根目录维护一份 `GLOSSARY.md`，决策统一放在 `docs/adr/` 下：

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

**多上下文**仓库在根目录放一份 `GLOSSARY-MAP.md`，它列出各上下文的词汇表位置及相互关系（例如 "Ordering → Fulfillment：Ordering 发出 `OrderPlaced` 事件，Fulfillment 消费后开始拣货"）；系统级决策仍进根目录 `docs/adr/`，上下文级决策跟随各自的 `GLOSSARY.md` 所在目录：

```mermaid
flowchart TD
    A[仓库根目录] --> B{存在 GLOSSARY-MAP.md?}
    B -- 否 --> C[单上下文形态<br/>根目录 GLOSSARY.md + docs/adr/]
    B -- 是 --> D[多上下文形态]
    D --> E[读 MAP 定位各上下文]
    E --> F["src/ordering/<br/>GLOSSARY.md + docs/adr/"]
    E --> G["src/billing/<br/>GLOSSARY.md + docs/adr/"]
    C --> H{当前主题归属哪个上下文?}
    H -- 不明确 --> I[询问用户]
    H -- 明确 --> J[写入对应上下文的词汇表]
```

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L10-L40)，[GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L32-L61)

一个关键工程约定是**惰性创建**：技能不预先搭建任何文件。`GLOSSARY.md` 在第一个术语敲定时才创建，`docs/adr/` 在第一份 ADR 过门槛时才创建。"什么都不需要事先存在，也不提前创建任何东西"——这保证了冷启动成本为零。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L40)，[domain-modeling.md](docs/engineering/domain-modeling.md#L24-L29)

## 会话中的五项行为

`SKILL.md` 的主体是五条会话行为指令，构成技能的执行循环：

1. **对照词汇表质疑**——用户用词与 `GLOSSARY.md` 既有定义冲突时立即指出："你的词汇表把'取消'定义为 X，但你的意思似乎是 Y。到底是哪个？"
2. **打磨模糊语言**——用户使用含糊或一词多义的术语时，提出精确的规范词："你说的是'账户'：指 Customer 还是 User？这是两个不同的东西。"
3. **讨论具体场景**——讨论领域关系时，发明探测边界情况的具体场景，迫使用户对概念边界表态。
4. **与代码交叉引用**——用户陈述系统如何工作时，核对代码是否同意，发现矛盾就摆到台面上："你的代码取消的是整笔订单，但你刚说支持部分取消。哪个是对的？"
5. **内联更新词汇表**——术语敲定的当下就更新 `GLOSSARY.md`，明确禁止攒批处理。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L42-L62)

把这五项行为串起来，就是一条"质疑 → 敲定 → 即时落盘"的流水线，其中只有跨过三重门槛的决策才走 ADR 支路：

```mermaid
flowchart TD
    S[设计对话进行中] --> Q{触发质疑}
    Q -->|术语与词汇表冲突| R[要求二选一]
    Q -->|模糊/一词多义| R
    Q -->|关系描述| T[具体场景压力测试]
    Q -->|行为陈述| U[与代码交叉核对]
    R --> V[术语敲定]
    T --> V
    U --> V
    V --> W[当场写入 GLOSSARY.md<br/>禁止批量补写]
    S --> X{出现架构级决策}
    X --> Y{三重门槛:<br/>难以逆转? 缺上下文会令人惊讶?<br/>真实权衡的结果?}
    Y -- 三条全中 --> Z[提议 ADR<br/>写入 docs/adr/NNNN-slug.md]
    Y -- 缺任何一条 --> N[跳过，不写 ADR]
```

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L42-L74)

## 产物一：GLOSSARY.md 的写作法则

`GLOSSARY-FORMAT.md` 给出了词汇表的标准结构：上下文名 + 一两句该上下文的存在理由，随后是 `## Language` 段落。每个术语的条目形态是三行——加粗术语名、一到两句的定义、`_Avoid_` 行列出被否决的同义词：

```md
**Invoice**:
A request for payment sent to a customer after delivery.
_Avoid_: Bill, payment request
```

四条写作规则约束这个文件：**要有立场**——同一概念存在多个词时，选出最佳的一个，其余全部进 `_Avoid_`；**定义要紧**——一到两句为上限，只定义"它是什么"，不定义"它做什么"；**只收录本项目上下文特有的术语**——超时、错误类型、工具类模式这类通用编程概念不属于这里；**出现自然聚类时用子标题分组**——单一内聚区域用平铺列表即可。

Sources: [GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L3-L30)

实践中最容易失守的恰恰是词汇表这一半。文档页直言：**它是词汇表，仅此而已**。不加约束时，模型会把"写入 GLOSSARY.md"理解为"把你说的每个答案都存下来"，文件逐渐膨胀成一份跑着的规格说明——这是该技能被报告最多的问题。因此 `SKILL.md` 用最强措辞重申：`GLOSSARY.md` 应当完全不含实现细节，不当作 spec、不当草稿纸、不当实现决策的仓库。膨胀后的矫正路径是显式指令：`/grill-with-docs make my GLOSSARY.md more concise and remove any implementation details from it`。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L60-L64)，[domain-modeling.md](docs/engineering/domain-modeling.md#L44)，[domain-modeling.md](docs/engineering/domain-modeling.md#L54-L55)

## 产物二：ADR 的三重门槛与极简格式

与词汇表"敲定即写"不同，ADR 是**提议制而非默认制**——只有三条测试同时通过才提供：

| `#` | 测试 | 含义 |
| --- | --- | --- |
| 1 | **难以逆转** | 事后改主意的代价是有分量的 |
| 2 | **缺上下文会令人惊讶** | 未来读者看到代码会问"当初为什么这么做？" |
| 3 | **真实权衡的结果** | 存在货真价实的备选方案，你因具体理由选了其一 |

缺任何一条就没有 ADR：容易逆转的决定反正会被逆转；不令人惊讶的决定没人会问；没有真实备选的决定只记录了"我们做了显而易见的事"。

Sources: [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L66-L74)，[domain-modeling.md](docs/engineering/domain-modeling.md#L42)

ADR 的格式刻意做到极简。正文模板只有标题加一到三句话（背景是什么、决定了什么、为什么），文件明确写道："一个 ADR 可以只是一个段落，价值在于记录**做过**这个决定以及**为什么**，而不在于填满各个章节。"编号规则是扫描 `docs/adr/` 取最大序号加一。

```md
# {决定的简短标题}

{1-3 句话：背景是什么，我们决定了什么，为什么。}
```

Sources: [ADR-FORMAT.md](skills/engineering/domain-modeling/ADR-FORMAT.md#L3-L15)

模板下方列了三个可选段落——Status frontmatter（`proposed | accepted | deprecated | superseded by ADR-NNNN`）、Considered Options、Consequences——并同样限定"只在有真实价值时加入，多数 ADR 用不到"。至于什么决策够格，`ADR-FORMAT.md` 给出七类清单，可直接当作判断参考：

| 资格类型 | 示例 |
| --- | --- |
| 架构形态 | "我们采用 monorepo""写模型事件溯源，读模型投影进 Postgres" |
| 上下文间集成模式 | "Ordering 与 Billing 通过领域事件通信，而非同步 HTTP" |
| 带锁定的技术选型 | 数据库、消息总线、认证提供方——只限换掉要一个季度的那些 |
| 边界与所有权 | "Customer 数据归 Customer 上下文所有，其他上下文仅凭 ID 引用" |
| 对显而易见路径的刻意偏离 | "我们手写 SQL 而不用 ORM，因为 X"——防止下一位工程师把刻意设计"修好" |
| 代码中不可见的约束 | "因合规要求无法用 AWS""响应时间必须低于 200ms，这是合作方 API 合同" |
| 非显而易见的被否决方案 | 六个月后有人会重新提议 GraphQL，除非白纸黑字记下当时为何否决 |

Sources: [ADR-FORMAT.md](skills/engineering/domain-modeling/ADR-FORMAT.md#L17-L48)

两个产物、两套门槛的对照可以压缩成一张表，文档页称"这个技能的大部分麻烦都来自把两者搞混"：

| | `GLOSSARY.md` | `docs/adr/NNNN-slug.md` |
| --- | --- | --- |
| 存放 | 术语：一两句话说清**是什么**，被否决的同义词进 `_Avoid_` | 单个决定：一到三句话——背景、选择、理由 |
| 写入门槛 | 模糊术语成为规范词 | **三条测试全过** |
| 写入方式 | 内联，术语敲定的当下 | 提议，而非默认 |
| 永不存放 | 实现细节、spec、草稿、通用编程概念 | 本次会话每个选择的流水账 |

Sources: [domain-modeling.md](docs/engineering/domain-modeling.md#L31-L40)

## 调用生态：谁在驱动这个技能

`domain-modeling` 主要作为**模型调用（model-invoked）的引用**运行，且更多时候是*在别的技能之下*运行，而非独挑大梁。仓库中有两处显式的驱动点，都采用同一句约定式指令——"调用两次 Skill tool，分别为 grilling 和 domain-modeling"：

- `grill-with-docs` 在入口处就声明这一双重调用，把质询与建模绑成一个会话；
- `wayfinder` 在三个位置重复这一指令：默认的 grilling 场景、为决策地图"命名目的地"的步骤、以及处理工单时拿不准该加载哪个技能的兜底。

Sources: [grill-with-docs/SKILL.md](skills/engineering/grill-with-docs/SKILL.md#L7)，[wayfinder/SKILL.md](skills/engineering/wayfinder/SKILL.md#L79-L124)

用户也可以直接输入 `/domain-modeling`，但文档页坦承：自动调用是本技能实践中最薄弱的一环。与之互补的是一批**被动读者**——它们只读词汇表而不改变模型。本仓库的 ADR 0001 把这套关系制度化：强依赖技能（`to-tickets`、`to-spec`、`triage`）缺少配置时输出会错，必须带显式的 setup 指针；软依赖技能（`diagnose`、`tdd`、`improve-codebase-architecture`）只以模糊措辞引用"项目领域词汇表"和"你触碰区域的 ADR"，文档缺席时技能仍能工作，只是输出没那么锋利。

Sources: [domain-modeling.md](docs/engineering/domain-modeling.md#L7-L9)，[domain-modeling.md](docs/engineering/domain-modeling.md#L84-L86)，[0001-explicit-setup-pointer-only-for-hard-dependencies.md](.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md#L5-L9)

```mermaid
flowchart LR
    subgraph 驱动层
        G["grill-with-docs<br/>有状态质询"]
        W["wayfinder<br/>决策地图"]
        U["用户 /domain-modeling<br/>直接调用（最弱路径）"]
    end
    subgraph 本技能
        DM["domain-modeling<br/>五项会话行为"]
    end
    subgraph 产物
        GL["GLOSSARY.md<br/>（或 MAP 指向的各上下文）"]
        ADR["docs/adr/NNNN-slug.md"]
    end
    subgraph 被动读者
        R1["tdd / diagnose"]
        R2["to-spec / triage<br/>（强依赖：缺配置输出会错）"]
    end
    G -- "Skill tool ×2" --> DM
    W -- "Skill tool ×2" --> DM
    U --> DM
    DM -- 术语敲定即写 --> GL
    DM -- 三重门槛通过才提议 --> ADR
    GL -.只读借用词汇.-> R1
    GL -.只读借用词汇.-> R2
```

交叉引用的边界同样被明确划定：技能核对的对象只有**代码**、已提交的 `GLOSSARY.md` 与 ADR，**不搜索你的 issue tracker**。团队若在数月前某个已关闭的 issue 里解决过命名冲突，技能会把它当作新问题再次提出来。

Sources: [domain-modeling.md](docs/engineering/domain-modeling.md#L46-L50)

## 已知边界与社区经验

几条来自文档页"常见问题"的实操结论值得记录。**从零起步**：想要给没有词汇表的存量代码库搭一份，不要等它自然积累，用文档化的路径 `/grill-with-docs help me scaffold my existing repo with a GLOSSARY.md` 显式发起——预期一场长质询，有用户报告用了五十多个问题才把文件整理成型。**自定义 ADR 格式**：目前做不到干净地并存，因为词汇表与 ADR 两半打包在同一个技能里，已有自家 ADR 规范（不同模板、位置、命名）的团队会收到与家规冲突的指令，当前出路只有复制技能到本地再改。

Sources: [domain-modeling.md](docs/engineering/domain-modeling.md#L63-L67)

另有一个清醒的定位：**词汇表未必总是划算**。DDD 越靠近实现层越不划算，收益在上游的命名与概念对齐——同义词控制真正起作用的地方是命名边界：模块名、表名、状态枚举、issue 标题、CLI 命令。同时技能拒绝反向服务："它不能替你把含糊的提示词变成领域语言"——你自己都不理解的领域语言，写下来也毫无意义；它是在你已有理解之后强制精确。

Sources: [domain-modeling.md](docs/engineering/domain-modeling.md#L69-L73)

## 成功判据：怎么知道它在起作用

文档页给出了一份可操作的行为清单，逐条对应前面的机制设计：

- 它会在你说到一半时停下来问"你指的是哪一个"，而不是替你选一个继续往下走；
- `GLOSSARY.md` 在**对话进行中**变化，而不是结尾一次性爆发；
- 它会拒绝为"明天就能撤销"的东西写 ADR，并指出三条测试中挂掉的是哪一条；
- 新条目用一两句话定义"是什么"，并在 `_Avoid_` 里写出你放弃的词；
- 你的代码和你的话矛盾时，它把代码原样引回来质问你；
- `GLOSSARY.md` 变短的频率和变长一样高（修剪也是它的职责）。

Sources: [domain-modeling.md](docs/engineering/domain-modeling.md#L75-L82)

## 仓库自身的印证：词汇表与 ADR 的活样本

这个仓库自己就在使用该技能规定的产物形态，可作为格式参照。根目录 [GLOSSARY.md](GLOSSARY.md#L1-L31) 完全遵循 `GLOSSARY-FORMAT.md`：`## Language` 段落下每个术语三行（加粗术语、定义、`_Avoid_`），并额外维护 `## Relationships`（"一个 Issue 同一时刻携带一个 Triage role"）与 `## Flagged ambiguities`（记录"backlog"曾同时指工具和工作体、后收敛为 Issue tracker 的历史）。

Sources: [GLOSSARY.md](GLOSSARY.md#L1-L31)，[GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L3-L23)

ADR 侧同样有活样本：`.agents/adr/0001` 采用极简模板（短标题 + 紧凑段落论述 hard/soft 依赖的分野），而 `.agents/adr/0002` 在最小模板之上启用了可选段落——Decision、Invariants、带日期的 Updates——恰好演示了"可选段落只在有真实价值时加入"的弹性边界。注意两处细节差异：技能规定产物落在 `docs/adr/`，而本仓库自身的 ADR 存放在 `.agents/adr/`——各仓库可自定位置，格式精神保持一致。

Sources: [0001-explicit-setup-pointer-only-for-hard-dependencies.md](.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md#L1-L11)，[0002-ship-as-a-claude-code-plugin.md](.agents/adr/0002-ship-as-a-claude-code-plugin.md#L1-L18)

## 延伸阅读

理解 domain-modeling 在整个技能体系中的位置，建议按以下顺序展开：先回到质询的原语层 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen)，再看驱动它的两个宿主 [grill-me 与 grill-with-docs：无状态与有状态质询](10-grill-me-yu-grill-with-docs-wu-zhuang-tai-yu-you-zhuang-tai-zhi-xun) 与 [wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin)；随后进入下游消费词汇表的主流程 [to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu)；关于本仓库自身共享语言与写作规范的完整实践，见 [仓库自身的共享语言实践：GLOSSARY.md 与无破折号写作规范](26-cang-ku-zi-shen-de-gong-xiang-yu-yan-shi-jian-glossary-md-yu-wu-po-zhe-hao-xie-zuo-gui-fan)。