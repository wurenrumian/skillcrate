---
name: project-memory
description: 在项目根 ./tmp/ 维护项目记忆、实验记录与当前状态（过程进 ./tmp/，结论进 ./docs/）。工作目录存在 ./tmp/ 时自动加载；用户要求记录、整理或查找项目记忆、研究 / 实验、进度、文档索引，或提到 journal、多 agent 协作时也使用。Maintain project memory, research notes, experiments and current state under ./tmp/.
---

# Project Memory

在项目根 `./tmp/` 下维护一份**过程性记忆**：现状、待办、研究笔记、实验定义与结果、踩过的坑，以及确认过的本机硬规则（`./tmp/RULES.md`）。

它**不是**面向读者的项目文档（那是 `./docs/`），也**不是**能随便 `rm -rf` 的临时目录——失败的尝试、没定论的探索和「当初为什么放弃」都留在这里。

---

## 核心纪律

1. **过程进 `./tmp/`，结论进 `./docs/`**。升级毕业前先问用户、按项目格式重写，并在 `STATE.md` 记清去向。
2. **捕获要轻，沉淀才排版**。随手观察追加 `journal/` 一行，新动作记 `TASKS.md` 一行；值得长期查才进 `docs/`。
3. **入口少而清**：看现状读 `STATE.md`；行动前读 `RULES.md`（有规则才有）；找待办读 `TASKS.md`（有任务才有）；查文档用 `find-memory.py --tag` 或直接扫目录，不必通读整个 `./tmp/`。
4. **实验定义、提炼聚合与原始产物分开，产物不覆盖**。定义与结论放 `experiments/EXP-XXXX-slug/`，原始运行产物只增不改放 `outputs/<run>/`（聚合落位见下）。
5. **只读不建，按需建目录**。首次写入才初始化入口文件；其余目录和 `RULES.md` / `TASKS.md` 用到再建。
6. **移动是常态，删除是例外**。退役内容移进 `archive/` 并在 `archive/LOG.md` 记一行；只有 `scratch/` 随时可删，不做批量删除。
7. **各守各的分工**：`STATE.md` 管「现在怎样」（任务只引 `T-xxxx`，不抄详情），`TASKS.md` 管「还有啥没做」，`journal/` 管「发生了什么」，`RULES.md` 只放可执行的本机硬规则（理由留 `docs/memory/`，提取是**移动**不是复制；规则冲突先问用户，不擅自改约束）。
8. **多 agent 只动自己的地盘，多 worktree 不共享 `./tmp/`**。并行才建 `agents/`：在 `BOARD.md` 认领即锁，中途不改 `TASKS.md` 和全局 `STATE.md`，收尾由协调者统一对账（见 `references/multi-agent.md`）；各 worktree 的 `./tmp/` 互不可见且不会自动合并，重要结论收尾显式同步。长期维护（约一个月以上）的 worktree 可以有自己的 `./tmp`，是否建立由用户决定；短期并行 worktree 不建。

---

## 目录结构（按需创建，默认不进版本库）

```
./tmp/
├── README.md            # 目录说明与约定（首次写入从 assets/tmp-readme.md 复制）
├── STATE.md             # 【必读】现在 / 进行中 / 下一步 / 待决 / 关键链接 / 已毕业（<150 行）
├── RULES.md             # 【行动前读】本机硬规则，依据链回 docs/memory/（有规则才建）
├── TASKS.md             # 【找事做】进行中 / 待办 / 最近 60 天已完成（有任务才建）
├── .memory-cache.json   # 检查工具的增量缓存（可删）
├── journal/YYYY-MM-DD.md# 追加式时间线，一行一条，不排版
├── remote/              # 远程增量：cursor.json（覆盖写指针）+ YYYY-MM-DD.md（只增）
├── docs/
│   ├── memory/          # 决策、架构、约定、踩过的坑
│   ├── research/        # 研究讲解、分析长文、论文笔记
│   └── plans/           # 不动手验证的方案与路线图（动手验证开实验）
├── experiments/
│   └── EXP-0001-slug/   # README.md（实验卡）+ config.yaml + 提炼聚合结果 + scripts/
├── outputs/             # 原始运行产物（单次 run 一个目录，不覆盖）
├── annotated/           # 讲解落盘（calm-explain / geeklens 产物走这里，默认单文件）
├── agents/              # 多 agent 协作（并行才建）：BOARD.md + 各 agent 子目录
├── scripts/             # 跨实验复用的项目脚本（检查工具不放这里）
├── scratch/             # 唯一可随时删的草稿区
└── archive/             # LOG.md（追加日志）+ journal/ + remote/ + docs/ + annotated/ + tasks/ + EXP-XXXX/
```

`docs/index.md` 和 `experiments/INDEX.md` **不是标配**：多到看不清时才用脚本按需生成，随时可删。改动本目录表时同步更新 `assets/tmp-readme.md`。

---

## 冷启动与日常四拍

**冷启动（了解现状或接续之前的工作）**：
1. 读 `./tmp/STATE.md`（不存在说明尚未启用，按空状态继续——**只读不初始化**）。
2. 存在则读 `./tmp/RULES.md`（仓根 `AGENTS.md` 仍须遵守）与 `./tmp/TASKS.md`，挑出本次推进的 1~3 件。
3. 扫一眼最新一个 `./tmp/journal/*.md` 的尾部；有 `agents/` 时看一眼 `BOARD.md`。
4. 按 `STATE.md`「关键链接」按需读文档；找文档用 `find-memory.py --tag` 或直接看目录。仅在涉及远程同步、周检或用户提及时，才检查 `remote/cursor.json` 是否落后于 `origin/main`（滞后只**提示**，不自动 `fetch`）。

**日常四拍**：开工按冷启动定 1~3 件 → 过程中随手记 `journal/`、新任务记 `TASKS.md` → 收尾覆盖 `STATE.md`、对账 `TASKS.md`、journal 记一行、跑 `check-memory.py` → 每周同步远程、按需整理与归档。

---

## 写入路由

| 场景 | 写到哪 | 写什么 / 注意 |
|---|---|---|
| 随手观察 / 进展 | `journal/YYYY-MM-DD.md` | 一行一条，只追加不排版 |
| 新建 / 更新任务 | `TASKS.md` | `进行中` 1~3 条、`待办`、`已完成（最近 60 天）`；`STATE.md` 只引 `T-xxxx` |
| 会话收尾 | `STATE.md` | 覆盖更新现状、进行中、下一步、待决、关键链接（挂重要 `docs/` 与 `annotated/` 入口，过期移除）、已毕业（<150 行） |
| 确认硬性规则 | `RULES.md` | **先问用户**是否立规及档位（`禁止/必须/默认`）；每条带依据链接；不重复 `AGENTS.md` |
| 沉淀长期知识 | `docs/{memory,research,plans}/` | 须同时满足「脱离当时上下文也读得懂」且「以后会回头查」，重要文档挂入 `STATE.md`「关键链接」；`memory` 写「背景 → 决定 → 理由与代价 → 引用」，`research` 写「一句话 → 正文 → 证据 → 未决」，`plans` 写「目标 → 方案 → 备选与取舍 → 验证方式」 |
| 讲解落盘 | `annotated/<slug>` | 不必进 `docs/` 但值得回查的讲解，不限代码（`calm-explain` 完整档、`geeklens` 阅读版）；带 `tags`，阅读版另带源码来源（路径 + commit/日期），入口挂入 `STATE.md`「关键链接」 |
| 开新实验 | `experiments/EXP-XXXX-slug/` | 填实验卡到「方法」；原始产出放 `outputs/`，小聚合表留实验目录根 |
| 远程增量 | `remote/YYYY-MM-DD.md` + `cursor.json` | **先写摘要、后推水位**（详流程见 `references/remote-sync.md`）；进本地记忆必须用自己的话重写 |
| 退役 / 归档 | `archive/` + `archive/LOG.md` | 移动不删；退役文档正文留「被 X 取代」链接；`LOG.md` 追加一行（日期/原路径/去向/原因） |
| 临时草稿 | `scratch/` | 唯一可随时清的区域 |

---

## 实验与原始产物的边界

- **原始产物**（单次 run 的日志、metrics、检查点、图）→ `outputs/<run>/`：多、只增、可重建、可按单个实验清理（真删只限范围明确的可重建旧 run，并在实验卡「运行记录」留一行）；不往里塞人工整理的表。位置只记一处（有实验记进实验卡「运行记录」，无实验记当天 `journal/`）。
- **提炼后的聚合结果**（跨 run 汇总的指标表、对比图）→ **直接放实验目录根下**（与 `README.md` 同级，**不另开 `results/`**）。须同时满足三条：**会被结论引用、有人会回头查、体量小到能和实验卡一起看**；否则留在 `outputs/` 只给链接。
- **实验卡「结果」**：写 1~3 句结论和关键数字，链到聚合文件；需展示时内嵌 ≤5 行摘要并注明完整数据位置，不维护第二份全表。
- **跨实验横向对比** → `docs/research/` 一篇文档，数据文件放同目录 `assets/`。
- **聚合脚本与重算**：脚本放实验 `scripts/`（跨实验复用才升到 `tmp/scripts/`），在「方法」或「运行记录」写清生成命令。**重算不覆盖**：加日期或版本后缀写新文件。目录名只用 `experiments/` 与 `outputs/`，不建 `exp/`、`out/`、`results/` 等别名。
- **产物元数据 sidecar（可选）**：若需产物自证出处，由程序在同目录写 `<产物名>.meta.json`（含 `experiment / command / started_at / duration_s / git / inputs / artifacts / status`，`status` 为 `ok | failed | interrupted`），人不用手填。

---

## 格式与命名约定

时间戳一律取**系统真实本地时间**（`YYYY-MM-DD`、`HH:MM`），绝不凭印象编造。

**ID 与文件命名**：
- 实验 `EXP-0001-<slug>`（slug 小写 kebab-case ≤5 词）、任务 `T-0001`：单调递增、**永不复用**（新建时扫活文件 + `archive/` 取最大号 +1）；规则 `R-01` 同样递增永不复用（退役时在 `RULES.md` 划掉并标日期，不进 `archive/`）。
- 文档文件名用英文 kebab-case（`storage-latency-model.md`），标题可中文；**`docs/` 内 basename 必须唯一**。
- `STATE.md` 小节序：`现在` → `进行中` → `下一步` → `待决 / 阻塞` → `关键链接` → `已毕业`。
- `TASKS.md` 小节序：`进行中`（1~3 条）→ `待办` → `已完成（最近 60 天）`；阻塞原因写进 `STATE.md`，任务行只留 `· 阻塞：见 STATE`；实验里的可执行动作转成 `T-xxxx` 并互链。
- 实验 `README.md` 小节序：`状态` → `问题` → `假设` → `方法` → `结果` → `结论` → `未决` → `运行记录`（初期只填到「方法」，跑完补结论）。
- `remote/YYYY-MM-DD.md`：每次同步追加 `## HH:MM` 小节，头部必备**范围、抓取时间、是否降级**三行。

**高频格式样本**：

```markdown
# journal/YYYY-MM-DD.md 一行一条
- 15:30 做了什么 / 观察到什么 / 为什么

# TASKS.md 一行一条（[P0/P1/P2]、归属、截止均按需写，完成后勾 [x] 并补 完成 YYYY-MM-DD 与结果链接）
- [ ] **T-0001** [P1] 给 check-memory 加日常巡检 · 归属 EXP-0003 · 见 [设计](./tmp/docs/plans/daily-check.md)

# RULES.md 一行一条（强度只有 禁止 / 必须 / 默认；退役划掉标日期）
- **R-01** [禁止] 直接改动 outputs/ 历史产物；重跑写新目录。依据：[产物不可变](./tmp/docs/memory/outputs-immutable.md)
```

**`docs/` 与 `annotated/` 极简规范**：
- **Front-matter 只留 `tags`**（1~3 个小写 kebab-case，第一个为主 tag，优先复用已有 tag）；没有 tag 不写 front-matter。不写 `status` / `title` / `date`（由位置、H1、mtime 承担）：
  ```yaml
  ---
  tags: [storage, cache-eviction]
  ---
  ```
- **链接**：统一用 **Markdown 链接**，从项目根写 `./tmp/...`（如 `[笔记](./tmp/docs/research/x.md)`），文件相对路径和 `[[...]]` 兼容保留。关键数字带来源链接，不复制全表。演示类附件放文档旁或同目录 `assets/`。

---

## 规则毕业与文档升级

- **规则进 `AGENTS.md`**：先问用户 → 移入仓根 `AGENTS.md` → `RULES.md` 原条划掉并标去向，不两头保留生效正文。
- **文档进项目 `./docs/`**：先问用户 → 按项目格式**重写**（见 `references/migration.md`）→ `STATE.md`「已毕业」记一行 → 原件保留或移 `archive/docs/`。

---

## 检查工具与滚动整理

脚本位于本 skill 的 `assets/`（Python 3 标准库，**toolset 2**，**绝不复制进项目**；项目若留有旧版 `tmp/scripts/`，按提示删掉）。在项目根跑不用传 `--root`，子目录或指定路径加 `--root <项目根>/tmp`：

```bash
python "$SKILL/assets/check-memory.py"               # 结构 / 孤儿 / tag 规范 / 整理阈值（支持 --json / --limit 0 / --no-cache）
python "$SKILL/assets/find-memory.py" --tag <tag>    # 按 tag 找（可重复 AND；另有 --untagged / --orphans）
python "$SKILL/assets/index-memory.py"               # 按需生成 docs/index.md（派生物，可删，不手改）
python "$SKILL/assets/index-experiments.py"          # 按需生成 experiments/INDEX.md
```

**判定语义**：增量缓存在 `tmp/.memory-cache.json`（可删）；结构错（断链、裸 basename 歧义、`docs/` 重名）退出码 1；入链只算活目录（`docs/`、`experiments/`、`annotated/`、`STATE/RULES/TASKS.md`），`journal/`、`remote/`、`archive/`、`scratch/` 不计入链也不报断链；**孤儿** = 入链 0 且 mtime >30 天的 `docs/` 文档（只是复核线索）；链接解析忽略 `#锚点`/`?query`、支持目录与大小写不敏感 wiki；派生物 `docs/index.md`（含「正在关注」近 30 天 mtime 启发式与「全部文档」按主 tag 分组）、`experiments/INDEX.md` 与 `archive/LOG.md` 不参与检查。

**整理只提示、不自动执行**。`check-memory.py` 检出任一监控目录（`docs/{memory,research,plans}/`、`experiments/`、`annotated/`、`scripts/`、`archive/` 子目录）≥16 条（软）/ ≥20 条（硬），或 `journal/` 活跃月份 >2 个，或用户提出「整理一下」时提醒并按序执行：
1. 超过 60 天的整月 `journal/`、`remote/` 移进 `archive/{journal,remote}/YYYY-MM/`（不动 `cursor.json`）；超过 60 天的已完成任务按月移进 `archive/tasks/YYYY-MM.md` 并记 `archive/LOG.md`。
2. 跑检查修断链；孤儿与无 tag 清单交用户定去留（合并留「被 X 取代」链接，退役移 `archive/docs/`，阅读版移 `archive/annotated/`）。
3. 已完成且「未决」清空的实验移进 `archive/EXP-XXXX-slug/` 并记 `archive/LOG.md`。
4. 若之前生成过索引且已过期，再重跑索引脚本；当天 `journal/` 记一行整理结果。

---

## 惰性初始化（首次写入时）

触发条件：第一次要**写入** `./tmp/` 且 `./tmp/README.md` 不存在。只做最小动作：

1. 确认当前在项目根；若 `./tmp/` 已存在但无 `README.md`，先按 `references/migration.md` §2 问用户接管，别默默覆盖。
2. 确保项目 `.gitignore` 包含 `/tmp/`（防止过程记忆进版本库或被 `git clean -fdx` 误删）。
3. 复制 `assets/tmp-readme.md` 为 `./tmp/README.md`（防止别人误当临时目录删掉）。
4. 建最小 `./tmp/STATE.md` 骨架（六个空小节：`现在` / `进行中` / `下一步` / `待决 / 阻塞` / `关键链接` / `已毕业`）。
5. 只建这次要写的路径；不复制脚本，不预建 `RULES.md` / `TASKS.md` 和其他空目录。
