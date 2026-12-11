# Flower Spectrum: project context

Every Claude session for Flower Spectrum starts here and reads this file automatically.
This folder is the project's home. How to run the app is in `README.md`; the design system is
in `DESIGN.md`; what the suite is for and its limits are in `PRD.md`; what's planned is in `ROADMAP.md`.

## About
- **What it is:** Flower Spectrum, a CannaCre8ive aroma identity and design system for cannabis
  flower. Ten aroma profiles (Gas, Earth, Citrus, Fruit, Floral, Dessert, Spice, Pine, Herb, Tropical)
  turn a lab report's terpene numbers into a fingerprint, a colour band and an ID that carry
  through menus, labels, education and social posts. Built by Spencer Gray, Portland, Oregon.
- **Who it's for:** growers, dispensary buyers and retail staff; also a portfolio piece.
  Earlier client contexts: Ideal Cannabis, and a WVCC / Bando's pilot.
  <!-- fill in: who it's for now, and whether it is a product, a client offer or a portfolio piece -->
- **Look:** dark editorial. Background `#0e0e0c`, text `#e8e3d9`, sage-teal accent `#6AAFA0`,
  paper `#f4eee3`. Newsreader for headings, DM Sans for text, JetBrains Mono for labels.
  Each profile has a fixed colour (listed in `DESIGN.md`).
- **Voice:** <!-- fill in: tone for site copy and posts -->

## Two live sites: do not mix them up
| Site | Built from | Notes |
|---|---|---|
| **<https://www.flowerspectrum.com>** (the public site) | GitHub repo `cannacre8ive/the-flower-spectrum`, **not this folder** | Live and not to be changed without Spencer asking. The only copy on this Mac is an old one in `~/Documents/Codex/2026-10-27/cr/outputs/the-flower-spectrum`, 9 changes behind GitHub. Treat GitHub as the real version. |
| <https://flower-spectrum-suite.vercel.app> (this folder) | This repo, `cannacre8ive/flower-spectrum-suite` | The full tool suite (classifier, print menu, labels, education, social studio). Merging to `main` redeploys this one, not flowerspectrum.com. |

## Sections of this folder
| Folder | What's there |
|---|---|
| `src/` | The app: one module per tool in `src/modules/` (classifier, import, print menu, labels, profiles, tablet menu, education, workflows, social), shared data in `src/data/`, shared logic in `src/lib/` |
| `source/` | Exact copies of the original tools the suite was built from, with checksums in `manifest.json`. Never edit these. |
| `public/` | Images, profile cards and the case-study PDF served with the site |
| `portfolio/` | Case study, asset guide and ready-to-use share copy |
| `documentation/` | Where each original tool ended up (`SOURCE-MAP.md`), release checks and screenshots |
| `scripts/`, `tests/` | Checks and screenshot scripts; `npm run check` runs the tests and a build |
| `output/` | Generated PDFs and screenshots (local only, not deployed) |
| `notes/` | `decisions.md` and `todo.md`: project memory that outlives sessions |

## Where related things live
| What | Where |
|---|---|
| Code | This folder, `~/devOS/flower-spectrum-suite`, GitHub repo `cannacre8ive/flower-spectrum-suite`, branch `main` |
| Hosting | Vercel project `flower-spectrum-suite` (team `lucidseshs-projects`) |
| Full project background (June 2026) | `~/devOS/flower-spectrum-system-project-context/FLOWER_SPECTRUM_CONTEXT_PACK.md` |
| Brand guidelines, spectrum cards, print-menu templates | `~/Documents/00_Client_Work/FLOWER Spectrum/` |
| Old sales-sheet repo (ZIP) | `~/Documents/00_Client_Work/flower-spectrum-archive/` |
| LinkedIn post and case-study carousel | `~/Documents/Claude Outputs/2026-11-28 Flower Spectrum LinkedIn/` |
| Behance case study | `~/Documents/Claude Outputs/2026-11-28 Behance flagships/05 The Flower Spectrum/` |
| Photography site (same studio) | `~/devOS/cannacre8ive-website` (cannacre8ive.com), a separate project |

**Earlier versions** in `~/devOS/`, kept as they are. The suite already holds copies of the tools it uses.
| Folder | GitHub repo |
|---|---|
| `flower-spectrum-studio` | `flower-spectrum-studio` |
| `flower-spectrum-menu-gen-v2` | `flower-spectrum-menu-gen-v2` |
| `flower-spectrum-menu-5` | `flower-spectrum-menu-5` |
| `flower spectrum v3 menu generator` | `flower-spectrum-v3-menu-generator` |
| `flower-spectrum-education-v1_1-repo` | `flower-spectrum-education-v1_1-repo` |
| `flower-spectrum-cannabinoid-cards-v0_4` | `flower-spectrum-cannabinoid-cards-v0_4` |
| `flower-spectrum-education-materials` | none (local git only) |
| `06_10_Flower_Spectrum_Menu_generator`, `flower spectrum-cannabinoid-edu`, `flower-spectrum-buyer-portal`, `flower-spectrum-chemovar-fingerprint-classifier`, `flower-spectrum-education-figma-design`, `flower-spectrum-sales-sheet` | none |
| `cc-menu-generator-w-csv-import` | CannaCre8ive Menu Generator, which has a Flower Spectrum classifier built in |

Other Flower Spectrum repos on GitHub with no folder here: `flower-spectrum-case-study`,
`flower-spectrum-coa-classifier` (the lab-report reader flowerspectrum.com builds on), `flower-spectrum-menu-generator`.

## Working rules
- Every change goes in through a branch and a pull request, never straight to `main`.
  Nothing merges without Spencer's say-so.
- Never touch flowerspectrum.com or the `the-flower-spectrum` repo unless Spencer asks for it by name.
- Never invent terpene values, lab results, strain genetics or business results. Anything
  illustrative is labelled as illustrative. No health or effects claims.
- Never edit the files in `source/`; they are the preserved originals.
- Never commit `.env.local` or any key.
- Run the app with `npm run dev` and open the address it prints (127.0.0.1).
  Run `npm run check` before opening a pull request.
- Deliverables that aren't code (posts, carousels, exports) go in
  `~/Documents/Claude Outputs/<YYYY-MM-DD> Flower Spectrum .../`.
- Explain things in plain language; Spencer is a designer and photographer, not a developer.
- At the end of a session, add anything settled to `notes/decisions.md` and update `notes/todo.md`.
