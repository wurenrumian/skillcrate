# ./tmp — 项目过程性记忆

> **这个目录不是临时垃圾。** 顶层内容（除 `scratch/` 外）是开发与研究探索的过程记忆，**不要用 `git clean`、清理脚本或手工批量删除**。
> `scratch/` 可以随时删；其余内容退役时移进 `archive/`。只有范围具体、依据清楚的程序产物或明确无保留价值的文件才真删。

## 这是什么

- 探索中的、失败的、临时的、还没定论的东西都在这里。
- 项目正式文档在 `./docs/`；本目录只保存"过程"。值得长期查阅的知识才"毕业"到 `./docs/`（不要求完全定论）。

## 先看哪里

1. `STATE.md` — 当前状态与下一步
2. `RULES.md` — 本机 agent 的行动约束（存在才读；团队规则仍看仓根 `AGENTS.md`）
3. `TASKS.md` — 还有哪些事没做：进行中 / 待办 / 最近完成（存在才读）
4. `journal/` — 最近的原始记录
5. `remote/` — 上次同步拉到的远程变化（同步过才有）
6. 找文档：直接看 `docs/`，或用 `find-memory.py --tag`；目录多到看不清时再生成 `docs/index.md`
7. 找实验：直接看 `experiments/`；多到看不清时再生成 `experiments/INDEX.md`
8. `archive/LOG.md` — 退役内容与原因（追加式）
9. 其余按需：`experiments/*/README.md`、`docs/`、多 agent 时的 `agents/BOARD.md`

## 目录

| 目录 | 用途 | 可删？ |
|---|---|---|
| `STATE.md` | 现状 / 进行中 / 下一步 / 待决 / 关键链接 / 已毕业 | 否 |
| `RULES.md` | 本机硬性规则：ID / 强度 / 指令 / 依据；正文唯一处 | 否 |
| `TASKS.md` | 未完成任务：进行中 / 待办 / 最近完成（有任务才建） | 否 |
| `.memory-cache.json` | 检查工具的增量缓存（可随时删） | **可以** |
| `docs/{memory,research,plans}/` | 沉淀后的稳定内容；不预建 README / 索引 | 否 |
| `journal/` | 追加式时间线 | 否 |
| `remote/` | 远程仓库增量：水位 `cursor.json` + 每次同步的摘要 | 否（`cursor.json` 会被覆盖） |
| `experiments/` | 实验的定义与结论；提炼后的聚合结果直接放实验目录，「结果」只留结论与链接 | 否 |
| `outputs/` | 原始运行产物（单次 run 一个目录，内部结构自定）；单个过期实验的产物可删，整目录不批量清 | 部分 |
| `annotated/` | 代码讲解与带注释的源码片段 | 否 |
| `agents/` | 多 agent 协作：BOARD.md 任务板 + 各 agent 子目录 | 否 |
| `scripts/` | 跨实验复用的项目脚本（单实验脚本放各自实验目录 `scripts/`；检查工具不在这里，直接从 skill 的 `assets/` 跑） | 否 |
| `scratch/` | 草稿、一次性文件 | **可以** |
| `archive/` | 退役内容：`LOG.md` + `journal/YYYY-MM/`、`remote/YYYY-MM/`、`docs/`、`annotated/`、`tasks/YYYY-MM.md`、`EXP-XXXX-slug/` | 否 |

> 目录按需创建：还没出现的目录只是还没用到。
> `docs/index.md`、`experiments/INDEX.md` 不是目录标配，只在目录多到看不清时按需生成；生成物可随时删。

## 文档约定

- `docs/` 文档只有三种手写内容：**H1 标题、正文、`tags`**；没有 status / title / date 字段——位置就是状态（`docs/` 活、`archive/docs/` 退役）。
- `tags` 只写 front-matter，1~3 个，小写 kebab-case，**第一个是主 tag**；没有 tag 就不写 front-matter。
- 引用写成 Markdown 链接、路径 `./tmp/` 开头（如 `[延迟笔记](./tmp/docs/research/latency-notes.md)`；文件相对写法也认；带 `#标题` 锚点、指向目录都行），不写裸 ID；文末可放一节「引用」集中列出。
- `docs/` 内文档文件名不得重复；实验等按目录路径引用的文件可以重名。裸 basename 链接命中多个文件时，检查工具会报歧义。
- `docs/index.md`、`experiments/INDEX.md` 是按需生成的派生物，不手改、可随时删；`archive/LOG.md` 只追加。
- `.memory-cache.json` 是增量缓存，可随时删；`--no-cache` 强制全量解析。

## 项目规则

- `RULES.md` 是**手写**的本机行动清单；第一条规则出现时才创建。
- 一行一条：`- **R-01** [禁止|必须|默认] 指令。依据：[说明](./tmp/docs/memory/x.md)`。
- 是否立规、归为哪一档先问用户；ID 递增、永不复用，退役时划掉并标日期。
- 祈使句搬进 `RULES.md`，理由留在 `docs/memory/`；这是移动，不是复制。搬空的文档移进 `archive/`。
- 每条必须有依据；没有依据的先记 `journal/`。规则冲突时问用户。
- 团队规则先问用户，再毕业进仓根 `AGENTS.md`；不要两边同时保留生效正文。

## 任务

- `TASKS.md` 管任务：`进行中` / `待办` / `已完成（最近 60 天）`。
- 一条一行：`- [ ] **T-0001** [P1] 标题 · 归属 EXP-0003 · 见 [设计](./tmp/docs/plans/x.md)`。
- ID 四位零填充、递增、**永不复用**；完成任务勾 `[x]` 并补 `完成 YYYY-MM-DD` 与结果链接。
- 现在什么样看 `STATE.md`，发生过什么看 `journal/`；`TASKS.md` 不重复这两者，`STATE.md` 的进行中 / 下一步只引用 `T-xxxx`，没有任务就留空。
- 完成超过 60 天的任务滚到 `archive/tasks/YYYY-MM.md`；多 agent 时只往 `agents/BOARD.md` 认领，收尾再统一对账。

## 检查与索引

工具由 **project-memory skill 的 `assets/`** 提供，**不复制进本目录**（复制出来的副本一定会过期）。在**项目根**执行，把 `<skill>` 换成本机 skill 目录（如 `~/.config/opencode/skills/project-memory`）：

```bash
python "<skill>/assets/check-memory.py"               # 结构 / 引用 / 主题 / 整理阈值
python "<skill>/assets/check-memory.py" --json        # 机器可读
python "<skill>/assets/check-memory.py" --limit 0     # 列表不截断（默认每类 40 条）
python "<skill>/assets/find-memory.py" --tag storage  # 按 tag 找文件路径（可重复，多个为 AND）
python "<skill>/assets/find-memory.py" --untagged     # 没有 tag 的文档
python "<skill>/assets/find-memory.py" --orphans      # 孤儿清单
python "<skill>/assets/index-memory.py"               # 按需生成 docs/index.md
python "<skill>/assets/index-experiments.py"          # 按需生成 experiments/INDEX.md
```

最后两个是**按需**的：目录少时直接看，不生成也能正常工作；生成物可随时删。

在项目根执行时不用传 `--root`（脚本会从当前目录往上找带 `STATE.md` / `docs/` 的 `./tmp/`）；在子目录里跑或要指到别处，加 `--root <项目根>/tmp`。

- **结构**：断链、裸 basename 歧义、`docs/` 重名——有问题时退出码 1；首行 `toolset N` 只是工具版本标识；若提示 `scripts/memory_lib.py` 是旧副本，删掉 `scripts/` 即可；
- **引用**：孤儿 = 入链 0 且 mtime 超过 30 天的 `docs/` 文档，只是复核线索；`journal/`、`remote/`、`archive/`、`scratch/` 既不算入链，也不报断链；
- **主题**：无 tag 文档、tag 计数，以及 tag 规范提示（大写 / 非 kebab / 超过 3 个 / `cache` 与 `caching` 这类变体）；“近期活跃”按 mtime 推算，是启发式指标；
- **整理**：直接给出目录条目数与 `journal/` 活跃月份，过阈值时提示整理一轮。

## 脚本输出约定

- 程序产物统一写 `outputs/`，内部结构由程序决定，不设约定。
- **聚合统计分两档**：原始运行产物（单次 metrics / 日志 / 检查点）留 `outputs/<run>/`；被结论引用、人工核对过、体量小的汇总表 / 指标文件直接放实验目录（能由 `outputs/` + 脚本重建），`README.md`「结果」给结论性数字与链接，不维护第二份明细表；跨实验对比写 `docs/research/`；不另开 `results/` 子目录。
- 跑完把产物位置记在一处：有归属实验记实验 `README.md`「运行记录」，没归属记当天 `journal/`。
- 单个过期实验的产物可以删或移 `archive/`（在运行记录里留一行）；但整目录不要用 `git clean`、清理脚本或手工批量删除——只此一个例外，其余顶层内容（除 `scratch/`）不可批量删。

## 约定

- 结果不可变：每次运行独立目录，不覆盖历史。
- 任务与状态分开：`TASKS.md` 管任务清单（未完成 + 最近完成），`STATE.md` 管现在的样子，`journal/` 管发生过什么；同一件事只在一处保留完整描述。
- 只追加 journal，不回头整理；值得长期查阅的知识才写 `docs/`（不要求完全定论）。
- `remote/cursor.json` 是唯一常驻的覆盖写指针（同步水位）；`docs/index.md` 若按需生成也只是可删的派生索引。远程带来的变化只当作原料，结论仍写回本地 `STATE.md` / `docs/`。
- 多 agent 并行时启用 `agents/`：任务上 `BOARD.md` 认领，进展写各自 `agents/<agent-id>/`，全局 `STATE.md` 只在收尾时更新。
- 整理是**提示制**：`docs/{memory,research,plans}/`、`experiments/`、`annotated/`、`scripts/`、`archive/` 子目录任一 ≥16 条（软）/ ≥20 条（硬），或 `journal/` 活跃月份 >2 时提示（`check-memory.py` 的「整理」小节会直接给数）；旧整月滚到 `archive/`，退役文档移 `archive/docs/`，完成超过 60 天的任务移 `archive/tasks/`——移动，不删。
- 每次归档在 `archive/LOG.md` 追加一行：日期 / 原路径 / 去向 / 原因或取代者。
- 可以把本目录直接当作 Obsidian vault 打开（vault 根 = `./tmp/`）。
- 详细规则见本机安装的 project-memory skill（如 `~/.config/opencode/skills/project-memory/`）；没装它的人以本文件的约定为准。
