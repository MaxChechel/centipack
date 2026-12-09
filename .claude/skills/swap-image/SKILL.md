---
name: swap-image
description: Replace a picture on the site or add one where a slot is empty, and rewrite its alt text. Use for any request about photos, images or pictures. Not for videos.
---

# Swap image

## Steps

1. **Find where the picture is referenced**: search `src/content/` for its
   file name. A picture field is `src` + `alt` (+ optional `mobile`); its
   schema is `picture` in `src/schema/sections.ts`.
2. **Put the new file in the right folder** under `src/assets/`: `products/`,
   `categories/`, `home/`, `about/`, `shared/` (the closing band),
   `posters/` or `clients/`. Prefer `.avif`. Use a plain, descriptive file
   name: lower case, hyphens.
3. **Point the field at it** (`src: ../../assets/<folder>/<file>`).
4. **Rewrite `alt` against the NEW picture.** Describe what is actually in
   it, specifically, in a sentence. Never keep the old alt for a new picture.
   The one exception is the closing band, whose alt is deliberately `""`.
5. **Phone crops.** Wide pictures at the top of a page (home, categories,
   some products) can have a portrait version for phones in `mobile:`. If the
   picture you are replacing has one, the new one needs one too; ask for it,
   and say in the PR if it is missing.
6. **A slot with no picture** renders a labelled "[ image pending ]" box.
   That is the intended placeholder, not a broken image.
7. **Videos are not editable here.** The how-it-works videos are hosted on
   Cloudflare R2 and changing one needs a person with Cloudflare access. Say so
   plainly and do not attempt it. A video's POSTER (the still shown before it
   plays) is a file in `src/assets/posters/` named after the video's `src`
   (e.g. `puncture-pack-video-compressed.jpg`), found by that name rather
   than referenced from content. To swap it, replace the file under the SAME
   name, as `.jpg`, `.png` or `.webp` (not `.avif` here). A poster that does not
   match its video is a mistake only a person will notice: say so in the PR.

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
