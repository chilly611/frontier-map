# frontiermap.theknowledgegardens.com — v3

Static deploy of the Frontier 59 visual map (TKG-branded, 2026-05-25).

## Update procedure
Replace `index.html` with the latest export from the umbrella project, then:
```bash
cd ~/Documents/frontiermap-deploy
npx vercel --prod --token=<your-token>
```

The file is fully self-contained (CSS inline, SVG glyphs inline, MKG biomarker
image base64-embedded). No build step.

## Custom domain
`frontiermap.theknowledgegardens.com` — CNAME at GoDaddy → `cname.vercel-dns.com`

## Version history
- v1: 52 gardens, initial deploy
- v2: 55 gardens (+MKG, +NMK, +Parenting in Frontier)
- v3: 59 gardens (+Fashion, +Vanilla, +Cultivar, +Resale; Parenting & NMK promoted to Building)
