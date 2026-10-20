本页解析 `tdd` 技能的完整设计：它如何把红绿循环变成一个有纪律的执行单元，为什么测试只允许写在预先约定的接缝上，三大测试反模式各自的识别信号是什么，以及它如何嵌入 to-spec 到 code-review 的主链。核心结论先行：`tdd` 不只是"先写测试"的口号，它是一份约束测试质量的参考规范，每一节都在每个循环中生效，而不是事后补充。该技能无状态、无前置会话依赖，但依赖 `codebase-design` 提供的共享词汇表。

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L8-L10) [tdd.md](docs/engineering/tdd.md#L1-L5)

## 技能卡片：文件构成与触发方式

`tdd` 技能由四个文件构成，呈"主文档 + 两个专题附录 + 元数据"的形态。`SKILL.md` 是主参考，定义好测试标准、接缝约定、反模式与循环规则；`tests.md` 提供好坏测试的成对代码示例；`mocking.md` 专述 mock 边界与可测性设计；`agents/openai.yaml` 承载 Codex 侧的展示元数据。

| 文件 | 角色 |
| --- | --- |
| `skills/engineering/tdd/SKILL.md` | 主文档：好测试标准、接缝约定、三大反模式、循环三规则 |
| `skills/engineering/tdd/tests.md` | 好坏测试的 TypeScript 对照示例库 |
| `skills/engineering/tdd/mocking.md` | mock 边界清单与可测性接口设计 |
| `skills/engineering/tdd/agents/openai.yaml` | Codex 元数据：display_name 为 "TDD"，短描述为 "Test-driven red-green-refactor" |

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L16-L16) [tests.md](skills/engineering/tdd/tests.md#L1-L3) [mocking.md](skills/engineering/tdd/mocking.md#L1-L2) [openai.yaml](skills/engineering/tdd/agents/openai.yaml#L1-L4)

触发方式是双通道的。frontmatter 的 description 声明了模型自动触发的条件：用户想以测试先行的方式构建功能或修复 bug、提到 "red-green-refactor"、或需要集成测试。在 engineering README 的分类中，`tdd` 属于 Model-invoked 桶，即模型和用户都可达；用户也可直接输入 `/tdd`。与 `implement` 等用户专属技能不同，`tdd` 的 frontmatter 不含 `disable-model-invocation`，这是两类调用边界的具体实现差异。

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L1-L4) [README.md](skills/engineering/README.md#L29-L29) [SKILL.md](skills/engineering/implement/SKILL.md#L2-L4) [tdd.md](docs/engineering/tdd.md#L7-L11)

## 好测试的定义：行为规格而非实现快照

技能给出的好测试标准只有一句话的核心：测试通过公共接口验证行为，而不是实现细节；代码可以彻底重写，测试不应该跟着变。一个好测试读起来像一条规格说明，"user can checkout with valid cart" 直接告诉你存在什么能力，且因为它不关心内部实现，所以能在重构中存活。

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L12-L14)

`tests.md` 把这条标准落成了五条特征清单：测试调用者关心的行为、只用公共 API、在内部重构后存活、描述 WHAT 而非 HOW、每个测试一个逻辑断言。配套的正例通过 `checkout` 的返回值断言 "confirmed" 状态，全程不触碰内部协作对象。此外，技能要求在探索代码库时读取项目根目录的 `GLOSSARY.md`（如存在），使测试命名与接口词汇和项目领域语言保持一致，并尊重所触区域的 ADR。这把测试命名从个人习惯升级为项目共享语言的一部分。

Sources: [tests.md](skills/engineering/tdd/tests.md#L3-L23) [SKILL.md](skills/engineering/tdd/SKILL.md#L10-L10)

## 接缝约定：测试唯一合法的落点

**接缝**是本技能的支点概念，其定义来自 `codebase-design` 的共享词汇表：接缝是"你可以在不编辑该位置的情况下改变行为的地方"，即模块接口所在的位置，该术语源自 Michael Feathers。`tdd` 的版本更贴近测试视角：接缝是你观察行为的公共边界，不需要伸手到内部。`codebase-design` 词表进一步约定了关系：一个模块恰好有一个接口，接缝是接口所在之处，适配器坐在接缝上满足接口，深度为调用者产出杠杆、为维护者产出局部性。

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L20-L20) [SKILL.md](skills/engineering/codebase-design/SKILL.md#L22-L28)

接缝规则没有任何例外条款：**只在预先约定的接缝处测试**。写任何测试之前，必须先写下待测接缝清单并与用户确认；未确认的接缝上一个测试都不写。技能对这条规则的论证是资源性的：你不可能测试所有东西，预先约定接缝正是让有限的测试精力落在关键路径和复杂逻辑上，而不是撒在每条边角上。执行动作被明确为一次提问："公共接口是什么，我们应该在哪些接缝测试？"并且给每个候选接缝附上一行注记，说明它能捕获什么、会漏掉什么。

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L22-L24) [tdd.md](docs/engineering/tdd.md#L33-L35)

这一行 catch/miss 注记是 issue #607 摩擦的修复产物。docs 页记录的原始问题是最多用户报告的摩擦：技能只列出候选接缝的名字，不说明各自捕获什么漏掉什么，用户等于在标签之间盲选。changeset `tdd-seam-tradeoffs.md` 记录了对应的补丁：`tdd` 现在为每个提议的接缝提供一行捕获与遗漏的注记，使接缝之间的选择不再是猜测。值得注意的是文档页在该问题上仍写着"尚无修复已发布"，与已落地的技能文件存在时间差，阅读时应以 SKILL.md 第 24 行的现行要求为准。

Sources: [tdd.md](docs/engineering/tdd.md#L53-L55) [tdd-seam-tradeoffs.md](.changeset/tdd-seam-tradeoffs.md#L1-L6) [SKILL.md](skills/engineering/tdd/SKILL.md#L24-L24)

当接缝本身的形状成为问题时，`tdd` 不自行决断，而是显式升级：接口应该多深、接缝该放在哪、接口该暴露什么，这些问题交由 `codebase-design` 技能处理，后者是 module、interface、depth、seam、adapter、leverage、locality 这组术语的唯一权威来源。这个前置依赖是硬性的，docs 页明确 `codebase-design` 必须安装；v1.0 版本删除了 `tdd` 自带的深模块与接口设计笔记（`refactoring.md` 也在同一时刻移除），改用共享技能的词汇。

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L26-L26) [tdd.md](docs/engineering/tdd.md#L23-L25) [tdd.md](docs/engineering/tdd.md#L69-L71)

三个概念层的关系可以用下图概括：词汇层提供判断语言，约定层在规格阶段锁定接缝，执行层只在锁定处落测试。

```mermaid
flowchart LR
    CD["codebase-design<br/>module / interface / seam / adapter 词汇"] -.->|词汇来源| TS
    TS["to-spec<br/>勾画接缝并与用户确认"] --> LOOP["tdd 循环<br/>只在已确认接缝写测试"]
    LOOP --> CR["code-review<br/>核对接缝使用并拥有重构"]
```

Sources: [SKILL.md](skills/engineering/codebase-design/SKILL.md#L6-L12) [tdd.md](docs/engineering/tdd.md#L86-L94)

## 红绿循环的三条规则

循环规则压缩为三条，全部写在 SKILL.md 的 Rules of the loop 一节。第一，**红先于绿**：先写失败测试，然后只写刚好让它通过的代码，不为未来的测试预写代码、不加投机性功能。第二，**一次一个切片**：每个循环一个接缝、一个测试、一份最小实现。第三，**重构不在循环内**：它属于审查阶段，归 `code-review` 技能管，不属于红到绿的实现循环。

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L34-L38)

```mermaid
flowchart TD
    A["写下待测接缝清单<br/>每条附捕获与遗漏注记"] --> B{"用户确认接缝?"}
    B -- 否 --> C["调整接缝提案"] --> A
    B -- 是 --> D["红: 写一个失败测试"]
    D --> E{"因预期的原因失败?"}
    E -- 否 --> F["修正测试本身"] --> D
    E -- 是 --> G["绿: 只写刚好通过的实现"]
    G --> H{"还有下一个行为切片?"}
    H -- 是 --> D
    H -- 否 --> I["进入 code-review<br/>重构属于审查阶段"]
```

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L36-L38) [tdd.md](docs/engineering/tdd.md#L57-L59)

docs 页对循环的三个术语做了历史注解，其中最关键的是**重构阶段的移除**：技能在 2026 年 6 月砍掉了 refactor 步骤，理由有二，代理几乎从不执行这一步，以及审查与实现分成独立会话效果更好。由此产生了文档页问答里最直白的一问：描述里明明写着 "red-green-refactor"，为什么它不重构？官方回答是重构步骤被移除了而描述没有同步，这是刻意为之，循环产出更好的测试比严格符合教科书 TDD 更重要。这一描述漂移在仓库里有两处可见痕迹：engineering README 对 tdd 的一句话简介仍写着 "red-green-refactor loop"，openai.yaml 的短描述同样如此，而循环规则一节明确重构不在循环内。

Sources: [tdd.md](docs/engineering/tdd.md#L27-L35) [tdd.md](docs/engineering/tdd.md#L49-L51) [README.md](skills/engineering/README.md#L29-L29)

**垂直切片**是对第二条规则的正向命名：在一个接缝写一个测试，然后最小实现，然后重复。第一个循环被称为**曳光弹**，它证明单一路径能端到端贯通。垂直切片的对立面正是第三种反模式横向切片，即所有测试先行、所有实现后到。

Sources: [tdd.md](docs/engineering/tdd.md#L33-L33)

## 三大测试反模式

反模式一节是技能的"否面清单"，每条都附带一个可操作的识别信号。

| 反模式 | 识别信号 | 规范出处 |
| --- | --- | --- |
| 实现耦合 | 重构后测试挂掉但行为没变；mock 内部协作者、测试私有方法、绕过接口用旁路（如直接查数据库）验证 | SKILL.md L30，tests.md L27 起 |
| 同义反复 | 断言按代码同样的方式重算期望值，测试构造上永真，永远不会与代码意见相左 | SKILL.md L31，tests.md L63 起 |
| 横向切片 | 一批测试先落地、实现后到；批量测试验证的是想象中的行为，对真实变化不敏感 | SKILL.md L32，tdd.md L33 |

Sources: [SKILL.md](skills/engineering/tdd/SKILL.md#L28-L32)

**实现耦合**的典型旁路验证是绕过接口直接查库。tests.md 给出的对照示例中，坏版本在 `createUser` 之后用 `db.query` 检查数据库行是否存在，好版本改用 `getUser` 接口检索并断言返回值，验证行为可观察而非存储状态可查询。

Sources: [tests.md](skills/engineering/tdd/tests.md#L25-L45) [tests.md](skills/engineering/tdd/tests.md#L47-L61)

**同义反复**的对照示例最能说明"期望值必须有独立来源"这条规则。期望值按代码同样的方式算出来，测试就永远通过：

```typescript
// 坏: 期望值按代码的方式重算
test("calculateTotal sums line items", () => {
  const items = [{ price: 10 }, { price: 5 }];
  const expected = items.reduce((sum, i) => sum + i.price, 0);
  expect(calculateTotal(items)).toBe(expected);
});

// 好: 期望值是独立的已知字面量
test("calculateTotal sums line items", () => {
  expect(calculateTotal([{ price: 10 }, { price: 5 }])).toBe(15);
});
```

Sources: [tests.md](skills/engineering/tdd/tests.md#L63-L77)

docs 页把这个反模式和"是否值得进循环"的判断连了起来：技能决定接缝放在哪里，但技能内部没有任何东西决定一个变更是否值得走这个循环。如果对一个没有独立真值可断言的变更强行跑循环，得到的测试只会复述实现，这正是同义反复反模式的成因。docs 页的选型表将配置、接线、胶水、类型注解、直通式 CRUD 委派标为已知空白。

Sources: [tdd.md](docs/engineering/tdd.md#L13-L21)

## Mock 边界与可测性设计

`mocking.md` 的规则是双向清单。允许 mock 的只有系统边界：外部 API、数据库（有时，优先真实测试库）、时间与随机性、文件系统（有时）。明确禁止 mock 的是你控制的一切：自己的类与模块、内部协作者。docs 页将其压缩为一句：mock 只为系统边界服务，绝不 mock 你自己的模块。

| 位置 | 是否 mock | 备注 |
| --- | --- | --- |
| 外部 API（支付、邮件等） | 是 | 典型系统边界 |
| 时间 / 随机性 | 是 | 不确定性注入点 |
| 数据库 | 有时 | 优先真实测试数据库 |
| 文件系统 | 有时 | |
| 自己的模块、内部协作者 | 否 | 一切你控制的东西 |

Sources: [mocking.md](skills/engineering/tdd/mocking.md#L1-L12) [tdd.md](docs/engineering/tdd.md#L45-L45)

既然 mock 只发生在边界上，`mocking.md` 就顺势给出边界接口的可 mock 性设计：一是依赖注入，外部依赖作为参数传入而非内部创建，`processPayment(order, paymentClient)` 可测而 `new StripeClient(process.env.STRIPE_KEY)` 的内联版本不可测；二是 SDK 风格接口优于通用取值器，为每个外部操作提供具名函数（`getUser`、`getOrders`、`createOrder`），而不是一个带条件逻辑的通用 `fetch(endpoint)`，具名版本让每个 mock 只返回一种特定形状、测试准备不含条件分支、每个测试命中哪个端点一目了然，并获得按端点的类型安全。

Sources: [mocking.md](skills/engineering/tdd/mocking.md#L14-L39) [mocking.md](skills/engineering/tdd/mocking.md#L41-L60)

## 在主链中的位置与跨技能契约

`tdd` 在主链中不是独立一步，而是运行在构建步骤内部：

```mermaid
flowchart LR
    G["grill-with-docs"] --> S["to-spec"] --> T["to-tickets"] --> I["implement"] --> CR["code-review"] --> R["retro"]
    I -.->|按工单驱动| TDD["tdd 循环"]
    TDD -.->|测试成果进入审查| CR
```

Sources: [tdd.md](docs/engineering/tdd.md#L86-L94)

三个上游与下游技能与 `tdd` 形成了围绕接缝的契约链。上游 `to-spec` 在流程第 2 步勾画测试接缝：优先复用既有接缝而非新建、尽可能用最高的接缝、整个代码库接缝越少越好（理想数量是一），并且与用户核对接缝是否符合预期；产出的规格模板中设有 Testing Decisions 专节，要求写明好测试的标准（只测外部行为）、哪些模块会被测试、以及可参照的既有测试。`implement` 的执行文本则只有一行关键指令："在可能的情况下以预先约定的接缝调用 Skill tool 的 tdd"。下游 `code-review` 事后核查只使用了约定接缝，并接管了 `tdd` 不再承担的重构职责（携带 Fowler 坏味道基线）。

Sources: [SKILL.md](skills/engineering/to-spec/SKILL.md#L15-L17) [SKILL.md](skills/engineering/to-spec/SKILL.md#L59-L65) [SKILL.md](skills/engineering/implement/SKILL.md#L11-L11) [tdd.md](docs/engineering/tdd.md#L94-L94)

需要厘清的一组关系是 `/tdd` 与 `/implement` 的分工：两者不互相替代。`tdd` 记录方法论，`implement` 是简单的工作、反馈、提交循环；课程原来的单一 `/do-work` 步骤被拆分到 `/implement`、`/tdd` 与 `/code-review` 三处。

Sources: [tdd.md](docs/engineering/tdd.md#L65-L67)

## 已知摩擦与真实边界

docs 页没有回避技能的失败模式，记录了五类真实摩擦。除接缝选择困难已有补丁落地外，其余均为已记录、未修复的状态，理解这些边界比记住规则更能避免误用。

| 摩擦 | 现象 | 仓库记录状态 |
| --- | --- | --- |
| 接缝选择困难 | 候选接缝只有名字，用户在标签间盲选 | 最早见于 issue #607；补丁 changeset 已落地，SKILL.md 现要求每条接缝附捕获与遗漏注记 |
| 先写实现后写测试 | 模型承认"我知道规则，但默认回退到习惯" | docs 记录；技能接受指令并非总能获胜的现实 |
| 先写浏览器或 E2E 测试 | 慢反馈环拖垮红绿节奏；有用户记录代理先写 Playwright 测试，长循环后误判"测试坏了"而功能尚不存在 | docs 记录，通常不应如此，技能不会阻止 |
| 看不见兄弟工单 | 对单个工单运行时可能提出属于其他工单的工作 | issue #129，docs 判定这并非 tdd 的职责，随工单附上规格可缓解 |
| 描述漂移 | frontmatter 与 README 仍写 red-green-refactor，循环已无重构阶段 | docs 明确移除是刻意的，描述未同步 |

Sources: [tdd.md](docs/engineering/tdd.md#L49-L63) [tdd.md](docs/engineering/tdd.md#L73-L75) [tdd-seam-tradeoffs.md](.changeset/tdd-seam-tradeoffs.md#L1-L6) [SKILL.md](skills/engineering/tdd/SKILL.md#L38-L38)

## 健康信号清单

docs 页以六条可观察信号收束，每条信号都能反向追溯到一个具体规则。这是判断技能是否在正确运行的验收面，也是人工监督代理执行时最省力的检查点。

| 健康信号 | 验证的规则 |
| --- | --- |
| 在任何测试文件存在之前停下、报出接缝并等待确认 | 预先约定的接缝 |
| 一个测试出现、变红、拿到刚好够的代码，然后才出现下一个测试 | 红先于绿与一次一个切片 |
| 测试名读作能力描述（"user can checkout with valid cart"）而非内部调用（"checkout calls paymentService.process"） | 好测试定义 |
| 断言期望值是可追溯到规格的字面量，而非按代码方式重算的值 | 同义反复反模式 |
| 重命名一个内部函数不会破坏任何测试 | 实现耦合反模式 |
| mock 只出现在外部边界（支付 API、时钟），从不出现在自己的模块周围 | mock 边界约定 |

Sources: [tdd.md](docs/engineering/tdd.md#L77-L84)

## 小结与阅读路线

`tdd` 技能的设计重心不在循环本身，而在循环两侧的约束：进入循环前接缝必须约定，退出循环后重构与接缝核查交给审查。三大反模式分别锚定测试的三个失效维度，验证对象错了（实现耦合）、验证逻辑永真（同义反复）、验证时机错了（横向切片），而 mock 边界与可测性设计把"测得动"前置为接口设计问题。理解这一页后，建议沿主链继续：

- 上游接缝如何被写进规格：[to-spec 与 to-tickets：从对话到规格与追踪子弹工单图](12-to-spec-yu-to-tickets-cong-dui-hua-dao-gui-ge-yu-zhui-zong-zi-dan-gong-dan-tu)
- 谁在按工单驱动本技能：[implement 与 implement-spec：单工单实现与就绪前沿并行编排](13-implement-yu-implement-spec-dan-gong-dan-shi-xian-yu-jiu-xu-qian-yan-bing-xing-bian-pai)
- 重构与接缝核查的去处：[code-review 与 pr：双轴审查（标准 + 规格）与 PR 形态](15-code-review-yu-pr-shuang-zhou-shen-cha-biao-zhun-gui-ge-yu-pr-xing-tai)
- 接缝词汇的完整词表与深模块理论：[improve-codebase-architecture 与 codebase-design：深度模块体检](21-improve-codebase-architecture-yu-codebase-design-shen-du-mo-kuai-ti-jian)