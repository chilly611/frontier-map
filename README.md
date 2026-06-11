# The Knowledge Gardens — Frontier Map

**Live:** https://frontiermap.theknowledgegardens.com
**OS page:** https://frontiermap.theknowledgegardens.com/theKnowledgeGardensOS
**Status:** Production static deploy (v3, Frontier 59) · TKG-branded

This repository is the **source of truth for the public Frontier Map** — the visual
atlas of every vertical The Knowledge Gardens intends to build, plus the
platform-OS explainer. It is intentionally a zero-build static site so anyone on
the team can clone it, edit one HTML file, and ship.

---

## What The Knowledge Gardens is (one paragraph for new teammates)

One architecture — **four lanes × three surfaces × one self-improving knowledge
graph** — deployed across high-value verticals where knowledge is fragmented and
verification is non-negotiable. The moat is the **OS spine** (Constitution, the
16-pattern language, the Stance Card, the RSI loops), *not* the domain content.
Every new Garden makes the platform smarter. Thesis: **"The ground truth AI needs
to survive."** Money gardens fund meaning gardens.

---

## Repo contents

| Path | What it is |
|---|---|
| `index.html` | The Frontier 59 map — fully self-contained (inline CSS, inline SVG glyphs, base64 imagery) |
| `theKnowledgeGardensOS/index.html` | The Platform OS explainer page |
| `walkthrough.html`, `john.html`, `john/descent.html` | Investor / partner walkthrough surfaces |
| `images/` | Emblems (TKG, OKG) + MKG signal-tree |
| `animations/` | 11 garden animation loops (`.mp4`, ≤4.5 MB each) |
| `llms.txt`, `robots.txt` | AI-fabric / crawler directives (citation strategy) |
| `vercel.json` | Routing + headers for the Vercel deploy |

> **Not committed (by design):** `.vercel/` (deploy linkage) and `.env*` (contains
> only a Vercel OIDC token). See `.gitignore`.

---

## The roster at a glance (59 gardens, 4 status layers)

- **Deployed (3):** Orchid (OKG), Builder's (BKG), Toxicology (TKG)
- **Building (9):** Healthcare (HKG), Biomarker (MKG/Marker), Parenting (PKG),
  Fashion, Vanilla, NatureMark (NMK), Cultivar, Resale & Vintage, Marketing
- **Industry / scoped, post-seed (9):** Legal, Education, Finance, Agriculture,
  Energy, Real Estate, Pharma & Biotech, Insurance, Government & Defense
- **Frontier (38):** Extinction, Sound, Migration, Mind, Fossil, Colony, Mycelium,
  Language, Deep Sea, Bioluminescence, Pollen, Herbarium, Ocean Core, Atom,
  Variable Star, Suppressed Medicine, Shipwreck, Roman World, Wellcome Medicine,
  Neotoma, Meteorite, Impact, FaceBase, Kinsey, Endangered Archives, EEBO,
  Archaeology, Ancient DNA, Folkways, Wax Cylinder, PaleoMap, PAGES, Dream,
  Near-Death, Psychedelic, UAP + reserved slots

A vertical **earns** a full Garden only when it has all five: a rich knowledge
graph, multi-stakeholder lanes, a defined lifecycle, a compliance dimension, and
an expert-gatekeeping pattern to dissolve. Otherwise it's a feature inside a
Garden, not a Garden.

---

## Update & deploy procedure

The site is self-contained — no build step.

```bash
cd <repo>
# 1. edit index.html (or theKnowledgeGardensOS/index.html)
# 2. preview locally
python3 -m http.server 8080      # → http://localhost:8080
# 3. ship to production (Vercel project: "frontiermap")
npx vercel --prod --token=<your-vercel-token>
```

**Custom domain:** `frontiermap.theknowledgegardens.com` — CNAME at GoDaddy →
`cname.vercel-dns.com`. Domain attachment lives in the Vercel dashboard.

---

## Version history

- **v1** — 52 gardens, initial deploy
- **v2** — 55 gardens (+MKG, +NMK, +Parenting in Frontier)
- **v3** — 59 gardens (+Fashion, +Vanilla, +Cultivar, +Resale; Parenting & NMK
  promoted to Building) · TKG-branded · 2026-05-25

---

## Related repositories & docs

- **Builder's Knowledge Garden (canonical design Constitution lives here):**
  `github.com/chilly611/builders-knowledge-garden` →
  `docs/design-constitution.md`
- **Umbrella working docs:** `00_README.md … 16_*` in the Knowledge Gardens
  Umbrella project (strategy, branding, platform, frontier map, playbooks)

---

*The pattern that builds products. The ground truth AI needs to survive.*
