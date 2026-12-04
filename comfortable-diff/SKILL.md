---
name: comfortable-diff
description: Report a diff, commit range, or PR as a comfortable per-file change summary: what changed, why, behavior impact, risk, and review order. Use when the user asks what changed, wants a diff or PR summarized, or needs a handoff report; never dump the raw diff by default.
---

# Comfortable Diff

A comfortable diff is a **change report**, not a diff dump. It answers five questions:

1. What changed?
2. Why did it change?
3. What behavior moved?
4. What could break?
5. In what order should a reviewer read it?

## When to use

- The user asks "what changed?", "summarize this diff", "review my changes", "write a change report", or "舒适 diff".
- After a commit, before opening a PR, or when handing work to another person or agent.
- The scope is the working tree, staged changes, a commit or range, a PR/MR, or a patch file.

## Core principles

1. **Scope first.** Pin the base and head before reading any hunk.
2. **Intent over lines.** Group files by what they are trying to do, not by path.
3. **One change, one row.** The change map is the spine; per-file notes hang off it.
4. **Risk is a first-class column.** A "refactor" that changes behavior is not low risk.
5. **Facts, then inference.** Mark what the diff shows, what you read around it, and what you are guessing.
6. **Comfortable by default.** Short sections, no raw hunks unless asked; deep mode is opt-in.

## Workflow

### 1. Pin the scope

- Working tree: `git status --short`, `git diff --stat`, `git diff --name-status`.
- Staged: `git diff --cached --stat`, `git diff --cached --name-status`.
- Commit or range: `git log --oneline <base>..<head>`, `git diff --stat <base>..<head>`.
- PR/MR: `gh pr view`, `gh pr diff --name-only`; use `glab` on GitLab.
- Patch file: read the file; do not assume it applies.

If the scope is ambiguous, ask one short question or state the assumption at the top of the report.

### 2. Collect facts

- Read the stat first, then the per-file diff.
- For behavior changes, read the surrounding function, type, or config — not just the hunk.
- Check tests, migrations, generated files, lockfiles, and dependency changes.
- Run the narrowest relevant test when the change is code and tests are available; otherwise say **not run**.

### 3. Build the change map

Group by intent, for example: feature, fix, refactor, tests, docs, config/build, data/migration, generated/vendor.

For each group, record: files, one-line intent, risk. This map is also the suggested review order; do not sort it alphabetically.

### 4. Write per-file notes

For each file that matters:

- **What:** 1–3 sentences on the change.
- **Why:** the problem, request, or constraint behind it.
- **Impact:** behavior, API, data, config, or performance.
- **Risk:** low / medium / high, plus the reason.
- **Review:** the one line, function, or hunk to check first.

Skip generated, binary, and lock files with a single note. Do not give every file the same amount of space.

### 5. Write the report

Lead with the one-paragraph summary, then the change map, then per-file notes. End with verification, open questions, and the review order.

## Report template

```markdown
# Change report: <scope>

## In one paragraph

<What changed, why, and the main risk in 3–5 sentences.>

## Change map

| Area | Files | What changed | Risk |
|---|---|---|---|
| ... | ... | ... | ... |

## Per file

### `path/to/file`

- **What:** ...
- **Why:** ...
- **Impact:** ...
- **Risk:** low / medium / high — ...
- **Review:** ...

## Verification

- Ran: ...
- Not run: ...

## Open questions

- ...

## Suggested review order

1. ...
```

## Quick mode

When the user asks for a brief report, compress to:

- **Scope:** one line (`base..head`, working tree, or PR).
- **Summary:** 3–5 bullets, one per change area.
- **Risk:** one line for the highest-risk change.
- **Next:** one line on what to review or run.

Skip per-file notes unless a file is high risk.

## Risk checklist

- **Behavior:** same input, different output?
- **Contract:** API, CLI, config, file format, or error shape changed?
- **Data:** migration, backfill, schema, ordering, idempotency?
- **Concurrency:** locking, memory ordering, retries, timeouts?
- **Failure:** error handling, rollback, partial writes?
- **Performance:** hot path, allocations, extra I/O, N+1?
- **Security:** permissions, secrets, input validation?
- **Tests/docs:** coverage, examples, migration notes?

## Evidence labels

- `[diff]` — directly visible in the diff.
- `[context]` — read from surrounding code, tests, config, or history.
- `[inference]` — reasoned, not verified.
- `[not run]` — not executed.

Do not present inference as fact.

## Tone

- Short sentences; one idea per bullet.
- Use file paths as anchors and line numbers for the hot spot.
- Prefer 3–6 bullets per file; move detail to deep mode.
- No praise, no filler, no raw diff unless the user asks.

## Deep mode

Only when asked:

- Per-hunk notes for the 2–3 riskiest files.
- A before/after behavior example.
- A test-gap list.
- A rollback plan.

## Don't

- Dump the raw diff or list every file alphabetically.
- Call a behavior change a refactor.
- Hide a high-risk change in a long list.
- Claim tests pass without running them.
- Invent intent; mark it as inference or ask.
