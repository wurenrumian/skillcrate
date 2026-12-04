# geeklens

给一段**聚焦的真实源码**做一份能直接顺读的**注解阅读版**：把打断顺读的调试/埋点/死代码清掉、只留核心逻辑，把“这段在做什么、为什么这样写、和谁同步”讲清楚。关键结论标到 `文件:行号`，复杂结构用 mermaid 画出；另给一条“讲给别人听”的因果路线和反述题。产出是副本，源码保持原样。

讲解风格按 `calm-explain`，存放与生命周期按 `project-memory`；两者都只在 `SKILL.md` 里引用，不在这里复述。

## 何时用

- 给某条路径、某个函数或某次改动做**加注解 / 出阅读版 / 逐行讲解 / 精读**。
- 需要**改前/改后对照**、整理**数据结构**，或比较同一契约的多个实现。
- 准备把这段代码**讲给别人听**：要一条按因果链组织的讲解路线和几道反述题。
- 焦点明确：一个功能、一次改动、一条数据流或调用链，不是把整个仓库注解一遍。

## 安装

把本目录复制或软链到 skills 目录，目录名须与 frontmatter 的 `name:`（`geeklens`）一致：

```powershell
# OpenCode
Copy-Item -Recurse . "$env:USERPROFILE\.config\opencode\skills\geeklens"

# Claude
Copy-Item -Recurse . "$env:USERPROFILE\.claude\skills\geeklens"
```

或用 Skills CLI 只装这一个（`skillcrate` 仓）：

```bash
npx skills add wurenrumian/skillcrate --skill geeklens --global --yes
```

## 目录内容

- `SKILL.md` — 完整契约：入口阅读路线（含“讲给别人听”）、注解与行号、`// 讲点`、对照摘录、必画图、project-memory 集成。
- `scripts/export-diagram.mjs` — 用 Pele 把 mermaid 导出成 SVG。
- `.gitattributes` — 强制 LF 行尾。
