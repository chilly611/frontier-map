# Frontier Map — The Knowledge Gardens

The umbrella narrative site for The Knowledge Gardens: the Frontier 59 map, the
Knowledge Gardens OS (Pattern Language, Strategy v3), the walkthrough, and
John's field brief.

**Live:** https://frontiermap.theknowledgegardens.com/

## Routes

| Route | File |
|---|---|
| `/` | `index.html` — The Frontier 59 (canonical 59-garden roster) + Layer 00, the growth-edge meta-garden **RDKG · The Meristem** (R&D & foresight; not counted in the 59) |
| `/walkthrough` | `walkthrough.html` — "Four screens. One conversation." |
| `/john` | `john.html` — John's Field Brief / demo script |
| `/john/descent` | `john/descent.html` — descent intro |
| `/theKnowledgeGardensOS` | `theKnowledgeGardensOS.html` — the OS / Strategy v3 (**route is case-sensitive, lowercase t**) |

Plus `llms.txt`, `robots.txt`, `sitemap.xml`, and `animations/*.mp4`.

## Provenance

This repo was reconstructed 2026-06-11 from the live Vercel deployment
(byte-identical capture: `index.html` 142,745 B, `theKnowledgeGardensOS.html`
230,853 B — matching the 2026-06-08 read-only Vercel API audit in
`builders-knowledge-garden` → `docs/findings/frontiermap-repo-identification.md`).
The site had been deployed via `vercel` CLI from a local folder with **no Git
link** — this repo is now the source of truth.

Authoring sources for two pages live in the builders repo:
`docs/strategy/the-knowledge-gardens-os.html` and
`john walkthrough May 28 files/walkthrough.html`. Edit here going forward, or
re-sync deliberately.

## Deploying

Static site, no build step. Served by Vercel project `frontiermap`
(`prj_qg864q1QlZoOEUBfS73Wp2FCqZDG`, team `team_4qRqC7dVa1IrrGvTpcptHf4o`).

One-time: connect this repo to the existing Vercel project so pushes to `main`
auto-deploy:

```bash
npx vercel link --project frontiermap   # authenticate as the team
npx vercel git connect                  # binds this GitHub repo to the project
```

Manual deploy (fallback): `npx vercel deploy --prod` from the repo root.

## Security note

A Vercel token was shared in a chat session on 2026-06-08 for the read-only
audit. **Rotate it** at vercel.com → Settings → Tokens if not already done.
