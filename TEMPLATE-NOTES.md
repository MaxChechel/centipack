# Notes for outredge-system

Everything CentiPack — the first project built on the template — turned up that
belongs back in the template. Written for whoever picks up outredge-system next,
not for this project.

**How to read this.** Section A is bugs that exist in the template right now and
ship into every site built from it. Section B is holes in the verify harness —
the reason the section A bugs survived. Section C is traps that cost real time
here and cost nothing once you know them. Section D is work from this project
worth promoting up. Section E is what the template got right and should not be
touched.

Attribution is exact: `git show <initial-commit>:path` against this repo is the
template as delivered, so every "the template does X" below was checked against
that, not remembered.

Nothing here edits the spec. ARCHITECTURE.md governs; this is the list of
changes to propose to it and to the template's code.

**Four phases are recorded here.** A1–A6, B1–B5, C1–C14 and D1–D7 came out of
the build. A7–A8, B6–B11, C15–C22 and D8–D11 came out of taking the site to a
soft launch — a phase the template has not been through before. A9–A12,
B12–B16, C23–C37 and D12–D17 came out of the v1 build and launch (WORKLOG
64–177, October–November 2026), and section **F** is the agent-editing layer
(WORKLOG 178–188): the work that lets a client edit the site through their own
Claude, which the template should ship as one package.

Every A and B item from the third phase was re-checked against `3927918`; the
check is stated in each. To apply this list to the template, see
`BACKPORT-BRIEF.md`.

That second phase found only **two** new template bugs and a great many holes in
the harness, which is itself the finding: the launch defects were mostly things
nothing was *checking*, not things the template got wrong. Several were visible
only in the built output, and one only in a deployed response header. Four more
were drafted as template bugs and withdrawn on checking — see the note at the end
of section A, because getting that distinction wrong is how this file would start
misleading people.

---

## A. Bugs in the template

### A1. Keyboard focus is invisible in every dark region — CRITICAL

`src/styles/global.css`, template lines 484–486:

```css
:root {
  --focus-ring: var(--text-primary);
  --selection-bg: var(--text-primary);
  --selection-text: var(--bg-base);
}
```

`[data-theme='dark']` redeclares `--text-primary` and `--bg-base`. These three do
not. **A `var()` inside a custom property is substituted where the property is
DECLARED, not where it is used** — so all three resolve once, at `:root`, using
the light theme's values, and keep them everywhere.

Measured in the browser on this project before the fix:

```
dark region, focused link: outline #1f1f1f on ground #1f1f1f
```

Every dark band on every page: the footer, any `theme="dark"` Section, any card
over a photograph. WCAG 2.4.7, failing silently, on every site built from this
template. `::selection` is wrong in the same places for the same reason.

**Fix:** redeclare all three inside each theme block. Then add the check in B1,
which catches the whole family instead of these three.

### A2. `SectionHeader` silently discards its default slot

The template's `SectionHeader.astro` renders `<slot name="lede">` and no default
`<slot />`. Pass it children and they vanish — no error, no warning, no element.
On this project a "Browse all formats →" button was passed to it and rendered
nowhere; it took a screenshot to notice.

**Fix:** render a default slot, or throw when `Astro.slots.has('default')` and
nothing will render it. Silently dropping children is the worst of the three
options and it is the current one.

### A3. Nothing in the template stops a long word leaving its box

There is no `overflow-wrap`, `word-break` or `hyphens` declaration anywhere in
the template's CSS. Default `overflow-wrap: normal` lets any unbreakable token —
a product name, an email address, a URL, an env var in `<code>` — push straight
out of its container and lie on top of whatever is beside it.

It does not scroll the document, so the page-level overflow sweep never sees it.
On this project "distributors" ran 30px out of a hero stat card and over its
neighbour at 320px while the sweep reported seven green widths.

**Fix:** `overflow-wrap: break-word` on `body` (inherited, conservative — it only
breaks a word that has no other way to fit) and `overflow-wrap: anywhere` on
`code, kbd, samp`. Do **not** add `hyphenate-limit-chars` globally; see C9.

### A4. Rotated chevrons overflow their own box

`.faq-chevron` in the template is a 0.5rem square with `transform: rotate(45deg)`.
A square of side *s* turned 45° occupies *s*·√2, so the drawn corner hangs 1.7px
out of the box on each side. `transform` does not move layout but it **does**
enlarge the scrollable overflow area, so the glyph pokes into the gutter and any
content-overflow assertion fires on every `<summary>` on the page.

**Fix:** draw the corner in a `::before` inside a box sized to the rotated
footprint. Same pattern for any caret built this way.

### A5. A logo in a flex row shrinks below its own token

The nav's logo link is a flex item with the default `flex: 0 1 auto` and
`min-width: auto`. `--spacing-nav-logo` declares a 152px floor; measured on this
project, the mark rendered at **63px at 320** and 133px at 390 — the row simply
squeezed it. A wordmark with a strapline at 63px is not small, it is illegible,
and nothing in the build says so, because a flex item shrinking is not an
overflow.

**Fix:** `flex: none` on the logo link. Then decide what gives at the narrowest
widths — on this project the full lockup became the badge alone below 26rem, by
clipping the link to the badge's width and letting the same SVG keep its own (see
D5, which is a pattern worth promoting, not just a fix).

### A6. The blur scale is killed by the reset with no way back

The template's reset removes Tailwind's `--blur-*` scale, so `backdrop-blur-sm`
and friends compile to nothing — the class ships in the HTML and no rule
generates. Caught here only by the dead-class check.

**Fix:** either re-expose one deliberate step (this project added
`--blur-overlay`) or document in the reset that a blur needs a token first.

---

### A7. The template generates no `srcset` anywhere — CONFIRMED

Checked against the initial commit: `src/lib/media.ts`, `src/lib/items.ts` and
`src/components/blocks/ItemCard.astro` contain **zero** references to `srcset`,
`densities` or `widths`. Every image helper resolves one file at one width and
the card emits a plain `<img src>`.

One fixed width cannot serve a responsive layout. Measured here, the same card
component on two pages:

```
index card    259px drawn      880px shipped   3.4x oversized
category card 656px drawn      880px shipped   needs 1312 at 2x
page hero     390px on a phone 2400px shipped  73 KB for a 10 KB job
```

Wasteful at the small end and soft at the large one, simultaneously, and it
arrives as "the images look bad" with no obvious cause.

**Fix:** a `widths` argument on the image helper, a `srcset` field on the
normalised picture shape (still source-agnostic — a CMS builds the same string
from its CDN), and a `sizes` prop that the LAYING-OUT component passes. `sizes`
cannot live in the media component: the same card is 259px on one page and 656px
on another, and only the parent knows which.

Three gotchas are in C15, C16 and C18 — all three produced confident wrong
readings while this was being built.

### A8. Every page ships its internal design notes to visitors — CONFIRMED

The template comments in `<!-- -->`. **Astro emits those**; only `{/* … */}` is
stripped at build. Counted in the initial commit:

```
src/components/shells/BaseLayout.astro    1
src/components/shells/Nav.astro           4
src/pages/contact.astro                   2
src/pages/_styleguide.astro              20
                                   TOTAL 27
```

So every site built from this template publishes its own implementation notes.
On this project that reached ~11.8 KB across seven pages, and included a
paragraph beside the contact form naming the honeypot field and explaining that
it was a trap — served to precisely the audience it existed to fool.

**Fix:** convert every `<!-- -->` in a `.astro` template to `{/* … */}` and keep
long-form reasoning in frontmatter, which is compiled away. Then B8 holds the
line. Note C18 before writing the check — Astro's stripping is not uniform.

---

**Four entries were drafted here and withdrawn after checking them against the
initial commit.** They are real defects on this project and NOT template bugs,
and the difference matters to whoever reads this:

- *The `<picture>` branch drops its `srcset`.* The template has no `<picture>`
  support at all; CentiPack added it. Recorded as a caveat in D2 instead.
- *The mobile nav fold has no link to its column's page.* The template's
  `NavColumn` is `{ title, links }` with **no `href`** — its columns have no
  landing page to link to. CentiPack added `href` and `browseLabel`, wired the
  desktop panel and missed the mobile fold. Recorded as C22, because the shape
  of that mistake is reusable.
- *`legalLinks` ships two dead links.* The template has no `legalLinks`. Its
  `footerLinks` are `/`, `/styleguide` and `/contact`, all of which exist.
  CentiPack introduced `/terms` and `/privacy` against pages nobody wrote.
- *Cards put white type on a photograph with nothing behind it.* **The template
  ships `--scrim-strength` and uses it.** CentiPack removed it. That one is in
  section E, under what the template got right.

### A9. `spaceTop="nav"` counts a sticky nav twice

Template `global.css` line 200: `--spacing-section-nav: calc(var(--nav-height) +
var(--spacing-section-md))`, documented (there and in ARCHITECTURE.md §4.4) as
clearing the "fixed nav". The template's nav is `sticky top-0` (Nav.astro line
55): it is in flow and already occupies its own height. Every first heading here
sat 178px below the nav where the design drew 78, on all four page types.
Latent in the template (no template page uses `spaceTop="nav"`); fires on the
first site that does. Verified at 3927918.

**Template action:** the token becomes `var(--spacing-section-md)` (CentiPack
`global.css` line 303); fix the spec's "fixed nav" wording. Keep the `calc` only
for a `position: fixed` nav. WORKLOG 78, commit 05a0a75.

### A10. No 404 page, so every unknown URL is the home page with a 200

The template ships no `src/pages/404.astro` (its pages: index, contact,
_styleguide, robots, sitemap), though `sitemap.xml.ts` already filters a `404`
route. Without `404.html`, Cloudflare Pages treats the site as a single-page app
and answers any path with `index.html` and status 200: unlimited duplicate home
pages, and PageSpeed parsing the home page as `/llms.txt` and
`/ai-catalog.json`. Verified at 3927918.

**Template action:** ship a noindexed `404.astro`, and a contract that
`dist/404.html` exists (the status itself is only checkable after deploy).
WORKLOG 176, commit 3f4c14d.

### A11. The dormant scroll-reveal contract cannot work as written

Three faults, verified at 3927918 (`global.css` 1036–1076, `Section.astro`
41–50 and 109, `BaseLayout`):
- the CSS animates the element carrying `[data-reveal]` with one
  `transition-delay` from `--reveal-index`, while its comment says the attribute
  goes on the wrapper and the children stagger: one element has one delay;
- `Section` emits `data-reveal-group` and no CSS targets it;
- the only safety rule is `html:not(.js) [data-reveal]`, but nothing in the
  template sets `.js`, and if it is set and the module dies the content stays at
  opacity 0.

**Template action:** CentiPack's shape: the group is the trigger, its children
animate, the hidden state is written under `html.js [data-reveal-group] …`, and
the failsafe lives in the inline head script (see D13's caveat). WORKLOG 85–88,
commit 7f0194f.

### A12. `astro check` passes only on a machine that happens to have Node's types

Template `astro.config.mjs` is `// @ts-check` and reads `process.env.INCLUDE_STYLEGUIDE`
(line 23); `tsconfig.json` includes `**/*`; `package.json` has no `@types/node`.
So `process` is untyped, and `astro check` fails — except on any machine with a
stray `node_modules/@types/node` in a PARENT directory, because TypeScript
loads `@types` from every ancestor. That was this project's development machine
(`~/node_modules/@types/node` 18.11), so every local check passed for two months
and the first CI run, from a clean checkout, failed. Reproduced in a clean clone
outside the home folder. Verified at 3927918.

**Template action:** add `@types/node` (major matching `.nvmrc`) as a
devDependency. Source: WORKLOG 182, commit 5a6e461.

## B. Holes in the harness

Each of these is the reason a section A bug survived. Every one of them was
fault-injected on this project before it counted (§9): inject the fault, watch it
fail with a legible message and a non-zero exit, revert.

### B1. The contrast matrix does not check declaration sites

Add two assertions to `scripts/verify/lib/contrast.mjs`, both reading the BUILT
CSS:

- **`rootDeclaration()`** — every semantic token a component uses must be
  declared at `:root`. A token declared only inside `[data-theme]` blocks does
  not exist on an unthemed region, so the declaration dies at computed-value
  time and the property falls back to its initial value. On this project
  `--bg-inverse-hover` was declared only in the theme blocks, so the primary
  button's hover background resolved to `transparent` and the near-white ground
  showed through. It was reported three times as "the button hovers to white",
  and the token's value was correct every time it was checked.

- **`themeCompleteness()`** — list every custom property each theme block
  redeclares, then fail any `:root` property whose value references one of them
  without being redeclared per theme. This is the A1 family, caught
  structurally rather than three at a time.

Fault injection: delete `--line-overlay` from the dark block →

```
FAIL  contrast matrix
      theme completeness: `--line-overlay` is declared at :root with a value
      referencing `--text-primary`, which [data-theme='dark'] re-declares.
      It resolves once, at :root, using the LIGHT value.
```

### B2. The keyboard check asserts a ring EXISTS, never that it is VISIBLE

`scripts/verify/keyboard.mjs`, template line 67:

```js
hasOutline: cs.outlineStyle !== 'none' && parseFloat(cs.outlineWidth) > 0,
```

A `#1f1f1f` outline on a `#1f1f1f` ground passes this. **This is exactly why A1
shipped in the template and survived every green run.**

**Fix:** compare the resolved outline colour against the focused element's
effective background and require 3:1 (WCAG 1.4.11). And make sure the page list
includes a dark-themed surface — on this project every page the keyboard check
ran was light, which is the second half of the same hole.

### B3. Nothing checks that content fits its own box

The sweep asks one question: does the **page** scroll sideways. A word wider than
its own card does not scroll the page — it lies on top of the card beside it.

Added here as a `spills` assertion in `scripts/verify/sweep.mjs`: for every
element, is `scrollWidth` greater than `clientWidth`, with three exclusions —
the element scrolls or clips, the element is invisible, or the element is marked
`data-bleed`. Only the deepest offender in a chain is reported.

`data-bleed` is the one escape hatch and it is deliberately **inconvenient**: it
is written in the markup, at the element that bleeds, where a reviewer reading
the component sees it. Two things on this site legitimately extend past their own
box — the product rail, which cancels the page gutter with a negative margin, and
the volume collage, whose character is two shots hanging into the margin. Neither
is discoverable from geometry alone, which is why the author declares it rather
than the checker guessing from negative margins and absolute positions.

Fault injection: remove the guard from the hero stat label →

```
FAIL  overflow + structure
  / @320px — content spills its box: dd.text-h5 +30px "distributors in between"
  / @360px — content spills its box: dd.text-h5 +16px "distributors in between"
  / @390px — content spills its box: dd.text-h5  +6px "distributors in between"
```

It immediately found four more the moment it was switched on, including A4.

### B4. Nothing checks for Astro's reserved prop names

The template already documents that `as` is reserved for `Section` (a leaf with
an `as` prop makes Astro's type layer discard its Props type entirely). `slot` is
worse and was undocumented — see C3.

Added here as `slotIsReserved()` in `scripts/verify/contracts.mjs`, scanning
every component's frontmatter. Fault injection:

```
FAIL  build contracts
      src/components/blocks/Media.astro declares a `slot` prop. `slot` is
      reserved by Astro for slot assignment — the attribute is consumed
      before the component sees it, and a component passed `slot="…"` as a
      direct child is silently dropped.
```

### B5. Contrast matrix rows the template does not have

Three added here, all worth promoting: `inverseMatrix()` for the primary button's
fill pair, `fadeMatrix()` compositing faded text over its grounds (so a hover
fade that drops text under AA fails the run), and the `:root` declaration row
from B1.

---

### B6. Nothing checks that an internal link resolves

§9 demands "zero broken refs" for images and says nothing about `href`. A static
build has no objection to an anchor pointing at a URL it never wrote.

This project shipped `/terms` and `/privacy` in the footer of every page from
the first build, and a later change would have left 39 dead links per page —
thirteen names across three lists — all of which built clean, typed clean, swept
clean and passed axe. **A 404 is not a rendering defect.**

`internalLinksResolve()` in `scripts/verify/contracts.mjs`: every internal
`href` in the PRODUCTION build must resolve to a page that build emits. It found
14 real dead links on its first run.

### B7. Nothing checks the CSP against what the site actually loads

A CSP is a response header. `astro dev` and `astro preview` do not apply
`_headers`, so **the policy is inert everywhere except a real deploy** and no
rendered check can see it.

Here, a form moved to a new endpoint and `_headers` was not followed through:
`connect-src` named a service the site no longer used and not the one it now
posted to. Every submission was refused by the browser. Nothing in the harness
could object.

`cspMatchesTheSite()` asserts both directions — every origin the build
references is permitted, and every permitted origin is referenced, which is what
catches an allowlist rotting into a list of things somebody once used.

**Its first version passed its own fault injection** and had to be rewritten:
reading the CSP as a flat set of origins, removing an origin from `connect-src`
while it remained in `form-action` looked fine. The form endpoint is now checked
PER DIRECTIVE.

### B8. Nothing checks that comments stay out of the build

See A8. `noCommentsInShippedHtml()` asserts the production build contains no
`<!-- -->` at all. Flat rule on purpose — the author of a comment is the last
person able to judge whether it is safe to publish.

**Its first fault injection passed too**, for a reason worth knowing (C18).

### B9. The JS census cannot declare an external script

`js-census.mjs` hard-fails any `<script src="https://…">` as "UNDECLARED", with
no way to declare one. The rule is right and the list it implies does not exist,
so the first legitimate third-party tag forces someone to weaken the check.

Fix: an `EXTERNAL` list beside `EXPECTED` — declared with a reason, undeclared
still fails. **No byte budget on an external entry**: the payload is served by
somebody else and can change without the repo changing, so a number there would
assert a measurement the harness cannot take.

### B10. Nothing checks contrast of text over a photograph

The contrast matrix reads token pairs out of the built CSS. It cannot see a
photograph, so a card whose heading sits on an image is unchecked — and a green
matrix on such a page means the tokens are sound, not that the page is legible.

Method that works, if someone wants to wire it up: render the page, take the
bounding box of each text node over an image, sample the **darkest decile** of
pixels behind it (so white glyphs do not flatter the reading), and compare to
the text colour. That is how every number in section E's scrim note was taken.

### B11. Nothing asserts a navigation surface contains a link

C22's mobile menu was valid HTML, passed the sweep, passed axe and passed the
link check — because every assertion was about links that exist, and none about
a menu having any.

### B12. The heading check never looks before the `<h1>`

`sweep.mjs` (verified at 3927918, probe lines 48–52) starts with `prev = 0` and
tests only `if (prev && level > prev + 1)`, so headings BEFORE the h1 pass. This
project shipped six `<h2>` nav-card titles ahead of the h1 on every page; an
outside audit found them, verify did not. CentiPack fixed the markup, not the
check (still unfixed in the current tree).

**Template action:** assert that the first heading in document order is the h1.
WORKLOG 176.

### B13. `PORT` moves the preview server but not the checks

`run.mjs` serves on `PORT`; every check reads `BASE` from `cdp.mjs`, which
defaults to 4321 on its own. `PORT=4331 npm run verify` serves on 4331 and
measures whatever is on 4321 (here, a dev server; `assertServingDist` caught
it). Verified at 3927918; still unfixed.

**Template action:** derive `BASE` from `PORT` in one place. WORKLOG 97 (open
question 102).

### B14. The swept page list is hand-kept and nothing checks its coverage

Template `PAGES = ['/', '/contact', '/styleguide']` with a "PROJECT: extend"
note and no enforcement. Adding three product pages (chosen to cover all eight
section types) took the sweep from 6 to 9 pages and failed twice at once on real
overflow (NumberedList +96px at 768) that had been invisible. Verified at
3927918. CentiPack now appends content pages automatically (F6), but route
families and section types are still hand-covered.

**Template action:** assert every route family the build emits, and every
section type, appears in `PAGES`; or derive the list from `dist/` behind the
referent guard. WORKLOG 64.

### B15. The harness drives Chrome on fixed ports, so two projects collide

Verified at 3927918: `sweep.mjs` connects on 9400, `keyboard.mjs` on 9402,
`cdp.mjs` uses a fixed `/tmp/<profile>` directory, and `eval()` reads
`r.result.result` with no guard. Two template projects verifying at the same
time drive one browser between them: this project's sweep was found rendering
another project's page, and died with `TypeError: Cannot read properties of
undefined` (or exit 13, "unsettled top-level await") instead of a legible error.

**Template action:** take a free port per run (or derive one from the repo
path) and a per-repo profile directory; make `eval()` fail naming the CDP error
and the page. Source: WORKLOG 185.

### B16. The template has no CI, so `npm run verify` only ever runs on one machine

Verified at 3927918: no `.github/`. The verify standard is only as good as the
machine it runs on (see A12). **Template action:** ship
`.github/workflows/verify.yml` (section F3).

## C. Traps

No code change. Knowing them is the whole value.

### C1. Custom property substitution happens at the DECLARATION site

Say it out loud before writing any `--token: color-mix(… var(--other-token) …)`.
Three separate bugs on this project, one of them shipping an accessibility
failure on every page. The corollary is the useful half: a `var()` used **directly
in a rule** resolves per element, per theme, correctly — so
`background-image: linear-gradient(…, color-mix(in oklab, var(--text-primary) 14%, transparent), …)`
is safe where storing that same expression in a `:root` property is not.

### C2. Tailwind utilities beat `@layer components` — three bugs

Every time a component rule "isn't winning", this is why. It cost three bugs here:

| Symptom | Cause | Fix used |
| --- | --- | --- |
| Nav help arrow stayed ink-on-ink when the circle filled | `text-primary` utility in the markup | set the resting colour in the component rule, drop the utility |
| Product card arrow, identically | same | same |
| Nav logo rendered squashed instead of cropped | `w-full` on the SVG beat the crop's `width` | express the crop as `min-width`, which no utility sets and which outranks `width` anyway |

Two escapes: take the utility out of the markup and own the resting state in the
component rule, or express the rule in a property nothing in the utility layer
sets.

### C3. `slot` is reserved by Astro, and the build will not tell you

A prop named `slot` is consumed as Astro's slot-assignment attribute. A component
passed `slot="…"` as a direct child of a parent with no matching named slot is
**discarded** — no error, no warning, no element. Here the category pages shipped
with no hero image, `astro check` passed, `npm run verify` passed, and nothing in
the output was wrong; there was simply less of it. It survived everywhere the
component sat inside a plain `<div>` and vanished on the one page where it did
not. Covered by B4.

### C4. A type scale outside `@theme` has no variants

Deliberate, and worth restating because it surprises every time: semantic colours,
the type scale and layout tokens sit outside `@theme` so illegal utilities do not
compile. The cost is that `md:text-h5` **does not exist**. Type does not jump at
a breakpoint; the tokens are fluid instead. When a label genuinely will not fit at
a narrow width, the answer is hyphenation or a layout change, not a type step.

### C5. The Tailwind scanner reads source as text

No `` `bg-${variant}` ``. Every class must appear as a complete literal string
somewhere in the source. Prop-to-class lookups are maps of literals, and that is
why (`PAD`, `VARIANT`, `SIZE`, `COLUMNS`) all look the way they do.

### C6. Headless hover probing is unreliable — three reasons, all measured

1. `CSS.forcePseudoState` sets the state for rendering but `getComputedStyle`
   does not see it;
2. headless reports `hover: none` unless pointer capability is emulated, so every
   `@media (hover: hover)` rule is inert;
3. transitions do not tick without a compositor frame, so a transitioned property
   reads its **start** value.

Write every hover rule with a `:focus-visible` twin carrying identical
declarations — which accessibility requires anyway — and assert the twin, driven
by real `Tab` key events, which the browser does honour.

### C7. `1fr` is `minmax(auto, 1fr)`

A grid track will not shrink below its content. A card's media inset by −6px put
the arrow 6px past the card edge because the implicit column was sized to the
aspect-ratio-derived width. `minmax(0, 1fr)` for columns. Do not reflexively
apply it to rows — doing that here collapsed a picture to 57px.

### C8. Scroll-snap eats the gutter unless you inset the snapport

`scroll-snap-align: start` snaps to the start of the **snapport**, which defaults
to the scrollport — the padding box. A full-bleed rail that cancels the gutter
with a negative margin therefore snaps to the bled-out edge, and mandatory
snapping scrolls the rail by one gutter **on load, before any gesture**. Measured:
`scrollLeft: 16` at 320, `27` at 768 — exactly one `--site-margin` every time, so
the first card sat flush against the screen edge instead of on the gutter line
every heading uses. `scroll-padding-inline: var(--site-margin)` fixes it.

### C9. Hyphenation limits can make things worse

`hyphenate-limit-chars` looked like restraint and was the opposite. Forbidding the
good break does not stop the word needing to break — `overflow-wrap: break-word`
takes over and produces a single orphaned letter on its own line. Measured at 320
with both `10 5 4` and `auto 4 3`: `betwee / n`, `industr / y`. The browser's own
dictionary breaks the same words at `be-tween` and `in-dustry`, which is correct
English and the whole reason `<html lang>` is set. Leave the limits alone.

### C10a. The grid-row trick does not animate `<details>`

`grid-template-rows: 0fr → 1fr` is the widely-recommended way to animate a
disclosure open, and it is the right answer for a `div` toggled by a class. It is
**not** the answer for `<details>`: the panel leaves `content-visibility: hidden`
on open, and a track list has no rendered start state to interpolate from, so it
jumps in a single frame. Measured — one frame from `0px` to `102.391px`, with the
transition correctly declared.

`block-size: 0 → auto` on `::details-content`, with `interpolate-size:
allow-keywords` scoped to the element, does animate, because the base rule
declares the zero. Add `transition-behavior: allow-discrete` so the discrete
content-visibility flip is carried across the duration rather than snapping at
the start.

**Always run a control.** An instant reading looks identical to a blind
measurement. Point the same sampler at something known to animate, in the same
browser on the same run, before concluding anything from a flat curve.

### C10. A table that scrolls must say so

Touch platforms draw scrollbars as an overlay that fades to nothing when idle, so
a wide table on a phone shows a cell cut mid-value with no indication there is
more. The four-layer scroll shadow is CSS alone and needs no script, no resize
listener and no state — see D4.

### C11. Astro does not allow JSX comments among attributes

`{/* … */}` between an element's attributes is a parse error that surfaces as a
cascade of unrelated TypeScript errors (`Cannot find name 'progress'`, `No value
exists in scope for the shorthand property 'data'`). Use an HTML comment above
the element.

### C12. Three ways to break a CDP probe string

The probes are template literals in the runner, so inside one:

- a nested `${…}` is interpolated by Node at definition time — SyntaxError at
  import. Use string concatenation.
- a backtick anywhere, **including in a comment**, closes the literal.
- `\s` is consumed as an unrecognised string escape, so `/\s+/g` compiles in the
  page as `/s+/g`. This one is nastier than the other two because it does not
  throw: it silently replaced every letter "s" in the evidence and printed the
  stat-card bug as `"di tributor in between"`. The check was right; its own
  report was lying. Write `\\s`.

### C13. Figma can bake a placeholder frame into an export

Three category images came out of Figma with the design's **dashed placeholder
stroke in the pixels** — the export caught the inner two rows of the frame's
outline. On the page it read as a dashed hairline across the hero and looked
exactly like a CSS bug.

Detect it by measuring, not by eye: saturation per pixel along each edge, counting
how many sit under 6. A dashed grey stroke over a warm photograph is a spike in
the top two rows that vanishes by the fourth.

```
range-cold-chain.jpg 2400×1167
  row 0: 41% neutral   row 1: 32%   row 2: 3%   row 3: 0%  ← photograph
```

No check was added for this, deliberately: it would be a heuristic over
photographic content, and a repo-wide sweep produced four false positives where
the greyness ran flat fourteen rows deep (a dark table, a foil mailer). It belongs
on the launch punch list as a human look at every asset.

### C14. Two small operational ones

- `npx astro dev stop` leaves the worker holding the port. The referent guard
  fires on the stale server, which is the guard working.
- Lazy images never load under `captureBeyondViewport`, so a screenshot script
  must walk the page first and flip `loading` to `eager` before shooting.

---

### C15. `getImage().attributes.width` is the width you ASKED for

Astro will not upscale: request 1320 from a 1037px source and you get 1037. But
`attributes.width` reports **1320**.

Build a `srcset` from it and you ship `… 1320w` pointing at a 1037px file. That
is worse than no `srcset`: a browser picking by descriptor takes that candidate
believing it is the largest and renders it SOFTER than the one it would
otherwise have chosen.

Clamp candidates to `picture.src.width`, the source's real intrinsic width. The
emitted HTML looks perfect either way — this was caught by running `sips` on the
emitted files.

### C16. Chrome divides `naturalWidth` by the emulated device pixel ratio

Under `Emulation.setDeviceMetricsOverride` with `deviceScaleFactor: 2`, an 880px
image reports `naturalWidth` **440**. A srcset audit written on `naturalWidth`
therefore reports that the browser is picking the smallest candidate everywhere,
when it is picking correctly.

Use `currentSrc`, mapped back through the element's own `srcset`. It names a
file and cannot be rescaled.

### C17. A leftover `astro preview` daemon makes every new port serve nothing

`astro preview` daemonises, and a second instance does not fail — it logs
`Preview server already running … SKIP_FORMAT` and exits. **Every subsequent
port you ask for then serves nothing**, while `curl -sf -o /dev/null` still
returns success, because an empty 200 is a success.

Three measurement passes here reported a clean result over nothing — an empty
`{}` of geometry and a contrast table with no rows reporting "tightest margin
+99.00". This is the port-4321 incident in miniature, in a throwaway script.

`lib/preview.mjs` and `lib/served.mjs` exist for this. **A script written
outside them does not inherit their protection**, so assert that the server is
serving THIS build — count a known string in the response against the same count
in `dist` — before trusting a single number.

### C18. Astro strips some HTML comments and not others

```astro
<BaseLayout>        a comment here — a direct child of a component slot —
  <!-- x -->        is STRIPPED and never reaches dist.

<div>               a comment here — inside a plain HTML element —
  <!-- x -->        SHIPS verbatim.
</div>
```

This is why B8's first fault injection passed: the comment was injected in the
first position. It is also why A8 must be checked against `dist` rather than
grepped in source — a source grep flags both and half its hits are false.

### C19. An `as const` array plus `.filter()` will not take a `number`

```ts
const WIDTHS = [440, 780, 900] as const;
const candidates = WIDTHS.filter(w => w < max);   // (440 | 780 | 900)[]
candidates.push(intrinsic);                       // ts(2345)
```

Annotate `const candidates: number[]`. A `readonly number[]` parameter does not
hit this, which is why the same code works in one function and not the next.

### C20. Turnstile's "flexible" widget has a hard 300px floor

`data-size="flexible"` governs the width ABOVE 300px and the iframe inside keeps
its own 300. A form column narrower than that — which includes a 320px phone AND
a two-column desktop layout at 768 — gets a horizontal scrollbar on the page.

`zoom`, not `transform: scale()`: `scale` paints smaller and leaves the original
box in layout, so it opens a gap under the widget. And a CONTAINER query, not a
media query — at 768 the viewport is wide and the column is 245px, so the
trigger is available width, not screen width.

### C21. Reading the tail of `astro check` hides errors

`npx astro check | tail -3` prints `0 warnings`, `0 hints` and the `Result`
line. **The error count and the errors themselves are above it.** A run with one
error looks identical to a clean one.

Grep the output for `error`, or read the `Result` block whole. This is why the
harness runs `astro check` first and parses all three counts.

### C22. Adding a landing page to a nav column wires two surfaces, and you will do one

The template's `NavColumn` is `{ title, links }` — **no `href`**. Its columns are
groupings, not pages, so nothing links a column heading anywhere.

The moment a project gives its sections real landing pages it adds `href` to that
interface, and there are **two** places that render a column: the desktop
mega-panel and the mobile fold. They are structurally different on purpose (a
disclosure vs a nested `<details>`), so the compiler cannot pair them.

Here the desktop panel got a "Browse …" button and the mobile fold did not, which
meant category pages were reachable on a laptop and not on a phone — and nobody
noticed, because the fold still listed the children under each heading.

It became total later: gating the child pages turned every child link into a
`<span>`, and the mobile menu went to **zero links**. A menu with no way out of
it. The gating was right; the fold had been one link short all along.

**Two lessons.** Any field added to `NavColumn` has two render sites. And a tap
target measured **11px** tall — `text-eyebrow` is small caps — needs
`py-xs -my-xs` to reach WCAG 2.5.8's 24px without moving anything, because *the
link existing* and *the link being usable* are different assertions and only the
first is visible in the markup. See B11.

---

### C23. Figma's `get_screenshot` blends in the canvas by default

`contentsOnly` defaults to false, so a render includes the canvas behind the
frame. Here the canvas was `#f2eee8`, also a real section ground, so unfilled
sections read as filled: section grounds were misread three times in two days.
Always pass `contentsOnly: true`; render a section alone when a colour matters.
WORKLOG 69, 76.

### C24. Astro hoists `export` in frontmatter

`export const ICON_NAMES = Object.keys(ICONS)` below `const ICONS = {…}` ran
first and the build died with "ICONS is not defined"; `astro check` reported 0
errors. Frontmatter is not a module scope; shared data goes in a `.ts` file.
WORKLOG 64.

### C25. A probe that scrolls must use `behavior: 'instant'`

The template sets `html { scroll-behavior: smooth }`, and `scrollIntoView`
obeys it. The pointer probe measured wherever the animation had got to after
260ms: two 799px cards were never actually pressed and the line read green.
Give probes an instant-scroll helper. WORKLOG 79.

### C26. An image inside a draggable or whole-card link starts the browser's image drag

Native image drag begins on `pointerdown`; `preventDefault()` on `pointermove`
and `setPointerCapture` are too late. The carousel moved 0px when grabbed on a
picture, 824px with `pointer-events: none` on the media. Make that a component
pattern for any drag track or stretched link. WORKLOG 116.

### C27. Splitting text into lines: per character, after fonts, and a WebKit quirk

A Range over a word wrapped across two lines ("high-volume" after the hyphen)
returns one rectangle spanning both, so grouping words by top edge misplaces
them. Measuring before `document.fonts.ready` freezes fallback-font breaks
(64px heading growth, reported as three separate bugs). WebKit reports the
character after a hyphen on the previous line, so Safari split "high-v / olume";
the fix snaps breaks back to the last space or hyphen (confirmed by emulating
the quirk in Chrome, not yet in Safari). WORKLOG 87, 174.

### C28. IntersectionObserver reveals: watch the content, catch what scrolled past

Watching a mostly empty band's container fires before its words are on screen.
A small target can jump from below the viewport to above it (anchor link,
restored scroll) without intersecting: `rootMargin: '9999px 0px -12% 0px'`. A
"reveal everything after 3s" failsafe quietly disabled the feature below the
fold. WORKLOG 88.

### C29. Lenis, if a client insists on smooth scrolling

Not a template default (§12.4). If asked for: `duration` turns wheel-following
into a fixed animation per tick ("slow and heavy"); `data-lenis-prevent` plus
`overscroll-behavior: contain` stopped the page scrolling (997px vs 400px over
ten ticks); Lenis listens on window in the capture phase so `stopPropagation`
does nothing; CSS smooth scrolling must be off under `html.lenis`; never start
under reduced motion. WORKLOG 86, 89.

### C30. A sizing utility inside a shared component beats the caller's

`Media` puts `w-full h-full` on its `<img>`. A caller's `w-[8rem]` lost on
stylesheet order (thumbnail 432px, text column 0px); as a grid item, `h-full`
resolved against the row and overrode `aspect-ratio`, clipping a drawing. Size
the wrapper, never the img. Caveat for D2. WORKLOG 66, 102.

### C31. The canonical origin is the host that answers 200

`SITE.origin` named the apex, which 301s to `www`: every canonical, `og:url`,
sitemap `<loc>` and JSON-LD URL pointed at a redirect. One constant, one-line
fix, once noticed. Warn beside `SITE.origin`. WORKLOG 176.

### C32. Astro's generated collection types are `any` for these schemas

`getCollection('<name>')[0].data` assigns to `number` without an error — true
for every collection here, on main too (probed). Callbacks that rely on it get
implicit-any errors; ones annotated with `CollectionEntry<...>` silently check
nothing. **Fix:** export `z.infer<...>` types from the named schema factories
and annotate the adapter with those (`PageData`, `SiteData`, `RedirectData`,
`ProductSectionInput` in `src/content.config.ts`). WORKLOG 183 (decision 15).

### C33. Astro's `file()` loader fails silently, and serves stale data locally

A YAML error (duplicate key, bad indent) in a `file()` collection is LOGGED and
the build carries on with no entries: exit 0. Locally it is worse: the content
cache keeps the LAST GOOD load, so a broken file can come back as old data.
Any `file()` collection that matters needs its own guard comparing what is
written with what loaded (`src/pages/[redirects].ts`). WORKLOG 183, 186.

### C34. A file whose name starts with `_` is never routed

`src/pages/_redirects.ts` builds nothing. To emit `/_redirects` (or `_headers`)
from content, use a one-path dynamic route: `src/pages/[redirects].ts` with
`getStaticPaths() → [{ params: { redirects: '_redirects' } }]`. WORKLOG 183.

### C35. `build.format: 'file'` is a host decision, not a build one

Template comment (verified at 3927918, lines 51–55) states it as a Cloudflare
fact without saying it is host-coupled. On Vercel every page but the home 404s
until `cleanUrls: true` is set. **Template action:** say so in the comment.
WORKLOG 19, 178.

### C36. Querying an empty content collection warns on every build

`The collection "x" does not exist or is empty`. A warning on every build
teaches everyone to ignore warnings. Give empty an explicit spelling (`{}`) and
skip the query. WORKLOG 186.

### C37. A GitHub PR opened before its label exists runs the unlabelled path

`dev-change` must exist before a developer PR is opened, or `scope` fails
(correctly) until the label is added; the `labeled` trigger then re-runs it.
Put the label on the setup checklist. WORKLOG 187.

## D. Worth promoting into the template

### D1. The catalogue adapter, and the proof that it works

One adapter, the only file that knows the source shape. No `CollectionEntry`
crosses into a component. The template says this; this project **measured** it.

A throwaway loader returning the twelve products as Sanity documents — system
fields, a `cdn.sanity.io` URL in place of a local image — was put behind the
adapter and the site built: 19 pages, 12 product pages, 12 footer links, 12 nav
panel links, the remote URL in the built HTML. Not one component, page or data
module changed.

Exactly two things had to move:

1. **The loader must project.** `.strict()` rejected `_id`, `_type`, `_rev`,
   `_createdAt`, `_updatedAt` — correctly. A GROQ query that names its fields
   returns none of them, so `.strict()` costs nothing and still catches the
   renamed field nobody updated. Keep it; do not reach for `.passthrough()`.
2. **One function breaks: `toPicture()`.** `getImage()` refuses a remote `src`
   without explicit dimensions. The CMS branch is
   `typeof picture.src === 'string'` → return the URL with the dimensions the CMS
   reports, no `getImage()` call.

Two things to carry into the template's own version:

- **`slug` is a field, not the entry id.** Read `entry.data.slug`, never
  `entry.id`. Filenames happening to equal slugs makes an id lookup work today
  and fail silently the day the id is a document id.
- **Do not ship a `render()`-based body helper before a body exists.** The one
  here was dead code and carried both couplings above.

### D2. `Media` — the pending-image box

An image slot and what stands in its place while photography is owed. Renders the
slot's own name, visibly, because the failure it guards against is shipping a
silent grey rectangle everyone stopped noticing. Dashed, not a flat fill, so it
reads as unfinished at a glance and in a screenshot. It self-deletes: when the
photographs land the component collapses to the `<img>` branch.

Name the caption prop `label`. Not `slot` — see C3.

### D3. `.fade-group`

Hovering one link in a column drops its siblings back. Applied to the container,
because "my sibling is hovered" is not expressible from the sibling. `:hover` and
`:focus-within`, and the opacity is a token per ground so faded text still clears
AA — with `fadeMatrix()` (B5) failing the run if it does not.

### D4. The CSS-only scroll shadow

Four background layers: two **cover** layers painted in the container's own ground
with `background-attachment: local` so they travel with the content, parked over
two **shadow** layers attached to the scrollport. At the left end the cover sits on
the shadow and hides it; scroll and the cover moves away. No script, no resize
listener, no state — the shadow is a fact about the scroll position because it
*is* the scroll position.

### D5. One logo asset, two lockups, no second file

The badge occupies the first 48 of the lockup's 228 viewBox units. Clip the link
to a 48-unit window and let the SVG keep its full width, and you get the badge
alone — no second file, no duplicated path in the markup for a hidden variant, no
`viewBox` swap (which CSS cannot do anyway). Express the inner width as
`min-width`, per C2.

### D6. `Breadcrumb` emits its JSON-LD from the same array

One `trail` prop renders the visible trail and the `BreadcrumbList` structured
data, so they cannot drift. Start every trail at Home — on this project the
product template started at Products while the two pages above it started at Home,
which is a visible inconsistency and an inconsistent structured-data graph for one
branch of the site.

### D7. The native scroll-snap rail

Ruled against Swiper on measurement: ~15KB gzipped for its pagination build
against 2KB for this entire site, to replace a scroller the platform already ships
correctly. The only thing the browser does not give is a pagination indicator —
431 B computes the visible fraction and the scroll fraction and writes two custom
properties; the shape and the colours are CSS. Ships with C8's
`scroll-padding-inline`.

---

### D8. A launch gate that the compiler enforces

`LAUNCH.productPages` in `src/consts.ts` with one derived helper, for shipping a
site before a whole route family is ready.

The mechanism is not the boolean — it is that **the view model's `href` becomes
optional**. A product with no page has no URL, and saying so in the type turns
every consumer into a compile error until it handles the absence. Four consumers
here, all found by `astro check`, none by grep. The alternative is a string
pointing at a route the build does not emit, which is a 404 nothing catches.

Each consumer renders a `<span>`, never an href-less `<a>` — that is still
announced as a link and still takes a tab stop.

Pair it with: `getStaticPaths` returning `[]` when the gate is shut, and NO dev
override. An override was tried and removed — it made `npm run dev` serve 52
links the build did not, so the preview disagreed with the artifact on exactly
the question under review.

### D9. Three checks, in priority order

`internalLinksResolve`, `cspMatchesTheSite`, `noCommentsInShippedHtml` — see B6,
B7, B8. All three found real defects on their first run. The first is the one to
take if only one is taken.

### D10. `build-icons.mjs`

Generates `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` and the share
image from two brand sources. Run by hand, committing its output, following the
`subset-fonts.py` precedent — these change when the brand changes, which is
never, and a build step re-deriving identical bytes on every deploy earns
nothing.

Three things in it are not obvious:
- **One SVG answers both themes.** A `media` attribute on `<link rel="icon">` is
  not reliably honoured; the `prefers-color-scheme` rule goes INSIDE the SVG.
- **The raster icons must be flattened.** iOS renders alpha as black, so a
  knocked-out mark ships as a black shape on a dark square.
- **`sizes="32x32"` on the `.ico` link is load-bearing** — without it a browser
  may take the ICO as the better candidate and never look at the SVG.
- `sharp` cannot write ICO. The container is a 6-byte header, a 16-byte entry
  and a PNG verbatim; writing those 22 bytes beats a dependency.

### D11. Structured data as one `@graph`

`Organization` / `WebSite` / page-type nodes in `BaseLayout`, linked by `@id`,
with `pageType` a closed union rather than a string — a typo in structured data
fails silently because structured data has no runtime.

`BreadcrumbList` stays emitted by `Breadcrumb` from the same array that draws the
visible trail. That coupling is what makes it trustworthy and moving it into the
graph would break it.

The discipline worth copying: **every value is something the page already says.**
No address, telephone or `sameAs` that does not appear in the markup, and no
`SearchAction` on a site without search — it names an endpoint that 404s.

### D12. `pointer.mjs`: whole-card links really catch the click

For each container claiming to be clickable as a whole, `elementFromPoint` at
nine points must land on an `<a href>`, at rest. Catches a moved containing
block, a clip, z-index or `pointer-events`. Found every category card dead (0 of
9) after an unconditional `position: relative` on Button. Hardened: probes each
target by index, fails (not skips) a target it cannot bring on screen, scrolls
instantly (C25), takes `open`/`close` expressions for targets in hidden panels.
Promote with the `::after` stretched-link pattern; strip the CentiPack
selectors. Gap: 1440 only. WORKLOG 73, 79, 98; commits f731995, 2d0efff, 2640b3e.

### D13. The scroll-reveal module and its `reveal` check

`src/scripts/reveal.ts`, `scripts/verify/reveal.mjs`, the reveal block in
`global.css` §8, the head one-liner in `BaseLayout.astro`, the settle step in
`axe.mjs`. Three states checked: scripting off, reduced motion, a scrolled
read-through. Fault injection is why it exists: removing the `html.js` guard hid
content on 8 pages and 9 of 10 other checks stayed green. Lessons in it: axe must
drop `js` and kill transitions or it fails contrast mid-fade; a closed
`<details>` keeps a bounding box (test the open state); a `<details>` is one
reveal item; a rule moved out of its layer replaces the component's
`transition` list. Promote the group reveal first (332 B a page); per-line
splitting (C27) as an opt-in tier; not Lenis. Strip CentiPack's item list and
`HERO_CARRY_MAX`. WORKLOG 85–88, 93, 136, 174.

**Caveat, a live defect in CentiPack too:** the failsafe is the `setTimeout` at
the foot of `reveal.ts` (line 433), while `.js` is set inline in the head. If
the module fails to load or throws first, hidden content stays hidden. The
failsafe belongs in the inline head script.

### D14. A looping carousel on native scroll-snap, about 1 KB

`src/scripts/carousel.ts` (1,017 B gzipped). The snap-centred slide carries a
class; the loop uses `aria-hidden`, unfocusable clones with set-width jump
arithmetic that does not drift (14 steps back to the identical position); mouse
drag in script, touch left native; release velocity projected; snap restored
after the settle; scale a continuous function of position. Measured before
optimising: the handler cost 0.03 ms a frame, so "clunky" was behaviour, not
speed. Swiper rejected at ~15 KB. Promote with D7, C26's image rule and F10's
"the block owns its script". Strip the 800px slide and 0.95 scale. WORKLOG
80–82, 116.

### D15. Pages as an ordered list of typed sections, the launch gate derived from it

Five products, eight section types, five orders: the sections are an ordered
list and the template is a `switch` with a `never` guard, so a new type fails
the build until it is handled. A product has a page exactly when it has
sections, which supersedes D8's single flag. Now `src/schema/sections.ts`,
`SectionStack.astro`, `productPagesShip` (F4). WORKLOG 64, 80.

### D16. An icon map checked against the content schema

The icon path data and the schema's `z.enum` are two lists the type system
cannot join: an icon in the enum with no paths passes `astro check` and renders
an empty 48px circle. `iconNamesMatchSchema()` compares both directions, with a
"parsed 0" guard. Ship a starter set, not CentiPack's fifteen. WORKLOG 64.

### D17. `llms.txt` generated from the content

Same shape as the sitemap generator: an H1, a summary blockquote, `##` sections
of `- [name](url): note`; pages without a URL left out, noindexed pages excluded
(F9), so every link resolves. Pairs with A10. Rebase on the template's own
content model. WORKLOG 176.

## F. The agent-editing layer (WORKLOG 178–188)

The pilot for "the client edits the site by asking their own Claude". The
boundary: **the client's Claude composes from the system and never extends
it** (content, pages from existing sections, menus, pictures, redirects — never
components, styles, section types or categories). These items are one package;
the order below is the order to build it in. Source brief:
`CLAUDE-EDITABLE-BRIEF.md` and its addendum (not in the repo; summarised in
WORKLOG 178 and 183). Commits are on `main` unless noted.

### F1. Editing mode in `AGENTS.md`

`AGENTS.md` (with `CLAUDE.md` a symlink to it) opens with "Which mode you are
in": **Editing mode is the default**; the template's existing rules become
**Build mode (developers only)**. Editing mode lists what may change, the PR
procedure (`claude/<desc>` branch, verify, PR, never merge your own), and the
content rules (copy in `src/content/` is the source of truth, schema is strict,
slugs need redirects, no invented claims, a missing section type is a developer
change). Commits a68f1be, ac5d765. The CentiPack-specific lines to strip: the
product/category names and the "PuncturePack™" naming example.

### F2. `scripts/verify/edit-scope.mjs`

A path allowlist read from `git diff <base>...HEAD`: a content PR may touch only
`src/content/` and named picture folders under `src/assets/`. Exit 1 naming the
files, exit 2 on an empty diff. **Two fixes the drafted version needed, both
shown:** `--no-renames` (otherwise moving a component INTO `src/content/` lists
one allowed path and passes) and `-z` (otherwise a non-ASCII picture name is
quoted and fails). It is safe only because the collections load `**/*.md`, never
MDX: an MDX entry could import a component. Commit a68f1be.

### F3. `.github/workflows/verify.yml`, three jobs

`scope` (F2, skipped by a `dev-change` label), `urls` (F8) and `verify` (the
full harness). Notes that matter: Ubuntu 24.04 needs
`sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` for Chrome's sandbox
(the harness rightly launches without `--no-sandbox`); `actions/checkout@v5` and
`setup-node@v5` (v4 target Node 20, which runners are dropping);
`node-version-file: .nvmrc`. Branch protection requires all three. First runs:
`verify` 3m 33s, `urls` 52s, `scope` 6s. Commits a68f1be, 5a6e461, 1ca9556.

### F4. The section union in its own module, base + project

`src/schema/sections.ts`: BASE sections (split, features, numbered, cards,
carousel, faq) that every project gets, plus PROJECT sections a site adds
(CentiPack's steps/specs/formats). The union is base plus project. A second
union adds page-only types. `SectionStack.astro` is the one renderer, with a
`never`-checked exhaustiveness switch (D15). Commits 24f3242, 9c84dd5. See also the
base-set backlog in F12.

### F5. Pages and site entries: every editorial string is content

- `pages` collection: an entry has a `route` (one of the built-in pages, each
  keeping its own template for its layout) or a `slug` (a new page). Per-route
  section allowlist, so the wrong type is a schema error naming what is allowed.
- `site` entry: shared labels, the email address, menus, closing band.
- `src/lib/site.ts` adapter beside the catalogue adapter: components still see
  view models, never `CollectionEntry`.
- **Description field** on every entry, 50–160 characters, with a carry-over
  allowlist pattern for a refactor that must not change output: each exempt
  entry capped at its measured length, so the exemption can only shrink.
- **`LENGTH_CAPS`** on the few fields a layout is drawn to (today's length +10%),
  instead of a brittle line-count check.
- A `{email}` token filled by the adapter, so the address is stated once.
- Contact-form messages as `data-` attributes, not script literals.
Commits 1309179, 9c84dd5. Strip: every CentiPack page section type.

### F6. New pages from content: `src/pages/[slug].astro`

A `slug` entry becomes `/<slug>` with no code change, in the sitemap and
llms.txt. Reserved slugs (`RESERVED_SLUGS`, the system's own routes and root
files) fail the build naming the slug; duplicate slugs fail across the set. The
harness's swept page list appends every content page automatically
(`cdp.mjs`, `newPagesFromContent()`), or a client's page is never swept.
Commits 9c84dd5, c225995.

### F7. Menus as content, and a check that every menu link is built

Hand-made links in `site.md` (`nav`, `footer.columns`) beside the
catalogue-derived lists. Contract `menusLinkToBuiltPages` reads the BUILT
header and footer and reports by label and href. Commit 492f049.

### F8. Redirects as content, and the `urls` job

`src/content/redirects.yaml` (keyed by old path) → `dist/_redirects` via C34.
Contract `redirectsAreSound`: target built, no duplicate, no chain or loop, no
live page shadowed. C33's guard and C36's explicit empty. `scripts/verify/urls.mjs`
builds the base branch in a worktree (reusing `node_modules` when the lockfile
matches) and the PR, compares sitemaps, and fails naming any URL that vanished
without a redirect; not skipped by `dev-change`. Commits 1ca9556, cf373c1.

### F9. SEO fields and one noindex rule

`description`, `ogImage` (cropped to the declared 1200 × 630, JPEG) and
`noindex` on every page, product and category. `isNoindexedPath()` joins
`SITE.noindex` (system routes) with the content field; the robots tag, the
sitemap and llms.txt all ask it. Commit d6f1063.

### F10. Every block owns its script

A behaviour a block needs is imported BY the block (`<script>` in
`Carousel.astro`), never by the page that uses it today. Then it loads wherever
the block renders and nowhere else, and a new page cannot get markup without
behaviour. Found because a carousel on a product or new page rendered without
its script. Apply to every scripted block in the template. Commit 8742074.

### F11. Six skills for the client's Claude

`.claude/skills/`: update-copy, faq-edit, new-product, swap-image, new-page,
rename-or-remove. They point at schema comments and existing entries rather
than restating them (so they cannot drift), and share one Finish block. Rules
worth keeping in the template versions: search all content when a factual claim
changes; keep capped fields near their length; a renamed slug gets a redirect
and, if allowlisted, a shorter description; videos need a person with hosting
access; a missing section type is a developer change. Commit ac5d765 (branch
`phase-3-skills` until merged). Strip: CentiPack categories, folders, names.

### F12. The template backlog (WORKLOG 184, 186)

Not built in CentiPack: a general base section set (hero, prose with the MDX
vocabulary, split, features, cards, stats, quote, logos, FAQ, CTA); safe layout
enums per section (`theme`, maybe `space`); a posts collection; an optional
Keystatic editor on the same files; `UPGRADING.md`; an "Agent editing" section in
ARCHITECTURE.md; `EDITING.md` for clients; actions in base sections with a
`style: button | link` field; the arbitrary-value check (brief Phase 4).

### F13. Proving a refactor changes nothing

Build `main` and the branch, compare every non-asset file byte for byte and the
`_astro/` name sets; any difference is a bug or an AUDIT entry. Used for every
Phase 2 commit (each built and checked on its own). Worth shipping as a script
for `UPGRADING.md`. WORKLOG 183.

## E. What the template got right — leave it alone

- **Semantic colours, type scale and layout tokens outside `@theme`.** Illegal
  utilities do not compile. Worth the cost in C4.
- **Section as the only page-level parent.** No `max-w-*`, no gutters, no `py-*`
  rhythm below it. The one leak found here was reached through Tailwind's
  arbitrary-property syntax (`max-w-(--container-narrow)`), which token placement
  does not block — a contract could.
- **The referent guard.** A check whose counts are real but whose referent is
  somebody else's website has proven nothing. It fired twice here, correctly.
- **The JS census as a set of rulings.** "The bundler made it" is a reason, not an
  exemption — a shared-chunk pointer gets a named entry and a budget like anything
  else.
- **Read built output, not source.** Most of what is in section A was invisible in
  source and obvious in `dist/`.
- **Fault-inject every new check.** A check whose red path has never run is an
  assertion about the harness, not about the code. Every check in section B has
  its red path recorded above. Two of them PASSED their first injection and had
  to be rewritten (B7, B8) — which is the rule earning its place, not an argument
  against it.
- **`--scrim-strength`, and the band behind type on a photograph.** This project
  removed it, on the reasoning that the client's photographs arrived
  pre-darkened and the scrim was therefore redundant. **Do not repeat that.**

  `CategoryCard` and `CtaPlate` set `data-theme="dark"` and lay white type
  directly over an image, so with no scrim the contrast is whatever the
  photograph happens to be in that corner. Measured across five rounds of
  re-exported photography, heading contrast against a 3.0 requirement:

  ```
  round 1   3.17  3.25  3.17     all three pass
  round 3   2.13  2.60  1.78     all three fail
  round 5   2.97  3.64  2.80     one passes
  ```

  Photographs get chosen for how they look; the type needs a specific luminance
  in a specific corner. Those goals fight, and the photograph wins, because it is
  the thing anyone is actually looking at. The template's scrim is the insurance
  that makes the two independent — a project with genuinely pre-darkened art can
  turn it down, and a project without one is a single photo swap from a WCAG
  failure that nothing in the harness can see (B10).

  Five rounds of client re-exports, and still not resolved at the time of
  writing. The scrim was one line.
