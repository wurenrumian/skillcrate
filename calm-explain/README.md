# calm-explain

An agent skill for explaining things well.

`calm-explain` writes the way a patient colleague would draw on a whiteboard:
a route of question-named parts and a concept table up front, then one block per
section in dependency order, closing by fitting the parts back into the
skeleton and handing the reader a short teach-back task. Each block opens with
its position, lands one load-bearing conclusion, and marks what can be skimmed
or deferred. The reader sets their own pace; the skill decides what is in view
at any point — never more than a handful of new concepts per section.

## When it applies

Whenever the user asks to explain, clarify, walk through, compare, teach,
annotate, or understand why something behaves a certain way — even when they do
not say "explain". Also for requests like 讲讲 / 解释一下 / 分层讲 / 一块一块讲.

## How it works

`SKILL.md` fixes the shape of the answer:

1. **Skeleton up front.** One sentence saying who the reader will be able to
   explain this to; 3–7 *question-named* parts; one sentence on how they
   connect; a table of the core concepts (name + one-line gloss); and a
   transition naming the order. Mark what can be skimmed and what is deferred.
   No mechanism, no numbers, no identifiers.
2. **One block per section.** Each block opens with its position (`第 k/n 块`)
   and, when needed, what the previous block left behind. It answers three
   things — what it is, why it exists, how it joins its neighbours — and lands
   one load-bearing conclusion; a transition says what this block closed and
   what the next one picks up when the join is not obvious. Sections follow
   dependency order; a different order is announced with a reason.
3. **Close.** Bring the skeleton back in one sentence, then hand over a
   teach-back task: say it in your own words without internal identifiers,
   return to the source where you stumble, and answer one boundary question
   (a counterexample or a fitting analogy). No script.

When the reader tries it, act as a listener: mirror what was clear, name one
place a listener would get stuck, offer two ways to phrase that step, and ask
one real audience question — no interrogation. For a small question, keep only
a one-line teach-back task; save the gap check and boundary question for
difficult material.

A block is one cluster of related concepts, capped at 7 new concepts the reader
must hold at once. Blocks are cut by *the problem being solved*, not by files,
chapters, classes or directories; a block that is too big becomes its own small
skeleton, one layer per section.

**Concept names vs identifiers.** Concepts keep the name the reader, the repo or
the field already uses — English stays English (`reclaim`, `fence`, `SQ/CQ`),
Chinese stays Chinese. A coined name is the last resort; naming is confirmed
once before writing starts. Class names,
function names and config keys stay out of the prose; they appear once, in a
code block or a mapping table at the end, after the reader knows what to call
the thing.

**Diagrams where it gets dense.** When the relations between concepts and
symbols cannot be laid out in prose without strain — many connections,
branching, irreversible ordering, state transitions — the section carries a
Mermaid diagram (flowchart, sequence, state) instead of a run-on sentence.
Nodes use concept short names; identifiers stay out of the diagram.

The same shape carries long documents and code: the skeleton becomes a map of
the document (what it settles, which parts argue or implement it, what order to
read them in), and each block becomes one claim or one call chain. Key claims
carry **源码事实 / 推断 / 待验证** (or **原文事实** for documents).

## Pairs with geeklens

When `geeklens` produces an annotated reading edition, `calm-explain` is the
explanation protocol for it: geeklens owns the artifact shape and its
"讲给别人听" route, calm-explain owns the explanation style, evidence labels and
the teach-back / boundary check. `calm-explain` also works on its own.

## Install

Copy or symlink this directory into the agent's skills folder, keeping the
directory name equal to the `name:` field in the frontmatter (`calm-explain`):

```powershell
# OpenCode
Copy-Item -Recurse . "$env:USERPROFILE\.config\opencode\skills\calm-explain"

# Claude
Copy-Item -Recurse . "$env:USERPROFILE\.claude\skills\calm-explain"
```

Or with the Skills CLI (installs just this skill from the `skillcrate` monorepo):

```bash
npx skills add wurenrumian/skillcrate --skill calm-explain --global --yes
```

## Contents

- `SKILL.md` — the skill itself: the question-led shape, block size, concept
  naming, attention markers, teach-back closing, diagram placement, and the
  voice rules.
- `reference/examples.md` — a question-led opening skeleton, a block section with
  deferred identifiers, a long-document skeleton, a term card, a Mermaid
  sequence diagram, and a teach-back closing.
- `reference/math.md` — LaTeX and symbol conventions for answers that carry
  formulas.

## Related

- `geeklens` — focused annotated reading editions of real code (uses this skill's
  explanation protocol).
- `mermaid-diagrams` — syntax reference when diagrams get involved.
- `project-memory` — process memory under a project's `./tmp/`.
