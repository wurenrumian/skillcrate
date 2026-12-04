# comfortable-diff

Turn a diff into a readable change report: per-file intent, behavior impact, risk, and review order. It is a summary, not a diff dump.

## When it applies

- "What changed?" / "summarize this diff" / "review my changes" / "write a change report" / "舒适 diff".
- After a commit, before a PR, or when handing work to another person or agent.
- Working tree, staged changes, a commit or range, a PR/MR, or a patch file.

## How it works

1. **Pin the scope.** Base and head first: working tree, staged, commit range, PR, or patch.
2. **Collect facts.** Stat, per-file diff, surrounding code, tests, config, migrations.
3. **Build the change map.** Group by intent, not by path; risk is a column, not an afterthought.
4. **Write per-file notes.** What / Why / Impact / Risk / Review, short enough to scan.
5. **Report.** One-paragraph summary → change map → per-file notes → verification → open questions → review order.

The report uses four evidence labels: `[diff]`, `[context]`, `[inference]`, `[not run]`.

For a brief report, it compresses to scope + 3–5 summary bullets + the highest risk + the next review step; per-file notes are skipped unless a file is high risk.

## Install

Copy or symlink this directory into the agent's skills folder, keeping the directory name equal to the `name:` field in the frontmatter (`comfortable-diff`):

```powershell
# OpenCode
Copy-Item -Recurse . "$env:USERPROFILE\.config\opencode\skills\comfortable-diff"

# Claude
Copy-Item -Recurse . "$env:USERPROFILE\.claude\skills\comfortable-diff"
```

Or with the Skills CLI (installs just this skill from the `skillcrate` monorepo):

```bash
npx skills add wurenrumian/skillcrate --skill comfortable-diff --global --yes
```

## Contents

- `SKILL.md` — the report contract: scope, change map, per-file notes, risk checklist, evidence labels, deep mode.

## Related

- `calm-explain` — explanation style when the report needs to teach, not just summarize.
- `geeklens` — focused annotated reading editions when one file needs a deep read.
- `project-memory` — where to record a decision or handoff note, if the repo keeps one.
