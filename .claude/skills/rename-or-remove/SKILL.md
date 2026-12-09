---
name: rename-or-remove
description: Change the slug (URL) of a product or page, or remove a product or page. Use whenever a slug changes or something with a URL is deleted; other skills hand off to this one.
---

# Rename or remove

A slug is a URL. People and search engines have it; changing or deleting it
without a redirect turns it into a 404. CI's `urls` check fails any PR that
does, and names each URL.

## Steps

1. **Work out the old URL(s).** A product with a page:
   `/products/<category>/<slug>`. A new page: `/<slug>`. A product without
   `sections` has no page and no URL, so renaming it needs no redirect.
2. **Make the change**: edit the `slug` field (never rename the file to do it:
   the field is the URL), or delete the entry.
3. **Add a redirect in the same PR** in `src/content/redirects.yaml`, keyed by
   the old path:

       /products/cold-chain-shipping/old-name:
         to: /products/cold-chain-shipping/new-name
         reason: Renamed, <month year>.

   Point it at the nearest useful page: the renamed page, or for a removal the
   page that replaces it or its category. **Not the home page by default.**
4. **Fix anything that linked to the old URL**: search `src/content/` for it
   (menus in `site/site.md`, `action` links, other redirects whose `to` is the
   old path: point those straight at the new page, never chain them).
5. **If the slug is on the description allowlist**
   (`DESCRIPTION_CARRY_OVER` in `src/content.config.ts`), shorten the
   description to 160 characters or fewer in the same PR: the exemption is
   keyed by slug, so a renamed entry must pass the normal cap.
6. Removing a product changes its category's list and the menus; say so in the
   PR.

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
