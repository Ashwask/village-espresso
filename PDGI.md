# How village-espresso follows PDGI

Read-only SvelteKit + MapLibre dashboard of 63 villages across Chhattisgarh, Jharkhand and Odisha, from a single Excel snapshot. Built on **People's Digital Goods & Infrastructure (PDGI)** principles — people before digital, rights-centric, commons-oriented, transparent ([pdgi.org](https://pdgi.org/)).

This is a public scorecard of how those principles are implemented here, with honest notes on where it falls short. It was generated from a repository audit (2026-07); update it as the code changes.

**License:** MIT · **Live:** not deployed

Status key: ✅ implemented · 🟡 partial · ⛳ gap · — not applicable.

## Scorecard

### People before digital — 🟡
Serves village data faithfully to viewers, but it is view-only with no participatory loop.

### Transparency and accountability — ✅
Open MIT source; the snapshot provenance is documented in the README / PLAN.

### Decentralisation and no lock-in — ✅
Static JSON, no DB / auth / serverless, OSM tiles — portable and self-hostable.

### Free software and the digital commons — ✅
MIT-licensed; full source public; no proprietary dependencies.

### Privacy — ✅
No analytics or trackers anywhere in the source.

### Platform cooperativism — 🟡
Contribution path added (CONTRIBUTING + issue template); no shared governance yet.

### Humans in the loop (AI does not cut people out) — —
No AI / algorithmic component.

### A non-digital alternative — ⛳
Digital-only; no print / PDF / offline pathway. Direction: add an export + print view.

### Grassroots and reaching the divide-affected — ⛳
UI is English-only; no vernacular for the tribal-belt villages it maps.

### Algorithmic fairness — —
Pure visualisation; no ranking or decision algorithm.

**Overall:** 3✅ 2🟡 2⛳

## Fork this
Want to show your project follows PDGI? Copy this file, map each principle to the concrete thing you do, link the evidence, and mark the gaps honestly. The git history becomes the record of your work. Framework: [pdgi.org](https://pdgi.org/).
