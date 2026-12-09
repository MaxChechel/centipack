# Brief: backport CentiPack's lessons into outredge-system

For the agent working in the **outredge-system** template repo. CentiPack, the
first site built from the template, sits beside it as `../centipack`. Read the
template's own `AGENTS.md` and `ARCHITECTURE.md` first; they govern. This is a
Build mode task, phase-gated: stop at each gate, report, and wait for the human
to close the phase.

## Source material

- **`../centipack/TEMPLATE-NOTES.md`** is the list. Every item has an id (A1…,
  B1…, C1…, D1…, F1…), the evidence, the template action, and where to find the
  code (WORKLOG entry, files, commits). Section E is what the template got right:
  do not change it.
  - A: bugs in the template's own code. B: holes in the verify harness.
  - C: traps (knowledge, not code). D: CentiPack work worth promoting.
  - F: the agent-editing layer, one package.
- **`../centipack`'s git history.** Its root commit `3927918` is the template as
  delivered to CentiPack (`git -C ../centipack show 3927918:<path>`). Commits
  named in the notes hold the exact code to adapt
  (`git -C ../centipack show <hash>`).
- `../centipack/WORKLOG.md` only when an item needs more than the notes give;
  look up the entry number, do not read it end to end (it is 500 KB).

## Ground rules

- **`../centipack` is read-only.** Never edit, commit, or run anything that
  writes there (no `npm` scripts in it; reading git is fine).
- **The template may have moved since 12 September 2026.** Before applying any
  item, check it against the template as it is now. An item can be already
  fixed, partly applied, or no longer relevant. Say which.
- **Nothing CentiPack-specific comes across:** no product, category or page
  names, no `centipack.com`, R2 or Formspark settings, no CentiPack section
  types, copy, images, colours or icons. Where an item names what to strip, strip
  it; where it does not, judge and say what you stripped.
- `npm run verify` green at the start (record the baseline) and at every gate.
  **Every new check demonstrates its red path** (inject the fault, watch it fail
  with a legible message and a non-zero exit, revert) before it counts.
- Dependencies: default no. `@types/node` (A12) is already ruled in.
- Log decisions, measurements, deviations and numbered open questions in the
  template's WORKLOG, append-only. Cite each notes id you act on.
- The template's `ARCHITECTURE.md` is the canonical spec. Propose spec changes as
  a diff in your gate report; apply them only when the human rules.

---

## Phase 0: Triage

1. Baseline verify on the template.
2. For **every** item in TEMPLATE-NOTES sections A, B, D and F, check the
   template's current code and classify:
   **apply** / **already done** / **partly done** / **not applicable** (with why) /
   **needs a ruling** (with the question).
3. For section C, propose where each trap should live: a comment beside the code
   it bites, a note in a harness file, or a short `TRAPS.md`. Code comments are
   preferred where there is code to put them beside.
4. Propose the order for Phases 1–3 and flag anything that conflicts with the
   template's spec.

**Gate 0:** the triage table (id, title, classification, one-line reason), the
proposed homes for the traps, and open questions. Nothing is changed in Phase 0.

## Phase 1: Bugs and harness (A, B)

Fix every A item classified "apply" and close every B hole classified "apply".
These protect every future site, so they come first. Priority inside the phase:
A1 (invisible focus, critical), A12 (no Node types; CI fails without it), A10
(no 404), then the rest of A, then B, starting with B16 (no CI) and B15 (fixed
Chrome ports), because the later phases' checks run on them.

**Gate 1:** per item, the change and its verification; every new check's red
path; verify green.

## Phase 2: Promote (D) and record the traps (C)

Apply the D items the human approved at Gate 0, generic and stripped. Put each C
trap where Gate 0 agreed.

**Gate 2:** per item, what was promoted and what was stripped; verify green;
the built output of the template's demo pages read, not just the source.

## Phase 3: The agent-editing layer (F)

Build F1–F11 in the order the notes give them, as the template's default
editing layer: Editing mode in `AGENTS.md`, the scope check, CI, the section
split, pages and site content, new pages, menus, redirects and the `urls` job,
SEO fields, blocks owning their scripts, and the skills, written against the
template's own example content rather than CentiPack's.

F12 (the backlog: a fuller base section set, layout enums, posts, Keystatic,
`UPGRADING.md`, `EDITING.md`) and F13 (the dist-diff method) are **proposals**:
list them with an estimate each, and build only what the human picks.

**Gate 3:** each F item built, with its red path where it is a check; one run of
each skill against the template's example content; verify green; and the
proposed "Agent editing" section for `ARCHITECTURE.md` as a diff.

## Out of scope

- Any change to `../centipack`.
- Any CentiPack content, branding or client-specific decision.
- Hosting, DNS, accounts, GitHub settings (branch protection, labels): list
  them as human setup steps.
- Pulling the result into `outredge.com`: a separate task after this one.
