---
name: project-memory
description: 在项目根 ./tmp/ 维护项目记忆、实验记录与当前状态（过程进 ./tmp/，结论进 ./docs/）。工作目录存在 ./tmp/ 时自动加载；用户要求记录、整理或查找项目记忆、研究 / 实验、进度、文档索引，或提到 journal、多 agent 协作时也使用。Maintain project memory, research notes, experiments and current state under ./tmp/.
---

# Project Memory

在项目根的 `./tmp/` 下维护一份**过程性记忆**：项目记忆、研究讲解、脚本、实验记录、实验结果、待办任务、当前状态与后续方向；另把已经确认、需要反复遵守的硬性约束提炼成 `./tmp/RULES.md`，作为 agent 的行动清单。

它**不是**项目文档，也**不是**随时可清的临时目录：`./docs/` 是给项目读者的结论，`./tmp/` 是产生这些结论的过程——失败的、没定论的、以及“当初为什么放弃”的记录都在这里。

## 核心规则

1. **过程进 `./tmp/`，结论进 `./docs/`。** 毕业时在 `STATE.md` 记一笔，说明从哪来、到哪去。
2. **实验定义、提炼结果与原始产物分开。** 定义与结论在 `experiments/`（小、稳定、人读，提炼后的聚合结果直接放实验目录），原始运行产物在 `outputs/`（多、只增、程序写）。
3. **捕获便宜，沉淀才排版。** 日常只追加 `journal/` 一行或 `TASKS.md` 一条；值得长期查阅才升级到 `docs/`（门槛见下）。
4. **产物不覆盖。** 每次运行写独立目录，`outputs/` 内部结构由程序决定。
5. **一个必读入口 + 两个按需入口，索引按需。** 看现状读 `./tmp/STATE.md`；行动前读 `./tmp/RULES.md`（有规则才存在）；找未完成的事看 `./tmp/TASKS.md`（有任务才存在）；找文档用 `find-memory.py --tag` 或直接看 `./tmp/docs/`，需要全量目录时才生成 `docs/index.md`。不必通读整个 `./tmp/`。
6. **移动是常态，删除是例外。** 退役内容进 `archive/`，`scratch/` 随时可删；不做批量删除，真删只限范围具体、依据清楚的可重建产物（如 `outputs/` 单个过期实验，在实验 `README.md`「运行记录」留一行）。
7. **初始化是惰性的。** 只读不建；第一次写入才落 `.gitignore`、`README.md`、`STATE.md`，其余目录用到再建；第一条规则出现时才建 `RULES.md`，第一条任务出现时才建 `TASKS.md`。
8. **多 agent 只动自己的地盘。** 并行才开 `agents/`：`BOARD.md` 认领即锁，进展写自己的子目录，收尾才写回全局。
9. **远程是原料。** 增量只进 `remote/`，再反向更新 `STATE.md` / `docs/` / 实验；`cursor.json` 是唯一常驻的覆盖写指针，`docs/index.md` 若按需生成也只是可删的派生物。
10. **规则与理由分离。** 可执行指令只写 `RULES.md`，理由与依据留在 `docs/memory/`；是否立规、归为哪一档先问用户，从 memory 提取是移动而不是复制。
11. **任务与状态分离。** `TASKS.md` 管「还有哪些事没做 + 最近完成」，`STATE.md` 管「现在是什么样」，`journal/` 管「发生过什么」；同一件事只在 `TASKS.md` 保留完整描述，`STATE.md` 只引用 `T-xxxx`。

## 目录结构

`./tmp/` 是这份记忆的唯一根，**整个目录默认不进版本库**；顶层（除 `scratch/` 外）受“不可随意删”约定保护。目录**按需创建**：下面列的是「该放哪」，不是「启动时就要全建出来」。

```
./tmp/
├── README.md            # 这目录是什么、约定与入口指引（人读一次）
├── STATE.md             # 【必读】现在 / 进行中 / 下一步 / 待决 / 关键链接
├── RULES.md             # 【行动前读】本机硬性规则；正文唯一处，依据链回 docs/memory/
├── TASKS.md             # 【找事做】未完成任务：进行中 / 待办 / 最近完成（有任务才建）
├── .memory-cache.json   # 检查工具的增量缓存（可删，不参与检查）
├── journal/
│   └── 2026-09-27.md    # 追加式时间线，一天一个文件
├── remote/              # 远程仓库增量（同步过才有）
│   ├── cursor.json      # 水位；覆盖写（指针）
│   └── 2026-09-29.md    # 每次同步追加一节，只增不改
├── docs/                # 沉淀后的内容；不预建 README / index
│   ├── memory/          # 决策、架构、约定、踩过的坑
│   ├── research/        # 研究讲解 / 分析长文 / 论文笔记
│   └── plans/           # 不动手验证的方案、路线图、想法（动手验证就开实验）
├── experiments/         # 实验的「定义与结论」——小、稳定、人读
│   └── EXP-0001-slug/
│       ├── README.md    # 实验卡：问题/假设/方法/结果/结论/未决（不是索引入口）
│       ├── config.yaml  # 该实验固定参数
│       ├── summary.csv  # 提炼后的聚合结果（文件名自定，直接放实验目录）
│       └── scripts/     # 实验专属脚本（可复用时才提升到顶层 scripts/）
├── outputs/             # 原始运行产物（单次 run 一个目录）；内部结构自定
├── annotated/           # 需着重讲解 / 强调的代码
├── agents/              # 多 agent 协作：BOARD.md + 各 agent 子目录（并行才建）
├── scripts/             # 实验 / 分析脚本（检查工具不落这里，直接跑 skill 的）
├── scratch/             # 真正的草稿，允许随时删
└── archive/             # 退役内容
    ├── LOG.md           # 追加式归档日志（原路径 / 去向 / 原因）
    ├── journal/YYYY-MM/ # 滚动归档的旧日志
    ├── remote/YYYY-MM/  # 滚动归档的旧同步摘要
    ├── docs/            # 退役文档
    ├── annotated/       # 退役的阅读版（geeklens 的产物）
    ├── tasks/YYYY-MM.md # 滚动归档的已完成任务
    └── EXP-XXXX-slug/   # 归档的实验
```

`docs/index.md` 与 `experiments/INDEX.md` **不是目录标配**：只在文档 / 实验多到目录看不清时按需生成（见「索引与检验」），生成物可随时删，不做入口。实验 `README.md` 是实验卡，不是导航索引；`archive/LOG.md` 是追加式日志，首次归档时创建。

**原始产物不进 `experiments/`**：定义与提炼结果少而稳、原始产物多而只增，分开后大文件集中在一处，归档实验时不会漏带数据。原始产物的位置只记**一处**——有归属实验的记进实验 `README.md`「运行记录」，没归属的记当天 `journal/`。

**聚合统计分两档**：原始产物留 `outputs/`，**提炼后的聚合结果跟着结论走**。

- **原始产物**（单次 run 的 metrics / 日志 / 检查点 / 图）→ `outputs/<run>/`，多、只增、可重建、可按单个实验清理；不往里塞人工整理的表。
- **提炼后的聚合结果**（跨 run 汇总的指标表、对比图，会被 README / 文档引用的那几份）→ 实验目录根下（与 `README.md` 同级）：小（几份文件，不是成千上万行明细）、人工核对过、能由 `outputs/` + 脚本重建。这样结论、数据和归档实验待在一起，`outputs/` 清理也不影响引用；不另开 `results/` 子目录。
- **判据**：会被结论引用、有人会回头查、体量小到能和卡片一起看——三条都满足才放进实验目录；否则留在 `outputs/` 并只给链接（体量大或有价值但不可重建的，也算这一档）。
- **实验卡「结果」**写 1~3 句结论和关键数字，链接实验目录里的聚合文件；要展示时内嵌 ≤5 行摘要，并注明完整数据所在，不维护第二份全表。
- **跨实验的横向对比** → `docs/research/` 一篇文档：结论 + 表 + 各实验聚合文件的链接；数据文件放同目录 `assets/`。
- **聚合脚本**放实验 `scripts/`（跨实验复用才升到 `tmp/scripts/`）；「方法」/「运行记录」写清哪条命令从哪份 `outputs/` 生成哪份聚合结果。
- **重算不覆盖**：重新聚合写新文件（加日期或版本后缀），不改已被引用的结果。
- 目录名只用 `experiments/` 与 `outputs/`，不建 `exp/`、`out/`、`results/` 等别名；聚合结果直接放实验目录，不另开子目录。

`assets/tmp-readme.md` 是这份目录表的落盘版（首次写入时原样复制）；改目录结构时两处一起改。

## 写入协议

默认**只追加 `journal/`**；值得长期查阅时才升级到 `docs/`（门槛见「`docs/` 的门槛」）。

| 生命周期 | 什么时候 | 写到哪 | 装什么 |
|---|---|---|---|
| 入口 | 会话收尾 | `STATE.md` | 现在 / 进行中 / 下一步 / 待决 / 关键链接；覆盖更新，<150 行；任务只引用 `T-xxxx` |
| 少而稳定 | 规则确认 / 从 memory 提取 | `RULES.md` | ID / 强度 / 指令 / 依据；正文只在这里，冲突先问用户 |
| 少而稳定 | 新建任务 / 状态变化 | `TASKS.md` | ID / 优先级 / 任务 / 归属 / 链接；进行中 / 待办 / 最近完成 |
| 入口 | 首次写入 | `README.md` | 声明这是记忆、列目录与约定 |
| 只增 | 任意观察 / 想法 / 进展 | `journal/YYYY-MM-DD.md` | 一行一条，不排版 |
| 只增 | 同步远程增量 | `remote/YYYY-MM-DD.md` | 范围、合入与关闭的 PR、“对我方的影响” |
| 指针 | 每次同步收尾 | `remote/cursor.json` | 新水位；覆盖写，不做历史 |
| 只增 | 程序产生产物 | `outputs/` | 原始运行产物（单次 run 一个目录），内部结构自定，不覆盖历史产物 |
| 只增 | 实验完成 / 文档与阅读版退役 | `archive/` | 移动不删；退役文档加「被 X 取代」链接 |
| 少而稳定 | 开新实验 | `experiments/EXP-XXXX-slug/` | 定义、结论与提炼后的聚合结果（小、可重建、被引用）；不装原始运行产物 |
| 少而稳定 | 项目脚本第二次复用 | `scripts/` | 跨实验复用的项目脚本（检查工具不复制，见「索引与检验」） |
| 只增 | 每次归档 | `archive/LOG.md` | 日期 / 原路径 / 归档到 / 原因或取代者 |
| 只增 | 完成任务超过 60 天 | `archive/tasks/YYYY-MM.md` | 按完成月份移动，不重写；`archive/LOG.md` 记一行 |
| 稳定后沉淀 | 决策 / 约定 / 架构 / 坑 | `docs/memory/` | 背景 → 决定 → 理由与代价 → 引用 |
| 稳定后沉淀 | 研究讲解 / 分析 / 论文笔记 | `docs/research/` | 一句话 → 正文 → 证据 → 未决 |
| 稳定后沉淀 | 不动手验证的方案 / 路线图 | `docs/plans/` | 目标 → 方案 → 备选与取舍 → 验证方式 |
| 稳定后沉淀 | 讲清某段代码 | `annotated/<slug>` | 围绕代码讲；摘来的代码记来源（路径 + commit/日期） |
| 按需 | 文档 / 实验多到目录看不清 | `docs/index.md` / `experiments/INDEX.md` | 派生物，可删；不预建、不做入口，见「索引与检验」 |
| 并行协作 | 多个 agent 同时干活 | `agents/` | 任务在 `BOARD.md` 认领（认领即锁），进展写各自子目录 |
| 可丢 | 随手草稿 | `scratch/` | 唯一可任意删除的区域 |

两条容易混的分界：

- **`docs/` 文档 = H1 + 正文 + `tags` + 引用链接**；没有 status / title / date 字段，位置即状态。
- **`docs/` 与 `annotated/`**：前者是随时查的参考（演示、成品、讲稿也放这），后者围着代码讲实现。

## 日常循环

按「开工 → 过程中 → 收尾 → 每周」四拍运转，细节见「冷启动协议」「写入协议」「整理与滚动归档」：开工读 `STATE.md` / `RULES.md` / `TASKS.md` 与最近 journal，当天 1~3 件进 `STATE.md`；过程中新任务进 `TASKS.md`、观察进 `journal/`；收尾覆盖 `STATE.md`、对账 `TASKS.md`、journal 记一行、跑 `check-memory.py`；每周同步远程、按需重建索引、清理 60 天前完成任务。

多 agent 只写自己的子目录与 `BOARD.md`，收尾统一对账；没有任务就不建 `TASKS.md`，收尾只留现状、不重写历史。

## 任务（`TASKS.md`）

`TASKS.md` 是项目的**任务清单**：主体是未完成事项，尾部保留最近 60 天的完成记录；不承担现状（`STATE.md`）与历史（`journal/`）。第一次真正要记任务时才创建，不预先落盘。

### 与相邻文件的分工

| 文件 | 回答的问题 | 边界 |
|---|---|---|
| `TASKS.md` | 还有哪些事没做？ | 完整任务描述只在这里；一条一行 |
| `STATE.md` | 现在是什么状态？ | 只引用 1~3 个 `T-xxxx`，不复制任务详情 |
| `journal/` | 今天发生了什么？ | 追加一行；不抄任务清单，也不靠它找未完成项 |
| 实验 `README.md` | 这个实验的未决问题是什么？ | 科学问题留在「未决」；可执行动作转成 `T-xxxx` 并链接 |
| `agents/BOARD.md` | 多 agent 时谁在做什么？ | 只登记 `T-xxxx` / 文件占用与认领人 |

`STATE.md`「进行中」对应 `TASKS.md`「进行中」，「下一步」对应「待办」里按优先级最靠前的 1~3 条；没有任务时这两节留空，不要写没有 `T-xxxx` 的待办。

### 条目格式

一条任务一行，字段按需出现：

```markdown
- [ ] **T-0001** [P1] 给 check-memory 加日常巡检 · 归属 EXP-0003 · 截止 2026-12-10 · 见 [设计](./tmp/docs/plans/daily-check.md)
```

- `[ ]` 未完成，`[x]` 完成；完成后补 `完成 YYYY-MM-DD` 与结果链接。
- `T-0001`：四位零填充、单调递增、**永不复用**（含归档）；新建时扫 `TASKS.md` 与 `archive/tasks/` 取最大编号 +1。
- `[P0/P1/P2]` 可选；只有优先级会改变做事的顺序时才写。
- `归属 EXP-0003` / `@agent-id` 可选；用于回指实验或多 agent 认领。
- `截止 YYYY-MM-DD` 只在真有截止日期时写，不编造。
- 标题以动词开头，一条只装一件事；需要背景就链接到已存在的 `docs/` 或实验文档，不把段落塞进任务行，也不链接还没生成的产物。
- 阻塞原因写进 `STATE.md`「待决 / 阻塞」，任务行只留一句 `· 阻塞：见 STATE`，避免两处各写一份。

### 文件骨架

```markdown
# TASKS

> 任务清单：未完成在前，最近完成在后；现在什么样看 `STATE.md`，发生过什么看 `journal/`。

## 进行中

- [ ] **T-0002** [P1] ...

## 待办

- [ ] **T-0003** [P2] ...

## 已完成（最近 60 天）

- [x] **T-0001** ... · 完成 2026-12-02 · 见 [...]
```

`进行中` 保持 1~3 条，超出的留在 `待办`；`已完成` 只留最近 60 天，更早的滚到 `archive/tasks/YYYY-MM.md`。只要 `STATE.md` 的「进行中 / 下一步」要写任务，就先建 `TASKS.md`；没有任务时这两节留空。

### 多 agent

多 agent 并行时，`TASKS.md` 仍是共享 backlog；工作期间只往 `agents/BOARD.md` 认领 `T-xxxx`，不改 `TASKS.md`。收尾由协调者统一更新 TASKS 状态，避免并发读改写撞车。

## 项目规则（`RULES.md`）

`RULES.md` 是手写的**本机行动清单**，不从 memory 自动生成；第一条规则出现时才创建。

**发现规则候选时先问用户**：是只作为决策 / 约定留在 `docs/memory/`，还是提炼成硬性规则？强度也由用户确认，agent 不自行归类。确认后才写：

```markdown
- **R-01** [禁止] 直接改动 outputs/ 里的历史产物；重跑写新目录。依据：[产物不可变](./tmp/docs/memory/outputs-immutable.md)
```

- 强度只有 `禁止 / 必须 / 默认`；`R-xx` 递增、永不复用，退役时划掉并标日期。
- 每条必须有依据；没有依据的先留 `journal/`。不重复仓根 `AGENTS.md` 已有的规则。
- 从 memory 提取是**移动，不是复制**：祈使句进 `RULES.md`，理由留原文档；搬空的文档移进 `archive/`。
- 规则冲突时问用户，不擅自改约束。团队规则也先问用户，再毕业进 `AGENTS.md`，不要两边同时保留生效正文。

## 冷启动协议

需要了解项目当前状态、或继续之前的工作时：

1. 读 `./tmp/STATE.md`。不存在说明还没有记忆，按空状态继续——**只读不初始化**。
2. 读 `./tmp/RULES.md`（存在才读）：这是本机行动约束，缺了不代表没有团队规则，仓根 `AGENTS.md` 仍要遵守。
3. 读 `./tmp/TASKS.md`（存在才读）：看「进行中」与「待办」，确定这次要推进的 1~3 件；没有任务就跳过。
4. 读最新一个 `./tmp/journal/*.md` 的尾部。
5. 看 `./tmp/remote/cursor.json`（存在才看）：与 `git log -1 --format=%h origin/main` 对不上、或 `synced_at` 已过一周，就**提示**用户同步——只提示，不自动 `fetch` / `gh`。
6. 按「关键链接」按需读文档；找实验直接看 `./tmp/experiments/`（多到看不清时再生成 `INDEX.md`），找文档用 `find-memory.py --tag` 或直接看 `./tmp/docs/`。存在 `agents/` 时看一眼 `BOARD.md`。
7. 只在必要时深入 `outputs/`；怀疑文档过期时跑 `check-memory.py` 看孤儿与断链，不凭印象判断。

## 远程增量同步

**什么时候做**：用户 `pull` / `fetch` 之后，或用户说“同步一下远程”；冷启动只提示不执行。

**三步，顺序不能换**（命令、PR 分类、摘要模板与坑见 `references/remote-sync.md`）：

1. **算增量**：`git fetch --prune` 后取 git / PR 增量；没有 `gh` / 非 GitHub 就只做 git 侧，摘要头部标**降级**。
2. **写摘要** `remote/YYYY-MM-DD.md`：头部写清范围（sha 区间 + 时间区间），每次同步追加一节。
3. **推水位** `remote/cursor.json`：写临时文件再 rename，避免半截 JSON。

> **先写摘要、后推水位。** 反过来，中途失败会让那段增量永久丢失。

**然后反向更新本地记忆**：按摘要里的 `## 对我方的影响` 收过时待决、复核被改到的 `docs/`、更新实验「未决」；无关的别人进展留在 `remote/`。`journal/` 只记一行指针。

两条纪律：**远程的措辞不等于我们的结论**——进 `STATE.md` / `docs/` 必须用自己的话重写；**cursor 是每个 checkout 一份**——多 worktree / 多机器各同步各的，不冲突，但不自动对齐。

## 索引与检验

**索引是工具，不是目录结构。** 默认不生成：文档 / 实验少时直接看目录或用 `find-memory.py --tag`；多到看不清时再跑脚本生成。生成物是派生物，可随时删，不做入口，也不计入入链。

**`docs/index.md`（按需生成，不手改）**：

- 「正在关注」：近 30 天有**文件活动**的 tag，按最近活跃排序，带文档数、最近日期、入链数——工作区最近在碰什么的启发式视图；
- 「全部文档」：按主 tag（第一个 tag）分组，每篇一行：文档链接 + 首段首句 + 入链数 + 最后更新。

> mtime 受复制、解压、checkout 影响，所以“正在关注”是启发式，不代表主题重要性或人工关注状态。

**`experiments/INDEX.md`（按需生成）**：从每个实验 README 的 `状态 / 问题 / 结论` 小节生成，一行一个；归档实验标 `archived`；由 `index-experiments.py` 维护。

**`archive/LOG.md`（首次归档时创建，只追加）**：每次归档追加一行——日期、原路径、归档到、原因 / 被谁取代。它是“当初为什么放弃”的记录，不是导航索引，不做生成器。

> `docs/index.md` 与 `experiments/INDEX.md` 不是初始化产物；`./tmp/` 里没有它们也能正常工作。

**检查工具（Python 3 标准库；共享逻辑在 `memory_lib.py`）**：就在本 skill 的 `assets/` 里，**不复制进项目**——复制会让每个项目各留一份会过期的副本，改了工具也传不过去。下称 `$SKILL` 为本 skill 所在目录（如 `~/.config/opencode/skills/project-memory`）：

```bash
python "$SKILL/assets/check-memory.py"               # 结构 / 引用 / 主题 / 整理阈值
python "$SKILL/assets/check-memory.py" --json        # 机器可读
python "$SKILL/assets/check-memory.py" --limit 0     # 列表不截断（默认每类 40 条）
python "$SKILL/assets/find-memory.py" --tag storage  # 按 tag 找路径（可重复，多个为 AND）
python "$SKILL/assets/find-memory.py" --untagged     # 没有 tag 的文档
python "$SKILL/assets/find-memory.py" --orphans      # 孤儿清单
python "$SKILL/assets/index-memory.py"               # 按需生成 docs/index.md
python "$SKILL/assets/index-experiments.py"          # 按需生成 experiments/INDEX.md
```

在项目根执行时不用传 `--root`：脚本会从当前目录往上找带 `STATE.md` / `docs/` 的 `./tmp/`。在子目录里跑、或想指到别处时显式写 `--root <项目根>/tmp`。

首行的 `toolset N` 只是工具版本标识（当前 **toolset 2**）。项目里如果还留着旧版复制出来的 `tmp/scripts/`，`check-memory.py` 会提示——直接删掉那个目录即可。

**增量缓存**：解析结果存在 `tmp/.memory-cache.json`，按 `mtime + size + 活目录归属` 命中，三个命令共享；可随时删，`--no-cache` 强制全量解析。缓存文件不参与检查。

报告分四类：**结构**（断链、裸 basename 歧义、`docs/` 重名，退出码 1）、**引用**（孤儿）、**主题**（无 tag 文档、tag 计数与 tag 规范）、**整理**（目录条目数、journal 活跃月份）。四条判定规则：

- 入链只算活引用（`docs/`、`experiments/`、`annotated/`、`STATE.md`、`RULES.md`、`TASKS.md`）；`journal/`、`remote/`、`archive/`、`scratch/` 既不算入链，也不报断链——它们只追加、不回头整理，报出来也修不了；
- **孤儿** = 入链 0 且 mtime 超过 30 天的 `docs/` 文档，只是复核线索，不是“该删”的结论；
- 生成的 `docs/index.md` / `experiments/INDEX.md` 与 `archive/LOG.md` 自身不参与检查（否则索引会制造入链）；
- 链接按文件系统语义判定：Markdown 链接的 `#锚点` / `?query` 不算路径；路径先按文件相对试、再按 tmp 根试（`./tmp/docs/x.md` 与 `../research/x.md` 都算数），指向目录的链接、大小写不一致的 wiki 链接（Windows / macOS）都算有效。

有 Obsidian 1.12+ CLI 的人可以用 `obsidian unresolved` / `orphans` / `backlinks` 人工复核；它需要 app 在运行，脚本是无头等价物。

## 整理与滚动归档

**触发是提示，不是自动**：收尾时跑 `check-memory.py`，「整理」小节会直接给出目录条目数与 journal 活跃月份（不用手动数），满足任一就提示用户“要不要整理一轮”：

- 任一可读目录（`docs/{memory,research,plans}/`、`experiments/`、`annotated/`、`scripts/`、`archive/` 子目录）条目数 ≥ 16（软）/ ≥ 20（硬）；
- `journal/` 活跃月份超过 2 个；
- 用户主动说“整理一下”。

`outputs/` 不适用目录长度规则。流程：

1. **滚动归档**：`journal/`、`remote/` 里结束超过 60 天的整月整体移到 `archive/journal/YYYY-MM/`、`archive/remote/YYYY-MM/`；只移动、不重写，`cursor.json` 留在原地。
2. **归档完成任务**：`TASKS.md`「已完成」里完成超过 60 天的条目，按完成月份移到 `archive/tasks/YYYY-MM.md`；只移动、不重写，并在 `archive/LOG.md` 追加一行（日期 / 原路径 / 去向 / 原因或取代者）。
3. **跑检查**：修断链；孤儿与无 tag 文档是候选清单，处理前由用户判断（合并 / 移 `archive/docs/`）；`docs/` 内重名先改名再改引用。
4. **归档完成实验**：状态 done 且「未决」已清空的 → `archive/EXP-XXXX-slug/`，并在 `archive/LOG.md` 追加一行（日期 / 原路径 / 去向 / 原因或取代者）。
5. **按需重建索引**：目录还看得清就跳过；已经生成过 `docs/index.md` / `experiments/INDEX.md` 且内容明显过期时，再跑 `index-memory.py` 与 `index-experiments.py`。
6. **记一笔**：当天 journal 一行，写清搬了哪些、退役了哪些、修了几条链接。

**淘汰是移动，不是删除**：合并 = 内容进新篇 + 旧篇留「被 X 取代」链接；退役 = 整篇移 `archive/docs/`，阅读版移 `archive/annotated/`。不重写正文、不替用户做合并决定、不动别人进行中的工作。

## 常用操作

| 任务 | 动作 |
|---|---|
| 收尾 | 更新 `STATE.md` 的「现在 / 进行中 / 下一步」，删掉过期的「关键链接」；核对 `TASKS.md` 的进行中 / 已完成；把当天 `journal/` 的结论归纳到 STATE / docs；实验完成 → 补「结论」；遗留阻塞写进「待决」；顺手看整理阈值 |
| 记任务 | 取下一个 `T-xxxx`（规则见「任务」）；写进 `TASKS.md`「待办」；现在就要做才放「进行中」，并在 `STATE.md` 引用 |
| 完成任务 | `TASKS.md` 勾 `[x]`、补 `完成 YYYY-MM-DD` 与结果链接；当天 journal 记一行；从 `STATE.md`「进行中」移除 |
| 看任务 | 读 `TASKS.md` 的「进行中 / 待办」；不要扫 `journal/` 找未完成项 |
| 开新实验 | 取下一个 `EXP-XXXX`（规则见「格式约定」）；建 `experiments/EXP-XXXX-slug/{README.md,config.yaml,scripts/}`（**不建产物目录**）；`README.md` 先填到「方法」；`STATE.md` 与当天 journal 各记一行（多 agent 时中途只记 BOARD 与自己那份） |
| 沉淀成文档 | 判类型 → `docs/{memory,research,plans}/`；按对应结构写；`STATE.md`「关键链接」挂上；相关实验「结论」同步；需要目录索引时再跑 `index-memory.py` |
| 立规 / 从 memory 提取 | 先问用户是否立规、归为哪一档；确认后祈使句移入 `RULES.md`，理由留原文档；新 ID 取最大号 +1 |
| 毕业规则到 `AGENTS.md` | 先问用户 → 搬进仓根 `AGENTS.md` → `RULES.md` 原条目标为已退役并注明去向；不要两边同时保留生效正文 |
| 毕业到项目 `./docs/` | 见 `references/migration.md`：先问用户 → 按项目格式**重写** → `STATE.md` 记一行 → 原件保留或移 `archive/docs/` |
| 检验 / 按需索引 | `check-memory.py` 检查（`--json` 可机读，`--limit` 控制列表长度）；`find-memory.py` 查 tag / 无 tag / 孤儿；目录看不清时再用 `index-memory.py`、`index-experiments.py` 生成索引；语义见「索引与检验」 |
| 整理 | 见「整理与滚动归档」；只提示不自动 |
| 归档 | 实验 / 退役文档移入 `archive/`，并在 `archive/LOG.md` 追加一行（日期 / 原路径 / 去向 / 原因或取代者） |
| 同步远程 | 见「远程增量同步」：摘要在前、水位在后，再做反向更新 |

## 多 agent 协作

多个 agent **同时**在同一个项目里干活才启用；单 agent 时 `agents/` 不存在，根 `STATE.md` 仍是全局入口。工作期间只写 BOARD 与自己子目录，收尾才写回全局；`TASKS.md` 是共享 backlog，工作期间不改，收尾由协调者统一对账。各 worktree 的 `./tmp/` 互不共享、**不会自动合并**——重要结论要在收尾时显式同步到共享位置，不能假设 BOARD 或本地 `STATE.md` 跨 worktree 可见。任务板格式与认领规则见 `references/multi-agent.md`。

## 格式约定

- **时间戳**：journal 文件名 `YYYY-MM-DD.md`；文档日期看 mtime（需要时正文写 `YYYY-MM-DD`）；行内时间 `HH:MM`。用本地时间。
- **链接**：文档间引用用 **Markdown 链接**，路径从项目根写、以 `./tmp/` 开头：`[延迟笔记](./tmp/docs/research/latency-notes.md)`——不用管当前文件在哪一层，人和 agent 都能直接定位。按文件相对写（`[x](../research/x.md)`）也照样解析，且优先按文件相对解析。Obsidian 习惯的 wiki 形式 `[[…]]` 保留兼容：`[[./tmp/docs/research/x]]` 与 `[[docs/research/x]]` 等价（`./`、`tmp/` 前缀会剥掉），`[[x]]` 裸 basename 只在唯一时有效。两种都可带 `#标题` 锚点与别名，都由 `check-memory.py` 解析。结论指向实验目录里的聚合文件或 `outputs/` 里的实际路径；不复制整表或全量数字，关键数字必须带来源链接（口径以实验目录里的聚合文件为准，没有时才以 `outputs/` 为准）。
- **basename 唯一（限于 `docs/`）**：`docs/` 内文件名不得重复；实验等按路径引用的文件可以重名。裸 basename 命中多份时检查工具报歧义。
- **实验 ID**：`EXP-0001`，四位零填充、单调递增、**永不复用**（含归档）。目录名 `EXP-0001-<slug>`，slug 小写 kebab-case、≤5 词。新建时扫 `experiments/` 与 `archive/` 取最大编号 +1。
- **任务 ID**：`T-0001`，四位零填充、单调递增、**永不复用**（含归档）。新建时扫 `TASKS.md` 与 `archive/tasks/` 取最大编号 +1；条目格式见「任务」。
- **文件命名**：文档用英文 kebab-case（`storage-latency-model.md`）；标题可以中文，文件名保持跨平台稳定。
- **`remote/`**：一天一份摘要，每次追加 `## HH:MM` 小节；头部必备**范围**、**抓取时间**、**是否降级**三行。

### 各类文件的结构

结构的价值是**扫一眼就知道去哪找**；字段名不硬性，但小节顺序尽量保持。

- `STATE.md`：`## 现在` → `## 进行中` → `## 下一步` → `## 待决 / 阻塞` → `## 关键链接` → `## 已毕业`（骨架见「惰性初始化」）。
- `TASKS.md`：`## 进行中` → `## 待办` → `## 已完成（最近 60 天）`（条目格式见「任务」）。
- 实验 `README.md`：`状态` → `问题` → `假设` → `方法` → `结果` → `结论` → `未决` → `运行记录`（每行指向 `outputs/` 实际产物）；「结果」写结论性数字 + 实验目录里聚合文件的链接（可内嵌 ≤5 行摘要，注明完整数据所在），原始明细仍留 `outputs/`。初期只填到「方法」，跑完再补结论。
- `annotated/<topic-slug>`：形态不限——`<slug>.md` 纯讲解、`<slug>.<ext>` 带注释的源码片段、`<slug>/` 主题目录（**默认单文件，多份文件才建目录**；geeklens 产出的阅读版走这一格）。**硬要求**：`tags` 写在 front-matter（第一个是主 tag，`find-memory.py --tag` 靠它找到），从项目源码摘来的代码记来源（路径 + commit/日期），放文件顶部或同目录的入口文件（拆分阅读版时是 `README.md`）。
- `docs/` 的演示类内容无独立形态要求——slides、一页纸、demo 脚本、html 成品放文档旁或同目录 `assets/` 即可。

### 文档 front-matter（极简）

只留一个字段，没有 tag 的文档**不写 front-matter**：

```yaml
---
tags: [storage, cache-eviction]
---
```

原来的 `type` / `status` / `title` / `created` / `related` 字段都不要了：分别看子目录、位置（`docs/` 活、`archive/docs/` 退役）、正文 H1、mtime / git、正文链接。

- **tag 只写 front-matter**，不用行内 `#tag`（代码块里会误报）；小写 kebab-case，一篇 1~3 个，第一个是**主 tag**。
- **优先复用已有 tag**，避免 `cache` / `caching` / `缓存` 这类同义变体。`check-memory.py` 的「tag 规范」小节会提示大写、非 kebab、超过 3 个、以及词干相近的变体。
- **退役不靠字段**：正文留一条「被 … 取代」的链接，再整篇移 `archive/docs/`；链接断了下一次检查会报出来。

### journal 条目

```markdown
- 15:30 做了什么 / 观察到什么 / 为什么
```

一行一条，不要求完整句子或排版；一个文件对应一天，只追加，不回头整理。

### `docs/` 的门槛

`docs/` 和 `scratch/` 的区别不是“沉淀程度”，而是**是否值得留**：

| | 想留吗 | 组织方式 | 时间性 |
|---|---|---|---|
| `scratch/` | 不想（丢了不心疼） | 无 | 当下草稿 |
| `journal/` | 想留（作为**记录**） | 无，按时间 | 强——“哪天发生的” |
| `docs/` | 想留（作为**知识**） | 有，按主题 | 弱——与时间脱钩 |

进 `docs/` 要同时满足两点：① **时间脱钩**——不知道当时上下文也读得懂；② **有人会来查**——未来的决定 / 实验会回头指向它。不要求完全定论：未成熟可先写并说明局限；拿不准是否值得留的观察先记 `journal/`。

### 产物元数据（可选）

`outputs/` 不要求自带元数据。若希望产物能自证出处，让程序写一份 sidecar（建议 `<产物名>.meta.json`，与产物同目录，程序写、人不用手填；字段可裁剪）：

```json
{
  "experiment": "EXP-0001",
  "command": "python scripts/run.py --config config.yaml",
  "started_at": "2026-09-27T15:30:12+08:00",
  "duration_s": 123.4,
  "git": { "rev": "abc1234", "dirty": true },
  "inputs": ["config.yaml"],
  "artifacts": [{ "path": "metrics.csv", "bytes": 2048 }],
  "status": "ok"
}
```

`status` 建议记 `ok | failed | interrupted`——失败 / 中断的产物同样值得留。

## 惰性初始化（首次写入时）

**没有独立的「初始化」步骤**：只读（冷启动、查资料）不创建任何东西。触发条件：第一次要**写入** `./tmp/`，且 `./tmp/README.md` 不存在。此时只做这套最小动作：

1. 确认当前目录是项目根（`./tmp/` 建在这里，不是子目录）。
2. 若 `./tmp/` 已存在但没有 `README.md`，先按 `references/migration.md` §2 接管：问用户、并入 `tmp/scratch/` 或挪走，不要默默接手。
3. 确保 `.gitignore` 有 `/tmp/`；已有规则就不重复加。
4. 复制 `assets/tmp-readme.md` 成 `./tmp/README.md`。
5. `./tmp/STATE.md` 落一个最小骨架（见下）。
6. **不复制工具**：检查 / 索引脚本直接从本 skill 的 `assets/` 运行（命令见「索引与检验」），`./tmp/` 里不留脚本副本。项目里若已有旧版的 `tmp/scripts/`，提示用户可以删掉。
7. **只创建这次要写的路径**（加上面的入口文件）；其余目录用到再建。`RULES.md` 不预先创建，第一条规则出现时才写；`TASKS.md` 同样等第一条任务出现时才建。

第 3、4 步是**不可逆保护**：少了 `.gitignore`，过程记忆会被提交进版本库、以后 `git clean -fdx` 会连它一起清掉；少了 `README.md`，以后没人知道这个目录不是垃圾。

### 1. 项目 `.gitignore` 追加

```gitignore
# ./tmp —— 过程性记忆，默认不进版本库（整个目录）
/tmp/
```

### 2. `./tmp/STATE.md`（最小骨架）

入口文件，覆盖式更新；初期就是空的，有内容再填：

```markdown
# STATE

## 现在

## 进行中

## 下一步

## 待决 / 阻塞

## 关键链接

## 已毕业
```
