本页解析工程主流程中的两个构建技能：`implement` 是单工单执行器，一次调用只落地一张工单；`implement-spec` 是编排器，把整个规格拆出的工单图交给多个后台子代理并行实现，最终汇入一条集成分支。两者都严格只做"已决定的构建"，不重开计划、不质询需求，是 [to-spec 与 to-tickets](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu) 产出的直接消费者。术语说明：仓库文档表面语言使用 "ticket"（工单），GLOSSARY.md 已将其规范化为 "Issue"，本页跟随技能原文使用"工单"并在引用处保留原词。

Sources: [SKILL.md](skills/engineering/implement/SKILL.md#L1-L5), [SKILL.md](skills/engineering/implement-spec/SKILL.md#L1-L5), [GLOSSARY.md](GLOSSARY.md#L5-L8)

## 两个构建技能：执行器与编排器的生态位

两个技能共享同一调用边界约束：frontmatter 中的 `disable-model-invocation: true` 表示代理与其它技能都不能主动调用它们，只能由用户显式输入 `/implement` 或 `/implement-spec` 触发；对应的 openai.yaml 元数据同样声明 `allow_implicit_invocation: false`。这保证了"构建"这一高成本动作永远出自人的明确指令，而非模型在对话中自行升级。

Sources: [SKILL.md](skills/engineering/implement/SKILL.md#L1-L5), [SKILL.md](skills/engineering/implement-spec/SKILL.md#L1-L5), [openai.yaml](skills/engineering/implement/agents/openai.yaml#L1-L6)

两者的分工不是规模差异，而是**并发模型差异**。`implement` 的契约是"一次调用、一张工单"，在用户当前上下文窗口内串行完成；`implement-spec` 把工单视为任务图而非列表，将每张处于就绪前沿的工单派发给独立 worktree 中的实现者子代理，追求图允许的最大并发。文档明确给出了二选一路由：想要一次运行落地整个规格用 `/implement-spec`，想在自己的上下文窗口里逐张清工单（每张之间清理上下文）则逐次 `/implement`。

Sources: [implement.md](docs/engineering/implement.md#L55-L57), [implement-spec.md](docs/engineering/implement-spec.md#L3-L5), [implement-spec.md](docs/engineering/implement-spec.md#L11-L16)

下表从架构维度对齐两个技能：

| 维度 | implement | implement-spec |
| --- | --- | --- |
| 输入单位 | 单张工单引用、单份规格、或当前会话内已达成的计划 | 规格及其关联的整套工单图 |
| 并发模型 | 串行，单会话内完成 | 后台子代理并行，前沿上所有工单同时跑 |
| 分支模型 | 直接提交到当前分支，不建分支不询问 | 新建集成分支，每个子代理一个 worktree 一个分支 |
| 内部 Skill 调用 | `tdd`（接缝处）、`code-review`（完成后） | 每个实现者调 `tdd`，终点在集成分支上调 `code-review` |
| 收尾动作 | 停在 commit，不触碰追踪系统上的工单状态 | 按追踪系统的关闭约定逐一解决工单，或合并 draft PR |
| 触发方式 | 仅用户 `/implement` | 仅用户 `/implement-spec` |

Sources: [SKILL.md](skills/engineering/implement/SKILL.md#L7-L18), [SKILL.md](skills/engineering/implement-spec/SKILL.md#L13-L41), [implement.md](docs/engineering/implement.md#L27-L29), [implement.md](docs/engineering/implement.md#L51-L61)

```mermaid
flowchart LR
    subgraph 上游对齐层
        GWD["grill-with-docs"] --> TS["to-spec"] --> TT["to-tickets"]
    end
    TT -->|"规格 + 工单图"| IS["/implement-spec<br/>编排器"]
    TT -->|"单张工单"| IM["/implement<br/>单工单执行器"]
    subgraph implement 内部
        IM --> TDD1["Skill: tdd"]
        IM --> CR1["Skill: code-review"]
    end
    subgraph implement-spec 内部
        IS --> EX["exploration 子代理"]
        IS --> IMP["implementer 子代理 ×N<br/>各自 worktree"]
        IMP --> TDD2["Skill: tdd"]
        IS --> MG["merger 子代理"]
        IS --> CR2["Skill: code-review<br/>集成分支终点"]
    end
```

Sources: [implement.md](docs/engineering/implement.md#L85-L97), [implement-spec.md](docs/engineering/implement-spec.md#L78-L86)

## implement：单工单的执行契约

`implement` 的定义文件只有 18 行，但它编码了一条精确的执行契约。第一步是**引用消歧**：如果用户传入工单引用，技能必须先从已配置的追踪系统拉取该工单并陈述其标题，引用有歧义时必须询问。这条规则来自真实故障反馈：用户在新会话中输入 `/implement #2`，代理却把 `#2` 解析到上下文里某个无关的编号清单（如待办文件）上。现在运行前核对标题即可拦截这类错配。

Sources: [SKILL.md](skills/engineering/implement/SKILL.md#L7-L10), [implement.md](docs/engineering/implement.md#L73-L75), [implement-ticket-reference.md](.changeset/implement-ticket-reference.md#L1-L6)

核心步骤是一次运行五步走：读工单或规格并确定接缝、在接缝处驱动 `tdd` 逐片红绿、过程中频繁做类型检查和单文件测试、结尾跑一次完整测试套件、调用 `code-review` 后提交到当前分支。注意最后两步的顺序：审查发生在提交之前。测试节奏的"频繁单文件、一次全量"是刻意的成本分配，一次非平凡工单的运行（探索代码库、每个接缝一轮红绿、全量套件、审查）超过 10 万 token 属于正常现象，问题应在上游拆分工单时解决，而不是怀疑技能故障。

Sources: [implement.md](docs/engineering/implement.md#L31-L41), [implement.md](docs/engineering/implement.md#L69-L71)

技能的中心概念是**接缝**：在不伸入内部的前提下观察行为的公共边界，测试就架在接缝上。接缝在代码存在之前预先商定，测试才能在实现反复重写之下保持稳定。文档坦承这是该技能最薄弱的一环：`implement` 自身不商定接缝，真正拒绝在未确认接缝上写测试的是 `tdd`，因此商定动作实际发生在上游规格中，或运行首轮对话里。这条内部调用通过 Skill tool 显式发起（而非裸的 `/skill` 文本提示），与第 7 页的调用约定一致。

Sources: [implement.md](docs/engineering/implement.md#L43-L47), [SKILL.md](skills/engineering/implement/SKILL.md#L12), [implement-skill-tool-wording.md](.changeset/implement-skill-tool-wording.md#L1-L6)

执行契约同时划出了四条硬边界，理解它们能避免对技能行为的误判：

| 边界 | 具体行为 | 用户须知 |
| --- | --- | --- |
| 不重开计划 | 无访谈、无澄清轮、不提出替代方案 | 上游决定什么就是输入，需求变更要回 [to-spec](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu) |
| 不收尾工单 | 运行止于 commit，从不更新追踪系统上的工单状态，也不执行 code-review 的整改建议 | 验收框未勾选、工单仍开启都是预期行为 |
| 不建分支 | 直接提交到你所在的当前分支 | 运行前自行确认分支正确 |
| 无 PR 模式 | 无配置项、无开关 | 需要时在调用语中覆盖，如"提交到分支并开 PR" |

Sources: [implement.md](docs/engineering/implement.md#L3-L5), [implement.md](docs/engineering/implement.md#L51-L61), [implement.md](docs/engineering/implement.md#L27-L29)

判定运行健康的检查点：会话开头复述要构建的内容而非反问你要构建什么、追踪日志里能看到真实的 `tdd` Skill 调用而非只是 diff 里冒出测试、单文件测试与类型检查反复出现而全量套件只出现在末尾、无需催促即抵达当前分支上的 commit、diff 是单张工单的纵向切片（贯穿各层）而不是几张工单混在一起。

Sources: [implement.md](docs/engineering/implement.md#L77-L83)

## implement-spec：就绪前沿并行编排

`implement-spec` 的输入前提是三件套：一个已配置的追踪系统（未配置则停下来指引 `/setup-matt-pocock-skills`，绝不猜测）、一张带阻塞边的工单图、一个支持后台子代理且能给每个子代理独立 git worktree 的运行环境。第三条最容易被低估：在串行执行子代理的环境上，该技能退化为一个更慢的 `implement`，并发的价值完全依赖运行环境能力。

Sources: [SKILL.md](skills/engineering/implement-spec/SKILL.md#L7-L11), [implement-spec.md](docs/engineering/implement-spec.md#L18-L22)

编排的核心抽象是把工单读作**任务图**而非步骤列表：阻塞边决定什么能开工，任一时刻总存在一个**前沿**，即所有阻塞者都已落地的工单集合，前沿上的每张工单同时开跑。这与逐张串行处理的本质区别在于：前沿随合并事件动态推进，一张工单完成即可能解锁新的工单，编排器立即捕获新并发。目标态是整份规格落在一条**集成分支**上，每张工单按追踪系统的关闭约定被解决。

Sources: [SKILL.md](skills/engineering/implement-spec/SKILL.md#L13-L15), [SKILL.md](skills/engineering/implement-spec/SKILL.md#L19), [implement-spec.md](docs/engineering/implement-spec.md#L3-L5)

```mermaid
flowchart TB
    subgraph 初始前沿 F0
        A["工单 A"]:::ready
        B["工单 B"]:::ready
    end
    subgraph 第一波合并后 F1
        C["工单 C"]:::ready
    end
    subgraph 全部合并 F2
        D["工单 D"]:::ready
    end
    A --> C
    B --> C
    A --> D
    C --> D
    classDef ready fill:#90EE90,stroke:#333
```

图解：阻塞边为 A→C、B→C、A→D、C→D。t0 时刻前沿为 {A, B}，两者并行；A 合并后 D 解锁进入前沿，B 合并后 C 解锁；C 合并后 D 的最后一个阻塞者落地。编排器在每次前沿变化时（第 6 步）派发新的实现者，实现"最后一阻塞者落地即开工"。

Sources: [SKILL.md](skills/engineering/implement-spec/SKILL.md#L29-L33), [implement-spec.md](docs/engineering/implement-spec.md#L72-L76)

编排器调度三类子代理，通信纪律是**稀疏沟通**：只传递上下文指针（规格、工单、共享探索笔记、先前 commit 的引用），不复述指针已可达的信息。这使每个子代理的提示保持精简，为编排器自身上下文留出余量，也让所有实现者能共享探索产物。

| 子代理 | 职责 | 关键约束 |
| --- | --- | --- |
| exploration（可选） | 预研工单要求的代码库文件或外部文档 | 必须能写文件，笔记存到仓库外的目录，供全部后续子代理访问 |
| implementer ×N | 在自己的 worktree 与分支上实现单张工单 | 确认 worktree 基于集成分支（否则重置）、调 `tdd` 构建、报告完成前先合并集成分支顶端 |
| merger | 将完成的实现者工作合并进集成分支 | 单张工单完成即触发一次合并 |

Sources: [SKILL.md](skills/engineering/implement-spec/SKILL.md#L17-L19), [SKILL.md](skills/engineering/implement-spec/SKILL.md#L23-L31), [implement-spec.md](docs/engineering/implement-spec.md#L24-L34)

九步生命周期按依赖关系可归并为四个阶段：**准备**（读规格与工单理解任务图、可选探索子代理、建集成分支）、**并行构建**（实现者在各自 worktree 中跑 `tdd`，完成即由合并者汇入集成分支，前沿变化则派发更多实现者）、**终点审查**（全部工单完成后在集成分支上调 `code-review`，整改由单个实现者子代理一次性完成）、**收尾**（有 draft PR 则标记 ready，否则按追踪系统约定解决各工单并报告分支；最后清理全部 worktree）。draft PR 的时机也有精确规定：若追踪系统通过 PR 关闭工作或用户要求，则在第一次合并之后才创建（领先 main 零提交的分支开不了 PR），并标记为关闭该规格与工单。

Sources: [SKILL.md](skills/engineering/implement-spec/SKILL.md#L21-L39), [SKILL.md](skills/engineering/implement-spec/SKILL.md#L27), [implement-spec.md](docs/engineering/implement-spec.md#L32)

## 并行正确性：worktree 与 fast-forward 契约

每个实现者与集成分支之间存在一条三步契约，其设计目标是让合并成为**fast-forward** 而非冲突解决：开工前确认 worktree 基于集成分支顶端（否则重置到它）、用 `tdd` 逐红绿片构建工单、报告完成前把集成分支顶端合并进自己的分支。契约保证实现者的分支永远是集成分支的超集，合并者落地时无需解冲突。文档将"合并全是 fast-forward"列为运行健康的判据之一。

Sources: [implement-spec.md](docs/engineering/implement-spec.md#L26-L34), [implement-spec.md](docs/engineering/implement-spec.md#L75)

```mermaid
sequenceDiagram
    participant O as 编排器
    participant E as exploration
    participant I1 as implementer 1
    participant I2 as implementer 2
    participant M as merger
    O->>E: 探索任务（可选）
    E-->>O: 笔记指针（仓库外目录）
    par 前沿并发
        O->>I1: 指针：规格 + 工单A（worktree）
        O->>I2: 指针：规格 + 工单B（worktree）
        I1->>I1: Skill: tdd 红绿循环
        I2->>I2: Skill: tdd 红绿循环
        I1->>M: 合并集成分支顶端 → 报告完成
        I2->>M: 合并集成分支顶端 → 报告完成
    end
    M->>O: A、B 汇入集成分支（fast-forward）
    O->>O: 前沿推进 → 派发工单 C、D
    O->>O: 全部完成 → code-review（集成分支）→ 修整改 → 收尾
```

Sources: [SKILL.md](skills/engineering/implement-spec/SKILL.md#L17-L39), [implement-spec.md](docs/engineering/implement-spec.md#L34)

## 已知陷阱与对策

两份文档的问答区沉淀了大量实战故障模式，以下按"单工单"与"编排"两个层面归并。共同的主题是：`code-review` 以整份规格为基准比较代码，因此它只在"所有工单都已落地"这一个时点上才有意义；任何提前触发都会把未构建的工单误读为失败，触发无休止的修复循环。

| 陷阱 | 层面 | 根因 | 对策 |
| --- | --- | --- | --- |
| code-review 称看不到改动 | implement | 审查基于 `git diff <fixed-point>...HEAD`，不含暂存与工作区改动，而 implement 在提交前审查 | 先提交再审查，或在全新会话中针对固定点跑 code-review |
| 运行结束工单仍开启 | implement | 设计如此，无收尾步骤 | 手动关闭，或由上游流程处理 |
| 审查修复循环跑数小时 | implement-spec | code-review 在终点之外运行 | 只允许它出现在全部工单落地之后 |
| 实现者不继承 tdd 指令 | implement-spec | 历史缺陷，子代理不继承会话指令 | 已修复：每个实现者显式调 `tdd` |
| 并行实现者碰撞同一文件 | implement-spec | worktree 只是把冲突推迟到合并时，阻塞边是对文件归属的猜测 | 上游写阻塞边时更精确，接受合并期解冲突 |
| 被阻塞工单迟迟不开工 | implement-spec | GitHub 的 blocked-by 计数只在阻塞者关闭时下降，而工单常在 PR 合并时才关闭 | 让编排器自行跟踪前沿，不以追踪系统为运行中实时信源 |
| worktree 内关键测试被跳过却报绿 | implement-spec | worktree 只含 git 跟踪的文件，读 gitignored 夹具、本地数据库或凭据的测试会静默跳过 | 该类工单改在主 checkout 中运行 |
| `/implement #2` 做了无关工作 | implement | 引用被解析到上下文中的其他编号清单 | 已修复：运行前从追踪系统拉取并陈述标题，歧义即询问 |

Sources: [implement.md](docs/engineering/implement.md#L51-L75), [implement-spec.md](docs/engineering/implement-spec.md#L46-L68)

## 在主链中的位置与阅读路径

两个技能都是主链 `grill-with-docs → to-spec → to-tickets → implement → code-review → retro` 与其并行变体 `... → to-tickets → implement-spec → retro` 中的构建步骤。`implement-spec` 实质上是"逐张运行 implement"的并行替代品，其存在动机来自用户诉求：不想在一个规格被拆分后，逐个开新会话逐张指派工单。上游 [to-tickets](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu) 声明阻塞边并产出适合单上下文窗口的纵向切片工单，下游 [code-review 与 pr](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai) 提供规格对照审查，[tdd](14-tdd-hong-lu-xun-huan-jie-feng-yue-ding-yu-ce-shi-fan-mo-shi) 则是两个技能共同驱动的红绿引擎。

Sources: [implement.md](docs/engineering/implement.md#L85-L97), [implement-spec.md](docs/engineering/implement-spec.md#L78-L86), [implement-spec.md](docs/engineering/implement-spec.md#L38-L40)

不确定自己处于哪条流程时，[ask-matt](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu) 是覆盖全部技能集的路由器。接下来建议按工作重心分流：要理解工单图与阻塞边如何生成，读 [to-spec 与 to-tickets](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu)；要深入红绿循环与接缝约定，读 [tdd](14-tdd-hong-lu-xun-huan-jie-feng-yue-ding-yu-ce-shi-fan-mo-shi)；要理解终点审查如何同时核对标准与规格，读 [code-review 与 pr](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai)。