本页回答一个问题：一个"技能"在磁盘上长什么样。我们将逐层解剖技能目录的物理结构，说明 SKILL.md 中 frontmatter 每个字段的含义，解释 agents/openai.yaml 为何存在、以及它与 frontmatter 之间必须维持的同步关系，最后追踪这些元数据如何被各代理运行时读取。理解本页后，你就具备了读懂仓库中任何一个技能、甚至动手编写新技能的基础。调用方式的完整概念模型不在本页展开，请参阅 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。

## 一个技能就是一个目录

整个仓库的技能都放在 `skills/` 下的五个桶中：`engineering/`、`productivity/`、`misc/`、`in-progress/` 和 `deprecated/`，每个技能是桶下的一个子目录。目录内唯一必需的文件是 `SKILL.md`；每个技能还固定携带一个 `agents/openai.yaml`；除此之外可以有任意数量的"同伴文件"。以 wizard 技能为例，它的目录同时包含入口文件、一个供复用的 bash 模板、以及 Codex 元数据。

```text
skills/engineering/wizard/        ← 一个技能 = 一个目录
├── SKILL.md                      ← 必需：frontmatter + 指令正文
├── template.sh                   ← 可选：SKILL.md 按需引用的同伴文件
└── agents/
    └── openai.yaml               ← 固定位置：Codex 侧界面元数据
```

Sources: [CLAUDE.md](CLAUDE.md#L1-L7)、[skills/engineering/ask-matt/SKILL.md](skills/engineering/ask-matt/SKILL.md#L1-L98)

桶本身也有语义：`engineering/` 与 `productivity/` 是 **promoted 桶**，其中的技能会被打进 Claude Code 插件；`in-progress/` 是公开测试区，"public on purpose, feedback wanted, not shipped in the plugin"；`misc/` 保留但很少使用；`deprecated/` 已退役。桶的划分与 promoted 集合的完整讨论见 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he)。

Sources: [CLAUDE.md](CLAUDE.md#L1-L9)、[scripts/link-skills.sh](scripts/link-skills.sh#L17-L24)

## SKILL.md：唯一必需的入口文件

`SKILL.md` 由两部分组成：顶部的 **frontmatter** 和正文。frontmatter 是夹在两行 `---` 之间的 YAML 键值对，供代理运行时机器读取；正文是 Markdown 写的指令，供模型在技能被触发后执行。以下是 ask-matt 的完整 frontmatter，只有四个键中的三个：

```yaml
---
name: ask-matt
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---
```

Sources: [skills/engineering/ask-matt/SKILL.md](skills/engineering/ask-matt/SKILL.md#L1-L5)

正文的组织遵循"渐进披露"：SKILL.md 只保留主干指令，细节材料放到同伴文件里，正文用相对链接指向它们，需要时才被读取。这种分层在仓库中随处可见：ask-matt 的正文末尾指向同目录的 PHASE-BOUNDARIES.md，writing-for-agents 开头指向 SKILL-MECHANICS.md，wizard 的正文声明所有共享的脚本库都住在 template.sh 里。目录中还可以出现更复杂的资产，例如 diagnosing-bugs 带有自己的 `scripts/` 子目录。

Sources: [skills/engineering/ask-matt/SKILL.md](skills/engineering/ask-matt/SKILL.md#L79)、[skills/productivity/writing-for-agents/SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L8)、[skills/engineering/wizard/SKILL.md](skills/engineering/wizard/SKILL.md#L8-L10)

这一分层不是随意的排版偏好，而是有文档支撑的设计纪律：writing-for-agents 技能（本仓库技能写作规范的权威来源，见 [writing-for-agents：为代理而写的文档规范](24-writing-for-agents-wei-dai-li-er-xie-de-wen-dang-gui-fan)）把内容分为"常驻上下文的材料"与"按指针才加载的材料"两种预算，SKILL.md 的正文属于前者，同伴文件属于后者。技能专属的拆分规则（frontmatter、调用方式选择、路由技能）被单独抽到 SKILL-MECHANICS.md，本身就是渐进披露的一次实践。

Sources: [skills/productivity/writing-for-agents/SKILL.md](skills/productivity/writing-for-agents/SKILL.md#L20-L39)、[skills/productivity/writing-for-agents/SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L1-L3)

## frontmatter 字段清单

对全部 38 个 SKILL.md 的扫描显示，本仓库实际使用的 frontmatter 字段只有五个。没有任何技能使用 `allowed-tools` 之类的权限字段，字段集保持得非常小。

| 字段 | 出现位置（示例） | 作用 |
| --- | --- | --- |
| `name` | 全部 38 个技能 | 技能名，与所在目录同名（如 `ask-matt`） |
| `description` | 全部 38 个技能 | 双重角色字段，详见下一节 |
| `disable-model-invocation` | 23 个技能（置为 `true`） | 关闭模型自主触发，只允许人类输入名字调用 |
| `argument-hint` | handoff、teach、claude-handoff、loop-me | 输入斜杠命令时向用户展示的参数提示 |
| `metadata.credits` | pr | 出处署名：来源技能、作者、组织、原始 URL |

Sources: [skills/engineering/ask-matt/SKILL.md](skills/engineering/ask-matt/SKILL.md#L1-L5)、[skills/productivity/handoff/SKILL.md](skills/productivity/handoff/SKILL.md#L1-L6)、[skills/engineering/pr/SKILL.md](skills/engineering/pr/SKILL.md#L1-L10)

两个较少见的字段值得各看一眼实例。`argument-hint` 是纯界面层的便利：handoff 用它提示你回答"下一个会话要用来做什么"，teach 用它提示"你想学什么"：

```yaml
---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---
```

Sources: [skills/productivity/handoff/SKILL.md](skills/productivity/handoff/SKILL.md#L1-L6)、[skills/productivity/teach/SKILL.md](skills/productivity/teach/SKILL.md#L1-L6)

`metadata.credits` 则记录技能的移植出处：pr 技能的 PR 正文模板移植自 Humanlayer 的 show-me 技能，署名信息完整保留在 frontmatter 里，正目录下另有 CREDITS.md。这属于仓库治理习惯，代理运行时并不消费它。

```yaml
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
```

Sources: [skills/engineering/pr/SKILL.md](skills/engineering/pr/SKILL.md#L1-L10)

## description：一个字段，两副面孔

`description` 是整个 frontmatter 中唯一有"双重身份"的字段，它的写法完全取决于技能处于调用轴的哪一侧。`.agents/invocation.md` 是这条规则的权威定义：每个 SKILL.md 要么是 **user-invoked（用户调用）**，要么是 **model-invoked（模型调用）**，没有中间态。

| | 模型调用（默认） | 用户调用 |
| --- | --- | --- |
| `description` 面向谁 | 模型 | 人类 |
| 典型写法 | 富含触发分支："Use when the user wants…, mentions…, asks for…"，可含负向触发 | 一句话摘要，触发列表被刻意删除 |
| 上下文代价 | 常驻模型上下文（context load），每一轮都占预算 | 零上下文，代价转为认知负担：你得自己记住它存在 |
| 能否被其他技能调用 | 能 | 不能，只有人类能触发 |

Sources: [.agents/invocation.md](.agents/invocation.md#L1-L13)、[skills/productivity/writing-for-agents/SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L5-L12)

对比两个真实样本，差异一目了然。tdd 是模型调用的，它的 description 写满了正向触发词（"Use when the user wants to build features or fix bugs test-first, mentions 'red-green-refactor', or wants integration tests"），模型据此判断何时自主取用；wizard 甚至写入了负向触发条件（"Don't invoke this for steps the agent can perform itself"），主动告诉模型哪些情况不该触发。而 grill-me 是用户调用的，description 只剩一句面向人类浏览者的摘要。

Sources: [skills/engineering/tdd/SKILL.md](skills/engineering/tdd/SKILL.md#L1-L4)、[skills/engineering/wizard/SKILL.md](skills/engineering/wizard/SKILL.md#L1-L4)、[skills/productivity/grill-me/SKILL.md](skills/productivity/grill-me/SKILL.md#L1-L5)

为什么模型调用的 description 代价这么高？SKILL-MECHANICS.md 给出了解释：description 是技能的"顶层上下文指针"，一旦存在就被强制常驻加载，用永久的上下文开销换取可发现性。因此仓库的选择标准是：只有当模型必须能自主触达它（或其他技能必须调用它）时，才保留模型调用。grilling 是一个很好的例子：它是被 grill-me 和 grill-with-docs 通过 Skill tool 显式调用的共享原语，所以必须保持模型可触达，尽管它的 description 只有一句简介加触发短语。技能间显式调用的完整规则见 [技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze)。

Sources: [skills/productivity/writing-for-agents/SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L9-L12)、[skills/productivity/grilling/SKILL.md](skills/productivity/grilling/SKILL.md#L1-L4)

## agents/openai.yaml：Codex 侧的界面元数据

每个技能目录里都有一个 `agents/openai.yaml`。`.agents/invocation.md` 明确了它的定位：这是 Codex 界面的元数据，包含技能选择器显示用的 `interface.display_name` 与 `interface.short_description`，以及用户调用技能所需的 `policy.allow_implicit_invocation: false`。

| 键 | 示例值（ask-matt） | 作用 |
| --- | --- | --- |
| `interface.display_name` | `"Ask Matt"` | 技能选择器中显示的人类可读名称 |
| `interface.short_description` | `"Find the right skill or workflow"` | 选择器中的一句话简介 |
| `policy.allow_implicit_invocation` | `false`（仅用户调用技能携带） | Codex 侧的"禁止模型隐式调用"开关 |

Sources: [.agents/invocation.md](.agents/invocation.md#L11-L13)、[skills/engineering/ask-matt/agents/openai.yaml](skills/engineering/ask-matt/agents/openai.yaml#L1-L6)

一个模型调用的技能（如 tdd、pr）的 openai.yaml 只有 `interface` 块，整个 `policy` 块都不出现：

```yaml
interface:
  display_name: "TDD"
  short_description: "Test-driven red-green-refactor"
```

Sources: [skills/engineering/tdd/agents/openai.yaml](skills/engineering/tdd/agents/openai.yaml#L1-L4)、[skills/engineering/pr/agents/openai.yaml](skills/engineering/pr/agents/openai.yaml#L1-L4)

注意这个文件位于 `agents/` 子目录而非技能根目录，这与 `link-skills.sh` 的注释相互印证：`~/.agents/skills` 是 "Codex and other Agent Skills-compatible harnesses" 的技能目录，`agents/openai.yaml` 服务于这一族代理。

Sources: [scripts/link-skills.sh](scripts/link-skills.sh#L7-L13)

## 同步不变式：一个开关，两处表达

本页最重要的规则由 CLAUDE.md 一句话写死："每个 SKILL.md 要么是用户调用的（`disable-model-invocation: true` 加上 `agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`，仅人类可触达），要么是模型调用的（模型或用户均可触达）"。`.agents/invocation.md` 补充了原因：每个代理排除用户调用技能的方式各不相同，因此两个文件必须同步，"a skill is user-invoked in both harnesses or neither"。

Sources: [CLAUDE.md](CLAUDE.md#L19-L20)、[.agents/invocation.md](.agents/invocation.md#L9-L13)

用图表达这个"一处决策、两处落笔"的关系：

```mermaid
flowchart TD
    Q{"这个技能由谁触发？"}
    Q -->|"只有人类输入名字"| U["用户调用 user-invoked"]
    Q -->|"模型可自主判断"| M["模型调用 model-invoked"]
    U --> U1["SKILL.md<br/>disable-model-invocation: true<br/>description 改为面向人类的一句话"]
    U --> U2["agents/openai.yaml<br/>policy.allow_implicit_invocation: false"]
    M --> M1["SKILL.md<br/>省略 disable-model-invocation<br/>description 写满触发分支"]
    M --> M2["agents/openai.yaml<br/>省略整个 policy 块"]
```

这张图有一个前提需要说明：Claude Code 与 Codex 是两套独立运行时，各自只认识自己格式的开关，所以同一个决策必须在两份文件里各表达一次，格式不同但语义严格等价。

这个不变式不是纸面要求。对全部 38 个技能的双重扫描显示，两个开关在每个桶中都精确地一一配对，无一例外：

| 桶 | 技能总数 | 用户调用 | 模型调用 |
| --- | --- | --- | --- |
| engineering | 20 | 11 | 9 |
| productivity | 7 | 5 | 2 |
| in-progress | 7 | 7 | 0 |
| misc | 4 | 0 | 4 |
| 合计 | 38 | 23 | 15 |

Sources: [CLAUDE.md](CLAUDE.md#L19-L20)、[skills/in-progress/loop-me/agents/openai.yaml](skills/in-progress/loop-me/agents/openai.yaml#L1-L6)

几个数字背后的模式也值得留意。in-progress 桶的七个技能全部是用户调用：它们处于公开测试期，作者希望反馈由明确输入命令的人给出。misc 桶的四个技能全部是模型调用。promoted 桶（engineering 加 productivity）则是混合的：11 加 5 共 16 个用户调用技能靠 ask-matt 这个路由技能串联，它是"一个用户调用技能为其余技能充当人类可记的索引"这一模式（router skill）的实例。

Sources: [skills/engineering/ask-matt/SKILL.md](skills/engineering/ask-matt/SKILL.md#L1-L5)、[skills/productivity/writing-for-agents/SKILL-MECHANICS.md](skills/productivity/writing-for-agents/SKILL-MECHANICS.md#L22-L23)

各桶的 README 也以调用类型作为一级分组，把每个技能列在 **User-invoked** 或 **Model-invoked** 标题之下，engineering 与 productivity 的 README 还在标题旁注明了两套开关的写法，相当于把本页的同步规则又复制了一份到人类读者的视野里。

Sources: [skills/engineering/README.md](skills/engineering/README.md#L5-L23)、[CLAUDE.md](CLAUDE.md#L13-L15)

## 元数据的消费链路：谁读取这些文件

理解格式之后，最后一块拼图是分发：这些文件如何到达代理运行时。仓库有两条并行的分发路径，SKILL.md 与 openai.yaml 在两条路径上都是一同被搬运的，区别在于到达后谁去读它们。

```mermaid
flowchart LR
    subgraph REPO["仓库"]
        S["skills/&lt;bucket&gt;/&lt;skill&gt;/<br/>SKILL.md + agents/openai.yaml"]
        P[".claude-plugin/plugin.json<br/>skills 数组：27 个 promoted 技能"]
    end
    subgraph DIST["分发"]
        INST["插件市场安装<br/>（Claude Code / Codex / Copilot / VS Code）"]
        LINK["scripts/link-skills.sh<br/>符号链接到 ~/.claude/skills 与 ~/.agents/skills"]
    end
    subgraph RUN["代理运行时读取"]
        CC["Claude Code：读 frontmatter<br/>（含 disable-model-invocation）"]
        CX["Codex：读 openai.yaml<br/>（选择器元数据 + policy）"]
    end
    S --> P --> INST --> CC
    INST --> CX
    S --> LINK --> CC
    LINK --> CX
```

Sources: [.claude-plugin/plugin.json](.claude-plugin/plugin.json#L21-L49)、[scripts/link-skills.sh](scripts/link-skills.sh#L7-L13)、[CLAUDE.md](CLAUDE.md#L11)

两条路径的要点如下。第一，插件路径：`.claude-plugin/plugin.json` 的 `skills` 数组以路径形式逐一列出 27 个 promoted 技能（engineering 的 20 个加 productivity 的 7 个），"the Claude Code plugin ships exactly the promoted set"；misc、in-progress、deprecated 中的技能因此天然被排除在插件之外。第二，开发者路径：维护者用的 `link-skills.sh` 把每个技能目录以符号链接（symlink，指向原目录的"快捷方式"）放进 `~/.claude/skills` 与 `~/.agents/skills`，于是 `git pull` 即等于技能更新；脚本同时跳过 `deprecated/` 与 `misc/`，但特意保留 `in-progress/` 的链接，因为公开反馈正是在本地安装环境里进行的。

Sources: [CLAUDE.md](CLAUDE.md#L1-L9)、[scripts/link-skills.sh](scripts/link-skills.sh#L7-L13)、[scripts/link-skills.sh](scripts/link-skills.sh#L17-L31)

面向最终用户的安装（插件市场、Copilot、VS Code、Gemini CLI、skills.sh 脚本）在 [快速开始：各代理安装与一次性初始化](2-kuai-su-ka-shi-ge-dai-li-an-zhuang-yu-ci-xing-chu-shi-hua) 中有完整步骤；插件版本号如何随 npm 版本发布同步、以及 promoted 集合的治理门槛，则属于 [范围治理与发布流程：SCOPE 门槛、.out-of-scope、changesets 与 CI](8-fan-wei-zhi-li-yu-fa-bu-liu-cheng-scope-men-jian-out-of-scope-changesets-yu-ci) 的内容。

Sources: [README.md](README.md#L25-L107)、[.agents/install-block.md](.agents/install-block.md#L1-L17)

## 小结

把本页收拢为四句话：技能是一个以 SKILL.md 为唯一必需文件的目录；frontmatter 只有五个字段在用，其中 description 的写法由技能在调用轴上的位置决定；agents/openai.yaml 把同一个调用决策翻译成 Codex 的格式，两处必须严格同步；这些文件经插件打包或符号链接两条路径进入各代理，由各代理读取自己认识的那些字段。掌握了这套物理形态，下一页的 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie) 将解释本页反复出现的"调用轴"在运行时究竟意味着什么，而 [技能间调用与依赖约定：Skill tool 显式调用规则](7-ji-neng-jian-diao-yong-yu-yi-lai-yue-ding-skill-tool-xian-shi-diao-yong-gui-ze) 会展开"用户调用技能不能被其他技能调用"这条不变式的推论。