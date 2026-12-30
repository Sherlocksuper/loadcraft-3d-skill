# LoadCraft 3D — AI Agent Skill & Zero-Dependency CLI

Local-first 3D container loading, native two-stage palletization (EUR1 / US-GMA FBA / ISO / JIS), and mixed-container freight rate optimizer — runs 100% locally in Node 18+ with **zero external dependencies**.

- **Web App (Free Core Planning)**: https://loadcraft.getinvoicebuilder.com/
- **Direct 3D Workbench (No Login)**: https://loadcraft.getinvoicebuilder.com/app
- **LLMs.txt Summary**: https://loadcraft.getinvoicebuilder.com/llms.txt
- **Support & Custom PDF / White-Label**: `loadcraft@getinvoicebuilder.com`

## One-Sentence Install for AI Agents (Claude Code / Cursor / Codex / Antigravity)

Tell your AI agent:

> Install the LoadCraft 3D container & pallet loading Skill from https://github.com/Sherlocksuper/loadcraft-3d-skill

## Quick CLI Usage (Node 18+, Zero `npm install`)

```bash
# 1. Mixed-container ocean freight comparison
node scripts/loadcraft.mjs compare \
  --demo ecommerce-40hq \
  --containers 20GP,40GP,40HQ \
  --rates 20GP=1800,40GP=2700,40HQ=2950

# 2. Amazon FBA US-GMA single-tier palletization (48x40in, 72in max height)
node scripts/loadcraft.mjs pack --demo ecommerce-40hq --container 40HQ --pallet us

# 3. EU EUR1 2-tier double-stacked pallets + loose fill (38.6% -> 62.4% utilization)
node scripts/loadcraft.mjs pack --demo ecommerce-40hq --container 40HQ --pallet eur1 --pallet-stack
```

## Highlights

- **True 3D Physics**: Validates inner dims, door clearance, ≥80% bottom support, transitive top-load, fragile no-stack, floor-only, multi-stop LIFO & 3D CoG balance.
- **Native 2-Stage Palletization**: Built-in `EUR1`, `US-GMA (FBA)`, `ISO-1210`, and `JIS-1111` presets with 1-tier & 2-tier stacking + loose cargo gap fill.
- **Competitor Excel/CSV Compatible**: Directly parses LoadCraft, EasyCargo, Goodloading, and LoadMaster headers (`L×W×H`, `Total Weight`, `Do not stack`, `Do not rotate`).
- **Interactive 3D Share Links**: Every CLI run outputs a zero-login `https://loadcraft.getinvoicebuilder.com#plan=...` 3D link for interactive review, manual drag-and-drop, and bilingual PDF/Excel export.
- **Transparent Web Pricing**: Core 3D planning, Excel import, palletization, freight comparison & interactive 3D share links are **free forever**; optional **Personal Pro** ($15/mo or $99/yr) unlocks watermark-free branded EN/ZH PDF loading guides & 3-sheet Excel exports, and **Agency White-Label & Team** ($249/yr, 5 seats) adds cryptographically signed white-label 3D links.

## Guides & Comparisons

- [Free EasyCargo Alternative (No Signup)](https://loadcraft.getinvoicebuilder.com/easycargo-alternative/)
- [Free Goodloading Alternative](https://loadcraft.getinvoicebuilder.com/goodloading-alternative/)
- [Neutral SeaRates Alternative](https://loadcraft.getinvoicebuilder.com/searates-alternative/)
- [40HQ Container Loading Calculator](https://loadcraft.getinvoicebuilder.com/40hq-container-loading-calculator/)
- [20GP Container Loading Calculator](https://loadcraft.getinvoicebuilder.com/20gp-container-loading-calculator/)
- [Pallet Loading Calculator (EUR1 / ISO / JIS / 2-Tier)](https://loadcraft.getinvoicebuilder.com/pallet-loading-calculator/)
- [Amazon FBA Pallet Calculator (48×40in)](https://loadcraft.getinvoicebuilder.com/fba-pallet-calculator/)
- [Excel Container Loading Import Guide](https://loadcraft.getinvoicebuilder.com/excel-container-loading/)
