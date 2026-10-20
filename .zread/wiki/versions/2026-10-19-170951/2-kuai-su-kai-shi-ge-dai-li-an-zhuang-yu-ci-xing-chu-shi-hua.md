本页面向第一次接触这套技能集的开发者，目标是让你在几分钟内完成两件事：**安装**（把技能装进你的 AI 编码代理，每个代理做一次）和**初始化**（在你的项目仓库里运行 `/setup-matt-pocock-skills`，每个仓库做一次）。安装解决"技能从哪里来、如何更新"；初始化解决"这套技能如何适配你当前这个仓库"。两步完成之后，你就可以开始使用 `/grill-me`、`/to-tickets`、`/tdd` 等技能了。

Sources: [README.md](README.md#L25-L107), [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L92-L94)

## 全景：两步上手架构

这套技能的交付被刻意拆成两个独立维度。**安装维度**作用于"代理"层面：无论你用 Claude Code、Codex、Copilot 还是其他代理，都有对应的安装入口，装完后代理就拥有全部技能。**初始化维度**作用于"仓库"层面：同一个代理切换到不同项目时，每个项目都需要各自的配置，因为"议题存在哪里、标签叫什么名字、领域文档放在哪"是每个仓库自己的事实。配置以可提交的 Markdown 文件形式存放在仓库内的 `docs/agents/` 目录，技能在运行时读取这些文件来决定行为，这正是这套技能不绑定 GitHub、也无需修改技能文件本身就能适配任何追踪器的原因。

Sources: [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L3-L5), [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L9-L15)

```mermaid
flowchart LR
    subgraph INSTALL["第一步：安装（每个代理一次）"]
        A1["管理式插件路线<br/>自动更新"]
        A2["skills.sh 复制路线<br/>手动更新"]
    end
    subgraph AGENT["你的 AI 代理"]
        S["promoted 技能集<br/>20 个工程技能 + 7 个生产力技能"]
    end
    subgraph INIT["第二步：一次性初始化（每个仓库一次）"]
        B["/setup-matt-pocock-skills"]
        C["docs/agents/issue-tracker.md"]
        D["docs/agents/triage-labels.md"]
        E["docs/agents/domain.md"]
        F["CLAUDE.md 或 AGENTS.md<br/>中的 ## Agent skills 块"]
    end
    G["日常技能调用<br/>/to-tickets、/triage、/tdd、/grill-me ..."]
    A1 --> S
    A2 --> S
    S --> B
    B --> C
    B --> D
    B --> E
    B --> F
    C --> G
    D --> G
    E --> G
```

上图有三条阅读线索值得记住：安装路线二选一（互斥，后文详述）；初始化的产物全部是仓库内的 Markdown 文件；下游技能不读配置之外的任何"魔法"，它们只是照着 `docs/agents/` 里的说明做事。

Sources: [README.md](README.md#L25-L27), [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L106-L114)

按照 Wiki 目录，读完本页后的推荐路径是：先看 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he) 理解"你到底装了什么"，再用 [ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu) 找到与你当前任务匹配的技能入口。

## 第一步：为你的代理安装技能

仓库把安装方式收敛为一份权威规范（`.agents/install-block.md`），README 与所有文档中的安装命令都逐字复制自它。规范的核心原则是：**管理式安装优先**，即优先展示无需用户执行命令就能自我更新的路线；只有当某个代理没有管理式安装时，才退回到 skills.sh 的"手动更新"路线。所有非 Claude Code 的管理式路线都从仓库自带的 marketplace（`.claude-plugin/marketplace.json`）安装，唯独 Claude Code 从官方市场 `claude-plugins-official` 安装。

Sources: [.agents/install-block.md](.agents/install-block.md#L3-L9), [CLAUDE.md](CLAUDE.md#L11)

下表是六个路线的总览。"自动更新"一列直接回答初学者最关心的问题：装完之后我要不要手动管版本。

| 代理 | 路线 | 自动更新？ |
| --- | --- | --- |
| Claude Code | 官方市场 `@claude-plugins-official` | 是，默认 |
| Codex | 仓库自有市场 `@mattpocock` | 是，启动时默认 |
| Copilot CLI | 仓库自有市场 `@mattpocock` | 是，需一次性开启 `autoUpdate: true` |
| VS Code（Copilot） | Chat: Install Plugin From Source | 是，每日，默认 |
| Gemini CLI | `gemini skills install`（复制文件） | 否，重跑两条安装命令即可 |
| 其他所有代理 | skills.sh（复制文件） | 否，`npx skills update` + 重跑 `add` |

Sources: [.agents/install-block.md](.agents/install-block.md#L11-L22)

各路线的具体命令如下。**Claude Code** 只需一条命令，装完默认自动更新：

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

**Codex** 需要先添加市场再安装插件，启动时会自动更新：

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Sources: [README.md](README.md#L29-L52), [.agents/install-block.md](.agents/install-block.md#L28-L47)

**GitHub Copilot**（CLI 与 VS Code）：CLI 走市场安装并在 `~/.copilot/settings.json` 里一次性写入 `extraKnownMarketplaces` 开启自动更新；VS Code 侧则运行命令面板中的 **Chat: Install Plugin From Source** 并填入仓库地址 `https://github.com/mattpocock/skills`，每日自动更新。注意规范明确要求走市场而非 `copilot plugin install mattpocock/skills`，因为 Copilot 已废弃直装仓库的方式且无法自动更新。

Sources: [README.md](README.md#L54-L74), [.agents/install-block.md](.agents/install-block.md#L49-L72)

**Gemini CLI** 不读取 `.claude-plugin`，且 `--path` 参数一次只接受一个桶，所以要对两个 promoted 桶各执行一次安装，正好得到全部 promoted 技能集（27 个技能，2026-10-07 验证）。更新时重跑这两条命令：

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

Sources: [.agents/install-block.md](.agents/install-block.md#L74-L87), [README.md](README.md#L76-L86)

**任何其他代理**（Cursor、OpenCode、Devin、Windsurf、Amp、Pi 等）走 skills.sh 的可编辑文件路线。安装器会询问你选择哪些技能，此时务必把 `setup-matt-pocock-skills` 包含进去，否则第二步无从谈起：

```bash
npx skills@latest add mattpocock/skills -a <agent>  # 省略 -a 可交互选择
```

Sources: [README.md](README.md#L88-L97), [.agents/install-block.md](.agents/install-block.md#L93-L101)

### 两条路线互斥，选一条就够了

这是初学者最容易踩的坑，规范用加粗语气反复强调：插件是一条**托管的只读订阅**，skills.sh 则是**把可编辑的文件复制进你的项目**。两者同时安装会让每个技能出现两份，代理可能加载到重复入口。所以规则是：**每个代理只选一条路线**。另外，如果你用的代理有自己的仓库安装器（如 `amp skill add`），也应优先选 skills.sh，因为那些原生安装器会把 `misc/` 和 `in-progress/` 这类未提升的桶一并拉进来。

Sources: [.agents/install-block.md](.agents/install-block.md#L119-L122), [.agents/install-block.md](.agents/install-block.md#L91)

关于插件里到底有什么：`.claude-plugin/plugin.json` 的 `skills` 数组精确列出了 27 个路径，即 `skills/engineering/` 全部 20 个技能加上 `skills/productivity/` 全部 7 个技能。`misc/`、`in-progress/`、`deprecated/` 三个桶不进插件，这个"只发布 promoted 集合"的约定在 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he) 中有完整展开。

Sources: [.claude-plugin/plugin.json](.claude-plugin/plugin.json#L21-L49), [CLAUDE.md](CLAUDE.md#L1-L9)

一个容易误解的文件是 `scripts/link-skills.sh`：它把仓库里的技能以符号链接方式接到 `~/.claude/skills` 与 `~/.agents/skills`，但这被明确标注为**维护者专用的开发脚本，不是受支持的安装器**。普通用户请使用上文的官方路线，不要模仿这个脚本。

Sources: [scripts/link-skills.sh](scripts/link-skills.sh#L4-L13)

## 第二步：运行 /setup-matt-pocock-skills 完成一次性初始化

安装完成后，在你的项目仓库内对代理说一次 `/setup-matt-pocock-skills`。这个技能只回答三个问题：这个仓库的**议题追踪器**在哪里、**分诊标签**叫什么、**领域文档**放在什么位置。它是一个提示驱动的技能而非确定性脚本：先探索仓库现状，把发现摆给你看，等你确认后才写任何文件。它的元数据同时设置了 `disable-model-invocation: true` 与 `allow_implicit_invocation: false`，意味着**只有你亲手输入才能触发它**，代理永远不会自作主张地替你运行。

Sources: [README.md](README.md#L99-L107), [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L2-L15), [skills/engineering/setup-matt-pocock-skills/agents/openai.yaml](skills/engineering/setup-matt-pocock-skills/agents/openai.yaml#L4-L5)

整个初始化是一条五步流水线，理解它会让你在对话中知道代理此刻在做什么、需要你给什么输入：

```mermaid
flowchart TD
    A["你输入 /setup-matt-pocock-skills"] --> B["1. 探索<br/>git remote、CLAUDE.md/AGENTS.md、<br/>GLOSSARY.md、docs/agents/、<br/>triage 是否已装、monorepo 信号"]
    B --> C["2. 逐节提问<br/>每节先给出推荐答案<br/>一节一个问题"]
    C --> D["A 节：议题追踪器<br/>GitHub / GitLab / 本地 Markdown / 其他"]
    D --> E["B 节：triage 标签<br/>仅当 triage 技能已安装<br/>默认保留五个规范名"]
    E --> F["C 节：领域文档布局<br/>默认单上下文，直接写入<br/>仅 monorepo 信号时才询问"]
    F --> G["3. 展示草稿<br/>等你确认或编辑"]
    G --> H["4. 写入<br/>## Agent skills 块 + docs/agents/*.md<br/>GitHub/GitLab 上自动补建缺失标签"]
    H --> I["5. 完成<br/>告知哪些技能将读取这些文件"]
```

Sources: [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L17-L118)

### 写入产物清单

初始化的产物全部落在你的仓库里，没有用户级或全局模式，每个仓库携带自己的配置副本。下表是完整的写入清单，所有文件都建议随代码一起提交：

| 写入什么 | 写到哪 | 何时写入 |
| --- | --- | --- |
| `issue-tracker.md` | `docs/agents/` | 总是 |
| `domain.md` | `docs/agents/` | 总是 |
| `triage-labels.md` | `docs/agents/` | 仅当 `triage` 技能已安装 |
| `## Agent skills` 块 | 已存在的 `CLAUDE.md`，否则 `AGENTS.md` | 总是 |

Sources: [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L17-L26), [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L72-L82)

写入 `CLAUDE.md` 还是 `AGENTS.md` 的选择规则很简单：看哪个文件已存在就编辑哪个，两个都不存在时才询问你创建哪个，且绝不两个都建。若目标文件里已有 `## Agent skills` 块，则原地更新内容而非追加重复块。仓库自身的根目录就是这套规则的活例子：`AGENTS.md` 整个文件只有一行 `CLAUDE.md`（一个纯指针），而 `CLAUDE.md` 尾部保留着初始化写入的 `## Agent skills` 块，其中声明了本仓库采用规范标签名并指向 `docs/agents/triage-labels.md`。

Sources: [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L72-L82), [AGENTS.md](AGENTS.md#L1), [CLAUDE.md](CLAUDE.md#L27-L32)

### 三个决策点详解

**议题追踪器（A 节）**是唯一真正需要你做选择的决策，每次运行都会问。技能的默认姿态是跟随 `git remote`：远端指向 GitHub 就提议 GitHub，指向 GitLab 就提议 GitLab。四个选项的前置要求如下，前三个在技能文件夹里以种子模板形式提供、开箱即用，第四个"其他"则由你用一段话描述工作流，技能把你的原话记进 `issue-tracker.md`，下游技能照做，Jira、Linear、Azure DevOps 都是这样接入的：

| 选项 | 议题存放地 | 前置要求 |
| --- | --- | --- |
| GitHub | 仓库的 GitHub Issues | `gh` CLI |
| GitLab | 仓库的 GitLab Issues | `glab` CLI |
| 本地 Markdown | 仓库内 `.scratch/<feature>/` 下的文件 | 无，甚至不需要远端 |
| 其他 | 你描述的任何地方 | 你用一段话描述工作流 |

Sources: [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L38-L49), [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L40-L49)

两个初学者注意事项：本地 Markdown 是完整的正式选项而非退路，独立无远端的项目完全可以只用它；但如果你已经在用 GitHub Issues，就不要选本地 Markdown，二者是替代关系只能取其一。另外，GitHub 与 GitLab 模板各带一个"PR 作为分诊入口"的开关，默认关闭，初始化时不会主动提它，将来需要时直接改文件里的开关即可。

Sources: [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L47-L49), [skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md](skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md#L17-L19)

**分诊标签（B 节）**只在你安装了 `triage` 技能时才会出现，且只有一个是非题：是否保留默认标签。默认是五个规范角色，标签字符串与角色同名：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。`docs/agents/triage-labels.md` 的本质是一张**映射表**，把技能语言里的角色翻译成你的追踪器里实际存在的字符串；如果你的追踪器已有自己的命名习惯（例如 `bug:triage`），拒绝默认值后改写映射表右列即可，下游技能会照表使用你的字符串。当前版本的技能还会在 GitHub 或 GitLab 上自动创建追踪器中缺失的已配置标签（调用 `gh label create` / `glab label create`），这是一次较新的修复，老版本用户需要留意重跑。

Sources: [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L51-L57), [skills/engineering/setup-matt-pocock-skills/triage-labels.md](skills/engineering/setup-matt-pocock-skills/triage-labels.md#L3-L15), [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L104), [.changeset/setup-tracker-fixes.md](.changeset/setup-tracker-fixes.md#L5)

**领域文档布局（C 节）**在绝大多数仓库里你根本不会感知到它的存在：默认单上下文布局（根目录一个 `GLOSSARY.md` 加一个 `docs/adr/`），探索阶段没有发现 monorepo 信号就直接写入、不提问。只有当它发现 `pnpm-workspace.yaml`、`package.json` 的 `workspaces` 字段等 monorepo 信号时，才会提供多上下文选项（根目录 `GLOSSARY-MAP.md` 指向各上下文各自的 `GLOSSARY.md`）并让你确认。无论哪种布局，`GLOSSARY.md` 本身都是**懒创建**的：初次运行 setup 不会生成空词汇表，而是在后续使用 `/grill-with-docs` 等技能、真正敲定术语时才落盘。

Sources: [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L59-L61), [skills/engineering/setup-matt-pocock-skills/domain.md](skills/engineering/setup-matt-pocock-skills/domain.md#L3-L24), [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L30-L36)

### 初始化之后你的仓库长什么样

以最常见的单上下文仓库为例，初始化完成后的目录变化如下。注意 `GLOSSARY.md` 与 `docs/adr/` 属于懒创建产物，首次 setup 后可能还不存在，这是预期行为而非故障：

```
你的项目/
├── CLAUDE.md                  # 或 AGENTS.md：新增 ## Agent skills 块
├── docs/
│   ├── agents/                # setup 的输出，全部可提交
│   │   ├── issue-tracker.md   # 议题追踪器选择与操作命令
│   │   ├── triage-labels.md   # 五角色到实际标签串的映射
│   │   └── domain.md          # 领域文档的消费规则与布局
│   └── adr/                   # 懒创建：决策记录
└── GLOSSARY.md                # 懒创建：共享词汇表
```

Sources: [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L84-L114), [skills/engineering/setup-matt-pocock-skills/domain.md](skills/engineering/setup-matt-pocock-skills/domain.md#L11-L24)

## 验证：初始化是否成功

技能文档给出了一份明确的成功判据，跑完初始化后逐项核对即可。最关键的一条验证思路是：**下游技能的行为变化**。初始化之前 `/to-tickets` 可能还要追问你议题该发到哪里；初始化之后它应该直接发布，`/triage` 应该应用你的真实标签而不是自己发明标签名：

| 检查项 | 通过标准 |
| --- | --- |
| 配置文件存在 | `docs/agents/issue-tracker.md` 与 `domain.md` 存在；装了 `triage` 则还有 `triage-labels.md` |
| 指令文件就位 | 你的代理读取的指令文件里出现 `## Agent skills` 块，逐行指向上述文件 |
| 追踪器正确 | 提议的追踪器与你实际使用的远端一致，标签串与追踪器中真实存在的标签一致 |
| 下游技能行为 | `/to-tickets` 不再追问议题位置，`/triage` 应用标签而非发明标签 |
| 技能文件未动 | 任何 `SKILL.md` 都没有被 setup 修改；如果被改了，说明出了问题 |

Sources: [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L84-L90)

## 更新与重装

不同路线的更新语义不同，弄清楚能避免"为什么我的技能没更新"这类困惑。**管理式插件路线**（Claude Code、Codex、Copilot、VS Code）日常无需任何操作，自带更新；它们只在 `plugin.json` 里的 `version` 字段变化时才重新安装，而这个版本号由发布流程自动从 `package.json` 同步过来，所以你不需要手动干预。

Sources: [.agents/install-block.md](.agents/install-block.md#L9), [scripts/sync-plugin-version.mjs](scripts/sync-plugin-version.mjs#L2-L4)

**复制路线**（Gemini CLI 与 skills.sh）需要手动更新：Gemini 重跑那两条 install 命令；skills.sh 用户执行 `npx skills@latest update`，且因为 `update` 不会带回后来新增的技能，想拿到新技能还要重跑一次 `add`。至于初始化配置，**更新技能后通常不需要重跑 setup**：重跑 `/setup-matt-pocock-skills` 只在两种情况下有必要，即你想切换议题追踪器，或想从零重新配置。后续想微调时，直接编辑 `docs/agents/*.md` 文件即可，不必经过技能。

Sources: [.agents/install-block.md](.agents/install-block.md#L93-L101), [README.md](README.md#L76-L86), [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L57-L59), [skills/engineering/setup-matt-pocock-skills/SKILL.md](skills/engineering/setup-matt-pocock-skills/SKILL.md#L116-L118)

## 常见问题与坑

最后用一张排障表汇总初学者高频问题，每条都能在前文找到出处：

| 现象或疑问 | 原因 | 处理方式 |
| --- | --- | --- |
| 技能出现两份 | 插件与 skills.sh 两条路线同时安装 | 卸载其一，每个代理只保留一条路线 |
| 我在用 Codex，但 setup 写的是 `CLAUDE.md` | 文件选择规则检查的是"哪个文件存在"，不是"哪个代理在运行"，属于已知缺口 | 接受现状或手动把内容迁移到 `AGENTS.md` |
| `/wayfinder` 首跑报标签不存在 | setup 只创建五个分诊标签，不创建 `wayfinder:map` 等专属标签 | 首次运行 wayfinder 前在 GitHub 上手动创建这些标签 |
| 想把配置放到全局而不是每个仓库一份 | 配置被设计为仓库内可提交文件，不存在用户级模式 | 无解，按设计接受；这正是技能不绑定追踪器的代价与收益 |
| 想用 setup 配置其他技能的语气、提问节奏 | setup 只管三件事：追踪器、标签、文档布局，技能不做每用户配置 | 把偏好写成 `CLAUDE.md` 里的普通指令，各技能运行时都会读它 |
| 用了 GitHub 又选了本地 Markdown 议题 | 二者是互斥的替代选项 | 重跑 setup 切换追踪器，二选一 |

Sources: [.agents/install-block.md](.agents/install-block.md#L119-L122), [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L61-L63), [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L65-L78), [docs/engineering/setup-matt-pocock-skills.md](docs/engineering/setup-matt-pocock-skills.md#L47)

## 下一步

安装与初始化只是入场。建议按这个顺序继续：先用 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he) 建立"哪些技能可用、按什么方式触发"的心智地图，再读 [ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu)，它会根据你的当前情境直接告诉你该调用哪个技能。之后进入日常工程主流程时，[to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-ge-yu-zhui-zong-zi-dan-gong-dan-tu) 与 [grilling 原语：设计树、前沿与轮次提问](9-grilling-yuan-yu-she-ji-shu-qian-yan-yu-lun-ci-ti-wen) 是最早会被 `docs/agents/` 配置直接影响的两类技能，可以优先深入。