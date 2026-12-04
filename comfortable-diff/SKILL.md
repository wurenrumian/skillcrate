---
name: comfortable-diff
description: Summarize branch changes relative to the mainline into a clear, low-noise report showing what was added, changed, or removed per file plus a brief summary.
---

# Comfortable Diff

Produce a short, readable change report for humans. By default, show what the current branch changed relative to the mainline, one file at a time (what was added, changed, or removed), followed by a brief summary.

Do not produce risk scores, evidence-label systems, review orders, or audit checklists unless the user asks.

## Scope

Default to comparing the current branch against the mainline:

- Resolve the base with `git merge-base HEAD main` (falling back to `master` or `origin/main`). If no mainline base can be resolved or HEAD is in an ambiguous state, state that clearly instead of guessing.
- Inspect commit history with `git log --oneline <base>..HEAD` and file stats with `git diff --stat <base>..HEAD`, then read diffs only for files that matter.
- If the user specifies a commit range, PR, staged changes, or working tree, use that scope instead.
- State the resolved scope in one line near the top of the report.
- Open surrounding code outside the diff only when a hunk is unclear.

## Noise and Large Diffs

- Give lockfiles, generated files, build artifacts, vendored code, binaries, and snapshots at most one line or table row; never describe them line by line.
- For large diffs or large files, describe the shape of the change and the key hunks rather than covering every line.

## Per-File Breakdown

- Order files by importance, placing trivial changes (such as typos or formatting) together on a single line at the end.
- Use 1–4 concise bullets per file with only the labels that apply (`Added`, `Changed`, `Removed`).
- For whole-file additions or deletions, state that the entire file was added or removed and summarize its purpose or what it contained.
- Describe concrete behavior, interface, or structure changes, naming only functions, flags, config keys, or endpoints that appear in the diff.

## Accuracy

- State only what the diff or commit messages support.
- If a change appears implied but is not visible in the diff, say it is not shown in the diff.
- Do not infer intent unsupported by the commits or diff; note uncertainty plainly when it matters.

## Output Format

- Start with a one-line scope note and a concise `Summary` (3–5 sentences covering what the branch does and the main areas touched).
- Include a brief `Commits` list only when multiple commits add helpful context beyond the summary; omit it for single-commit or noisy message histories.
- Follow with `Files`, using `### path/to/file` headings and `Added` / `Changed` / `Removed` bullets, ending with any one-line trivial file rollup.
- Keep the tone short, flat, and concrete—no praise, filler, or raw diff dumps unless requested.
