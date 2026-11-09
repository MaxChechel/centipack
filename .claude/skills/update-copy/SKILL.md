---
name: update-copy
description: Change any text on the CentiPack site — a heading, a paragraph, a button label, a menu link's words, a meta description. Use for any request to reword, correct or replace copy.
---

# Update copy

Every word on the site lives in `src/content/`. Nothing you need is in a
component or a page template; if you think it is, it is a developer change.

## Steps

1. **Find the entry that owns the string.** Search `src/content/` for a
   distinctive phrase from it (`grep -rn "phrase" src/content/`). Pages are in
   `pages/`, products in `products/`, categories in `categories/`, and words
   every page shares (the quote button, the footer line, the closing band, the
   menus, the email address) in `site/site.md`.
2. **Read the schema comment for that field** in `src/content.config.ts`
   (page sections: `src/schema/sections.ts`). It says where the field appears
   and any limit on it.
3. **Edit only that field.** Keep the tone, and keep the length close to the
   original unless asked otherwise.
4. **Four fields are drawn to a fixed shape** and capped in
   `LENGTH_CAPS` (`src/schema/sections.ts`): the home headline, the home
   hero paragraph, the About headline and the home testimonial. Stay close to
   their current length; the cap is a ceiling, not a target.
5. **Descriptions** (`description:`) are search-result snippets: 50 to 160
   characters. If you change a page's opening paragraph, re-read its
   description.
6. **When you change a factual claim** (a temperature, a duration, a size, a
   capability, a material, a price, a certification), search all of
   `src/content/` for every other place that states it, and either change them
   too or list them in the PR for the CentiPack team to decide. Never introduce
   a claim you were not given.
7. **If the change touches a `slug`**, stop and use the rename-or-remove
   skill: a slug is a URL.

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
