本页是整个文档站的入口。如果你刚开始接触 AI 编码代理（Claude Code、Codex、Copilot 等），或者刚克隆了这个仓库不知道从哪看起，这一页会回答三个问题：这个仓库是什么、它解决什么问题、它的内容是如何组织的。读完之后，你可以顺着文末的阅读路径进入更具体的章节。

## 这个仓库是什么

这个仓库叫 **Skills For Real Engineers**（作者 Matt Pocock，MIT 许可，当前版本 1.3.1），一句话定位是：作者每天真实使用的 AI 编码代理技能集合，用于"真实工程，而不是 vibe coding（凭感觉生成代码）"。这里的"技能"指一个带 `SKILL.md` 的文件夹：它以斜杠命令（比如 `/grill-me`）或行为约定的形式装进编码代理，指导代理在特定场景下怎么做事。仓库自带的词汇表把项目定义为"代理技能集合：斜杠命令与行为"。

Sources: [README.md](README.md#L11-L15)、[package.json](package.json#L1-L21)、[GLOSSARY.md](GLOSSARY.md#L1-L3)

它和 GSD、BMAD、Spec-Kit 这类"接管整个开发流程"的框架走的是相反路线。README 明确指出：那些框架替你做决定，一旦流程出 bug 就很难排查；而这套技能刻意保持**小、易改造、可组合**，适配任何模型，你可以只取一两个，也可以随意魔改。这个设计立场是理解整个仓库的钥匙：每个技能都是独立工具，不是流水线的一环。

Sources: [README.md](README.md#L17-L19)

## 为什么需要它：四个真实失败模式

README 用整整一章回答"这些技能为什么存在"：作者从日常使用 Claude Code、Codex 的经验中提炼出**四个最常见的失败模式**，每个失败模式对应一组技能作为解法。这是本仓库的组织逻辑：技能不是功能堆砌，而是逐一针对具体痛点的工程实践。

Sources: [README.md](README.md#L109-L111)

| 失败模式 | 典型症状 | 解法技能 | 底层思想 |
|---|---|---|---|
| #1 代理没做你想要的 | 你以为它懂了，看到产出才发现完全跑偏 | `/grill-me`、`/grill-with-docs` | 质询会话：动手前让代理追问你 |
| #2 代理太啰嗦 | 用 20 个词说 1 个词能说清的事 | `/grill-with-docs` + 项目 `GLOSSARY.md` | 共享语言：统一术语，命名一致，省 token |
| #3 代码跑不起来 | 没有反馈环，代理"盲飞" | `/tdd`、`/diagnosing-bugs` | 小步前进，反馈率就是速度上限 |
| #4 造出一团泥球 | 代理加速写码，软件熵加速膨胀 | `/to-spec`、`/improve-codebase-architecture` | 每天投资代码设计 |

Sources: [README.md](README.md#L113-L128)、[README.md](README.md#L130-L165)、[README.md](README.md#L167-L184)、[README.md](README.md#L185-L203)

值得注意的是，这四个解法都引用了经典软件工程著作（如《程序员修炼之道》《领域驱动设计》《软件设计哲学》），而不是 AI 提示词技巧。作者的结论是：软件工程基本功在 AI 时代比以往更重要，这套技能就是把这些基本功压缩成可重复的实践。对初学者来说，这也是一个好消息：用这套技能的过程，本身就是在学真正的工程方法。

Sources: [README.md](README.md#L205-L207)

## 仓库结构：五个桶

所有技能按桶组织在 `skills/` 目录下，规则定义在 `CLAUDE.md` 中。其中 `engineering/` 和 `productivity/` 是**promoted（晋升）桶**：它们里面的每个技能必须同时登记在顶层 `README.md` 和 `.claude-plugin/plugin.json` 的 `skills` 数组里，插件打包的正是这个 promoted 集合。其余三个桶不进插件。

Sources: [CLAUDE.md](CLAUDE.md#L1-L9)

| 桶 | 定位 | 进插件？ | 当前规模 |
|---|---|---|---|
| `engineering/` | 日常编码工作 | 是 | 20 个技能 |
| `productivity/` | 日常非编码工作流 | 是 | 7 个技能 |
| `misc/` | 保留但少用，冻结不维护 | 否 | 4 个技能 |
| `in-progress/` | 公开 beta，欢迎反馈，随时可改可删 | 否 | 6 个技能 |
| `deprecated/` | 已弃用 | 否 | 当前为空 |

Sources: [.claude-plugin/plugin.json](.claude-plugin/plugin.json#L21-L49)、[skills/misc/README.md](skills/misc/README.md#L1-L8)、[skills/in-progress/README.md](skills/in-progress/README.md#L1-L9)、[skills/deprecated/README.md](skills/deprecated/README.md#L1-L4)

仓库的目录形态如下（已省略治理类文件）：

```
skills/
├── engineering/     # promoted：日常编码（20 个技能）
│   ├── ask-matt/          # 技能路由器
│   ├── grill-with-docs/   # 质询 + 领域文档
│   ├── to-spec/  to-tickets/  implement/  implement-spec/
│   ├── tdd/  code-review/  pr/  diagnosing-bugs/
│   └── ...
├── productivity/    # promoted：日常非编码（7 个技能）
│   ├── grill-me/  handoff/  teach/  wait-what/
│   ├── grilling/  to-questionnaire/  writing-for-agents/
├── misc/            # 冻结：git 防护、测试迁移等
├── in-progress/     # beta：loop-me、写作系列等
└── deprecated/      # 空
```

另外，promoted 桶的每个技能在 `docs/<bucket>/<skill-name>.md` 还有一份面向人的文档页，文档树镜像技能树；仓库自己的 `GLOSSARY.md` 则维护着一套共享术语（比如 Issue tracker、Issue、Decision ticket），确保代理与人对同一概念的理解一致。

Sources: [CLAUDE.md](CLAUDE.md#L13-L19)、[GLOSSARY.md](GLOSSARY.md#L7-L25)

## 分发架构：技能如何到达你的代理

先解释一个前提：这个仓库同时提供**两种安装渠道**，插件（自动更新）和可编辑文件复制（手动更新）。README 特别提醒：每个代理只能选一种，否则每个技能会被装两遍。

Sources: [README.md](README.md#L25-L27)

下面的架构图展示了从源码仓库到你本地代理的完整分发路径。主线是：`engineering/` 与 `productivity/` 两个 promoted 桶被 `plugin.json` 精确收录为 27 个技能，通过各代理的插件市场分发；副线是通过 `npx skills` 或 skills.sh 把可编辑文件复制进你的项目（这条线才能拿到 `in-progress/` 的 beta 技能）。无论走哪条线，最后都要在每个仓库里跑一次 `/setup-matt-pocock-skills` 做初始化。

```mermaid
flowchart TB
    subgraph SRC["GitHub 仓库 skills/"]
        ENG["engineering 桶<br/>20 个技能"]
        PROD["productivity 桶<br/>7 个技能"]
        BETA["in-progress 桶<br/>beta 技能"]
    end
    subgraph PLUGIN["插件渠道：自动更新"]
        MF["plugin.json<br/>promoted 集合 27 个"]
        CC["Claude Code"]
        CX["Codex"]
        CP["GitHub Copilot"]
    end
    subgraph COPY["文件复制渠道：手动更新"]
        NPX["npx skills 或 skills.sh"]
        OTHER["Cursor 等其他代理"]
    end
    ENG --> MF
    PROD --> MF
    MF --> CC
    MF --> CX
    MF --> CP
    ENG --> NPX
    PROD --> NPX
    BETA --> NPX
    NPX --> OTHER
    CC --> SETUP["setup-matt-pocock-skills<br/>每仓库初始化一次"]
    CX --> SETUP
    CP --> SETUP
    OTHER --> SETUP
```

Sources: [README.md](README.md#L29-L97)、[README.md](README.md#L99-L107)、[.claude-plugin/plugin.json](.claude-plugin/plugin.json#L1-L49)

初始化会问三个问题：你用哪个 issue 追踪器（GitHub、GitLab、本地文件等）、分诊时用什么标签、文档存到哪里。这些答案会以配置形式写进你的仓库，供 `to-spec`、`triage` 等技能后续读取。插件渠道还有一个细节：Claude Code 走官方插件市场，其余代理从仓库自带的 `.claude-plugin/marketplace.json` 安装以获得自动更新。

Sources: [README.md](README.md#L99-L106)、[CLAUDE.md](CLAUDE.md#L11)

## 两种调用模型：一个关键的分类轴

顶层 README 的参考部分指出，27 个 promoted 技能按**谁有权调用它们**分成两类。这个分类贯穿全仓库，每个技能的元数据都明确声明自己属于哪一类。

| 类型 | 谁能调用 | 角色定位 | 例子 |
|---|---|---|---|
| User-invoked（用户调用） | 只有人类输入命令时 | 编排者：串联其他技能 | `/grill-me`、`/to-spec`、`/implement` |
| Model-invoked（模型调用） | 人类或代理自动触发 | 可复用的纪律单元 | `tdd`、`code-review`、`grilling` |

Sources: [README.md](README.md#L209-L212)、[.agents/invocation.md](.agents/invocation.md#L3-L8)

一个直觉性的理解：user-invoked 技能是"你发起的流程"，model-invoked 技能是"代理随时该想起来的基本功"。例如 `/implement`（用户调用）会在合适的时机自动驱动 `tdd` 和 `code-review`（模型调用）。两者之间的调用规则有严格约定，深入细节请见后续章节[调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。

Sources: [.agents/invocation.md](.agents/invocation.md#L8)、[README.md](README.md#L226-L227)

## 治理约定：为什么这个仓库如此"纪律严明"

作为一套关于"代理纪律"的技能集，仓库自身也执行严格的纪律。对初学者来说，了解这三条约会有助于理解仓库里的各种文件为什么长这样。

第一，**变更门槛**。`SCOPE.md` 规定任何想法或反馈必须同时满足两条才能留下：描述真实会话中观察到的失败（而非"如果能这样就更好"的假设），并且不与 `.out-of-scope/` 里已拒绝的概念冲突。`.out-of-scope/` 目录每个文件记录一个被拒绝的概念及其原因，比如新技能提案已关闭、只支持主流 issue 追踪器等。

Sources: [SCOPE.md](SCOPE.md#L7-L31)

第二，**共享语言**。仓库自己的 `GLOSSARY.md` 定义并消除了术语歧义（例如 "backlog" 一词因同时指工具和工作体而被弃用），并要求代理主动维护项目的领域模型。这套方法对应 catalog 中的 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr) 一章。

Sources: [GLOSSARY.md](GLOSSARY.md#L27-L31)

第三，**写作规范**。仓库的全部散文（技能文件、文档、README、变更日志、代码注释）禁止使用长破折号，句子需要停顿时改用逗号、冒号、句号或连词。版本发布则通过 changesets 管理，并有一个同步脚本保证 `package.json` 与 `plugin.json` 的版本号一致。

Sources: [CLAUDE.md](CLAUDE.md#L25)、[package.json](package.json#L11-L19)

## 核心工程工作流鸟瞰

最后给出一张鸟瞰图，帮你把 27 个技能放进同一条故事线。日常编码的主干流程是：先用质询技能对齐意图并沉淀领域文档，再把对话提炼成规格，规格拆成工单，然后实现（内部驱动 TDD），收尾时做双轴代码审查，最后按固定形态写 PR。围绕这条主干，还有处理巨型任务的 `wayfinder`、分诊工单的 `triage`、复盘环境的 `retro` 等旁路技能。

```mermaid
flowchart LR
    A["grill-with-docs<br/>对齐意图与领域文档"] --> B["to-spec<br/>对话变规格"]
    B --> C["to-tickets<br/>规格变工单"]
    C --> D["implement 或 implement-spec<br/>驱动 tdd 实现"]
    D --> E["code-review<br/>标准轴加规格轴"]
    E --> F["pr<br/>PR 形态"]
```

Sources: [README.md](README.md#L213-L241)

请把这张图当作地图而非教程：每个节点的具体行为、参数与反模式都属于后续章节。如果你想先弄清"我的场景该用哪个技能"，最合适的下一站是路由技能 `ask-matt` 的专章。

## 下一步阅读路径

按 catalog 的结构，推荐的阅读顺序是：

1. **动手装起来**：[快速开始：各代理安装与一次性初始化](2-kuai-su-kai-shi-ge-dai-li-an-zhuang-yu-ci-xing-chu-shi-hua)，按你的代理选择插件或文件复制渠道，并完成一次性 setup。
2. **认识地形**：[技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he)，深入理解本页提到的桶结构与晋升规则。
3. **拿到地图**：[ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu)，学会用路由技能按场景找工具。
4. 之后按"深入解析"各章按需深入，比如质询层的 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen)，或主流程的 [to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu)。