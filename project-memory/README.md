# project-memory

在项目根的 `./tmp/` 下维护一份**过程性记忆**：项目记忆、研究讲解、脚本、实验记录、实验结果、待办任务、当前状态与后续方向；已确认的硬性约束另提炼为 `./tmp/RULES.md`，作为 agent 的行动清单。

它**不是**项目文档。`./docs/` 是给项目读者的结论，`./tmp/` 是产生这些结论的过程。

## 何时用

- 用户说"记录一下 / 记一下这个结论 / 维护项目状态 / 当前进度 / 下一步 / 研究记录 / 实验记录 / 开个实验 / 记录实验结果 / 整理探索笔记 / 这些先别放进 docs"
- 用户说"记个待办 / 加个任务 / 看还有什么事没做 / 完成了这个任务 / 整理任务清单"
- 用户说"整理一下 tmp / 清理一下文档 / 按 tag 找文档 / 检查断链"
- 提到 project memory、journal、experiment run、文档索引、项目规则、多 agent 协作
- 用户 pull / fetch 之后要"同步一下远程 / 看看远程有什么变化"

## 核心规则

1. **`./tmp/` 只放过程，项目 `./docs/` 只放结论。** 探索中的、失败的、临时的内容进 `./tmp/`；稳定且对项目有价值的才"毕业"到 `./docs/`。
2. **实验定义、提炼结果与原始产物分开。** 定义与结论在 `experiments/`（小、稳定、人读，提炼后的聚合结果直接放实验目录），原始运行产物在 `outputs/`（多、只增、程序写）。
3. **捕获便宜，沉淀才排版。** 日常只往 `journal/` 追加一行或往 `TASKS.md` 记一条；值得长期查阅的知识才写 `docs/`（不要求完全定论）。
4. **原始产物不覆盖**，也不写进 `experiments/`；提炼后的聚合结果直接放实验目录，重算写新文件。
5. **一个必读入口 + 两个按需入口，索引按需。** 了解现状读 `./tmp/STATE.md`；行动前读 `./tmp/RULES.md`（有规则才存在）；找未完成的事看 `./tmp/TASKS.md`（有任务才存在）；找文档用 `find-memory.py --tag` 或直接看 `./tmp/docs/`，需要全量目录时才生成 `docs/index.md`。
6. **删除是最后手段，移动是常态。** 完成 / 废弃的东西默认移进 `archive/`；`scratch/` 可随时删；只有范围具体、依据清楚的程序产物或明确无保留价值的文件才真删。
7. **初始化是惰性的。** 只读不建；第一次**写入**时才落最小集合（`.gitignore` 规则、`README.md`、`STATE.md`）；`RULES.md`、`TASKS.md` 等第一条规则 / 任务出现时才建。检查工具不复制进项目，直接跑 skill 的 `assets/`。
8. **多 agent 只动自己的地盘**，任务在 `agents/BOARD.md` 认领（认领即锁）。
9. **远程信息只是原料**：远程的提交 / PR 增量进 `remote/`，再反过来更新本地记忆；`remote/cursor.json` 是唯一常驻的覆盖写指针，`docs/index.md` 若按需生成也只是可删的派生物。
10. **规则与理由分离**：可执行指令只写 `RULES.md`，理由与依据留在 `docs/memory/`；从 memory 提取规则是移动，不是复制。
11. **任务与状态分离**：`TASKS.md` 管任务清单（未完成 + 最近完成），`STATE.md` 管现在的样子，`journal/` 管发生过什么；任务详情只在 `TASKS.md`，`STATE.md` 只引用 `T-xxxx`。

## 目录结构

`./tmp/` 是整个目录默认不进版本库的**唯一根**，顶层（除 `scratch/` 外）受"不可随意删"约定保护。目录**按需创建**——下面列的是「该放哪」，不是启动时全建出来。

```
./tmp/
├── README.md            # 这目录是什么、"顶层不可随意删"的约定、入口指引
├── STATE.md             # 【必读】现在 / 进行中 / 下一步 / 待决 / 关键链接
├── RULES.md             # 【行动前读】本机硬性规则；正文唯一处，依据链回 docs/memory/
├── TASKS.md             # 【找事做】未完成任务：进行中 / 待办 / 最近完成（有任务才建）
├── .memory-cache.json   # 检查工具的增量缓存（可删）
├── journal/             # 追加式时间线，一天一个文件
├── remote/              # 远程仓库增量：cursor.json 水位 + 每次同步的摘要
├── docs/                # 沉淀后的稳定内容：memory/ research/ plans/（不预建 index）
├── experiments/         # 实验的「定义与结论」（不含产物）
│   └── EXP-XXXX-slug/   # 每个实验一个目录（README.md 是实验卡，不是索引）
├── outputs/             # 所有程序产物；内部结构自定
├── annotated/           # 需着重讲解 / 强调的代码
├── agents/              # 多 agent 协作：BOARD.md + 各 agent 子目录（并行才建）
├── scripts/             # 实验 / 分析脚本（检查工具不在这里）
├── scratch/             # 真正的草稿，允许随时删
└── archive/             # 退役内容：LOG.md + journal/ remote/ docs/ annotated/ tasks/ EXP-XXXX-slug/
```

`docs/index.md` 与 `experiments/INDEX.md` 不是目录标配，只在目录多到看不清时按需生成，可随时删；`archive/LOG.md` 是追加式日志，首次归档时创建。

## 冷启动协议

1. 读 `./tmp/STATE.md`。不存在说明还没有任何记忆，按空状态继续——**只读不初始化**。
2. 读 `./tmp/RULES.md`（存在才读）；仓根 `AGENTS.md` 仍要遵守。
3. 读 `./tmp/TASKS.md`（存在才读）：看「进行中」与「待办」，确定这次要推进的 1~3 件。
4. 读最新一个 `./tmp/journal/*.md` 的尾部。
5. 看 `./tmp/remote/cursor.json`（存在才看）：与 `origin/main` 对不上或已过一周，提示用户"要不要同步一次远程"——只提示，不自动联网。
6. 按 `STATE.md` 的「关键链接」按需读对应 `docs/` 文档或 `experiments/*/README.md`；找实验直接看 `./tmp/experiments/`（多到看不清时再生成 `INDEX.md`），找文档用 `find-memory.py --tag` 或直接看 `./tmp/docs/`。存在 `./tmp/agents/` 时看一眼 `BOARD.md` 的认领情况。
7. 只在必要时才深入 `outputs/`；怀疑文档过期时跑 `check-memory.py` 看孤儿与断链。

## 其他要点

- **文档约定**：`docs/` 文档只有 H1 + 正文 + `tags` + 引用链接；front-matter 只保留 `tags`（第一个是主 tag）；引用用 Markdown 链接、路径 `./tmp/` 开头（如 `[x](./tmp/docs/research/x.md)`；文件相对写法也认），Obsidian 的 wiki 形式也兼容（`[[./tmp/docs/research/x]]`、`[[docs/research/x]]`、唯一时的 `[[x]]`）；`docs/` 内文件名不重复，实验等按路径引用的文件可以重名。
- **项目规则**：`RULES.md` 手写维护，格式为 `R-xx + 禁止/必须/默认 + 指令 + 依据`。是否立规、归为哪一档先问用户；理由留 `docs/memory/`，提取是移动而不是复制。团队规则毕业进仓根 `AGENTS.md`。
- **任务**：`TASKS.md` 只放未完成与最近完成，格式 `- [ ] **T-0001** [P1] 标题 · 链接`；`STATE.md` 只引用 `T-xxxx`，没有任务就留空。完成超过 60 天滚到 `archive/tasks/`；日常循环见 `SKILL.md`。
- **索引**：`docs/index.md` 与 `experiments/INDEX.md` 是**按需生成**的派生物，不是目录标配；不手改、可随时删，目录少时直接看或用 `find-memory.py --tag`。`archive/LOG.md` 是追加式日志（首次归档时创建），不是导航索引。
- **检查**：脚本在 skill 的 `assets/` 里直接跑、**不复制进项目**（`python "$SKILL/assets/check-memory.py"`，项目根下不用传 `--root`）。`check-memory.py` 一次跑完断链 / 歧义 / 重名 / 孤儿 / 无 tag / tag 规范 / 整理阈值（`--limit 0` 不截断）；`find-memory.py` 查 tag / 无 tag / 孤儿；目录看不清时再用 `index-memory.py`、`index-experiments.py` 生成索引。解析结果缓存在 `.memory-cache.json`（按 mtime + size + 活目录归属命中，`--no-cache` 可绕过）。孤儿只是复核线索，不是删除结论。
- **链接判定**：带 `#锚点` 的 Markdown 链接、指向目录的链接、`./tmp/` 开头（从项目根看）与文件相对两种写法、Windows / macOS 上大小写不一致的 wiki 链接都算有效；wiki 目标的 `./`、`tmp/` 前缀会先剥掉再按 tmp 根解析（`[[./tmp/docs/x]]` 与 `[[docs/x]]` 等价）；`journal/`、`remote/`、`archive/`、`scratch/` 里的链接不计入入链，也不报断链。
- **整理**：目录条目 ≥16（软）/ ≥20（硬）、`journal/` 活跃月份 >2 时提示——`check-memory.py` 的「整理」小节直接给数，不用手动数；旧整月滚到 `archive/`，退役文档移 `archive/docs/`，每次归档在 `archive/LOG.md` 追加一行——移动，不删。
- **写入协议**、**惰性初始化的落盘模板**（`assets/tmp-readme.md`）、**实验 ID / journal 格式**见 `SKILL.md`；多 agent 协作见 `references/multi-agent.md`。
- **毕业 / 接管既有 tmp / 旧版 front-matter 迁移**见 `references/migration.md`。
- **远程增量同步**（`remote/` 的 cursor 字段、`git` / `gh` 命令、摘要模板、坑）见 `references/remote-sync.md`。
- `docs/` 的门槛：进 `docs/` 要同时满足 ① 时间脱钩（不知道上下文也读得懂）、② 有人会来查。拿不准就先留 `journal/`。
- 链接优先用 Markdown 相对链接（wiki 形式也认）；结论指向 `outputs/` 里的实际路径，关键数字带链接，不复制整表。
- **聚合统计分两档**：原始运行产物（单次 metrics / 日志 / 检查点）留 `outputs/<run>/`；被结论引用、人工核对过、体量小的汇总表 / 指标文件直接放实验目录（能由 `outputs/` + 脚本重建），README「结果」给结论与链接；跨实验对比写 `docs/research/`；不另开 `results/` 子目录，顶层也不建 `exp/`、`out/` 等别名。

## 维护与同步

这个 README 只做快速入口、安全边界和常用命令；详细流程以 `SKILL.md` 为准。改规则时同步这几对文件：

| 改什么 | 同步到 |
|---|---|
| 目录结构 | `SKILL.md` 目录树 ↔ `assets/tmp-readme.md` 目录表 |
| 实验 / 产物 / 聚合统计的边界 | `SKILL.md` ↔ `README.md` ↔ `assets/tmp-readme.md` |
| 项目规则（正文唯一处 / 依据 / 毕业） | `SKILL.md` ↔ `README.md` ↔ `assets/tmp-readme.md` |
| 任务（ID / 条目格式 / 日常循环 / 归档） | `SKILL.md` ↔ `README.md` ↔ `assets/tmp-readme.md` ↔ `tests/tmp/TASKS.md` |
| 文档约定（tag / 链接 / 索引 / 检查 / 整理） | `SKILL.md` ↔ `README.md` ↔ `assets/tmp-readme.md` |
| 迁移 / 毕业流程 | `references/migration.md` ↔ `SKILL.md` 常用操作 |
| 脚本行为 | `assets/` 工具集 ↔ `tests/tmp/` 样本 ↔ `tests/run_tests.py` |
| 工具分发（不复制进项目 / `--root` 默认值） | `SKILL.md`「索引与检验」↔ `assets/tmp-readme.md`「检查与索引」 |

改完脚本或规则先跑 `python tests/run_tests.py`，全绿再提交。

## 安装

把本目录复制或软链到 agent 的 skills 目录，目录名须与 frontmatter 的 `name:`（`project-memory`）一致：

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.config\opencode\skills\project-memory"
```

或用 Skills CLI 只装这一个（`skillcrate` 仓）：

```bash
npx skills add wurenrumian/skillcrate --skill project-memory --global --yes
```

## 目录内容

- `SKILL.md` — skill 本体。
- `assets/tmp-readme.md` — 首次写入时原样复制到项目的 `./tmp/README.md`。
- `assets/memory_lib.py` — 扫描 / 解析 / 链接解析 / 统计的共享逻辑。
- `assets/check-memory.py` — 检查入口（断链、歧义、重名、孤儿、tag）。
- `assets/find-memory.py` — 查询入口（`--tag`、`--untagged`、`--orphans`）。
- `assets/index-memory.py` — 按需生成 `docs/index.md`。
- `assets/index-experiments.py` — 按需生成 `experiments/INDEX.md`。
- `tests/` — 工具集的回归测试与最小样本库，`python tests/run_tests.py`；性能基准 `python tests/bench.py`。
- `references/multi-agent.md` — 多 agent 协作的任务板格式与认领规则。
- `references/remote-sync.md` — 远程增量同步：水位、`git` / `gh` 命令、摘要模板、边界。
- `references/migration.md` — 毕业到项目 docs、接管既有 `tmp/`、旧版记忆升级。

## 相关

- `geeklens` — 聚焦代码阅读版，产物落 `./tmp/annotated/`。
- `host-memory` — 主机级、跨项目的记忆。
