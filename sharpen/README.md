# sharpen

用户给的是**意图**，不是**任务**时，把它做深一层，重写成能直接执行的 prompt。

做深不是做大：不加需求、不扩范围、不顺手补功能。同一件事，往专业深度再走一步。

## 何时用

- 你说：**我想做 X / 帮我把这个弄一下 / 这个该怎么搞**，但起点材料、方法、完成标准都没定。
- 手里已经有一段 prompt，读起来像许愿。
- agent 准备执行一个模糊任务，先花一轮问清楚比直接动手便宜。

不来的情形：需求已经明确，只差执行；要的是讲解用 `calm-explain`；连问题该叫什么都不知道先用 `reframe`；方案已成型只差拍板用 `informed-decision`。

## 四问

动笔前答完，每问一句话：

1. 这一行的顶尖从业者会顺手做、而你没要求的是什么？
2. 他会从什么原始材料开始，而不是你已经消化过的总结？
3. 他会用哪些具体方法、工具、检查？
4. 除了你我，什么能证明结果是对的？

答不出第四问，说明任务还没准备好，先补判据；缺的是事实就去查，不要用更漂亮的句子掩盖没查清的事。

## 产出形态

一段可直接复制的 prompt，包含：目标、起点（真实路径）、方法、完成判据、边界（不做什么）。

后面最多四行，说明四问各自改变了什么。不输出问卷，不解释方法论。任务本来就够清楚时，一行说完「已经够清楚，直接做」，然后停。

## 示例

「帮我把这个导出功能优化一下。」

先确认瓶颈在 CPU、IO 还是查询，跑一次基线 trace，只改最慢那段，用同一份数据复测；完成判据是总耗时下降且输出逐字节一致，同时明确不改导出格式、不加并发、不动 API 参数。

## 安装

把本目录复制或软链到你的 skills 目录，目录名须与 frontmatter 的 `name:`（`sharpen`）一致：

```powershell
# OpenCode
Copy-Item -Recurse . "$env:USERPROFILE\.config\opencode\skills\sharpen"

# Claude
Copy-Item -Recurse . "$env:USERPROFILE\.claude\skills\sharpen"
```

或用 Skills CLI 只装这一个（`skillcrate` 仓）：

```bash
npx skills add wurenrumian/skillcrate --skill sharpen --global --yes
```

## 目录内容

- `SKILL.md` — skill 本体：判断条件、四问、重写五件事、实验分流、回复形态、完整示例。
