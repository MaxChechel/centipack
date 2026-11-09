---
name: faq-edit
description: Add, edit, reorder or remove questions in a product page's FAQ. Use for any request about a product's "Questions" section.
---

# FAQ edit

An FAQ is a `faq` section in a product's `sections` list
(`src/content/products/<product>.md`). Its shape is in
`src/schema/sections.ts` (`faqSection`); PuncturePack's
(`puncture-pack.md`) is the fullest example.

## Steps

1. Open the product's entry and find the `- type: faq` section.
2. **Each item is a `question` and an `answer`.** The answer is a LIST of
   paragraphs, one per `-` line, never one long string with line breaks.
3. **Add** an item where it belongs in the order; **reorder** by moving items;
   **remove** by deleting the item. An item with an empty answer is not shown,
   which is how a half-written FAQ stays tidy: say so in the PR if you leave one.
4. **Never invent technical or compliance claims.** Temperature ranges,
   validation, durations, certifications, regulations and materials come from
   the CentiPack team. If an answer needs one you were not given, ask, or leave
   the item out of the PR and say why.
5. Keep the answer in the voice of the existing ones: short, plain, specific.
6. Adding an FAQ to a product that has none is a new section: add a
   `- type: faq` section with a `heading` and `items`, last in `sections`,
   like the products that have one.

## Finish (every skill ends this way)

1. Branch from an up-to-date `main` as `claude/<short-description>` if you are
   not on one already. Never commit to `main`.
2. Run `npm run verify` if your environment can (it needs Node and Chrome). If
   it cannot, say so; CI runs it on the PR either way.
3. Commit only the files you changed, push the branch, and open a PR. In the
   description, say what changed in plain words and list every page affected
   (as URLs, e.g. `/products/cold-chain-shipping/gel-packs`). Link the preview
   once Cloudflare posts it.
4. Never merge your own PR, and never change a check to make it pass. If a
   check fails, the content is wrong: read the message, fix the content.
