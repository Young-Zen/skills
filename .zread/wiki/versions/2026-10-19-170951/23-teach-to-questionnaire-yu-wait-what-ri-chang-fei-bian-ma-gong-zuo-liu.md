本页介绍 `productivity` 分类中的三个"纯用户调用"技能。它们不写代码、不碰工程主流程，分别解决三类日常问题：`teach` 解决"我要系统学会一件事"，`to-questionnaire` 解决"决定卡在一个只有别人知道答案的问题上"，`wait-what` 解决"代理刚才那段话我没听懂"。对初学者而言，这三个技能也是理解"技能可以多么轻量"的最佳样本：最小的 `wait-what` 全文只有 8 行。

Sources: [README.md](skills/productivity/README.md#L1-L13)

## 三个技能的共同设计立场

先解释两个前置概念。**frontmatter** 是每个 `SKILL.md` 开头用 `---` 包裹的元数据块，声明技能名称、描述和调用策略。**`disable-model-invocation: true`** 是其中最关键的一行：它禁止模型在对话中自行触发这个技能，只有你在输入框里敲 `/teach`、`/to-questionnaire` 或 `/wait-what` 时才会激活。仓库的分类 README 把这三个技能明确归入 "User-invoked" 组，并注明在 Codex 中对应 `policy.allow_implicit_invocation: false`。

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L1-L6)
Sources: [SKILL.md](skills/productivity/to-questionnaire/SKILL.md#L1-L5)
Sources: [SKILL.md](skills/productivity/wait-what/SKILL.md#L1-L8)
Sources: [README.md](skills/productivity/README.md#L3-L13)

三个技能都是**独立旁路工具**：不参与从想法到发布的工程链，不与 `implement`、`code-review` 等共享任何工件，各自在"你的知识"层面工作。下图展示了它们与工程主流程的关系（Mermaid 语法，若你的阅读环境不渲染则会显示为代码块，不影响理解）：

```mermaid
flowchart LR
    U["你（用户）"]
    subgraph P["productivity：只由用户调用"]
        T["/teach<br/>常设教学工作区"]
        Q["/to-questionnaire<br/>一次性问卷文档"]
        W["/wait-what<br/>重述刚才那条消息"]
    end
    subgraph E["engineering：工程主流程"]
        direction LR
        S["to-spec"] --> I["implement"] --> R["code-review"]
    end
    U -->|手动输入命令| P
    U -->|手动输入命令| E
    P -. "不产出工程工件，互不依赖" .-> E
```

Sources: [teach.md](docs/productivity/teach.md#L1-L11)
Sources: [to-questionnaire.md](docs/productivity/to-questionnaire.md#L75-L79)
Sources: [wait-what.md](docs/productivity/wait-what.md#L34-L37)

三者的分工可以压缩成一张表：

| 技能 | 触发方式 | 解决什么问题 | 产物 | 有状态吗 |
| --- | --- | --- | --- | --- |
| `teach` | `/teach` | 跨多个会话系统学习一个主题 | 一个教学工作区目录 | 有，状态存在目录里 |
| `to-questionnaire` | `/to-questionnaire` | 决定被"别人脑子里的答案"卡住 | `to-questionnaire-<slug>.md` | 无，一次性输出 |
| `wait-what` | `/wait-what` | 上一条消息没听懂 | 无文件，只是重述 | 无，改写当前对话 |

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L8-L20)
Sources: [SKILL.md](skills/productivity/to-questionnaire/SKILL.md#L7-L16)
Sources: [SKILL.md](skills/productivity/wait-what/SKILL.md#L1-L8)

## teach：把一个目录变成常设教学工作区

`teach` 的定义只有一句话：把你运行它的目录变成一个**教学工作区**，围绕一个主题跨多个会话持续授课。它的 frontmatter 里有一行 `argument-hint: "What would you like to learn about?"`，所以调用时可以直接带上主题。`SKILL.md` 开头即声明这是"有状态请求"，用户打算跨会话学习，而不是要一段即兴解释。

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L1-L8)

### 设计前提：参数化知识不可信

这个技能最重要的一条纪律写在哲学部分：**永远不要信任模型的参数化知识**。在 `RESOURCES.md` 填充完毕之前，代理的首要任务是寻找高质量、高可信的外部资源。每节课里必须遍布引用链接，任何论断都要有外部出处背书；每节课还要推荐一个"原始资料"让你自己去读。文档说得直白：仅凭技能本身的话，你无法保证它没在编造，但引用体系让核查变得便宜。

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L22-L32)
Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L91-L97)
Sources: [teach.md](docs/productivity/teach.md#L76-L83)

### 工作区布局

`teach` 产出的是一个目录而非单个文件，且假设一个工作区只服务一个使命。文档的部署建议是：用独立仓库最好，不要放进你正在开发的项目里。目录中的七个位置各司其职：

| 路径 | 作用 |
| --- | --- |
| `MISSION.md` | 学习的**原因**。其他一切文件都依赖它；缺失时代代理的第一件事是面试你直到补上 |
| `RESOURCES.md` | 审定过的教学资源清单，分 Knowledge 与 Wisdom（社区）两类 |
| `lessons/*.html` | 编号课程，教学的基本单位 |
| `reference/*.html` | 压缩的速查表、算法、词汇表，是你真正会反复回来的文档 |
| `learning-records/*.md` | ADR 风格的记录，写明你已被证实学会了什么，决定下一课教什么 |
| `assets/*` | 可复用组件，首个组件是共享样式表 |
| `NOTES.md` | 你的教学偏好便签 |

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L10-L20)
Sources: [teach.md](docs/productivity/teach.md#L22-L38)

一次典型的使用生命周期如下：

```mermaid
flowchart TD
    A["在专用目录输入 /teach"] --> B{"MISSION.md 存在？"}
    B -->|否| C["面试你：为什么学这个"]
    C --> D["写入 MISSION.md"]
    B -->|是| E["读取 learning-records 与 NOTES.md"]
    D --> E
    E --> F{"RESOURCES.md 已充实？"}
    F -->|否| G["检索高可信资源并记录"]
    F -->|是| H["在最近发展区内选定下一课"]
    G --> H
    H --> I["生成分节 HTML 课程 + reference 文档"]
    I --> J["你完成测验与练习"]
    J --> K["学习记录写入 learning-records/"]
    K --> L["新会话中说 next lesson 继续"]
    L --> E
```

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L71-L89)
Sources: [teach.md](docs/productivity/teach.md#L90-L98)

### 课程哲学：两种记忆，对难度的相反态度

`SKILL.md` 区分了两种学习成果：**流畅度（fluency）**是当下能回忆出来的感觉，读的时候像掌握了，一周后消失；**存储强度（storage strength）**才是长期保持，是真正的目标。围绕这个目标，技能对"难度"采取双重态度：**获取知识时，难度是敌人**，它会吃掉理解所需的工作记忆；**习得技能时，难度是工具**，费力的检索才能建立存储强度，手段包括检索练习、间隔与交错。第三种成果是**智慧（wisdom）**，它来自真实世界，所以遇到需要现实判断的问题时，代理先尝试回答，然后把你引向论坛、社群或线下课程去验证。

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L34-L45)
Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L97-L108)
Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L112-L120)

决定"下一课教什么"的机制是**使命（mission）**与**最近发展区（zone of proximal development）**的交集：每节课必须挂在使命上，否则课程会变得抽象、无从判断进度；难度要"刚好够"，依据是学习记录与使命。使命本身可以演进，但修改 `MISSION.md` 前必须先跟你确认，并把变更记入学习记录。

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L71-L89)

### 一节课长什么样

**课程（lesson）**是一个自包含的 HTML 文件，编号形如 `0001-<dash-case-name>.html`，短到一次坐姿内可完成，只教一个与使命紧绑的小目标。它必须美观（文档建议参考 Tufte 的排版）、带 HTML 锚点链接到兄弟课程和参考文档、推荐一个原始资料、并提醒你可以随时追问代理。与课程相对，**参考文档（reference）**承载你真正会反复查阅的压缩形态，例如语法表、流程图、词汇表；**组件（assets）**则是复用单元，复用是默认而非例外，任何第二节课可能用到的东西都不许内联。

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L47-L61)
Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L122-L136)
Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L63-L69)

测验题有一条专门的反作弊规则：每个选项的**词数必须完全相同**（可能的话连字符数也相同），正确答案的位置要在题目间轮换，不得通过格式或顺序泄露线索。这条规则有真实的修复史：早期版本在多个模型上被用户证实"正确答案总是第一个选项"，随后通过 changeset `teach-quiz-answer-position`（对应 issue #611）把位置轮换写入规范。

Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L110)
Sources: [teach-quiz-answer-position.md](.changeset/teach-quiz-answer-position.md#L1-L6)
Sources: [teach.md](docs/productivity/teach.md#L86-L90)

### 已知边界与历史修复

作为初学者，了解一个技能"不做什么"和"修过什么"同样重要。`teach` 没有入学评估步骤，会从使命和学习记录推断你的水平，所以第一次使用时它可能假设你已懂某些术语（这是最常见的真实抱怨）；它不调度间隔复习，没有 Anki 或日历集成，也没有明确的"结业标准"。历史上还有一个部署级修复：早期版本把工作区文件写进了技能自身目录 `~/.claude/skills`，后来通过 changeset `teach-workspace-root`（issue #377）修正为"写到运行 `/teach` 的那个目录"，`SKILL.md` 第 12 行现在明确规定只有 `*-FORMAT.md` 链接从技能文件夹解析，其余路径一律从工作目录解析。

Sources: [teach.md](docs/productivity/teach.md#L56-L98)
Sources: [teach-workspace-root.md](.changeset/teach-workspace-root.md#L1-L6)
Sources: [SKILL.md](skills/productivity/teach/SKILL.md#L12)

### 使用要点与成功判据

选择学习主题时，这个技能不限于代码：文档记录的真实用例包括韩语、钢琴、桌游设计、认证考试，甚至八到十岁的小孩用它做可打印的密室逃脱读物。验证它是否在正常工作的清单也很具体：空目录里它的第一反应是面试你而不是产课；`RESOURCES.md` 比课程先填满；每节课都能指出一个值得你自己去读的原始资料；在文件夹里开新会话说"next lesson"能续课而不是重启；你的判断类问题会被引向社区而非只得到一个答案。

Sources: [teach.md](docs/productivity/teach.md#L84-L98)

## to-questionnaire：把答不了的决定变成一份问卷

当你被一个决定卡住，而缺失的知识只存在于**另一个人的脑子里**（客户、领域专家、掌握业务规则的高管、不同团队的同事），`to-questionnaire` 把这个局面变成一份 Markdown 问卷：异步发给对方填，或开会时一起过。

Sources: [SKILL.md](skills/productivity/to-questionnaire/SKILL.md#L1-L7)

### 核心原则：质询发送方，而非主题

这个技能的设计精髓是一句话：**质询发送（send），而非质询主题（subject）**。既然你不懂主题才要写信给别人，围绕主题的访谈毫无意义；它只问你永远答得上来的两件事：**发给谁**（对方的角色、专业、与你的关系，这决定文档的语气和要携带多少背景），以及**你要拿回什么**（你无法独自解决的具体决定或事实清单）。问完这两轮就停，剩下的全是起草：把每个"需要拿回"的条目转化为瞄准"对方知道而你需要"这一空隙的问题。

Sources: [SKILL.md](skills/productivity/to-questionnaire/SKILL.md#L7-L16)
Sources: [to-questionnaire.md](docs/productivity/to-questionnaire.md#L22-L30)

```mermaid
flowchart TD
    A["输入 /to-questionnaire"] --> B["第一问：发给谁？<br/>角色 / 专业 / 与你的关系"]
    B --> C["第二问：你要拿回什么？<br/>列清具体决定或事实"]
    C --> D["按模板撰写问卷<br/>问题瞄准对方与你的知识差"]
    D --> E["写入 to-questionnaire-<slug>.md<br/>报告路径"]
    E --> F["交付由你完成<br/>贴工单 / Slack / 邮件 / 投屏共审"]
```

Sources: [SKILL.md](skills/productivity/to-questionnaire/SKILL.md#L12-L16)

### 问卷文档的固定形态

模板把文档定位为**发现式问卷（discovery questionnaire）**：你没上下文，对方有。形态上有一个隐含假设在支配所有细节：异步意味着**你可能只有一轮机会**。因此问题按最重要优先排序、按主题分组；每个问题只含一个想法、绝不复合；问题下方留答案占位符；只在可能被误读的问题下加一行"为什么这很重要"；明确许可对方回答"我不知道"，因为一个被标记的不确定性比一个读起来像事实的自信猜测有用得多；结尾固定一个兜底区"还有什么是我们没问但应该知道的"。

Sources: [SKILL.md](skills/productivity/to-questionnaire/SKILL.md#L18-L55)

### 三条明确不做的事

初学者容易对它产生三种过度期待，文档逐一否定了：**不做分支问卷**（按上一题答案跳过后续小节的设计被探索过但未采纳，输出是扁平的静态分组列表）；**不拆分多收件人**（第一步问的就是单数收件人，三个各持一部分答案的人就运行三次）；**不负责投递**（只写文件并报告路径，贴进工单、Slack 还是邮件由你决定）。

Sources: [to-questionnaire.md](docs/productivity/to-questionnaire.md#L44-L64)

### 与相邻技能的分界

选型的唯一维度是"答案在哪里"。它最常见的使用场景是：一场 grilling（质询访谈）因为某些问题不归你答而停滞，你在**同一会话**里运行 `/to-questionnaire` 把问题离线化，拿到答案后再回来继续质询。它不读取你的质询会话（没有摄取步骤），之所以能接得上，靠的是同一会话的上下文还在。

| 答案在…… | 应该用 |
| --- | --- |
| 你自己脑子里，只是没磨尖 | `grill-me` |
| 代码库里 | `grill-with-docs` |
| 别人脑子里 | `to-questionnaire` |
| 谁的脑子里都还没有，问题需要个东西来对着看 | `prototype` |

Sources: [to-questionnaire.md](docs/productivity/to-questionnaire.md#L7-L20)
Sources: [to-questionnaire.md](docs/productivity/to-questionnaire.md#L44-L73)

## wait-what：一条消息没听懂就喊停

这是整个仓库里最极端的技能样本：`SKILL.md` 全文 8 行，frontmatter 占 5 行，正文只有一段。文档明确说"三行正文是设计，不是没写完的草稿"，因为对抗冗长的技能通常死于自身变长：一个四百行的简洁技能依然让模型冗长，因为模型模仿的是指令的长度。正文的要求是：重述刚才那条内容，补上你缺的上下文，用 ASD-STE100 简明技术英语，并使用项目 `GLOSSARY.md` 里的统一语言（若仓库有多个词汇表，按 `GLOSSARY-MAP.md` 找到对应的那份）。

Sources: [SKILL.md](skills/productivity/wait-what/SKILL.md#L1-L8)
Sources: [wait-what.md](docs/productivity/wait-what.md#L1-L5)

### 名字即机制

为什么是"wait-what"而不是"be concise"？因为流行的简洁指令（`/tldr`、`/no-fluff`）命名的都是**输出**，模型会服从地删词，结果更短但没更清楚，反而把你丢得更远。**wait** 命名的是**你的状态**：你在这里停止了理解。它一次性要求两件事：更少的词，**加上**你缺失的前提。另一个细节在宾语上：技能说的是重述"that"（那件事）而非"上一条消息"，因为让你掉队的往往不止一个段落，由代理自己判断要回溯多远。

Sources: [wait-what.md](docs/productivity/wait-what.md#L13-L19)
Sources: [wait-what.md](docs/productivity/wait-what.md#L7-L11)

### 接入你已有的共享语言

这个技能单靠自己不完整，它复用你项目里已有的两样东西：全局 `CLAUDE.md` 的措辞惯例与 `GLOSSARY.md` 的领域名词，让项目术语替换掉代理自造的行话。没有 `GLOSSARY.md` 也能用，只是丢失领域词汇这一半。它的成功判据因此写成对照式：重述应该**更短且更清楚**，而不是更短且更硬；应该补上你缺失的前提，而不只是删词；可以连续用两次而不退化成电报体。

Sources: [wait-what.md](docs/productivity/wait-what.md#L21-L32)

注意适用边界：`wait-what` 是**事后修复**单条消息，真正治本的是在协作前就约定共享语言（由质询加词汇表完成，见 [grill-me 与 grill-with-docs：无状态与有状态质询](10-grill-me-yu-grill-with-docs-wu-zhuang-tai-yu-you-zhuang-tai-zhi-xun) 与 [domain-modeling：构建 GLOSSARY.md 词汇表与 ADR](11-domain-modeling-gou-jian-glossary-md-ci-hui-biao-yu-adr)）。但它可以在任何对话、任何其他技能内部使用，这也是"只由用户调用"设计的意义：只有你自己知道你从哪里开始没跟上。

Sources: [wait-what.md](docs/productivity/wait-what.md#L34-L37)

## 选型速查

最后把三者放进一张决策表。判断顺序建议是：先问"我是不是没听懂"（用 `wait-what` 修复对话），再问"是不是被别人的知识卡住"（用 `to-questionnaire` 离线取答案），最后问"是不是要系统学一个主题"（用 `teach` 开工作区）：

| 情境 | 用哪个 | 为什么 |
| --- | --- | --- |
| 代理这段话没听懂，会话还要继续 | `wait-what` | 零成本修复当前对话，接入既有词汇表 |
| 质询停滞，问题不归我答 | `to-questionnaire` | 同会话调用，把问题打包给唯一知情者 |
| 学习本身就是项目，要跨周推进 | `teach` | 目录级状态积累，课程与学习记录复利 |
| 只是想顺手问一个概念 | 都不用 | 直接在当前会话里问即可 |

Sources: [teach.md](docs/productivity/teach.md#L13-L20)
Sources: [wait-what.md](docs/productivity/wait-what.md#L7-L11)

三个技能都刻意保持"旁路"身份：不与工程链共享工件，所以你可以放心在任何阶段插入它们而不污染项目状态。想继续深入，建议的阅读路径是：先看 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie) 理解 `disable-model-invocation` 的完整机制，再看 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen) 理解 `to-questionnaire` 所接续的质询体系；若你在质询中遇到不懂的概念需要离线学习，`handoff` 与 `teach` 的组合在 [handoff 与阶段边界：五选项上下文卫生决策](22-handoff-yu-jie-duan-bian-jie-wu-xuan-xiang-shang-xia-wen-wei-sheng-jue-ce) 中有完整说明；想了解这些 `SKILL.md` 是如何被写出来的，请转到 [writing-for-agents：为代理而写的文档规范](24-writing-for-agents-wei-dai-li-er-xie-de-wen-dang-gui-fan)。