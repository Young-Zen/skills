本页解释这个技能仓库中技能与技能之间"如何互相调用、依赖如何表达"的完整约定。所有规则收敛为一条核心不变量：技能只能通过显式点名 Skill tool 来调用**模型调用**技能，而任何技能永远无法触达**用户调用**技能；依赖的强制性则由硬依赖指针与软依赖散文两级表达。全部规则沉淀在 [.agents/invocation.md](.agents/invocation.md) 与 ADR 0001 中，并由各技能的 SKILL.md 落实为可检索的调用点。

## 第一条轴线：可达性由谁决定

每个 `SKILL.md` 都是一个技能，而唯一把它们分开的轴是**调用权**：谁能触达它。**用户调用** 技能只能由人类键入名字触发，要求在 frontmatter 中设置 `disable-model-invocation: true`，并在 Codex 一侧的 `agents/openai.yaml` 中配对 `policy.allow_implicit_invocation: false`；其 `description` 是面向人类的单行摘要。**模型调用** 技能是默认形态：省略上述两处标记，`description` 面向模型并保留丰富的触发短语，让自动调用能够命中。
Sources: [invocation.md](.agents/invocation.md#L3-L8)

这条轴之所以重要，是因为它直接决定依赖图的形状：每个 harness 各自把用户调用技能从模型的可达集合中剔除，因此"除了人类，没有别的技能能触发它"。由此得到本页的关键不变量：**用户调用技能可以调用模型调用技能，但永远无法触达另一个用户调用技能**。
Sources: [invocation.md](.agents/invocation.md#L8)

双 harness 的配置与描述取向可以压缩为一张对照表。值得注意的是，两种形态共享同一个 `agents/openai.yaml` 文件：它总是携带 `interface.display_name` 与 `interface.short_description` 供技能选择器使用，只有用户调用技能才额外携带 policy 块（对比 [ask-matt 的 yaml](skills/engineering/ask-matt/agents/openai.yaml#L1-L6) 与 [domain-modeling 的 yaml](skills/engineering/domain-modeling/agents/openai.yaml#L1-L4)）。

| 维度 | 用户调用 | 模型调用 |
|---|---|---|
| Claude Code 标记 | `disable-model-invocation: true` | 省略该字段 |
| Codex 标记 | `policy.allow_implicit_invocation: false` | 省略 `policy` 块 |
| `description` 面向 | 人类浏览者的单行摘要 | 模型，保留 "Use when…" 触发短语 |
| 谁能触达 | 仅人类键入名字 | 模型自动命中，或人类点名 |
| engineering 桶示例 | `ask-matt`、`to-spec`、`implement-spec`、`triage` | `grilling`、`domain-modeling`、`tdd`、`code-review` |

Sources: [invocation.md](.agents/invocation.md#L5-L10)

两种描述风格在同一仓库中形成清晰对比：用户调用的 [to-spec](skills/engineering/to-spec/SKILL.md#L1-L5) 写的是"把当前对话变成规格并发布到追踪器"这种给人读的摘要；模型调用的 [grilling](skills/productivity/grilling/SKILL.md#L1-L4) 则写"Use when the user wants to stress-test their thinking"这种给模型匹配的触发语言。桶级 `README.md` 与顶层 `README.md` 也按 User-invoked / Model-invoked 两组重新罗列条目，engineering 桶的分组见 [README.md](skills/engineering/README.md#L5-L21)。
Sources: [invocation.md](.agents/invocation.md#L12)

用一张图固定这条可达性不变量：实线是允许的通路，虚线是被 harness 在结构上禁止的通路。

```mermaid
flowchart LR
    U(["人类用户"])
    M(["模型"])
    subgraph UVG["用户调用技能（人类专属入口）"]
        A["技能 A（如 to-spec）"]
        B["技能 B（如 setup-matt-pocock-skills）"]
    end
    subgraph MVG["模型调用技能（默认形态）"]
        C["grilling / tdd / code-review / research 等"]
    end
    T(["Skill tool"])

    U -->|"键入名字"| A
    U -->|"键入名字"| C
    M -->|"触发短语自动命中"| C
    A -->|"显式指令"| T
    M -->|"显式指令"| T
    T -->|"单次单技能"| C
    A -. "禁止：永不可达" .-> B
```

调用形态的完整语义（用户如何点名、模型如何自动命中）在上一页 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie) 中已展开，本页聚焦它对**技能间依赖**的推论。

## 依赖的表达式：为什么必须是 "Call the Skill tool"

仓库禁止三种弱表达，只承认一种强表达。依赖必须写成对 Skill tool 的显式点名指令（`Call the Skill tool with "grilling"`），而不是 `../other-skill/FILE.md` 式的深层文件交叉引用，也不是留给模型自行解释的裸 `/skill` 风格提及。**点名工具才是触发它的东西**：前两种写法都只是文本，模型没有被告知"现在去运行那个技能"。
Sources: [invocation.md](.agents/invocation.md#L14-L16)

这个约定只约束**操作性**指令，即技能自身步骤中"让代理现在就去运行另一个技能"的那部分。路由散文不在约束范围内：`ask-matt` 与各桶 `README.md` 只是向人类罗列技能名供挑选，没有触发任何东西，所以它们继续把 `/skill` 风格的名字当纯标签使用（通读 [ask-matt/SKILL.md](skills/engineering/ask-matt/SKILL.md#L13-L33) 可以看到满篇 `/to-spec`、`/tdd` 式的标签，且没有任何一处 Skill tool 指令）。
Sources: [invocation.md](.agents/invocation.md#L18)

第三条规则处理多目标步骤：Skill tool **一次只接受一个技能**，需要两个技能的步骤是两次调用，而不是一次带两个名字的调用。因此规定的措辞是 `Call the Skill tool twice, for "grilling" and "domain-modeling"`，而不是会被读成单次双参调用的 "call it with X and Y"。最极端的示范是 [grill-with-docs](skills/engineering/grill-with-docs/SKILL.md#L7)：它的整个技能体只有一行，就是这条 twice 指令。
Sources: [invocation.md](.agents/invocation.md#L20)

把三种写法放在一起对比，就能看出仓库对"歧义空间"的清除逻辑：

| 写法 | 例子 | 结果 |
|---|---|---|
| 深层文件引用（禁止） | 读 `../grilling/SKILL.md` 再照做 | 只是读文件，未触发技能运行时 |
| 裸斜杠提及（禁止） | "use `/grilling`" | 留给模型解释，可能不触发 |
| 单调用双名（禁止） | "call it with X and Y" | 被读成一次调用，签名不符 |
| 显式点名（规范） | `Call the Skill tool twice, for "grilling" and "domain-modeling"` | 确定触发、次数明确 |

Sources: [invocation.md](.agents/invocation.md#L16-L20)

## 不变量的推论：当被依赖方是用户调用技能时

整条约定只在被点名技能是**模型调用**技能时成立。根据上文的不变量，用户调用技能不可能以任何方式被其他技能触达，包括在 Skill tool 中点名它。那么当一个步骤的前置条件恰好是用户调用技能（例如 `setup-matt-pocock-skills`）时，技能该怎么办？仓库的答案是：把指针抛回给人类，以斜杠命令的形式让**人**去运行它。
Sources: [invocation.md](.agents/invocation.md#L22)

`setup-matt-pocock-skills` 本身是用户调用技能（带 `disable-model-invocation: true` 标记），它在 [ask-matt 的 Precondition 一节](skills/engineering/ask-matt/SKILL.md#L95-L97) 被声明为所有工程流程的一次性前置。依赖它的三个技能因此在文中安放了同款一行指针："issue tracker 和 triage 标签词汇应该已经提供给你；如果没有，告诉用户运行 `/setup-matt-pocock-skills`"，见 [to-spec](skills/engineering/to-spec/SKILL.md#L9)、[to-tickets](skills/engineering/to-tickets/SKILL.md#L11) 与 [implement-spec](skills/engineering/implement-spec/SKILL.md#L9)。注意措辞的主语：是"告诉用户"，不是"替用户调用"，这正是不变量在文本层的投影。
Sources: [to-spec/SKILL.md](skills/engineering/to-spec/SKILL.md#L9)

依赖的强制性并不都一样。ADR 0001 把依赖 per-repo 配置（issue tracker、triage 标签词汇、领域文档布局）的技能切成两级，避免把 setup 指针"货物崇拜"进一切非承重位置：
Sources: [0001-explicit-setup-pointer-only-for-hard-dependencies.md](.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md#L3-L5)

| 类别 | 成员（ADR 所列） | 缺配置的后果 | 措辞策略 |
|---|---|---|---|
| 硬依赖 | `to-tickets`、`to-spec`、`triage` | 输出**错误**，而非模糊（必须发布到具体追踪器、应用具体标签串） | 显式一行指针："… should have been provided to you; run `/setup-matt-pocock-skills` if not" |
| 软依赖 | `diagnose`（仓库中即 `diagnosing-bugs`）、`tdd`、`improve-codebase-architecture` | 仍可工作，输出较钝 | 仅在散文中含糊指称 "the project's domain glossary" 与 "ADRs in the area you're touching" |

Sources: [0001-explicit-setup-pointer-only-for-hard-dependencies.md](.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md#L7-L8)

这个切分的收益是双重的：软依赖技能保持 token 轻量（不重复携带 setup 指针的文本开销），而硬依赖技能的指针在正确性关键的位置承重。ADR 明确把这条设计判据写成结论：**指针只放在它承重的地方**。
Sources: [0001-explicit-setup-pointer-only-for-hard-dependencies.md](.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md#L10)

## 边界判例：被动阅读不是调用

并不是每一次"用到别的技能的产物"都构成一次技能间调用。仓库为 `domain-modeling` 划了一条判例线：仅仅**读** `GLOSSARY.md` 取词汇，只是一行散文指针，不是 `domain-modeling` 技能；只有主动的建构纪律（质疑术语、设计边界场景、写 ADR、就地更新 `GLOSSARY.md`）才算调用它。
Sources: [invocation.md](.agents/invocation.md#L24-L26)

这条判例在技能文本中得到了镜像实现：[tdd](skills/engineering/tdd/SKILL.md#L26) 在接口形状本身存疑时，指令是 `call the Skill tool with "codebase-design" for the vocabulary`，并自我限定这是"a reference to consult, not a session to run"（供查阅的参照，不是要运行的会话）；[domain-modeling](skills/engineering/domain-modeling/SKILL.md#L8) 的正文同样自我声明"读词汇表不算本技能"。换言之，**词汇层的依赖走轻量指针，行为层的依赖才走 Skill tool**，[domain-modeling 的词汇角色](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr) 由被调方与调用方两侧共同守护。

## 调用点全景：谁调用谁

把散落在各 SKILL.md 中的 Skill tool 指令收集起来，依赖图呈现出一个规整的结构：所有编排方都是用户调用技能，所有被调方都是模型调用技能，没有一条边穿过不变量。

```mermaid
flowchart TB
    subgraph UG["用户调用技能（编排方）"]
        GWD["grill-with-docs"]
        IMP["implement"]
        ISP["implement-spec"]
        TRI["triage"]
        WF["wayfinder"]
        ICA["improve-codebase-architecture"]
        RET["retro"]
    end
    subgraph MG["模型调用技能（被调方）"]
        G["grilling"]
        DM["domain-modeling"]
        TDD["tdd"]
        CR["code-review"]
        RES["research"]
        PRO["prototype"]
        CD["codebase-design"]
        WFA["writing-for-agents"]
    end

    GWD -->|"两次调用"| G
    GWD -->|"两次调用"| DM
    IMP --> TDD
    IMP --> CR
    ISP -->|"实现者子代理内"| TDD
    ISP -->|"整合分支收尾"| CR
    TRI -->|"两次调用"| G
    TRI --> DM
    WF -->|"两次调用"| G
    WF --> DM
    WF --> RES
    WF --> PRO
    ICA --> G
    ICA --> DM
    ICA --> CD
    TDD -.->|"咨询而非会话"| CD
    RET --> WFA
```

每个调用点的原文措辞与语义角色如下表所示，全部可在对应文件行验证：

| 编排技能（用户调用） | 被调技能（模型调用） | 原文措辞摘录 | 语义角色 |
|---|---|---|---|
| grill-with-docs | grilling + domain-modeling | `Call the Skill tool twice, for "grilling" and "domain-modeling"` | 整个技能体即一次双调用路由 |
| implement | tdd；code-review | `Call the Skill tool with "tdd" where possible, at pre-agreed seams` / `call the Skill tool with "code-review"` | 执行循环与收尾审查 |
| implement-spec | tdd；code-review | `calls the Skill tool with "tdd"`（每个实现者子代理）；`call the Skill tool with "code-review"`（整合分支） | 并行子代理内构建 + 单次总审查 |
| triage | grilling + domain-modeling | `call the Skill tool twice`（按需质询工单） | 旁路介入，把粗糙请求磨成可执行 |
| wayfinder | research；prototype；grilling + domain-modeling | `Resolved by a subagent that calls the Skill tool with "research"` 等 | 迷雾消解手段按票据类型分发 |
| improve-codebase-architecture | codebase-design；grilling；domain-modeling | `Call the Skill tool with "codebase-design" for the architecture vocabulary` 等 | 词汇来源、决策走查、内联建模 |
| retro | writing-for-agents | `Call the Skill tool with "writing-for-agents" for the writing style guide` | 产出物的写作风格约束 |
| tdd（模型调用方自身） | codebase-design | `call the Skill tool with "codebase-design" for the vocabulary` | 词汇咨询，明示"非会话" |

Sources: [grill-with-docs/SKILL.md](skills/engineering/grill-with-docs/SKILL.md#L7)、[implement/SKILL.md](skills/engineering/implement/SKILL.md#L11-L15)、[implement-spec/SKILL.md](skills/engineering/implement-spec/SKILL.md#L29-L36)、[triage/SKILL.md](skills/engineering/triage/SKILL.md#L76)

上表引用的其余调用点分布于 [wayfinder/SKILL.md](skills/engineering/wayfinder/SKILL.md#L77-L124)、[improve-codebase-architecture/SKILL.md](skills/engineering/improve-codebase-architecture/SKILL.md#L13-L71)、[retro/SKILL.md](skills/engineering/retro/SKILL.md#L11) 与 [tdd/SKILL.md](skills/engineering/tdd/SKILL.md#L26)。

图中有两处值得单独指出。其一是 `implement-spec` 的调用发生在**子代理内部**：实现者子代理各自调用 `tdd` 构建票据，总审查只跑一次 `code-review`，这让"调用哪个技能"成为编排语义的一部分而非全局状态，详见 [implement 与 implement-spec 的编排对比](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai)。
Sources: [implement-spec/SKILL.md](skills/engineering/implement-spec/SKILL.md#L21-L29)

其二是 `retro → writing-for-agents` 这条边是不变量的活体验证：retro 是用户调用技能（[frontmatter 带 `disable-model-invocation: true`](skills/engineering/retro/SKILL.md#L1-L5)），而 writing-for-agents 在 productivity 桶的 Model-invoked 分组中（[README.md](skills/productivity/README.md#L15)，其 description 使用 "Use when creating or editing skills" 触发短语，见 [SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L1-L4)）。用户调用技能调用了模型调用技能，边完全落在不变量允许的一侧。
Sources: [retro/SKILL.md](skills/engineering/retro/SKILL.md#L11)

## 把约定串起来

现在可以把本页浓缩成三条可执行的审查规则：第一，任何技能步骤里出现的技能间依赖，必须是显式的 `Call the Skill tool with "<name>"`，多目标写成 `twice` 句式，一次一个名字；第二，被点名技能必须是模型调用技能，否则依赖只能以"告诉用户运行 `/xxx`"的斜杠指针形式落回人类，且仅当指针承重（硬依赖）时才安放；第三，词汇消费走散文指针，纪律执行才走 Skill tool。这三条规则与技能元数据形态一起，构成了仓库"技能如何组合"的完整契约，治理侧的发布约束见 [范围治理与发布流程：SCOPE 门槛、.out-of-scope、changesets 与 CI](8-fan-wei-zhi-li-yu-fa-bu-liu-cheng-scope-men-jian-out-of-scope-changesets-yu-ci)。
Sources: [invocation.md](.agents/invocation.md#L16-L22)

理解了调用契约之后，两条自然的前进方向：往下钻被调方的运行语义，从 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen) 与 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr) 开始，它们是依赖图中入度最高的两个节点；或者横向看最复杂的编排方，见 [wayfinder：决策地图、迷雾机制与多会话推进](19-wayfinder-jue-ce-di-tu-mi-wu-ji-zhi-yu-duo-hui-hua-tui-jin)，观察同一套调用规则如何在子代理并行场景中展开。