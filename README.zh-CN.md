# `cstack`

[English](README.md) | **简体中文**

`cstack` 是一套轻量级的 **5 个 AI 软件工程 Skills**，构建在 **Domain Ontology**、**[上下文最小化原则（CMP）](https://www.contextcost.dev/cmp/)** 与 **Reflective Bootstrapping** 之上。遵循开放的 Agent Skills（`SKILL.md`）标准，可在你的 Coding Agent 中开箱即用。

---

## AI 编程真正棘手的问题

有了 Coding Agent，生成实现代码、补齐测试和做局部重构正变得近乎免费。但复杂软件系统的演进并没有因此变简单。当代码本身变得极其廉价之后，**编码不再是核心难题，真正棘手的是剩下的三个深层问题**：

### 1. 现实建模（以 10 倍速把错误的东西做出来）
在真实的存量系统（Brownfield）中，需求很少是干净清晰的。领域概念会漂移，同一个词在不同模块里含义打架，旧代码里往往还固化着早已过时的业务约束。当实现成本趋近于零时，概念模糊的代价反而被无限放大：勤快的 Coding Agent 会忠实地在过时抽象上打补丁、延续死去的假设，迅速交付一套看似工整、实则建立在错误心智模型上的代码。

### 2. 复杂度复利（快进版的架构腐化）
廉价代码会加速系统熵增。每一次局部看起来都合理的快速改动，都在悄悄堆叠特例分支、绕开既有边界，或让旧流程与新实现半死不活地长期并存。久而久之，**结构复杂度不断滚雪球**：哪怕改一个小需求，也得先通读几十个散落各处的文件才敢下手，常规改动开始频繁震碎远处的不变量。

### 3. 断裂的知识闭环与知识库熵增（一线真知蒸发，存量文档腐烂）
**实践出真知。** 在复杂软件工程里，真正深刻的理解很少单靠事前设计得来，而是在计划与现实碰撞的一线涌现出来的——某个漏写的前置条件、意外暴露的隐性耦合、失信的模块边界，或是文档里从未提过的真实约束，往往只有动手干活时才会撞见。

当我们把执行工作外包给 Coding Agent，**Agent 站在了计划与现实碰撞的一线，而人类只看到了最终的 Diff。** 对话一关，这些认知随之蒸发，**作为系统负责人的人类心智模型悄然与真实代码库脱节**。更糟的是，即便团队沉淀文档，也很容易掉进**“只增不减”的熵增陷阱**：过时的防呆提示、与代码现状打架的旧规则、不断叠加的零散特例越积越多，反过来变成新的上下文噪音，把后续 Agent 持续带偏。

---

## `cstack` 如何破局：Ontology + CMP + Reflective Bootstrapping

> **Better design, lower context cost.**
>
> *上下文最小化原则（CMP）：对于系统必须面对的真实修改，越容易以更低成本获取“充分上下文”的设计，就是越好的设计。*

`cstack` 不重复造编码、TDD 或 Code Review 的轮子，而是把三套互补的方法论浓缩为五个轻量的工作模式。这里的 **context cost** 并不是指 token 消耗，而是指**人或 Agent 为了安全完成一次修改，必须理解和查证的系统范围与认知负担**：

| 软件开发的核心难题 | `cstack` 的应对方式 | Skill |
| :--- | :--- | :--- |
| 需求模糊与过时假设 | **Domain Ontology（领域本体建模）**：先查代码库再发问，忠实捕获原案（`PS-*`），按依赖顺序做短轮次前沿追问与具体实例验证，把真实业务规则与术语边界钉死。 | **`/cs-explore`** |
| 范围蔓延与产品模型混乱 | **Product Specification（产品行为规格）**：在写代码前明确目标工作流、人/软件/Agent 职责边界、按需加载的界面双场景（**`interactive-ux` 好不好用** + **`visual-design` 好不好看/反样式 Slop**）、具体验收场景、原案覆盖表（`Solution Coverage`）与显式 `Out of Scope` 拒绝清单。 | **`/cs-spec`** |
| 结构复杂度不断复利 | **CMP Build（上下文成本驱动构造）**：以普适 CMP 内核搭配按需加载的领域架构 Case（后端 **Clean Architecture**、前端 **Frontend Architecture**，以及全栈任务的 **Cross-Boundary Seam** 跨端接缝规则），仅在存在未决 *What-level* 分歧时门控暂停，其余情况直接在对话内规划并完成由内向外的编码与验证。 | **`/cs-build`** |
| 知识闭环断裂与分支内架构漂移 | **Reflective Bootstrapping（热轨迹诊断与重构）**：任务刚结束趁执行轨迹尚热，检测架构摩擦（`Missing Path`、`Boundary Bypass`、`Unowned Capability`），带着边界历史上报 `Costly Compliance`（守了设计却代价高昂）交由你判断，起草并在授权后就地执行重构方案，完成人机双向认知同步，并将热现场线索写入 Change 文件第 4 节（不提前污染主干文档）。 | **`/cs-reflect`** |
| 知识库只增不减与文档腐化 | **Diff-Verified Knowledge Governance（局部 GC 与收口）**：合入主干前后无状态运行，对照最终 `git diff` 严格在本次触碰切片内执行 **`ADD` / `RESOLVE` / `COMPRESS` / `PRUNE`**（外加需确认的 `REMIND` 提醒），分流延后重构项并将已完成的 Change 文件标为 `merged`、移出 `index.md`（保留为按日期排序的历史决策记录）。 | **`/cs-merge`** |

---

## 核心设计哲学

1. **理解现实、设计产品、构造软件各司其职** —— 忠实建模业务现状（`Explore`）、创造性设计新工作方式与体验（`Spec`）与构造可持续演进的软件（`Build`）是三种不同的认知活动，混为一谈只会产生浑浊的抽象。
2. **知识保存在最适合表达它的载体中** —— 代码、类型、接口、测试以及语义注释是软件结构的第一载体。`/cs-build` 在对话中做决策导向的结构规划并直通开发，不制造用完即废的设计文档；一旦某条自然语言防呆提示已被重构内化进代码或测试，就应在知识库中及时剪枝退场。
3. **严格 Delta + Merge 与局部垃圾回收（Local GC）** —— 进行中的变更集中在带日期前缀的单个自包含文件 `.cstack/changes/YYYYMMDD-<change-slug>.md`；`/cs-reflect` 趁轨迹还热固化重构方案与知识信号，`/cs-merge` 在合入时原子化地治理主干 Living Knowledge，将已完成的 Change 标为 `merged` 并从 `.cstack/index.md` 移除——既保留完整的历史决策记录，又不污染后续活跃上下文。
4. **人类审阅既是治理，也是双向认知同步** —— AI 负责代码库侦察、结构化追问、方案对比、摩擦捕捉与局部 GC 提案；人类掌握未决的 *What-level* 决策权，并通过审阅把外包执行中产生的实践认知真正收回到自己脑中。

---

## 安装

使用标准 Agent Skills CLI 一键安装：

```bash
npx skills add leric/cstack
```

或者直接将本仓库的 `skills/` 复制到你的 Agent 配置目录中。

---

## 快速上手：怎么用起来

### 五个核心 Skill 一览

| Skill | 什么时候用 | 产出什么 |
| :--- | :--- | :--- |
| **`/cs-explore`** | 需求模糊、进入陌生业务领域、存量系统重构，或用户直接丢来一个解决方案时 | 代码查证 + 按依赖顺序的前沿追问 + 具体实例验证 → 实时写入 `.cstack/changes/YYYYMMDD-<change-slug>.md` 第 1–2 节（问题、原案 `PS-*`、领域增量） |
| **`/cs-spec`** | 准备设计产品工作方式与视觉基调（或直接处理小型 Brownfield 增量需求） | 产品模型、角色职责分工、按需加载的 `interactive-ux` / `visual-design` 规格、`PS-*` 覆盖表（`Solution Coverage`）与 `Out of Scope` 护栏 → 写入同一 Change 文件第 3 节*（大方案按需升级为多切片目录）* |
| **`/cs-build`** | 准备开展非平凡软件构造与验证 | 在对话中输出 Quick 或 Full 级 CMP 计划（按需加载 `clean-architecture`、`frontend-architecture` 或双端全栈接缝规则）→ 仅在存在未决 *What-level* 分歧时暂停等拍板，无门控则直接由内向外编码并验证 |
| **`/cs-reflect`** | 完成一次非平凡开发后立刻运行（趁一线执行轨迹还在上下文中） | 检测 `Missing Path` / `Boundary Bypass` / `Unowned Capability` 并给出 `[R-*]` 重构方案，经你授权就地执行重构（或标为 `defer-to-followup` 防止 PR 蔓延），附带边界历史上报 `[F-*]` `Costly Compliance` 观察，同步实践新知并将易失的热轨迹线索写入 Change 文件第 4 节 |
| **`/cs-merge`** | 准备合入或刚合入主干时（支持换用全新 Agent 会话无状态调用） | 对照最终 `git diff`，在触碰切片内对 Living Knowledge 执行 **`ADD` / `RESOLVE` / `COMPRESS` / `PRUNE`** 局部 GC（非失效的冗余路由先提 `REMIND` 提醒确认），分流延后重构/暂存议题，更新 `index.md` 并收口 Change 产物（标为 `merged` 并保留历史文件） |

---

### 完整工作流示例（新特性 / 复杂重构）

1. **探索领域与原案（`/cs-explore`）**
   ```text
   /cs-explore 客户希望用户选择设备类型后，系统自动推荐适用标准并直接生成评估任务。
   ```
   - Agent 会先读 `.cstack/index.md` 和代码库自行查证事实，不拿代码能回答的问题打扰你。
   - 忠实捕获原始提案（`PS-1`），通过具体场景与反例分轮追问（每题附推荐答案），并实时更新 `.cstack/changes/YYYYMMDD-<change-slug>.md`（如 `20261202-auto-recommend-standards.md`）。

2. **设计产品行为规格（`/cs-spec`）**
   ```text
   /cs-spec
   ```
   - 在同一个 Change 文件里定义目标工作流、用户/软件/Agent 职责边界、验收场景、逐条对照原案的 `Solution Coverage` 以及明确的 `Out of Scope`。
   - *按需画 HTML 草图与风格样片（Style Tile）*：布局、状态流转或 0→1 视觉调性用文字讲不清时，Agent 可以在讨论中直接生成原生 CSS 变量的 HTML 风格样片或交互草图辅助拍板，确认的行为、视觉支柱与决策写回 Change 文件。

3. **基于 CMP 构造与验证软件（`/cs-build`）**
   ```text
   /cs-build
   ```
   - 读取活跃 Change 规格与代码库，按需加载匹配的 CMP 架构 Case（后端 Clean Architecture、前端交互架构，或全栈变更同时加载双 Case + 跨端接缝规则），在对话中打印精炼的 **Quick** 或 **Full** 构造计划。
   - 仅当存在未决 *What-level* 决策时停下请你拍板；若边界清晰无门控，则直接按由内向外顺序完成编码与归属层验证（涉及界面布局或运行时行为时包含真实浏览器核验）。

4. **反思、就地重构与热轨迹埋点（`/cs-reflect`）**
   ```text
   /cs-reflect
   ```
   - 代码写完验证通过后立即调用，趁执行轨迹还在上下文中。
   - 暴露路由摩擦（`Missing Path`）、边界捷径（`Boundary Bypass`）与归属缺失（`Unowned Capability`），起草具体的 `[R-*]` 重构方案并反馈实践新知。
   - 上报合规代价（`Costly Compliance`）：设计被遵守了，而昂贵的恰恰是遵守本身。每条上报都附上 `.cstack/boundary-history.md` 中同一条边界此前的观察，由你判定 `noise`、`watch` 或 `redesign`。Agent 提供记忆；这些观察算不算架构漂移，由你判断。
   - 经你确认后，在本分支直接执行批准的重构（或记为 `defer-to-followup` 避免当前 PR 范围膨胀），并将重构记录、触碰切片与实现期易失线索写入 Change 文件第 4 节——此阶段绝不提前规划或改动主干 Living Knowledge。

5. **合入治理、局部 GC 与生命周期收口（`/cs-merge`）**
   ```text
   /cs-merge
   ```
   - 在合入主干前后运行（即便隔了几天、换了一个全新的会话也完全无状态可用）。
   - 将 Change 文件与最终 `git diff` 交叉核验，在本次触碰的 Living Knowledge 切片内执行 **`ADD`（补充）**、**`RESOLVE`（消歧）**、**`COMPRESS`（收敛）** 与 **`PRUNE`（剪枝：失效、矛盾或已被代码内化的规则）**，对其他未使用文档/过粗索引先给出 `REMIND` 提醒经你确认后再改；同时确认延后重构项的去向，将 Change 标为 `merged` 并移出 `index.md`（默认保留带日期前缀的历史文件）。

---

### 轻量快路径（按需组合，不是僵硬流水线）

不需要每次都跑完五个命令：

- **小型增量需求（Brownfield）**：`/cs-spec`（自动内联轻量知识缺口检查）→ `/cs-build` → `/cs-reflect` → `/cs-merge`
- **明确的 Bug 修复 / 重构**：`/cs-build` → `/cs-reflect`（若无延后重构与知识库变更则保持零文件开销；仅当存在待沉淀信号时才懒创建精简 Change 文件供 `/cs-merge` 收口）
- **既有设计体系内的像素级样式微调**：不改变领域规则、状态归属、Design Token 与架构边界时，直接结合真实浏览器预览微调即可*（若为 0→1 确立视觉风格或做界面改版，则运行 `/cs-spec` 加载 `visual-design` 场景）*
- **随时回流**：`/cs-build` 发现产品行为含糊就回到 `/cs-spec`；`/cs-spec` 撞见未知业务规则就回到 `/cs-explore`。

---

## 它会在你的项目里生成什么？

`cstack` 不强制你的文档目录规范，首次使用时仅懒创建极简锚点：

```text
.cstack/
├── index.md                             # 登记你现有的 Living Knowledge 路径（结构不限）与活跃变更
├── changes/
│   ├── YYYYMMDD-<change-slug>.md        # 默认：带创建日期前缀的单文件，如 20261202-auto-recommend-standards.md（/cs-merge 后标为 merged 并移出 index.md，文件保留）
│   └── YYYYMMDD-<topic-slug>/           # 可选（仅当 /cs-spec 发现方案过大时按需升级），如 20261202-billing-overhaul/
│       ├── overview.md                  #   共享第 1–2 节、PS-*/DT-* 总账与薄 Slice Map
│       └── 01-<slice-slug>.md           #   按需展开的当前切片 Spec + 第 4 节，如 01-invoice-lifecycle.md（合入后标为 merged 并保留）
├── boundary-history.md                  # 只追加的边界观察历史（由 /cs-reflect 写入，收口时不清理）
└── friction.log                         # 可选旁路摩擦日志（由 /cs-reflect 提炼消费，在收口时清理）
```

项目原本的 `docs/`、`GLOSSARY.md`、`DESIGN.md`、前后端 `architecture-map` 或 ADR 放哪都可以，只需在 `.cstack/index.md` 里登记路径即可。

---

## 更多参考

- [Context Minimization Principle (CMP)](https://www.contextcost.dev/cmp/) — `cstack` 背后的上下文成本软件设计理论
- [Reflective Bootstrapping: How Agents Turn Practice into Institutional Knowledge](https://www.airic.dev/research/reflective-bootstrapping/) — `/cs-reflect` 与人机双向知识同步背后的理论基础
- [`docs/prd.md`](docs/prd.md) — 完整产品需求文档与方法论阐述
- [`skills/`](skills/) — 五个核心 Skill 源码（`cs-explore`、`cs-spec`、`cs-build`、`cs-reflect`、`cs-merge`）
