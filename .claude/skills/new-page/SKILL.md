---
name: new-page
description: Create a new page on the site from existing section types (for example a guide, a landing page or an FAQ page), and optionally add it to the menus. Use when CentiPack asks for a page that does not exist yet.
---

# New page

A new page is one file, `src/content/pages/<slug>.md`, with a `slug`. It is
drawn by `src/pages/[slug].astro` and appears at `/<slug>`, in the sitemap
and in llms.txt, with no code change. The fields are the `pages` schema in
`src/content.config.ts`.

## Steps

1. **Check the request fits the sections that exist.** A new page may use the
   section types listed in `NEW_PAGE_SECTIONS` (`src/content.config.ts`),
   each defined in `src/schema/sections.ts`, plus `closing` for the quote
   band. If the request needs anything else (a new kind of block, a form, a
   different layout), **say plainly that it needs a developer** and describe
   what would have to be built. Do not approximate it with the wrong section.
2. **Pick the `slug`**: lower case, words joined by hyphens, not one of
   `RESERVED_SLUGS` (`src/content.config.ts`): the build refuses those and
   names them.
3. Fill `title`, `description` (50 to 160 characters), `label` (the page's
   short name, used in the breadcrumb) and `heading`; `lede`, `actions` and
   `image` are optional. Compose `sections` in order.
4. **Do not invent claims** to fill the page. Ask for the content.
5. **Ask whether the page should be in the menus.** A new page is NOT added
   automatically. If yes, add a link to `nav` (header, after Products) or to a
   column in `footer.columns` in `src/content/site/site.md`. Every menu link
   is checked against the build.
6. To keep a page out of search engines (a draft, a campaign page), set
   `noindex: true`.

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
