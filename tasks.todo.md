# Frontier Map — Tasks TODO

Garden: **FRONTIER-MAP**
Production: https://frontiermap.theknowledgegardens.com/
Last updated: 2026-05-28

Order matters. NOW = this session's candidate work. NEXT = once NOW clears. LATER = parked. DONE at the bottom.

---

## NOW

- [ ] **Rotate the Vercel token.** `vcp_REDACTED-BY-RESCUE-ROTATE-ME` was pasted into chat tonight. Revoke at https://vercel.com/account/tokens and mint a fresh one before next deploy.
- [ ] **Browser walk-through of the live site.** Desktop + 375px mobile + prefers-reduced-motion in dev tools. Confirm: umbrella hero plays, layer count strip reads 04/08/09/38, Marketing card opens marketing.theknowledgegardens.com on click, Builders/Health sub-thumbs tap-to-reveal on mobile, TKG/OKG show their PNG emblems under prefers-reduced-motion.
- [ ] **Reconcile working copy vs canonical.** `~/Documents/frontiermap-deploy/index.html` has been resynced (user-confirmed). Decide whether the Cowork working copy at `Knowledge Gardens Umbrella/frontiermap-deploy/` should be deleted, refreshed each session, or treated as a permanent mirror. Document the rule in `tasks.lessons.md`.

## NEXT

- [ ] **Wire animations for remaining Building-tier cards as MP4s arrive.** Re-use the `has-anim` / `card-anim` / `card-anim-main` / `.anim-fallback` pattern from tonight. Cards awaiting assets:
  - [ ] MKG (Biomarker Garden · Marker — distinct from MktKG Marketing)
  - [ ] PKG (Parenting)
  - [ ] FshKG (Fashion)
  - [ ] VanKG (Vanilla)
  - [ ] NMK (NatureMark)
  - [ ] CulKG (Cultivar)
  - [ ] ResKG (Resale)
- [ ] **Wire animations for Scoped-tier cards as assets arrive** (LKG already done). Cards: EdKG, FKG, AgKG, EKG, REKG, PKG (Scoped), IKG, GKG.
- [ ] **Glyph replacement pipeline.** Specs first (Claude Design session), then Cowork to swap the interim line-art SVGs and remove the "Glyph · prompt pending" / "No glyph yet" stamps from the asset-status panel.

## LATER

- [ ] **Marketing KG content beyond the card hookup** — the actual marketing.theknowledgegardens.com page itself is out of scope here; this todo is just a marker so the funnel improvement doesn't get forgotten.
- [ ] **Frontier mini-card animations.** None of the 38 frontier mini cards have animations. Likely overkill on a card that's already small, but if any get promoted to Scoped or Building they'll need them.
- [ ] **Asset-status panel refresh** inside index.html — the panel currently lists "in hand" vs "need to retrieve" assets. After tonight's push it's a bit out of date (the bottle/poppy MKG-Marker note still calls itself "the only finished brand-asset image in existence"). Reword once the new emblems and Marketing tree are inventoried.
- [ ] **Reduced-motion fallback for other animated cards.** Currently TKG and OKG show PNG emblems under prefers-reduced-motion; everyone else gets the parchment-block-with-copper-dot. If/when other gardens get dedicated emblems, swap them in via the same `.anim-fallback` hook.
- [ ] **Performance pass.** With more videos to come, eventually check FCP/LCP/CLS on mobile. Today's 9 videos with IntersectionObserver pause are fine, but past ~15 simultaneous metadata-preloads it may need lazy thumb generation.

---

## DONE — 2026-05-28

- [x] Umbrella animation as full-bleed page hero, above the layer count strip
- [x] Layer count strip updated 03/08/09/39 → 04/08/09/38 in all 8 occurrences
- [x] One Reserved frontier slot removed to keep total = 59
- [x] Marketing Knowledge Garden card added to Deployed tier (`MktKG`, signal-tree PNG, full-card cover link to marketing.theknowledgegardens.com)
- [x] TKG card animation + tkg-emblem.png reduced-motion fallback wired (was the only Deployed card without an animation)
- [x] OKG card reduced-motion PNG fallback added (okg-emblem.png)
- [x] Per-card animation thumbs verified live for OKG, BKG (+ Killer App, + Dream Machine), HKG (+ Biomarker), LKG
- [x] IntersectionObserver play/pause for video.anim-video confirmed in place
- [x] Mobile <768px tap-to-reveal for sub-thumb rows confirmed in place
- [x] `prefers-reduced-motion: reduce` rule rebuilt with `.anim-fallback` and `.has-fallback` hooks
- [x] CSS additions: `.anim-still`, `.anim-fallback`, `.card-cover-link`, `.has-fallback`
- [x] Deploy to https://frontiermap.theknowledgegardens.com/ — `Ready`, 7s, 142,745 bytes served
- [x] `.vercelignore` verified untouched (`.env.local` only)
- [x] Working copy edits synced back to `~/Documents/frontiermap-deploy/` (user-confirmed)
- [x] `session-log.md`, `tasks.todo.md`, `tasks.lessons.md` materialized at project folder root
