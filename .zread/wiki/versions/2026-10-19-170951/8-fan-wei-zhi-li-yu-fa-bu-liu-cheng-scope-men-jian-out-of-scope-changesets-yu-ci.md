本页解析该仓库的两条互补命脉：**范围治理**决定什么变更值得进入代码库，**发布流程**决定已接受的变更如何到达用户。前者以 `SCOPE.md` 为宪法、以 `.out-of-scope/` 为判例库、以三个 GitHub Actions 工作流为执行机构；后者以 changesets 为收集层、以一个版本同步脚本维系插件分发的版本不变量。两条链在"changeset 文件"处交汇：治理的产出以 changeset 形式进入发布管道。

## 双子系统总览

从第一性原理看，这是一个单人维护、面向多发行渠道（Claude Code 官方市场、`@mattpocock` 市场、skills.sh）的技能集，其架构压力来自两侧：输入侧必须过滤掉不可持续的维护面扩张，输出侧必须让多渠道安装器可靠地感知更新。治理子系统是一个漏斗：issue 进入后被判定为接受、拒绝或信息不足，只有接受的变更以 PR 附带 changeset 的形式合入 `main`；发布子系统则持续监控 `main` 上的未消费 changeset，将其折叠为版本提升并打 tag。

```mermaid
flowchart LR
    subgraph Governance["治理子系统：输入漏斗"]
        Issue["Issue / 表单"] --> Bar{"SCOPE.md<br/>双部件门槛"}
        Bar -->|不通过| OOS[".out-of-scope/<br/>判例库"]
        Bar -->|信息不足| NI["needs-info<br/>14 天窗口"]
        Bar -->|通过| PR["PR + changeset"]
    end
    PR --> Main["合入 main"]
    NI -->|自动关闭| OOS
    Main --> VPR["Version PR<br/>chore: version skills"]
    VPR --> Tag["changeset tag"]
    Tag --> Dist["插件分发<br/>版本即更新信号"]
```

治理判定依赖 `SCOPE.md` 定义的双部件门槛与 `.out-of-scope/` 的先例索引，发布动作则完全由 [release.yml](.github/workflows/release.yml#L1-L38) 与 [package.json](package.json#L11-L15) 中的 `version` 脚本驱动。每个方框在后文都有对应章节展开。

Sources: [SCOPE.md](SCOPE.md#L1-L36), [release.yml](.github/workflows/release.yml#L1-L38), [package.json](package.json#L11-L15)

## SCOPE.md：双部件门槛

`SCOPE.md` 开宗明义：这个仓库是维护者每天自己使用的技能集，是**策展（curated）**而非社区驱动的；issue 用于追踪技能变更，问答与讨论引流到 GitHub Discussions。真正的过滤器是"The bar"：一个 issue 只有同时清过**两个部件**才保持开放。部件一是**观察到的失败（Observed failure）**，必须描述真实会话中出错的事情：你运行了什么、技能做了什么、你期望什么；假设性改进（"如果这样会更好"）不过关。部件二是**符合哲学（Fits the philosophy）**，即不命中 `.out-of-scope/` 中任何判例或历史拒绝，且不是配置项请求、harness 特定分支或迁就个人工作流的调整，这类需求被引导到用户自己的 `CLAUDE.md` / `AGENTS.md` 或 fork。

| 部件 | 判定问题 | 不通过的典型形态 |
|------|---------|----------------|
| 1. Observed failure | 真实会话中具体发生了什么错误？ | 假设性改进："如果加个 X 会更好" |
| 2. Fits the philosophy | 是否命中判例？是否是配置项 / harness 分支 / 个人定制？ | "给 Jira 加个后端"、"改个名避开内置命令" |

门槛对变更规模完全不敏感：一个词的修复与整段重写面对同一把尺子，且表情回应与 "+1" 评论不计入判定权重。规则按目录分桶执行：`engineering/`、`productivity/`、`in-progress/` 适用上述门槛；`misc/` 冻结，所有 issue 直接关闭；新技能提案与贡献通道关闭，若行为可由现有技能组合而成则不新建技能（分桶体系的完整解析见 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he)）。

对于无法用门槛判定的 issue，`SCOPE.md` 规定给予**一轮提问**并打上 `needs-info` 标签，报告者 14 天无回复即关闭；被拒绝的 issue 以 "not planned" 理由关闭。这条规则不是纸面声明，它由 CI 工作流机械执行（见下文"治理的 CI 化"）。

Sources: [SCOPE.md](SCOPE.md#L3-L18), [SCOPE.md](SCOPE.md#L33-L35)

## .out-of-scope：判例库即缓存

`.out-of-scope/` 目录是治理系统的**判例法**：每个文件记录一个被拒绝的概念及其理由，把重复出现的辩论压缩为一次可查询的判断。所有判例遵循同一模板三段式：标题即判决、"Why this is out of scope" 给出结构性理由、"Prior requests" 列出历史 issue 编号作为证据锚点。`SCOPE.md` 要求提交 issue 前先通读全部判例。

| 判例文件 | 判决 | 结构性理由 |
|---------|------|-----------|
| frozen-misc-skills.md | `misc/` 下技能冻结，一切 issue 关闭 | 非日常使用无法验证修复正确性，维护成本与价值不对称 |
| new-skills.md | 不接受新技能提案与贡献 | 每个技能是永久维护面，须与文档、ask-matt 路由图、插件清单保持同步；可组合则不新建 |
| harness-name-collisions.md | 不为避开 harness 内置命令而改名或加别名 | 各 harness 命名持续变化，改名是追移动目标；用命名空间调用（如 `/mattpocock-skills:research`）化解 |
| mainstream-issue-trackers-only.md | issue 追踪器仅支持 GitHub / GitLab / 本地 markdown 三种 | 每个 backend 硬编码 CLI 形态，新增即是永久测试面，与流行度无关 |
| native-question-tool.md | 质询提问不走 harness 原生问题工具 | 技能须保持 harness 中立；结构化选择器会诱导选择题式提问，背离开放式质询设计 |
| question-limits.md | 不为质询设提问数量硬上限 | 质询本意是开放式的；已有用户中断与自然语言收束两条逃生舱 |
| setup-skill-verify-mode.md | 不为 setup 技能加 verify 模式 | 现有技能在会话内可完成校验，第二个技能会导致双份漂移 |
| subagent-recursion.md | 不在技能内加子代理递归守卫 | 嵌套深度限制是 harness 的职责，写在单个技能里只覆盖该技能且成本高 |
| lazy-load-writing-for-agents.md | retro 不懒加载 writing-for-agents | 判定阶段就需要其"无操作指令"定义，非仅写作时需要 |

判例库本身是活跃生长物。git 历史显示最新的判例经由 PR #1240 合入（commit `8267225` "out-of-scope: retro always loads writing-for-agents"），其对应的 [lazy-load-writing-for-agents.md](.out-of-scope/lazy-load-writing-for-agents.md#L1-L12) 已存在于目录中，但 `SCOPE.md` 的"Already decided"索引（L24-L31）当前仍列出 8 项、尚未包含这个最新条目：索引与判例目录之间存在一处可观察的轻微漂移，恰好印证判例库先于索引演进的事实。两个最具架构意义的判例值得展开：[new-skills.md](.out-of-scope/new-skills.md#L1-L22) 点明了整个仓库的可扩展性边界，即行为组合优先于技能增量，这与依赖约定中"显式调用现有技能"的设计一脉相承；[frozen-misc-skills.md](.out-of-scope/frozen-misc-skills.md#L1-L19) 则定义了晋升机制的逆过程，若某个 `misc/` 技能日后晋升回 `engineering/` 或 `productivity/`，它从那时起重新纳入治理范围。

Sources: [SCOPE.md](SCOPE.md#L20-L31), [new-skills.md](.out-of-scope/new-skills.md#L5-L11), [frozen-misc-skills.md](.out-of-scope/frozen-misc-skills.md#L9-L13), [harness-name-collisions.md](.out-of-scope/harness-name-collisions.md#L9-L20), [mainstream-issue-trackers-only.md](.out-of-scope/mainstream-issue-trackers-only.md#L1-L24), [native-question-tool.md](.out-of-scope/native-question-tool.md#L1-L20), [question-limits.md](.out-of-scope/question-limits.md#L1-L19), [setup-skill-verify-mode.md](.out-of-scope/setup-skill-verify-mode.md#L1-L16), [subagent-recursion.md](.out-of-scope/subagent-recursion.md#L1-L15)

## 治理的 CI 化：表单、triage-label 与 needs-info

治理规则通过三个无重叠的 CI 工作流落地，覆盖 issue 生命周期的三个时刻：入口约束、兜底标记、超时清理。入口处，[config.yml](.github/ISSUE_TEMPLATE/config.yml#L1-L6) 禁用空白 issue 并把问答引流到 Discussions，使每个 issue 必然携带结构化信息。[bug.yml](.github/ISSUE_TEMPLATE/bug.yml#L1-L44) 把"观察到的失败"部件直接编码为必填字段：必须填写所运行的内容、技能实际做了什么、期望行为及 SKILL.md 中对应行号；表单顶部还预置了 `misc/` 冻结的告知，让注定被拒的报告在提交前就看到判例。

| 工作流 | 触发条件 | 职责 | 关键机制 |
|--------|---------|------|---------|
| triage-label.yml | `issues: opened` | 给每个新 issue 打 `needs-triage`，保证无一漏判 | `gh issue edit` 直接加标签，作为表单之外的兜底 |
| needs-info.yml | 每日 cron + 手动触发 | 14 天无回复自动关闭 `needs-info` issue | actions/stale v10，`close-issue-reason: not_planned` |
| release.yml | push 到 `main` | 汇总 changeset，开 Version PR，发布时打 tag | changesets/action v1，见下节 |

[needs-info.yml](.github/needs-info.yml) 的配置是 `SCOPE.md` 14 天规则的机械化：`days-before-issue-close: 14` 配合 `days-before-issue-stale: -1`（禁用独立的 stale 阶段），`only-issue-labels: needs-info` 确保它只触碰带该标签的 issue、绝不自行标记任何东西为过期。一个精巧的回环藏在 `labels-to-add-when-unstale: needs-triage` 中：报告者在标签挂上后回复，会移除 `needs-info` 并把 issue 送回 `needs-triage` 队列重新判定，工作流头部注释明确要求"先提问、后加标签"。标签状态机的完整语义（`needs-triage`、`needs-info` 及后续流转）由 [triage 分诊角色状态机与标签映射](18-triage-fen-zhen-jiao-se-zhuang-tai-ji-yu-biao-qian-ying-she) 一页权威定义，本页只关注其 CI 执行面。

Sources: [config.yml](.github/ISSUE_TEMPLATE/config.yml#L1-L6), [bug.yml](.github/ISSUE_TEMPLATE/bug.yml#L5-L8), [bug.yml](.github/ISSUE_TEMPLATE/bug.yml#L30-L44), [triage-label.yml](.github/workflows/triage-label.yml#L1-L24), [needs-info.yml](.github/workflows/needs-info.yml#L1-L39)

## changesets：变更的收集层

这是一个单包私有仓库（`"private": true`），却采用 changesets 这一双包仓库常用的版本工具，原因在于它把"变更叙述"与"版本提升"解耦：每个合并进 `main` 的行为变更都伴随一个 `.changeset/*.md` 文件，格式为 YAML frontmatter 声明版本粒度加正文描述。以 [wizard-template-fixes.md](.changeset/wizard-template-fixes.md#L1-L6) 为例，frontmatter 声明 `"mattpocock-skills": patch`，正文以普态语气罗列修复并逐条引用 issue 编号；git 历史中可见 changeset 作为独立提交随 PR 进入（`b645f47` "Add changeset for ask-matt reading skills first"）。当前目录中有 18 个待消费的 changeset 文件，它们是下一次版本提升的原料。

[config.json](.changeset/config.json#L1-L16) 的关键决策均有明确意图：

| 配置项 | 值 | 含义 |
|--------|-----|------|
| changelog | `@changesets/changelog-github` | 生成带 PR 链接、commit sha 与作者致谢的 GitHub 风格 CHANGELOG |
| commit | `false` | `changeset version` 不自动提交，提交动作交给 CI 的 Version PR |
| privatePackages | `version: true, tag: true` | 私有包同样参与版本推进与 git tag |
| access | `restricted` | 不发布到 npm，分发完全走插件市场与 skills.sh |
| baseBranch | `main` | 版本机器只盯 `main` |

注意 [CLAUDE.md](CLAUDE.md#L25-L31) 的无破折号规范明确把 changesets 文本列入适用范围（"SKILL.md 文件、docs、README、CHANGELOG.md、ADR、changesets、代码注释"），即 changeset 的正文写作也受仓库共享语言实践的约束，详见 [仓库自身的共享语言实践：GLOSSARY.md 与无破折号写作规范](26-cang-ku-zi-shen-de-gong-xiang-yu-yan-shi-jian-glossary-md-yu-wu-po-zhe-hao-xie-zuo-gui-fa)。

Sources: [config.json](.changeset/config.json#L1-L16), [wizard-template-fixes.md](.changeset/wizard-template-fixes.md#L1-L6), [package.json](package.json#L1-L22), [CLAUDE.md](CLAUDE.md#L25-L31)

## release.yml 与版本不变量

[release.yml](.github/workflows/release.yml#L1-L38) 在每次 push 到 `main` 时运行，以 `${{ github.workflow }}-${{ github.ref }}` 做并发互斥（同分支不会出现两个并行版本机器），授予 `contents: write` 与 `pull-requests: write` 两种权限，核心是 [changesets/action](.github/workflows/release.yml#L29-L37) 的双命令配置：`version: npm run version` 与 `publish: npx changeset tag`。当 `main` 上存在未消费的 changeset 时，action 将它们折叠为一次版本提升并开启标题为 "chore: version skills" 的 Version PR；当 Version PR 被合并、changeset 队列清空时，action 执行 publish 命令，此处即 `npx changeset tag`，为版本提交打 git tag。注意 publish 不是 `npm publish`：包是私有的，tag 是唯一的发布动作。

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant Main as main 分支
    participant Act as changesets/action
    participant Repo as 仓库文件

    Dev->>Main: 合并带 changeset 的 PR
    Main->>Act: push 事件触发 Release
    Act->>Act: 汇总 .changeset/*.md
    Act->>Repo: npm run version<br/>(changeset version + sync-plugin-version.mjs)
    Act->>Dev: 开启 Version PR "chore: version skills"
    Dev->>Main: 合并 Version PR
    Main->>Act: changeset 队列已清空，执行 publish
    Act->>Repo: npx changeset tag（打版本 tag）
```

`npm run version` 是整个流程中唯一的人工编排点，[package.json](package.json#L11-L15) 将其定义为 `changeset version && node scripts/sync-plugin-version.mjs` 的串联：前者按 changeset 粒度提升 `package.json` 版本并生成 CHANGELOG 条目，后者把新版本号复制进 `.claude-plugin/plugin.json`。[sync-plugin-version.mjs](scripts/sync-plugin-version.mjs#L1-L42) 的实现刻意保守：用正则只重写 `version` 一行以保留键序与格式，替换后重新解析 JSON 校验成功；`--check` 模式不改任何文件，在两处版本不一致时以退出码 1 失败并提示修复命令。仓库提供了 `npm run check-plugin-version` 脚本（[package.json](package.json#L11-L15)），但 `.github/workflows/` 下仅有三个工作流且均未调用它：`--check` 目前是本地校验工具与 version 流程内部的隐式保障，而非独立 CI 关卡。

这条版本不变量并非随意，[ADR 0002](.agents/adr/0002-ship-as-a-claude-code-plugin.md#L25-L28) 将其列为插件化决策创造的"Invariants"：插件 `version` 是 Claude Code 及各托管安装渠道判定"已装用户是否有更新"的信号，必须与 `package.json` 同步提升。后续更新进一步收紧该约束：官方市场以**固定的 sha** 指向本仓库，发布到达用户的时间点是 sha pin 移动之时而非 tag 之时（[ADR 0002](.agents/adr/0002-ship-as-a-claude-code-plugin.md#L36-L41)）；而 [marketplace.json](.claude-plugin/marketplace.json#L1-L24) 结构上没有 `version` 字段，因此不可能漂移。各版本触点的职责划分如下：

| 文件 | 版本角色 | 同步机制 |
|------|---------|---------|
| package.json | 源版本，`changeset version` 唯一推进 | changesets 机器 |
| .claude-plugin/plugin.json | 分发版本，托管渠道的更新信号 | sync-plugin-version.mjs 单行正则复制 |
| .claude-plugin/marketplace.json | 无版本字段 | 结构上不可漂移 |
| CHANGELOG.md | 人类可读历史 | changelog-github 生成 PR 链接、sha 与作者致谢 |

Sources: [release.yml](.github/workflows/release.yml#L1-L38), [sync-plugin-version.mjs](scripts/sync-plugin-version.mjs#L1-L42), [ADR 0002](.agents/adr/0002-ship-as-a-claude-code-plugin.md#L25-L28), [ADR 0002](.agents/adr/0002-ship-as-a-claude-code-plugin.md#L49-L53), [plugin.json](.claude-plugin/plugin.json#L1-L51), [marketplace.json](.claude-plugin/marketplace.json#L1-L24)

## 一次变更的完整生命周期：版本粒度即治理语义

把两个子系统串起来看，版本号本身就是治理决策的公开记录。[CHANGELOG.md](CHANGELOG.md#L3-L7) 中 1.3.1 是典型 patch：单条 changeset 描述 `ask-matt` 的路由修正，一行带 issue 引用。而 [1.3.0](CHANGELOG.md#L9-L59) 是 minor 的语义范本：它一次性记录了三项治理级决策，`implement-spec`、`pr`、`retro` 三个技能从 `in-progress` 毕业（晋升）进 `engineering` 桶并进入插件清单，`resolving-merge-conflicts` 技能被移除，`CONTEXT.md` 约定更名为 `GLOSSARY.md`。晋升动作的完整含义在于 [plugin.json](.claude-plugin/plugin.json#L26-L50) 的 `skills` 数组同步增加条目，插件开始分发该技能（implement-spec 毕业后的形态见 [implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai)，pr 的见 [code-review 与 pr：双轴审查（标准 + 规格）与 PR 形态](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai)）。

```mermaid
flowchart TD
    A["新 issue<br/>needs-triage"] --> B{"SCOPE.md 双部件门槛"}
    B -->|"命中 .out-of-scope 判例"| C["关闭: not planned"]
    B -->|"无法判定"| D["一轮提问 + needs-info"]
    D -->|"14 天无回复"| E["needs-info.yml 自动关闭"]
    D -->|"报告者回复"| A
    B -->|"真实失败 + 哲学相符"| F["PR: 代码变更 + changeset 文件"]
    F --> G["合入 main<br/>changeset 进入待消费队列"]
    G --> H["Release 工作流开 Version PR"]
    H --> I["合并 Version PR: 版本提升 + CHANGELOG + plugin.json 同步"]
    I --> J["changeset tag"]
    J --> K["托管渠道感知新版本<br/>sha pin 移动后到达用户"]
```

这条链的每个环节都有独立的失败面，也因此都有独立的防御：入口用表单必填字段挡住无信息报告，判定用判例库挡住重复辩论，收集用 changeset 挡住无叙述的版本跳跃，发布用单一同步脚本挡住双版本源漂移。理解了这条链，就理解了这个仓库"小而持久"的工程选择如何在机械层面被执行。

Sources: [CHANGELOG.md](CHANGELOG.md#L3-L7), [CHANGELOG.md](CHANGELOG.md#L9-L59), [plugin.json](.claude-plugin/plugin.json#L26-L50), [SCOPE.md](SCOPE.md#L5-L18)

## 延伸阅读

范围治理的判定对象是技能本身，建议按以下路径继续：理解门槛所保护的对象，读 [技能分类与目录导航：五个桶与 promoted 集合](3-ji-neng-fen-lei-yu-mu-lu-dao-hang-wu-ge-tong-yu-promoted-ji-he)；理解 issue 进入队列后的完整标签状态机，读 [triage：分诊角色状态机与标签映射](18-triage-fen-zhen-jiao-se-zhuang-tai-ji-yu-biao-qian-ying-she)；理解 changeset 所描述的变更单元（SKILL.md 及其元数据），读 [技能剖析：SKILL.md、frontmatter 与 openai.yaml 元数据](5-ji-neng-pou-xi-skill-md-frontmatter-yu-openai-yaml-yuan-shu-ju)；理解 changeset 正文的写作约束，读 [仓库自身的共享语言实践：GLOSSARY.md 与无破折号写作规范](26-cang-ku-zi-shen-de-gong-xiang-yu-yan-shi-jian-glossary-md-yu-wu-po-zhe-hao-xie-zuo-gui-fa)。