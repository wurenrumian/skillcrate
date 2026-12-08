# reframe

用户手里有一个东西，但还叫不出名字。去它所属的领域、以及解决过同形状问题的邻域里借词，把词教会，再用新词重写他的描述。

产出是一段可以直接当 prompt 或需求说明的描述，不是术语百科。每个词都要能改变接下来怎么做，否则删掉。

## 何时用

- 你说：**我想做个 X 但说不清 / 这算什么 / 该用什么技术 / 有没有更专业的说法**。
- 描述里手段和目的混在一起：说了一个实现，但没说清要解决哪类问题。
- 准备让 agent 做研究或选型，但关键词还停在日常用语。

不来的情形：概念已经清楚，只差讲明白用 `calm-explain`；任务已经清楚，只差做到专业深度用 `sharpen`；候选方向都成立，需要你拍板用 `informed-decision`。

## 产出形态

候选问题（能对上多个问题时才有）→ 词表 → 邻域 → 盲区 → 重写后的描述。

词表给 4~8 个术语（大题最多 10 个），按**会改变做法的程度**排序。每个词五项：词的原形、一句人话、对应你描述里的哪部分、一个真实系统或论文的用法（联网核实再贴链接）、有了这个词能向 agent 要什么。

## 两条硬规则

- **引用必须打开确认**。打不开或用法不符，就删掉这个词，不要猜。
- **宁可少给三个词，不要给一个用错的词**。来源事实与推断分开标，分档沿用 `calm-explain` 的三档标签。

## 示例

「我想做个笔记软件，几台设备都能改，不要冲突。」

先分清是本地优先同步、实时协作还是版本化存储；按「不要冲突 + 多设备」选本地优先。词表里给 CRDT、oplog、tombstone，每个配一个真实系统的用法；最后用这些词重写需求，明确本地写入、后台同步、合并策略和删除语义。

## 安装

把本目录复制或软链到你的 skills 目录，目录名须与 frontmatter 的 `name:`（`reframe`）一致：

```powershell
# OpenCode
Copy-Item -Recurse . "$env:USERPROFILE\.config\opencode\skills\reframe"

# Claude
Copy-Item -Recurse . "$env:USERPROFILE\.claude\skills\reframe"
```

或用 Skills CLI 只装这一个（`skillcrate` 仓）：

```bash
npx skills add wurenrumian/skillcrate --skill reframe --global --yes
```

## 目录内容

- `SKILL.md` — skill 本体：判断条件、候选问题、词表五项、邻域借法、盲区、证据规则、完整示例。
