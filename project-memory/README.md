# project-memory

在项目根的 `./tmp/` 下维护一份**过程性记忆**：项目记忆、研究讲解、脚本、实验记录、实验结果、待办任务、当前状态与后续方向；已确认的硬性约束另提炼为 `./tmp/RULES.md`，作为 agent 的行动清单。

它**不是**项目文档。`./docs/` 是给项目读者的结论，`./tmp/` 是产生这些结论的过程。

## 何时用

- 用户说"记录一下 / 记一下这个结论 / 维护项目状态 / 当前进度 / 下一步 / 研究记录 / 实验记录 / 开个实验 / 记录实验结果 / 整理探索笔记 / 这些先别放进 docs"
- 用户说"记个待办 / 加个任务 / 看还有什么事没做 / 完成了这个任务 / 整理任务清单"
- 用户说"整理一下 tmp / 清理一下文档 / 按 tag 找文档 / 检查断链"
- 提到 project memory、journal、experiment run、文档索引、项目规则、多 agent 协作
- 用户 pull / fetch 之后要"同步一下远程 / 看看远程有什么变化"

## 核心纪律

1. **过程进 `./tmp/`，结论进 `./docs/`。** 升级毕业前先问用户、按项目格式重写，并在 `STATE.md` 记清去向。
2. **捕获要轻，沉淀才排版。** 日常只往 `journal/` 追加一行或往 `TASKS.md` 记一条；值得长期查阅才进 `docs/`。
3. **入口少而清。** 看现状读 `./tmp/STATE.md`；行动前读 `./tmp/RULES.md`（存在才读）；找待办看 `./tmp/TASKS.md`（存在才读）；找文档用 `find-memory.py --tag` 或直接看 `./tmp/docs/`，按需生成索引。
4. **实验定义、提炼聚合与原始产物分开，产物不覆盖。** 定义、结论与少量提炼聚合结果放 `experiments/EXP-XXXX-slug/`（不另开 `results/`，重算加后缀不覆盖），原始运行产物只增不改放 `outputs/<run>/`。
5. **只读不建，按需建目录。** 首次写入才落最小集合（`.gitignore` 规则、`README.md`、`STATE.md`）；`RULES.md`、`TASKS.md` 等用到再建。检查工具不复制进项目，直接跑 skill 的 `assets/`。
6. **移动是常态，删除是例外。** 退役内容移进 `archive/` 并在 `archive/LOG.md` 记一行；只有 `scratch/` 可随时删，不做批量删除。
7. **各守各的分工。** `STATE.md` 管现状（任务只引 `T-xxxx`，重要文档与阅读版入口挂入「关键链接」），`TASKS.md` 管未完成与最近 60 天已完成，`journal/` 管发生过什么，`RULES.md` 只放本机可执行硬规则（理由留 `docs/memory/`，提取是移动不是复制）。
8. **多 agent 只动自己的地盘，多 worktree 不共享 `./tmp/`。** 并行才建 `agents/`，在 `BOARD.md` 认领即锁，收尾统一对账；各 worktree 的 `./tmp/` 不自动合并。

## 目录结构

`./tmp/` 是整个目录默认不进版本库的**唯一根**，顶层（除 `scratch/` 外）受"不可随意删"约定保护。目录**按需创建**：

```
./tmp/
├── README.md            # 目录说明与约定（首次写入从 assets/tmp-readme.md 复制）
├── STATE.md             # 【必读】现在 / 进行中 / 下一步 / 待决 / 关键链接 / 已毕业
├── RULES.md             # 【行动前读】本机硬规则；正文唯一处，依据链回 docs/memory/
├── TASKS.md             # 【找事做】进行中 / 待办 / 最近 60 天已完成（有任务才建）
├── .memory-cache.json   # 检查工具的增量缓存（可删）
├── journal/             # 追加式时间线，一天一个文件
├── remote/              # 远程仓库增量：cursor.json 水位 + 每次同步的摘要
├── docs/                # 沉淀后的稳定内容：memory/ research/ plans/（不预建 index）
├── experiments/         # 实验定义、结论与少量提炼聚合结果（不含原始产物）
│   └── EXP-XXXX-slug/   # 每个实验一个目录（README.md 是实验卡，不是索引）
├── outputs/             # 原始运行产物（单次 run 一个目录，不覆盖）
├── annotated/           # 代码阅读版（geeklens 产物走这里）
├── agents/              # 多 agent 协作：BOARD.md + 各 agent 子目录（并行才建）
├── scripts/             # 跨实验复用脚本（检查工具不放这里）
├── scratch/             # 唯一可随时删的草稿区
└── archive/             # 退役内容：LOG.md + journal/ remote/ docs/ annotated/ tasks/ EXP-XXXX-slug/
```

`docs/index.md` 与 `experiments/INDEX.md` 不是目录标配，只在目录多到看不清时按需生成，可随时删；`archive/LOG.md` 是追加式日志，首次归档时创建。

## 冷启动

1. 读 `./tmp/STATE.md`（不存在说明尚未启用，按空状态继续——**只读不初始化**）。
2. 存在则读 `./tmp/RULES.md`（仓根 `AGENTS.md` 仍须遵守）与 `./tmp/TASKS.md`，确定本次推进的 1~3 件。
3. 扫最新一个 `./tmp/journal/*.md` 的尾部；有 `agents/` 时看一眼 `BOARD.md`。
4. 按 `STATE.md`「关键链接」按需读文档；找文档用 `find-memory.py --tag` 或直接看目录。仅在涉及远程同步、周检或用户提及时，才检查 `remote/cursor.json` 是否落后于 `origin/main`（只提示，不自动联网）。

## 其他要点

- **文档约定**：front-matter 只留 `tags`（1~3 个小写 kebab-case，第一个为主 tag）；引用用 Markdown 链接（`./tmp/...` 开头，文件相对与 `[[...]]` 兼容）；`docs/` 内文件名不重复。三类骨架：`memory`（背景 → 决定 → 理由与代价 → 引用）、`research`（一句话 → 正文 → 证据 → 未决）、`plans`（目标 → 方案 → 备选与取舍 → 验证方式）。
- **检查与索引**：脚本在 skill 的 `assets/` 直接跑（`python "$SKILL/assets/check-memory.py"`，项目根下不用传 `--root`）。`check-memory.py` 一次查断链 / 歧义 / 重名 / 孤儿 / 无 tag / tag 规范 / 整理阈值；`find-memory.py` 查 tag / 无 tag / 孤儿；`index-memory.py` 与 `index-experiments.py` 按需生成索引。缓存存于 `.memory-cache.json`（`--no-cache` 绕过）。
- **整理**：`docs/{memory,research,plans}/`、`experiments/`、`annotated/`、`scripts/`、`archive/` 子目录任一 ≥16 条（软）/ ≥20 条（硬），或 `journal/` 活跃月份 >2 时提示整理；超过 60 天的整月 `journal/`、`remote/` 与已完成任务滚进 `archive/`，移动不删。
- **专项手册**：多 agent 协作见 `references/multi-agent.md`；毕业 / 接管既有 `tmp/` / 旧版迁移见 `references/migration.md`；远程增量同步见 `references/remote-sync.md`。

## 维护与同步

这个 README 只做快速入口、安全边界和常用命令；详细流程以 `SKILL.md` 为准。改规则时同步这几对文件：

| 改什么 | 同步到 |
|---|---|
| 目录结构 | `SKILL.md` 目录树 ↔ `assets/tmp-readme.md` 目录表 |
| 实验 / 产物 / 聚合统计边界 | `SKILL.md`「实验与原始产物的边界」↔ `README.md` ↔ `assets/tmp-readme.md` |
| 项目规则与任务格式 | `SKILL.md`「格式与命名约定」↔ `README.md` ↔ `assets/tmp-readme.md` ↔ `tests/tmp/TASKS.md` |
| 迁移 / 毕业流程 | `references/migration.md` ↔ `SKILL.md`「规则毕业与文档升级」 |
| 脚本行为与整理阈值 | `assets/` 工具集 ↔ `SKILL.md`「检查工具与滚动整理」↔ `assets/tmp-readme.md` ↔ `tests/run_tests.py` |

改完脚本或规则先跑 `python tests/run_tests.py`，全绿再提交。

## 安装

```bash
npx skills add wurenrumian/skillcrate --skill project-memory --global --yes
```

或直接复制到 agent 的 skills 目录（目录名须与 frontmatter 的 `name: project-memory` 一致）。

## 目录内容

- `SKILL.md` — skill 本体。
- `assets/tmp-readme.md` — 首次写入时原样复制到项目的 `./tmp/README.md`。
- `assets/memory_lib.py` — 扫描 / 解析 / 链接解析 / 统计的共享逻辑。
- `assets/check-memory.py` — 检查入口（断链、歧义、重名、孤儿、tag、整理阈值）。
- `assets/find-memory.py` — 查询入口（`--tag`、`--untagged`、`--orphans`）。
- `assets/index-memory.py` — 按需生成 `docs/index.md`。
- `assets/index-experiments.py` — 按需生成 `experiments/INDEX.md`。
- `tests/` — 回归测试与最小样本库，`python tests/run_tests.py`；性能基准 `python tests/bench.py`。
- `references/multi-agent.md` — 多 agent 协作的任务板格式与认领规则。
- `references/remote-sync.md` — 远程增量同步：水位、`git` / `gh` 命令、摘要模板、边界。
- `references/migration.md` — 毕业到项目 docs、接管既有 `tmp/`、旧版记忆升级。

## 相关

- `geeklens` — 聚焦代码阅读版，产物落 `./tmp/annotated/`。
- `host-memory` — 主机级、跨项目的记忆。
