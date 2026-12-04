---
name: comfortable-diff
description: Report the important changes on the current branch as a readable per-file summary: what each file added and changed, plus a short overall report. Use when the user asks what changed, wants a branch, commit range, or diff summarized, or needs a quick change report.
---

# Comfortable Diff

A comfortable diff is a short change report for humans. Default job: show what the current branch changed relative to the mainline, one file at a time — what was added, what was changed — then a brief summary.

Do not produce risk scores, evidence-label systems, review orders, or audit checklists unless the user asks.

## Scope

Default: the current branch against the mainline.

- Find the base: `git merge-base HEAD main` (or `master`, `origin/main`).
- List commits: `git log --oneline <base>..HEAD`.
- List files: `git diff --stat <base>..HEAD`, then read the per-file diff.
- If the user names a range, PR, staged changes, or the working tree, use that instead.
- State the scope in one line at the top of the report.

## Read in this order

1. **Commits** — messages give the intent and the natural grouping.
2. **Stat** — which files matter, which are noise.
3. **Per-file diff** — only for the files that matter; open surrounding code only when a hunk is unclear.

## Skip the noise

Lockfiles, generated code, build output, vendored dependencies, binaries, and snapshots get one line (or one row) at most. Never describe them line by line.

Large diff: describe the shape of the change and the few important hunks. Do not try to cover every line.

## Report shape

```markdown
## Summary

<3–5 sentences: what the branch does and the main areas touched.>

## Commits

- `abc1234` message
- `def5678` message

## Files

### `path/to/file`

- **Added:** ...
- **Changed:** ...
- **Removed:** ...

...
```

`Commits` is optional — include it when there are several distinct commits and the messages carry useful intent.

## Per-file rules

- 1–4 bullets; include only the labels that apply: Added / Changed / Removed.
- Say the behavior or structure change concretely: "adds retry with backoff to the upload path", not "improves logic".
- Name functions, flags, config keys, and endpoints that actually appear in the diff.
- Order files by importance, not alphabetically.
- Fold trivial files (typos, formatting) into one line at the end.

## Accuracy

- Only state what the diff or commit message supports.
- If something looks changed but is not visible in the diff, say "not shown in the diff".
- Do not infer intent the commits do not support; ask when it matters.
- Do not claim tests were run unless they were.

## Tone

Short, flat, concrete. No praise, no filler, no raw diff unless the user asks for it.
