---
name: new-product
description: Add a product to the catalogue — a new entry in a category's list, with or without its own page. Use when CentiPack wants to list something new.
---

# New product

A product is one file, `src/content/products/<slug>.md`. Its fields and what
each is for are in the `products` schema in `src/content.config.ts`; copy the
shape of an existing product in the same category.

## Steps

1. **Ask for what you were not given.** Name, which category, a one-line
   summary, a description, any facts or specifications, and pictures. Do not
   write specifications, claims or prices yourself.
2. **Pick the category** (`cold-chain-shipping`, `custom-boxes` or
   `pharmacy-formats`: there is no other; a new category is a developer
   change) and **the `order`** (its position in that category's list; renumber
   the others if it goes between two).
3. **Pick the `slug`**: lower case, words joined by hyphens. It becomes the
   URL `/products/<category>/<slug>`, so choose it once.
4. Fill every required field, including `description` (50 to 160 characters).
5. **The launch gate: a product has its own page only if it has
   `sections`.** Without sections it appears in the footer and in its
   category's list as a name with no link (and in the header's Products menu
   the same way, when its category lists products there). That is intended, not a bug: say plainly in
   the PR which one this is. To give it a page, compose its `sections` from
   the types in `src/schema/sections.ts`, as the five products with pages do.
6. **Pictures** go in `src/assets/products/` (see the swap-image skill).
7. **If you are changing an existing product's `slug`**, use the
   rename-or-remove skill instead.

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
