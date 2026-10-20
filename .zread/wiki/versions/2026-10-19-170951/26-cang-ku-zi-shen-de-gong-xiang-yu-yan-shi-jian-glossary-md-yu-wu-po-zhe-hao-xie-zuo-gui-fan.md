一个教授"共享语言"与"为代理写作"的技能仓库，最好的教材是它自己。本页解剖这个仓库的**两项自我实践**：根目录的 [GLOSSARY.md](GLOSSARY.md#L1-L4) 如何为仓库自己的领域立词、裁决歧义并随决策演进；以及 `CLAUDE.md` 中那条覆盖全仓行文的**无破折号规范**如何从一次全仓清扫演变为持久的写作纪律。理解这两件事，你就理解了一个 AI 协作仓库如何把自己也当作"被代理读写的一等公民"来治理。

Sources: [GLOSSARY.md](GLOSSARY.md#L1-L4), [CLAUDE.md](CLAUDE.md#L25-L26)

## 共享语言：仓库为自己的领域立的四个词

打开根目录的 [GLOSSARY.md](GLOSSARY.md#L1-L4)，它的开头就遵循了自己规定的格式：一级标题是上下文名（`Matt Pocock Skills`），紧跟一两句话说明这个上下文是什么、为何存在。真正的词汇表在 `## Language` 小节，目前收录了四个术语：**Issue tracker**、**Issue**、**Decision ticket**、**Triage role**。每个条目都是同一个三段式：加粗术语、一到两句"它是什么"的定义、以及 `_Avoid_` 列表点出被否决的同义词。比如 **Issue tracker** 的定义是"承载仓库 issue 的工具：GitHub Issues、Linear、本地 `.scratch/` markdown 约定或类似物"，并明确拒用 *backlog manager*、*backlog backend* 这两个旧称。

Sources: [GLOSSARY.md](GLOSSARY.md#L5-L19)

这份词汇表不是凭空写的格式，而是逐条复刻了 `domain-modeling` 技能自带的 [GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L25-L31) 四条规则：**Be opinionated**（同一概念有多个词时，选出最好的一个，其余列入 `_Avoid_`）、**Keep definitions tight**（一到两句，定义"是什么"而非"做什么"）、**只收本项目上下文特有的术语**（通用编程概念不收）、**自然成簇时用子标题分组**。仓库自己的 GLOSSARY.md 用 `## Relationships` 小节记录术语间关系（"一个 Issue tracker 持有多个 Issue"、"一个 Issue 同一时刻携带一个 Triage role"），再用 `## Flagged ambiguities` 记录已裁决的歧义："backlog"曾经既指 issue 的宿主工具又指其中的一堆工作，裁决后工具叫 **Issue tracker**，"backlog"不再是领域词。

Sources: [GLOSSARY.md](GLOSSARY.md#L21-L30), [GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L25-L31)

对初学者而言，最容易忽略的是"仓库自己就是单上下文仓库的实例"这一点。[GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L32-L40) 规定：多数仓库只需根目录一个 `GLOSSARY.md`；只有多上下文（比如 monorepo 里的 ordering 与 billing 两个领域）才需要 `GLOSSARY-MAP.md` 索引到各上下文。本仓库没有 `GLOSSARY-MAP.md`，这正是"技能推断结构"规则在自身上的应用。而词汇的写入时机也有纪律：[domain-modeling 的 SKILL.md](skills/engineering/domain-modeling/SKILL.md#L60-L64) 要求**术语敲定的当下就内联更新**，不许攒批，且"GLOSSARY.md 应当完全不含实现细节，它只是词汇表，别无其他"。

Sources: [GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L32-L40), [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L60-L64)

下图画出了这套共享语言的流动方式：词汇从会话与决策中产生，经过质询与裁决，当场落入 GLOSSARY.md，再反向流出到每一个技能与文档，让全仓说同一种话。

```mermaid
flowchart LR
    A["会话或决策中出现新词"] --> B{"与 GLOSSARY.md 冲突或含糊?"}
    B -- "冲突" --> C["当场质询: 你指的是哪个意思?"]
    B -- "模糊" --> D["提出规范术语并给出边界"]
    C --> E["术语敲定"]
    D --> E
    E --> F["立即写入 GLOSSARY.md"]
    F --> G["Language 条目 + _Avoid_ 拒用词"]
    G --> H["各技能、文档、README 统一引用同一词"]
    H -.-> B
```

## 词汇是活的：git 历史就是裁决记录

静态结构只是表象，这套实践的精髓在于词汇**随决策演进**。对 `GLOSSARY.md`/`CONTEXT.md` 追溯 `git log`，能看到一条清晰的裁决轨迹：`179a14e` 完成了"backlog 换成 issue tracker"的换词（与 Flagged ambiguities 里的记载一一对应）；`7d694b7` 把 wayfinder 的工作单元命名为 **Decision ticket**。后者的来龙去脉记录在 [CHANGELOG.md](CHANGELOG.md#L142-L146)：用户总把 wayfinder 的工单读成普通的*实施*工单，于是技能显式引入 **decision ticket** 一词并说明它特殊在哪，同时"词汇表把 **Decision ticket** 记为领域术语，使 `_Avoid_: ticket` 的指引不再与 wayfinder 对 ticket 一词的刻意使用相矛盾"。这就是共享语言的闭环：技能的行为变了，词汇表同步裁决，规范与用法不再打架。

Sources: [GLOSSARY.md](GLOSSARY.md#L15-L16), [CHANGELOG.md](CHANGELOG.md#L142-L146)

## 名字的演化：从 CONTEXT.md 到 GLOSSARY.md 的两步重命名

今天你看到的 `GLOSSARY.md` 曾经叫 `CONTEXT.md`，而这场改名本身就是一次值得复盘的工程实践。git 历史显示它分两步走：提交 `006a52b` 先**只改名仓库自己的根文件**（`CONTEXT.md => GLOSSARY.md`，纯重命名、零内容改动），提交信息特意澄清"这是 skills 仓库自己的领域词汇表，不是 domain-modeling 和 grill-with-docs 在用户仓库里读写的 CONTEXT.md 约定，那套约定原封不动"；四分钟后，提交 `d80fa0f` 才**重命名约定本身**：`CONTEXT.md`/`CONTEXT-MAP.md` 全部改为 `GLOSSARY.md`/`GLOSSARY-MAP.md`，`CONTEXT-FORMAT.md` 改为 `GLOSSARY-FORMAT.md`，重指 28 个文件里的十个技能、全部文档页、`.agents/` 笔记与顶层 README。

Sources: [GLOSSARY.md](GLOSSARY.md#L1-L4), [GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L1-L4)

这次重命名对"历史记录"的态度尤其值得学习：`d80fa0f` 的提交信息明确列出**刻意不动**的部分，`CHANGELOG.md` 与那个尚未发布的 CONTEXT.md 时代 changeset 都保留旧名，"它们是旧名下实际发布内容的历史记录"；连 README 里指向另一个仓库的固定链接也不改，因为那个文件在那个提交点就真的叫 CONTEXT.md。对用户的迁移通知则走标准发布通道：changeset `rename-context-to-glossary.md` 告知存量用户用 `git mv` 改名，"技能往后只认 GLOSSARY.md/GLOSSARY-MAP.md"，随 1.3.0 发布进入 [CHANGELOG.md](CHANGELOG.md#L31-L33)。改名不是悄悄进行的行为变更，而是有公告、有迁移指引、版本化的对外事件（发布流程详见 [范围治理与发布流程：SCOPE 门槛、.out-of-scope、changesets 与 CI](8-fan-wei-zhi-li-yu-fa-bu-liu-cheng-scope-men-jian-out-of-scope-changesets-yu-ci)）。

Sources: [CHANGELOG.md](CHANGELOG.md#L31-L33)

不过这次重命名也留下了一个诚实到可爱的瑕疵：对 [docs/engineering/domain-modeling.md](docs/engineering/domain-modeling.md#L57-L58) 的机械替换把一个常见问题改成了自相矛盾的句子，原文是"Why is it `CONTEXT.md` and not `GLOSSARY.md`?"（为什么叫 CONTEXT.md 而不是 GLOSSARY.md？），替换后两个名字变成了同一个词，问题失去了意义；同一页里"`GLOSSARY-MAP.md` 指向多个 `GLOSSARY.md` 比另一种读法自然"的对比句，也在替换后成了自己跟自己对比。这个残留至今还在文档页里，它就是"**重写，而非盲目字符替换**"这条原则最生动的反面教材：名字替换类改动必须逐处理解语义，否则会留下逻辑上不成立的句子。

Sources: [docs/engineering/domain-modeling.md](docs/engineering/domain-modeling.md#L57-L58)

```mermaid
flowchart TD
    subgraph L["共享语言的演化"]
        A1["backlog 一词两义"] --> A2["179a14e: 统一为 Issue tracker"]
        A3["wayfinder 工单被误读为实施单"] --> A4["7d694b7: 命名 Decision ticket"]
        A4 --> A5["006a52b: 仓库自己的根文件改名"]
        A5 --> A6["d80fa0f: 28 个文件重指整套约定"]
        A6 --> A7["changeset + CHANGELOG 1.3.0 公告迁移"]
    end
```

## 无破折号写作规范：一条可执行的行文纪律

第二项实践写在 [CLAUDE.md](CLAUDE.md#L25-L26) 第 25 行，原文只有两句话，却是一份完整的技术规范。第一句划定**适用范围**：本仓库的一切行文，包括 `SKILL.md` 文件、docs、`README.md`、`CHANGELOG.md`、ADR、changesets、代码注释，一律不使用 em dash（英文长破折号 `—`，U+2014）。第二句规定**修复手段与禁忌**：句子想用破折号时，按"句子实际想要什么"改写成逗号、冒号、句号、括号或连词之一；**永远不做盲目的字符替换**。这条规范不是审美偏好，它和 GLOSSARY.md 一样，是写给"将要在这个仓库里干活的代理"的接口约束：任何代理提交的行文都被它检验。

Sources: [CLAUDE.md](CLAUDE.md#L25-L26)

这条规则的诞生过程在 [CHANGELOG.md](CHANGELOG.md#L43-L45) 里有完整记录，是一个"先试点、再推广、然后立法"的三段式。最早是 `#879` 在 `grilling` 单个技能上做试点：把 `SKILL.md` 里的破折号换成冒号和分号，"让指令读起来是纯文本"。随后 `#905` 做全仓清扫：移除 docs、`SKILL.md`、ADR、`README.md`、脚本、JSON/YAML 元数据里的每一个破折号，"逐句手工重写为逗号、冒号、句号、括号或连词，而非机械替换字符"，并让 `CLAUDE.md`/`AGENTS.md` 写明不得再引入。本地仓库里对应的提交 `3216582` 触及 **99 个文件**，+1155/-1154 行，从 `CHANGELOG.md` 到 `scripts/link-skills.sh` 再到每个技能的模板文件，无一幸免。

Sources: [CHANGELOG.md](CHANGELOG.md#L43-L45)

```mermaid
flowchart TD
    B1["#879 试点: grilling 单技能去破折号"] --> B2["#905 清扫: 全仓 99 个文件 +1155/-1154"]
    B2 --> B3["#911 善后: 6 个技能的 YAML frontmatter 修复"]
    B3 --> B4["立法: CLAUDE.md 第 25 行, 不得再引入"]
```

清扫并非零代价，随后的 `#911` 恰好证明了"禁止盲目替换"为什么写进了规则。问题出在 YAML frontmatter（技能文件头部用 `---` 包围的元数据块）：有些技能的 `description` 字段值**没有加引号**，清扫把其中的 ` — ` 替换成 `: ` 之后，值里出现了"冒号加空格"，这在 YAML 里是非法的，于是 `skills.sh` 在发现阶段直接跳过了全部六个技能（`to-spec`、`code-review`、`setup-matt-pocock-skills`、`writing-fragments`、`writing-shape`、`wait-what`），它们无法被列出或安装。修复方式是给这些 `description` 加上引号。git 历史里的前后对比非常直观，`writing-shape` 的描述行从破折号版变成了含冒号的版本：

| 阶段 | `writing-shape` 的 description 行 | 状态 |
| --- | --- | --- |
| 清扫前 | `description: Writing, exploit — shape raw material into an article, paragraph by paragraph.` | 合法 YAML |
| 清扫后 | `description: Writing, exploit: shape raw material into an article, paragraph by paragraph.` | 非法（未加引号的冒号空格） |
| #911 修复后 | 值加引号，冒号保留 | 合法 YAML |

Sources: [CHANGELOG.md](CHANGELOG.md#L37-L40)

这场事故的教训被原样编码进了规则本身：**重写的依据是句子实际想要什么，而不是找一个长得像的字符顶替**；同时它也提醒你，行文规范类改动同样需要回归验证（YAML 是否还能解析、链接是否还通），规范落地不是改完字符就算完成。另一个细节是规范如何做到"对两个 harness 同时生效"：仓库根目录的 [AGENTS.md](AGENTS.md#L1-L1) 只有一行、共 9 个字节，内容就是 `CLAUDE.md`，它是 1.2.0 版引入的符号链接（"Add `AGENTS.md` as a symlink to `CLAUDE.md` so Codex reads the same repo instructions"），让 Claude Code 与 Codex 读到同一份仓库指令，规则只有一个事实来源。

Sources: [AGENTS.md](AGENTS.md#L1-L1), [CHANGELOG.md](CHANGELOG.md#L94-L96)

## 两条实践，一件事：给代理的仓库也要有接口规范

把两项实践并排看，会发现它们是同一种思想的两面。GLOSSARY.md 管的是**词**：全仓对核心概念只用一个词，歧义当场裁决并入档；无破折号规范管的是**句**：全仓行文保持一种可预期的节奏与风格。两者的规则来源都是仓库自己的 steering 文件（`CLAUDE.md` 与技能自带的 FORMAT 文件），执行机制都是"代理在每次读写时对照检查"，失败模式也同构：词汇表会被当 Scratch pad 撑爆，行文规范会被机械替换打穿 YAML。

| 维度 | GLOSSARY.md 共享语言 | 无破折号写作规范 |
| --- | --- | --- |
| 管什么 | 领域术语的命名与边界 | 行文标点的风格与一致性 |
| 规则来源 | `GLOSSARY-FORMAT.md`（格式与四条规则） | `CLAUDE.md` 第 25 行（范围、手段、禁忌） |
| 执行时机 | 术语敲定当下内联写入，不攒批 | 写作与改写时逐句重写，禁止盲替 |
| 演进方式 | git 裁决记录（换词、命名、歧义归档） | 试点、全仓清扫、立法三段式 |
| 已知失败模式 | 被塞进实现细节变成"运行中的 spec" | 机械替换破坏 YAML frontmatter |
| 服务对象 | 人类与代理共享同一套词汇 | 人类与代理共享同一种行文预期 |

Sources: [GLOSSARY-FORMAT.md](skills/engineering/domain-modeling/GLOSSARY-FORMAT.md#L25-L31), [CLAUDE.md](CLAUDE.md#L25-L26), [CHANGELOG.md](CHANGELOG.md#L37-L40)

这套实践还有一个配套件：写文档页时"使用技能的 leading words，让页面与技能说同一种语言"，并优先采用 AI Coding Dictionary 的房屋词汇。也就是说，共享语言不只活在词汇表里，还贯穿到每一篇人类读的文档页中；模板与发布约定属于 [文档页面模板：固定框架、绝对链接与发布约定](25-wen-dang-ye-mian-mo-ban-gu-ding-kuang-jia-jue-dui-lian-jie-yu-fa-bu-yue-ding) 的领域，此处只取它"页面与技能同语言"的这一条约定。至于"如何为代理写作"的完整方法论，则属于 [writing-for-agents：为代理而写的文档规范](24-writing-for-agents-wei-dai-li-er-xie-de-wen-dang-gui-fan)，本页只讲仓库对自己的应用。

Sources: [.agents/writing-docs.md](.agents/writing-docs.md#L76-L77)

## 想在自己的仓库复刻？三步就够

这两项实践的门槛都不高，初学者在一个下午就能搬走。第一步，给仓库建一份根目录 `GLOSSARY.md`：按"上下文名 + 一句话定位 + Language 条目（术语、一两句定义、`_Avoid_` 拒用词）"起步，只收本项目特有的概念，歧义出现时当场裁决并写进 Flagged ambiguities。第二步，把行文纪律写进你的 `CLAUDE.md`/`AGENTS.md`（记得让后者指向前者，保持单一事实来源），措辞学本仓库：写清适用范围、按语义重写的手段、以及明令禁止机械替换。第三步，把命名的变更当发布事件对待：用 changeset 公告、给存量用户迁移指引、不改写历史记录。如果你想让代理自动维护词汇表，可以直接安装本仓库的 `domain-modeling` 技能，它的动机与格式约束详见 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr)。

Sources: [GLOSSARY.md](GLOSSARY.md#L5-L19), [CLAUDE.md](CLAUDE.md#L25-L26), [SKILL.md](skills/engineering/domain-modeling/SKILL.md#L60-L64)

最后提供一个自指的注脚：你在本页读到的中文行文，同样遵守了它所讲述的纪律，全程未使用中文破折号，需要停顿与补充的地方一律改用冒号、逗号与括号，正如 `CLAUDE.md` 要求的"依句子实际所需"重写。读到这里，建议继续两页：想深入词汇表与 ADR 的分工，去看 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr)；想理解这些约定如何随版本发布对外公告，去看 [范围治理与发布流程：SCOPE 门槛、.out-of-scope、changesets 与 CI](8-fan-wei-zhi-li-yu-fa-bu-liu-cheng-scope-men-jian-out-of-scope-changesets-yu-ci)。