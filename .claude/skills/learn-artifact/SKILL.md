---
name: learn-artifact
description: Internal stage of the learn framework — start with learn. Build, fact-check, pretest, clarify and issue the theory artifact of a subtopic — a short, easy-to-read HTML lesson page (hook, 3–5 sections in one fixed pattern, summary, self-check) grounded in resources.md, with the shared stylesheet and quiz. The build and the fact-check run as background agents; artifacts are prepared ahead of the pipeline. Called from learn ("learn pretest", "learn theory").
disable-model-invocation: true
---

# learn-artifact — the theory artifact

Read [../learn/RULES.md](../learn/RULES.md) first (iron rules; the pipeline; background agents).
Modes: **prepare** (build a draft + fact-check, don't issue), **pretest** (cold questions before
reading, then clarify the artifact where they failed), **issue** (hand it to the learner),
**theory session** and **self-check** (the learner works alone).

**The goal of the page: easy to read.** A short lesson the learner reads in one sitting, like a
good textbook section — not a full reference. Depth comes from practice and `check`, not from
length. Every rule below serves this; when a rule would make the page longer or harder to read,
the size limit and "each idea once" win.

## prepare

**Build** — normally a background agent. Inputs: the subtopic M.K, its hub (read-only), the plan
(map, palette, Mission, language level), `resources.md`, earlier artifacts, `artifacts/assets/`.

1. **Gather.** From `resources.md`, open the parts the hub's "Rests on" names; read them for this
   subtopic. A fact no listed source covers → search for one that passes the `learn-sources` bar
   and **report** it (the main session adds it to `resources.md`); if none, leave the point out
   and report a gap.
2. **Items.** Decide the §2 items: **3–5** (6 at most), each one idea that can be trained, together
   covering what the subtopic needs for its Mission — not everything the sources say. Choose the
   most important; leave side details out (or report them as a candidate for a later subtopic).
   The subtopic does not fit in 5–6 items or in the size limit → don't squeeze it: **report a
   split** into smaller subtopics (RULES.md › Subtopic) and build only the first part. Fold in
   every note in the hub's `## Notes for the artifact` that has no `→ folded` mark — within the
   limit; a note that does not fit goes into the report as a split or a later subtopic.
3. **Write** `artifacts/<subject-slug>-<M.K>-<subtopic-slug>.draft.html` per the template below, built from the
   components in `artifacts/assets/` (read them first). Don't edit `assets/`: if a reusable
   component is missing, write it inline and propose it in the report. Before reporting, count
   the words and reread the page once only to cut: anything said twice, any side detail.
4. **Media.** At most one support per item (template). Real images/screenshots first (download
   into `artifacts/media/`, no hotlinking, credit in the caption); draw your own diagram only if
   no real one exists and label it "diagram, not a screenshot".
5. **Report** to the main session: the draft's path, its word count, the §2 items (for the hub's
   `## Items`), sources to add, gaps, notes folded, a proposed split if any, components proposed,
   anything you could not do.

**Then the main session:**
6. Launches the **fact-check** as a separate agent (it did not write the page): "Read
   `.claude/skills/learn-artifact/SKILL.md` › Fact-check and check `<draft path>`". Without
   subagents: a separate pass after the build, and the hub says "self-checked" instead of
   "fact-checked".
7. Fixes every finding (or drops the claim), renames the draft to `.html`, applies the report:
   hub `## Items` + an empty counter with the plan's columns, `→ folded YYYY-MM-DD` on the notes
   used, `resources.md` additions and gaps, the hub line "Artifact: prepared YYYY-MM-DD ·
   fact-checked YYYY-MM-DD", plan status note "artifact prepared". A proposed split → ask the
   learner, then `add-topic`. Commit.

## Fact-check (the second agent)

For every non-trivial claim in §1–§2 and every §3 quiz key: open the source the item cites and
confirm it says that. Check each URL loads; each image is what its caption says; formulas and
examples are correct (run code and compute numbers where possible); nothing in §3 needs knowledge
outside §2; no hints toward §3 answers leak into §2 wording; every formula derived from geometry
has its labelled diagram. Also check **readability**: the size limit, no idea said twice, one
support per item, every section in the fixed pattern, language at the plan's level. Report a
list: `location · claim or rule · problem · what the source actually says`. Don't edit the file.

## pretest

The first stage of a subtopic in work. The artifact is prepared (fact-checked), not yet issued.
1. **Questions.** Cold questions on the theory of every §2 item, of the kind `check` asks (state
   it in your own words, why it holds, tell apart, which rule) — at least one per item, about
   10–15 minutes in all. Built from the prepared page; nothing from it shown. The learner may
   answer "don't know". Stage `pretest`; log the questions in the hub.
2. **Review**: `N ✓` / `N ✗` only (RULES.md). Not scored, no counter.
3. **Clarify** (background agent on the page, then fact-check the changes): for every item with ✗
   or "don't know", make that item **clearer, not longer**: simpler wording, the missing term
   explained in one clause, a better example, or a better single support — **swap, don't add**.
   The item stays in its pattern and the page stays within the size limit. An item that cannot be
   made clear within its section → split it into two items (still 6 at most), or report a split
   of the subtopic. Items answered ✓ stay as they are. No hint toward the pretest answers beyond
   what the explanation itself is.
4. Hub log: `pretest · ✗ on §2.x… · clarified`. Then **issue**.

Give the pretest at the end of a session when you can, so the clarifying runs before the next one.

## issue

1. Not prepared → **prepare** now (in the foreground if the learner is waiting); no pretest yet →
   **pretest** first.
2. Any note in the hub's `## Notes for the artifact` without `→ folded` → update the page within
   the limit (and the items/counter rows if an item is added), mark the note folded.
3. In chat, **2–4 lines**: what it is, about how many minutes to read, how to work (read alone,
   as many sessions as needed; §3 is the next stage, self-check), the **primary source** to read
   alongside, and the **absolute link** (`file:///` + this
   repo's path on this device) so it opens in one click. Open it with a CLI command if possible.
   **Never a hosted page.** The artifact is always the plain HTML file from the repo, opened in the
   learner's own browser without the assistant: never publish it with an artifact or page-hosting
   tool (e.g. a claude.ai Artifact), in any session, even when asked to "open" or "show" it. When the
   session cannot reach the learner's device (a cloud session): say so in one line, commit and push
   the page, and hand it over as one file — the page with the shared stylesheet and scripts inlined —
   attached in chat or sent through the learner's usual channel; on their device it also opens from
   the repo after a pull. *Why:* a hosted page needs the assistant's account and connection to open,
   and assistants kept defaulting to it.
4. Hub: "issued YYYY-MM-DD", stage `theory`; plan status; log; commit.

**Extras are separate and optional.** A mind map, slides, flashcards, an audio or video overview
of the subtopic are never put into the page. Offer them in one line at issue only if the learner
asked for such things before; build one only on their request, as its own file (e.g. through
`learn-video`), from the page's content and sources.

## theory session

The learner reads alone. When they report, write what they did into the hub's log; no checking,
no comments on their notes. When they say the artifact is read → stage `self-check`.

## self-check

The learner answers §3 (questions, quiz, exercises) on their own, from memory first and looking
into the page only for what they cannot recall; the quiz marks right/wrong only. Nothing is
checked or scored; log what they report. When they say it is done → `learn-practice check`.

## Artifact template (one for every subject)

A visual HTML page in the plan's language and level. It links the shared components and keeps
everything else inline; only explicit player embeds may be external. It opens from the repo (the
links are relative); for a copy outside the repo, print it to PDF from the browser.

```html
<link rel="stylesheet" href="assets/learn.css">
<script src="assets/quiz.js" defer></script>
```

### Size and readability (hard limits)

- **§1 + §2 + Summary: at most ~1,500 words** (about 10–15 minutes of reading at the learner's
  level). **The whole page with §3: at most ~2,500 words.** Over the limit → cut, or split the
  subtopic; never a longer page.
- **Each idea is said once.** No restating the same fact as text, then a table, then a diagram,
  then an example. The Summary is the only place that repeats, in one line per item.
- **One support per item:** the single thing that shows the idea best — a diagram, a table, a
  short code or worked example, an image, a formula, or an embedded clip. Chosen from the plan's
  palette by what fits *this* idea; never several for the same point. Exception: a formula
  derived from geometry (a cross-section, coordinates of a point, a triangle) — the formula and
  its labelled diagram count as one support: every point, radius, angle, axis and segment the
  formula uses is drawn and labelled with the formula's symbols, and the caption walks the
  derivation step by step.
- **Plain language** at the plan's level: short sentences, common words. A term is explained in
  one clause where it first appears, unless an earlier artifact of this subject explained it
  (then link there). Only terms the item really needs.
- **Same pattern in every section** (below), so after one section the learner knows the shape of
  the rest.
- Careful typography, a readable grid, colour accents only for what matters (not garish).
  Formulas in proper textbook form (MathML or rendered — the no-LaTeX rule is for chat only).
  Diagrams are inline SVG drawn with the `learn.css` diagram classes (`.ax`, `.ln`, `.c1`…, text
  `.m`, `.a1`…) and never hard-coded colours, so they stay legible in the dark theme. Set
  `<html lang="…">` to the page's language: the quiz labels follow it. A subject-specific
  interactive widget stays inline in its artifact (or in the module's own files), not in `assets/`.

**Accuracy (critical).** The artifact is a textbook page: no invented facts. Every non-trivial
fact — especially about an interface, a format or the rules of a task — comes from a source in
`resources.md`. Don't fill in details "as it usually is"; in doubt, check or don't claim it.
**Citations stay out of the reading flow:** each §2 section ends with one small line "Sources: 1,
3" (`<p class="src-line">` with links to §4); a single surprising claim may carry its own
`<sup class="cite">` mark. Not a mark on every sentence.

### Structure

```
<page title> — <subject> · Topic M. <topic> · Subtopic M.K. <subtopic>

## 1. Introduction  (~80–120 words)
- A hook: one short surprising question or fact from this subtopic that the page will answer
  (from the sources, not invented; no answer given here).
- "After this lesson you can:" — 3–4 short outcomes, one per main item, in plain words.
- One line linking to the earlier artifact it continues, only if there is a real one.
- A `.primary` callout (its `.label` in the page's language): the one best thing to read or
  watch alongside (from resources.md).

## 2. Core theory  — §2.1 … §2.N, 3–5 sections (6 at most), each in this pattern:
  ### §2.K <a heading that states the idea in a few words>
  1. The idea in 1–2 sentences.
  2. The explanation: 2–4 short paragraphs or a numbered list of steps (~150–250 words).
  3. One support (see above), with a one-line caption saying what to look at.
  4. `.key` line: "In short: …" — the idea in one sentence.
  5. Sources line.
  Illustrative examples only (NOT practice tasks — those live in the hub and chat).

## Summary  (one `.card`)
One line per §2 item, the same order — the main takeaways.

## 3. Check yourself  (short)
- 4–6 self-check questions whose answers are in §2.
- A quiz block (`quiz.js`), 5–8 questions: multiple choice, options of equal length and form, no
  formatting clues, the correct one in a varying position in the source; the component shuffles
  them and marks right/wrong only — no explanations.
- 2–4 exercises to practise on their own.
- One subtle question toward the learner's own associations (where they already used it, when
  they will recall it) — never "what does this remind you of", never a ready association.
- At most 2 extension questions marked * (follow links, search on their own).

## 4. Sources
`<ol class="src">`, each `<li id="src-N">` from resources.md: a working URL to the exact part,
what it is, which part is useful here. Plus at most two deepening ones marked * — also from
resources.md (add them there first).
```

**Not in the artifact:** the plan or prerequisites as a block, a long "why/where", instructions on
processing or notes, ready associations, strand items (chat), practice tasks (hub + chat),
procedural instructions (chat), extras (mind maps, slides, flashcards — separate files on request),
side details beyond the items.
