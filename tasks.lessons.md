# Frontier Map — Lessons

Garden: **FRONTIER-MAP**
Living file. Append patterns after every correction. Read at session start.

---

## Deploy / Vercel

- **Never add `/animations` to `.vercelignore`.** A prior session did this and silently killed the deploy. The current `.vercelignore` should contain only `.env.local`. If anything else seems like it ought to be excluded, ask first.
- The frontiermap site is a single static `index.html` deployed via Vercel CLI. It is **NOT** a git repo, **NOT** a Next.js project, and does **NOT** have a build step. Don't introduce `package.json`, frameworks, or any build tooling.
- `vercel.json` is locked: `cleanUrls: true`, `trailingSlash: false`, plus cache headers. Don't modify.
- **First `npx vercel` call in a fresh shell costs 10–25s for the package download.** Plan for the warm-up — the bash tool's 45s call timeout will kill a deploy that's still uploading at that point. Subsequent calls reuse the cached binary.
- **Vercel dedupes unchanged files by content hash.** After the first deploy of the night, animation files don't re-upload. A pure HTML change deploys in 2–3s.
- **`timeout 40 npx vercel --prod --token=$TOKEN --yes`** is the working invocation for this sandbox once warm.
- **Backgrounding (`nohup`, `&`, `disown`) does NOT survive** the Cowork bash session end — processes get killed when the parent exits. Stay synchronous and trim the payload.
- **The custom domain alias follows `--prod` automatically.** After a successful production deploy, `frontiermap.theknowledgegardens.com` repoints to it. Verify by curl on the custom domain, checking `Content-Length` matches the local file size.
- **`x-vercel-cache: HIT` is normal** on the production alias after a few seconds. To force-validate after deploy: curl with a cache-buster query param or just wait for `s-maxage` to expire (10 min).

## File access

- The Cowork session only sees the **selected folder**. `~/Documents/frontiermap-deploy/` is outside the Knowledge Gardens Umbrella mount, so Cowork has no direct read/write access. Workarounds: (a) re-select frontiermap-deploy as the mount, or (b) have the user copy the project into the umbrella folder, edit there, copy back after deploy.
- **Source-of-truth divergence between working copy and canonical.** If you deploy from the umbrella-mounted working copy, the live site can diverge from `~/Documents/frontiermap-deploy/` until manually synced. Always: deploy, verify live byte count, then ask the user to copy the edited file back to canonical. Or do the copy-back as the final step before closing.

## Animation/asset paths

- Animations live at `/animations/*.mp4` at the deployed root (NOT `/public/animations/`). Use absolute paths like `/animations/foo.mp4` in src attributes.
- Images live at `/images/*.png` at the deployed root. Same rule.
- `public/` is deprecated. Leave alone — don't move files into it, don't delete it.

## Per-garden asset map (locked)

- **Builders KG (BKG):** `hammer_roots_builders_garden_animation.mp4` + `builder_killerapp_animation.mp4` (Killer App) + `cdream-machine_animation.mp4` (Dream Machine)
- **Health KG (HKG):** `health_garden_animation.mp4` + `Health_garden_biomarker_app_animation.mp4` (Biomarker App)
- **Toxicology KG (TKG):** `toxicology_garden_animation.mp4` + `tkg-emblem.png` (reduced-motion fallback)
- **Orchid KG (OKG):** `orchid_garden_animation.mp4` + `okg-emblem.png` (reduced-motion fallback)
- **Legal KG (LKG):** `legal_knowledge_garden_animation.mp4`
- **Marketing KG (MktKG):** `mkg-signal-tree.png` (static only, no animation yet; full-card cover link to marketing.theknowledgegardens.com)
- **Hero:** `knowledge_garden_umbrella_animation.mp4`
- **KG-OS only:** `knowledge_garden_OS_animation.mp4` (used on a separate page, not the Frontier Map index)

## Abbreviation collisions

- **`MKG` is already taken** by "The Biomarker Garden · Marker" in the Building tier. The new Marketing card uses **`MktKG`**. Anyone touching the file may otherwise conflate the two. If a future rename happens, do it explicitly with a comment.
- **`PKG` is used twice** in the file already — once in Building (Parenting) and once in Scoped (a different garden). Existing collision, leave alone unless renaming both.

## Video performance

- Many videos on one page → autoplay-all kills performance. Always:
  - `preload="metadata"` not `"auto"`
  - IntersectionObserver to pause out-of-viewport videos (`rootMargin: '160px 0px'`, `threshold: 0.15` is the working config)
  - Mobile <768px: tap-to-reveal for sub-product rows so initial paint isn't burdened by simultaneous video loads

## Reduced motion

- `prefers-reduced-motion: reduce` must hide videos.
- **TKG** and **OKG** have dedicated PNG emblems for this state; use them instead of a generic block. Wire via `<img class="anim-fallback" src="/images/..." alt="" loading="lazy">` inside `.card-anim-main`, plus a `.has-fallback` class on the same div to suppress the default copper-dot pseudo-element. Both behaviors live in the `@media (prefers-reduced-motion: reduce)` rule already in `index.html`.
- Other gardens fall back to a parchment block with a small copper accent dot (the existing default).

## Brand (do not drift)

- Palette: parchment background (`--bone` / `--bone-pale` / `--bone-deep`), copper accents (`--copper` / `--copper-deep`), forest-ink text (`--forest-ink` / `--forest` / `--moss`).
- Type: Cormorant Garamond (display, often italic), Space Mono (labels, all-caps with .15–.22em letter-spacing).
- Match existing weight / size / spacing — don't introduce new scales.

## Layer count math

- **Total gardens: 59.**
- Tier distribution after 2026-05-28: **04 Deployed · 08 Building · 09 Scoped · 38 Frontier**.
- **The Frontier 59 number appears in 8 places** in `index.html`. Grep that catches them all:
  ```
  grep -nE '<b>0?[0-9]+</b> (Deployed|Building|Scoped|Frontier)|N = <b>0[0-9]</b>|LAYER 0[1-4] —|<b>0[0-9] / 0[0-9] / 0[0-9] / [0-9]{2}</b>' index.html
  ```
  Locations: hero meta strip (×4), section-header HTML comments (×2 — `LAYER 01 — DEPLOYED (4)`, `LAYER 04 — FRONTIER (38)`), `<div class="layer-count">N = <b>NN</b></div>` (×2 in Deployed and Frontier; Building and Scoped are also there for completeness), Reserved tier label (`Reserved <b>(2)</b>`), and footer summary `<b>04 / 08 / 09 / 38</b>`.
  - Always update every occurrence in the HTML, not just the first.
- **When moving a card between tiers, also adjust the actual card count in that tier** (remove or add a card), not just the labels. Removing a Reserved frontier mini-slot is the canonical move when promoting a card into a higher tier.

## Cover-link pattern (clickable cards)

- Marketing card uses a full-card overlay link, since it should open the live marketing site on click.
- Pattern: `<a class="card-cover-link" href="..." aria-label="...">label text</a>` as a direct child of `.card`, with CSS `position:absolute; inset:0; z-index:5; text-indent:-9999px; cursor:pointer`.
- Use `.card:has(.card-cover-link) .card-anim, .card-head, .card-meta { pointer-events: none }` to make clicks fall through to the link. **Do not** force `position:relative` on `.card-corner` — its `position:absolute` is intentional. Use `:has()` to scope the override only to cards that actually have a cover link.

## Don't touch

- `theKnowledgeGardensOS/` subdirectory — separate page, separate concerns.
- `vercel.json`, `llms.txt`, `robots.txt`, `README.md` — locked.
- `walkthrough.html` and `john.html` (if present) — separate ops pages, leave alone.
- `public/` — deprecated, but don't delete.

## Session-close hygiene

- At every session close, write three files at the project folder root:
  - `session-log.md` (append a dated entry with Goal / Shipped / Learned / Open / Next)
  - `tasks.todo.md` (check off completed, add discovered, reorder NOW if priorities shifted)
  - `tasks.lessons.md` (append any net-new lessons not captured inline during the session)
- The garden uses the **unprefixed** filenames in practice (not `frontier-map-session-log.md` etc.), despite the SESSION-PROMPTS.md template suggesting a `<garden>-` prefix. Stay consistent with what already exists in the project folder.
- **Rotate any token that got pasted into chat** as the very first item in NOW.
