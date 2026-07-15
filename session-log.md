# Frontier Map — Session Log

Garden: **FRONTIER-MAP**
Production: https://frontiermap.theknowledgegardens.com/
Project folder: `~/Documents/frontiermap-deploy/` (single static `index.html` deployed via Vercel CLI; not a git repo)

---

## 2026-05-28 — Cowork (consolidated parallel push) — Animations and brand emblems wired across the Frontier Map

**Garden:** FRONTIER-MAP
**Interface:** Cowork (multiple parallel sessions on the same folder, consolidated into one entry per the closer's direction)
**Deploy:** `dpl_5dsBXLYFto67uS3DHeXTmUQB7RqU` → `frontiermap-cdfgxun1p-chillyd-2693s-projects.vercel.app`, aliased to the production custom domain. File served: **142,745 bytes** (verified via curl after deploy).

### Goal
Make the 59-garden landscape feel alive. Wire animations and brand emblems throughout `index.html` so every Deployed and Building garden card has its own visual identity. Add a Marketing Knowledge Garden card. Surface the umbrella animation as the page hero. Reason for the urgency: contractor John demos the Frontier Map to a doctor in two hours, then it keeps mattering for every prospect after.

### Shipped
- **Hero.** Umbrella animation (`/animations/knowledge_garden_umbrella_animation.mp4`) inserted as a full-bleed page hero, first content child inside `<main class="page">`, above the layer count strip. `autoplay loop muted playsinline preload="metadata"`, `object-fit: cover`, `max-height: 60vh` desktop / `45vh` mobile, 80px parchment-bone gradient fade at the bottom edge.
- **10 animation MP4s landed at `/animations/`** (`umbrella`, `KG_OS`, `hammer_roots_builders_garden`, `builder_killerapp`, `cdream-machine`, `health_garden`, `Health_garden_biomarker_app`, `orchid_garden`, `toxicology_garden`, `legal_knowledge_garden`). Total ~36MB. Vercel deduped them after the first deploy of the night, so the final `--prod` upload was ~140KB of HTML only.
- **3 brand PNG emblems landed at `/images/`** (`mkg-signal-tree`, `okg-emblem`, `tkg-emblem`).
- **Per-card 16:9 video thumb areas** wired into the Deployed and Building cards:
  - **OKG** (Orchid): `orchid_garden_animation.mp4` + `okg-emblem.png` reduced-motion fallback.
  - **BKG** (Builders): `hammer_roots_builders_garden_animation.mp4` main, plus sub-product row with `builder_killerapp_animation.mp4` (Killer App) and `cdream-machine_animation.mp4` (Dream Machine).
  - **TKG** (Toxicology) — newly wired this push: `toxicology_garden_animation.mp4` + `tkg-emblem.png` reduced-motion fallback. Previously the only Deployed card with no animation.
  - **HKG** (Health): `health_garden_animation.mp4` main, sub-product row with `Health_garden_biomarker_app_animation.mp4` (Biomarker App).
  - **LKG** (Legal, in Scoped tier): `legal_knowledge_garden_animation.mp4`.
- **Marketing Knowledge Garden card added** to the Deployed tier — fourth card after OKG / BKG / TKG.
  - Abbreviation `MktKG` chosen to avoid colliding with the existing `MKG = Biomarker Garden · Marker` already present in the Building tier.
  - Static PNG thumb (`/images/mkg-signal-tree.png`) inside the same 16:9 `.card-anim-main` frame the videos use — same overlay treatment, no animation yet for this garden.
  - Full-card cover link to `https://marketing.theknowledgegardens.com/` via absolute-positioned `<a class="card-cover-link">` with focus-visible outline and sibling `pointer-events:none` scoped by `:has()` so it never interferes with the tap-to-reveal interaction on cards that have sub-thumbs.
  - Authored signal-tree glyph SVG (`Signum`) matching the existing copper/forest line-art style of the other deployed cards.
- **Layer counts updated** `03 / 08 / 09 / 39` → `04 / 08 / 09 / 38` in **all 8 occurrences**: hero meta strip (×4), `<!-- LAYER 01 — DEPLOYED (4) -->` and `<!-- LAYER 04 — FRONTIER (38) -->` section header comments, two `<div class="layer-count">N = <b>NN</b></div>` blocks, the Reserved tier label (`(3)` → `(2)`), and the footer summary (`04 / 08 / 09 / 38`).
- **One Reserved frontier mini-card removed** so the actual rendered card count matches the strip (38 frontier minis, 4+8+9+38 = 59).
- **Reduced-motion handling rebuilt.** Existing `prefers-reduced-motion: reduce` rule hid videos and rendered a generic copper dot; extended to swap in PNG emblems for TKG and OKG via new `.anim-fallback` hook + `.has-fallback` class that suppresses the dot for those cards. Other animated cards keep the parchment-block-with-copper-dot fallback per spec.
- **Mobile <768px tap-to-reveal** sub-thumbs interaction already in place (pre-existing), confirmed still functional for BKG (Killer App, Dream Machine) and HKG (Biomarker).
- **IntersectionObserver play/pause** for `video.anim-video` (rootMargin 160px, threshold 0.15) — pauses out-of-viewport cards, only the in-view videos play. `preload="metadata"` on every video, never `auto`.
- **CSS additions** (kept inline in `<style>` per the no-build-step rule): `.anim-still` (Marketing static), `.anim-fallback` + `.has-fallback` (PNG emblem fallback hook), `.card-cover-link` (full-card link overlay with focus-visible state and `:has()`-scoped pointer-events override on sibling panels).
- **Deploy.** From inside the Cowork-mounted copy at `Knowledge Gardens Umbrella/frontiermap-deploy/`: `timeout 40 npx vercel --prod --token=$VERCEL_TOKEN --yes` — built in 7s, aliased to `frontiermap.theknowledgegardens.com`. Verified content: 4 deployed cards, 38 frontier minis, 59 total, `MktKG` present, signal-tree image referenced, hero umbrella animation referenced, TKG/OKG emblem fallback images referenced, `.vercelignore` unchanged (still `.env.local` only).
- **Working copy synced.** Edited `index.html` copied back from the umbrella working folder to canonical `~/Documents/frontiermap-deploy/`, confirmed by user.

### Learned
- **Existing MKG abbreviation collision.** The file already had `MKG = "Biomarker Garden · Marker"` in the Building tier. New Marketing card uses `MktKG` so they don't conflate. Worth keeping straight in future passes — anyone touching the file may assume "MKG" means Marketing.
- **The Frontier 59 number lives in 8 places.** Hero strip (×4), two section-header comments with parens, two `layer-count` divs, the Reserved tier label, and the footer summary. Always update every occurrence; the grep pattern that catches them all is in `tasks.lessons.md`.
- **Card-count drift.** When moving a card between tiers (Marketing from Frontier to Deployed), the actual rendered card count in the source tier must change too — not just the labels. One Reserved mini-slot was deleted to balance the math.
- **Cowork-sandbox Vercel CLI quirks.** First `npx vercel` call downloads the package (10-25s warm-up). The bash tool's 45s call timeout will kill a deploy mid-upload if the first call is also doing the initial upload. Workaround: let the warm-up happen, then run `timeout 40 npx vercel --prod` synchronously — animation files get deduped after the first deploy so subsequent uploads are tiny.
- **Background detach does not survive.** `nohup` and `&` background processes get killed when the parent Cowork bash exits. Stay synchronous and trim the payload (Vercel dedupe makes this fine in practice).
- **The .vercelignore trap held this time.** Confirmed `.vercelignore` still contains only `.env.local`. A prior session's `/animations` entry there had silently killed deploys; tonight's lock-in: do not add anything to that file without asking first.
- **`:has()` is safe to use now.** Used `.card:has(.card-cover-link) .card-anim { pointer-events: none }` to scope the Marketing cover-link behavior without affecting other cards. May 2026 browser baseline supports it across Safari, Chrome, Firefox.
- **Source-of-truth divergence between working copy and canonical folder.** The Cowork session only had access to a copy under `Knowledge Gardens Umbrella/frontiermap-deploy/`, not the canonical `~/Documents/frontiermap-deploy/`. Vercel deploys whatever it sees in cwd, so the live site can diverge from canonical until the file is synced back. Tonight that sync happened manually; document the loop so it isn't missed next time.

### Open
- **Vercel token in chat history.** `vcp_REDACTED-BY-RESCUE-ROTATE-ME` was pasted into chat for this deploy. Rotate it at `https://vercel.com/account/tokens` before next session.
- **Remaining gardens without animations.** Building tier still has 7 unanimated cards: existing MKG (Biomarker Marker), PKG (Parenting), FshKG (Fashion), VanKG (Vanilla), NMK (NatureMark), CulKG (Cultivar), ResKG (Resale). Scoped tier has 8 unanimated cards (LKG is the only Scoped card animated tonight). All await asset generation. The card-anim wiring pattern is now repeatable from tonight's work — drop the MP4 into `/animations/`, add `has-anim` to the article, insert the `card-anim` div with `card-anim-main` and an optional `.anim-fallback` PNG.
- **Glyphs.** The small SVG icons next to each card name are still interim line-art with "Glyph · prompt pending" stamps. The asset-status panel inside the file flags this as the single biggest visual improvement still available. Would benefit from a Claude Design session for the visual spec before Cowork wires them.
- **Sub-session attribution.** This entry consolidates several Cowork sessions that worked on this folder tonight (per the closer's instruction). Per-session detail was not provided to the closer, so individual contributions are not attributed in this entry; if attribution matters for any reason, it must be reconstructed from prior chat transcripts.
- **Browser walkthrough by the user.** Suggested but not yet confirmed back: scroll the live site on desktop and at 375px wide; verify the hero plays, the Marketing card opens the right URL in a new tab on click, sub-thumb tap-to-reveal works on mobile, prefers-reduced-motion shows the TKG/OKG PNGs in dev tools.
- **Working-copy hygiene.** The Cowork working copy at `Knowledge Gardens Umbrella/frontiermap-deploy/` is now byte-identical to the deployed file, and the user has synced it back to `~/Documents/frontiermap-deploy/`. If the working copy lingers, future sessions may edit the stale copy by accident. Consider archiving or deleting it.

### Next
- **Interface:** Cowork. Reasons — physical-file work (asset arrives, get wired in) is exactly the shape of tonight's push. Cowork can read the project folder, deploy from it, and verify the live site in one loop.
- **Goal candidate:** wire animations for the remaining Building-tier gardens as their MP4s arrive (existing MKG biomarker, PKG, FshKG, VanKG, NMK, CulKG, ResKG). Re-use tonight's card-anim pattern; optionally add `.anim-fallback` PNGs for cards that have a dedicated emblem.
- **Stretch goal:** glyph replacement — kick off a Claude Design session for the per-garden glyph spec first, then a Cowork session to swap the SVGs and remove the "prompt pending" stamps from the asset panel.
- **Pre-flight for next session:** (1) rotate the Vercel token; (2) confirm `.vercelignore` still contains only `.env.local`; (3) confirm `~/Documents/frontiermap-deploy/index.html` matches what's served at the production URL (curl size check); (4) check whether the working copy under `Knowledge Gardens Umbrella/` should be deleted or refreshed.
