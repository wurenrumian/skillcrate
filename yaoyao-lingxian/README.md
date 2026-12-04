# yaoyao-lingxian（遥遥领先）

客气话只会换来「能用就行」。这个 skill 把软请求改成带绝对数字和「不许」的狠话，再交给 agent。

狠话不是空喊：每个指标都要能验收，撞到真上限就证明上限，不许编数字。

## 何时用

- 你说：**放狠话 / 遥遥领先 / 加点野心 / 往死里做 / be delusional**。
- 请求只会换来一次局部调参：参数从 5 调到 3，循环改成 map，文案润色一遍。
- 你知道要做什么，缺的是目标的高度。

不来的情形：要讲解用 `calm-explain`；要把任务问深用 `sharpen`；要给问题命名用 `reframe`；要拍板用 `informed-decision`。

## 怎么用

1. 它直接给**唯一一版狠话**，放在独立代码块里，不分析、不铺垫。
2. 你要**整段复制贴回来**才算接招。只回「行」「可以」「就这个」不算。
3. 贴回之前它不许动手，也不许降标或加戏。

这个仪式不是装饰：目标是你自己复述、自己贴回去的，执行时就没法说「我以为你只是随便说说」。

## 三个模板

- **压速度**：`[现状数据]` 压到 `[目标数据]`，快出 `[X]` 倍；不许用 `[偷懒手段]` 凑数。
- **砍代码**：代码砍掉 50%，功能一个不少，测试 100% 全过。
- **死磕异常**：1 万条极端脏数据也要 0 报错、0 遗漏，每种异常配一条自动化测试。

## 底线

除非能从第一性原理证明已经撞到物理或系统极限，否则不降标。不靠改测试断言、跳用例糊弄验收。

## 安装

把本目录复制或软链到你的 skills 目录，目录名须与 frontmatter 的 `name:`（`yaoyao-lingxian`）一致：

```powershell
# OpenCode
Copy-Item -Recurse . "$env:USERPROFILE\.config\opencode\skills\yaoyao-lingxian"

# Claude
Copy-Item -Recurse . "$env:USERPROFILE\.claude\skills\yaoyao-lingxian"
```

或用 Skills CLI 只装这一个（`skillcrate` 仓）：

```bash
npx skills add wurenrumian/skillcrate --skill yaoyao-lingxian --global --yes
```

## 目录内容

- `SKILL.md` — skill 本体：动词升级、三个狠话模板、立字据规则、示例、底线。
