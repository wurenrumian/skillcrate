# comfortable-diff

Report the important changes on the current branch as a readable per-file summary: what each file added and changed, plus a short overall report. No risk scores, no evidence-label system, no audit checklist.

## When it applies

- "What changed?" / "summarize this branch" / "summarize this diff" / "舒适 diff".
- After a commit, before a PR, or when handing work to someone else.
- Default scope: the current branch against the mainline. A commit range, PR, or working tree works too — just say which.

## How it works

1. **Scope.** Find the merge base with the mainline, then list commits and changed files.
2. **Read.** Commits first for intent, then the stat for shape, then only the diffs that matter.
3. **Skip noise.** Lockfiles, generated files, and binaries get one line at most.
4. **Per file.** A few bullets: **Added**, **Changed**, and **Removed** when something was deleted. Concrete behavior, real names from the diff.
5. **Summary.** 3–5 sentences on what the branch does and which areas it touches.

The report is: summary → optional commit list → per-file notes. Files are ordered by importance, not alphabetically.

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

- `SKILL.md` — the report contract: scope, noise handling, per-file rules, accuracy, tone.

## Related

- `calm-explain` — explanation style when the report needs to teach, not just summarize.
- `geeklens` — focused annotated reading editions when one file needs a deep read.
- `project-memory` — where to record a decision or handoff note, if the repo keeps one.
