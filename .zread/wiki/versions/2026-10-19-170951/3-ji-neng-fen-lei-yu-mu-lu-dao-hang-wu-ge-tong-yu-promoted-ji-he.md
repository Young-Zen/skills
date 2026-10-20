本页是目录导航页：解释这个仓库如何用 **五个目录桶** 组织所有技能，以及一个叫 **promoted 集合** 的机制如何决定"哪些技能会随插件安装到你的代理里"。读完本页，你会知道每个目录是什么、为什么有的技能装不到、以及去哪里找到某一类技能。

## 五个桶：目录本身就是分类

打开仓库的 `skills/` 目录，你会看到五个子目录。这个仓库没有用数据库或配置文件来管理分类，**目录结构本身就是分类体系**，每个桶的定位写在自己的 README 里：

| 桶（目录） | 定位 | 状态 | 是否进入 promoted 集合 |
|---|---|---|---|
| `skills/engineering/` | 每天做代码工作用的技能 | 稳定 | ✅ 是 |
| `skills/productivity/` | 与代码无关的通用工作流工具 | 稳定 | ✅ 是 |
| `skills/in-progress/` | Beta 技能，公开征求反馈 | 试验性 | ❌ 否 |
| `skills/misc/` | 保留但很少用、已冻结 | 冻结 | ❌ 否 |
| `skills/deprecated/` | 已退役技能 | 当前为空 | ❌ 否 |

这条目录即分类的设计有一个很直接的好处：你想找"跟写代码有关的技能"，就翻 `engineering/` 的 README；想找"帮我处理日常事务的技能"，就翻 `productivity/` 的 README。三个主要桶的 README 还会进一步把技能分成 **User-invoked**（只有你输入命令才会触发）和 **Model-invoked**（模型也可以自行调用）两组，形成"桶 → 调用方式 → 技能"的两层导航。调用方式的判定细节属于下一层话题，本页只需知道它是 README 里的分组标签即可。

Sources: [README.md](skills/engineering/README.md#L1-L35), [README.md](skills/productivity/README.md#L1-L21), [SCOPE.md](SCOPE.md#L14-L18)

## promoted 集合：插件清单就是权威名单

"promoted（晋升）"不是某个文件的内部字段，而是一个 **由插件清单定义的集合**：一个技能只有出现在 [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json#L21-L49) 的 `skills` 数组里，才算被 promoted。目前这份清单收录了 27 个技能，恰好等于两个稳定桶的全部内容：`engineering/` 的 20 个加 `productivity/` 的 7 个，不多不少。

反过来看非 promoted 桶的证据：`misc/` 的 README 自我描述为 "not promoted in the plugin"（不在插件中推广）；`in-progress/` 的 README 写明这些技能 "excluded from the plugin and the top-level README"（被排除在插件和顶层 README 之外），直到它们毕业进入稳定桶。也就是说，**目录桶决定"你可以装什么"，而 `plugin.json` 决定"默认会装什么"**，两者之间的差集就是 misc 与 in-progress。

```mermaid
flowchart LR
    subgraph repo["skills/ 目录（五个桶）"]
        ENG["engineering/<br/>20 个技能"]
        PROD["productivity/<br/>7 个技能"]
        INP["in-progress/<br/>Beta 技能"]
        MISC["misc/<br/>4 个技能（冻结）"]
        DEP["deprecated/<br/>空"]
    end

    subgraph plugin[".claude-plugin/plugin.json"]
        PROMOTED["skills 数组<br/>promoted 集合 = 27 个技能"]
    end

    ENG -->|"全部收录"| PROMOTED
    PROD -->|"全部收录"| PROMOTED
    MISC -.->|"不收录"| PROMOTED
    INP -.->|"毕业后收录"| PROMOTED
    DEP -.->|"已删除"| PROMOTED

    PROMOTED --> AGENTS["通过插件安装的代理<br/>Claude Code / Codex / Copilot"]
    INP -->|"需手动单装"| MANUAL["npx skills add --skill=名称"]
```

需要澄清一点：`plugin.json` 的清单是 **手工维护的快照**，而不是脚本从目录自动生成的。仓库里的 `scripts/list-skills.sh` 只是给维护者列出所有 `SKILL.md` 路径的辅助工具，promoted 集合的边界最终以清单文件为准。另外，[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json#L10-L20) 只是市场注册信息（插件名、来源、分类），不含技能清单，真正的名单在 `plugin.json` 里。

Sources: [plugin.json](.claude-plugin/plugin.json#L21-L49), [README.md](skills/misc/README.md#L1-L9), [README.md](skills/in-progress/README.md#L1-L17), [list-skills.sh](scripts/list-skills.sh#L1-L8), [marketplace.json](.claude-plugin/marketplace.json#L1-L24)

## 桶的准入规则：SCOPE.md 中的 "By bucket"

每个桶不只描述"放什么"，还带着不同的 **治理强度**。[SCOPE.md](SCOPE.md#L14-L18) 的 "By bucket" 一节给了明确的分界：`engineering/`、`productivity/`、`in-progress/` 三个桶的改动都要通过统一的高门槛（描述真实会话中观察到的失败 + 符合仓库哲学）；`misc/` 则被标注为 "frozen and unmaintained"（冻结且不再维护），所有相关 issue 一律关闭。

`deprecated/` 桶的处理方式最特殊：它的 README 明确说"这个桶目前是空的"，因为技能退役时会被 **直接删除**，由 changeset 说明它被什么替代了。所以你在目录树里永远看不到"一堆废弃技能堆积在 deprecated/ 里"的景象，这个桶更像一个生命周期状态的记录处，而不是仓库。对初学者而言，这解释了一个常见困惑：为什么老版本插件里的某技能在新版本里找不到了，答案通常写在 CHANGELOG 或对应 changeset 中。

Sources: [SCOPE.md](SCOPE.md#L14-L18), [README.md](skills/misc/README.md#L1-L9), [README.md](skills/deprecated/README.md#L1-L4)

## 安装视角：为什么你本机看不到全部桶

promoted 集合在真实安装路径上有三个不同的体现，理解它们能避免"装了插件却少技能"的疑惑：

| 安装方式 | 拿到什么 | 证据 |
|---|---|---|
| Claude Code / Codex / Copilot 插件 | promoted 集合的 27 个技能，自动更新 | [plugin.json](.claude-plugin/plugin.json#L21-L49) |
| Gemini CLI 手动安装 | 只装两个稳定桶，用 `--path` 明确指定 `skills/engineering` 和 `skills/productivity` | [README.md](README.md#L79-L82) |
| 想体验 in-progress 技能 | 插件不会给，需单独执行 `npx skills@latest add mattpocock/skills --skill=<名称>` | [README.md](skills/in-progress/README.md#L1-L17) |

仓库自己的开发脚本 [scripts/link-skills.sh](scripts/link-skills.sh#L18-L24) 把这套规则注释得最直白：它把仓库技能软链到维护者本机的技能目录时，**跳过** `deprecated/` 和 `misc/`（理由写在注释里：已退役和不推广的技能不该进日常驱动目录），但 **保留** `in-progress/`，因为维护者本机正是收集 Beta 反馈的环境。这印证了 promoted 集合的边界在仓库内部也是被一致执行的，而不是只对插件用户生效。

Sources: [plugin.json](.claude-plugin/plugin.json#L21-L49), [README.md](README.md#L79-L82), [README.md](skills/in-progress/README.md#L1-L17), [link-skills.sh](scripts/link-skills.sh#L18-L24)

## 一个导航细节：目录树与 README 清单的差异

作为目录导航页，需要指出一处真实的差异：`skills/in-progress/` 的目录树里目前有 7 个含 `SKILL.md` 的技能目录，但该桶 README 的导航清单只列出 6 个（`loop-me`、`writing-beats`、`writing-fragments`、`writing-shape`、`claude-handoff`、`setup-ts-deep-modules`），尚未收录 `chief-of-staff`，尽管后者的 [SKILL.md](skills/in-progress/chief-of-staff/SKILL.md#L1-L5) 已经存在。对初学者的实用结论是：**以各桶 README 为导航入口，以目录树为完整性核对**，两者偶尔不同步属于正常现象，不影响 promoted 集合的判断。

Sources: [SKILL.md](skills/in-progress/chief-of-staff/SKILL.md#L1-L5), [README.md](skills/in-progress/README.md#L1-L17)

## 下一步阅读路径

掌握了"五个桶 + promoted 集合"这张地图后，推荐按以下顺序继续：

1. 想**调用技能**而不是研究仓库：直接看 [ask-matt：技能路由器与全局地图](4-ask-matt-ji-neng-lu-you-qi-yu-quan-ju-di-tu)，它是 promoted 集合中专门帮你选技能的路由器。
2. 想**理解 README 里 User-invoked / Model-invoked 两组标签的确切含义**：读 [调用模型：用户调用与模型调用的分界](6-diao-yong-mo-xing-yong-hu-diao-yong-yu-mo-xing-diao-yong-de-fen-jie)。
3. 想**看单个技能目录里到底有什么**：进入 [技能剖析：SKILL.md、frontmatter 与 openai.yaml 元数据](5-ji-neng-pou-xi-skill-md-frontmatter-yu-openai-yaml-yuan-shu-ju)。
4. 想了解**桶的准入门槛如何影响贡献**：见 [范围治理与发布流程：SCOPE 门槛、.out-of-scope、changesets 与 CI](8-fan-wei-zhi-li-yu-fa-bu-liu-cheng-scope-men-jian-out-of-scope-changesets-yu-ci)。
5. 如果你还没完成安装初始化，回到 [快速开始：各代理安装与一次性初始化](2-kuai-su-kai-shi-ge-dai-li-an-zhuang-yu-ci-xing-chu-shi-hua)。