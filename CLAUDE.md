# Flower Spectrum: project context

Every Claude session for Flower Spectrum starts here and reads this file automatically.
Codex reads `AGENTS.md`, which sends it here, so both work from the same rules and notes.
This folder is the project's home. How to run the app is in `README.md`; the design system is
in `DESIGN.md`; what the suite is for and its limits are in `PRD.md`; what's planned is in `ROADMAP.md`;
how the code fits together is in `ARCHITECTURE.md`; what has been tested is in `TESTING.md`.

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
  Each profile has a fixed colour (listed in `DESIGN.md`; the code copy is `src/data/profiles.js`).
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
| `source/` | Exact copies of the seven original tools the suite was built from, with checksums in `manifest.json`. Never edit these. |
| `public/` | Images, profile cards, the case-study PDF and the bundled OCR files (`public/vendor/ocr`) served with the site |
| `portfolio/` | Case study, asset guide and ready-to-use share copy (not deployed; copies go to `public/assets/`) |
| `documentation/` | Where each original tool ended up (`SOURCE-MAP.md`), release checks and screenshots |
| `scripts/`, `tests/` | Checks and screenshot scripts; `npm run check` runs the tests and a build |
| `output/` | Generated PDFs (`output/pdf`, kept in git) and browser-check leftovers (`output/playwright`, local only) |
| `notes/` | `decisions.md` and `todo.md`: project memory that outlives sessions |

## Commands
Node 22.12 or newer. `npm ci` once after cloning (it installs from the lockfile).

| Command | What it does |
|---|---|
| `npm run dev` | Runs the app at <http://127.0.0.1:5173> (the address Vite prints) |
| `npm run dev -- --port 5178 --strictPort` | Same, on the port the browser-check scripts expect |
| `npm test` | 26 automated checks in `tests/` (under a second) |
| `npm run check` | `npm test` then a production build into `dist/`. **Must pass before any pull request.** |
| `npm run preview` | Serves the last build, to see the deployed version locally |

No environment variables are needed. `.env.local` only holds a Vercel sign-in token; never open or commit it.

## How it fits together
- **One app, two pages.** `index.html` → `src/main.jsx` → `src/App.jsx` (navigation and every tool).
  `social.html` is the social studio, shown inside the app in a frame so its original styling survives.
- **Pages are `#` links:** `#overview`, `#workflows`, `#import`, `#classifier`, `#menu`, `#print`, `#labels`,
  `#profiles`, `#education`, `#social`, `#portfolio`. Extras: `#menu?profile=gas_fuel`, `#social?strain=jb`,
  `#education?piece=quiz`, `#workflows?role=buyer`.
- **The flow:** a lab report (PDF, CSV or photo) is read on the device (`src/lib/extract-report.js`), turned into
  rows (`coa-import.js`, names matched by `coa-aliases.js`), checked by a person, then scored by the
  classifier (`src/lib/classifier.js` + `src/data/engine-terpenes.js`). The result is saved to the shared
  catalog (`src/lib/catalog.jsx`, stored in the browser under `fs-suite-catalog-v1`) and reused by the digital
  menu, print menu, labels (`src/lib/labels.js`, jsPDF) and social studio (`src/lib/social-catalog.js`).
- **Nothing is uploaded.** No server, accounts or database; catalog edits stay in that one browser.
- **One palette.** Profile names, keys and colours live only in `src/data/profiles.js`. Don't make another.

## Words used in this project
- **Profile:** one of the ten aroma families (key such as `citrus_bright`, colour, short name such as CITRUS).
- **Terpene panel / values:** a flower's measured terpenes, as `{myrcene: 0.65, ...}` in percent by weight.
- **COA:** certificate of analysis, the lab report. "Upload" in the app means reading one on the device.
- **Fingerprint:** the ten-spoke chart of a flower's relative model scores. Not a lab concentration chart.
- **Spectrum band / band:** the coloured strip of up to three leading profiles (those within 60% of the top score).
- **Confidence:** Defined, Leaning or Blend, from the gap between the top two profiles.
- **Modeled / unmodeled:** the classifier scores 38 terpenes; anything else stays visible but is not scored.
- **Gas / Fuel:** the one profile that comes from a balance of caryophyllene, limonene and myrcene/humulene.
- **Review gate:** an upload can only be saved when at least two scored compounds are present, the rows add up
  to the lab's total within 0.02 points, at least 95% of the total is scored, and a person ticks the review box.
- **Historical samples:** Jelly Breath (`jb`), Sunday Driver (`sdr`), Kush Mints (`km`); panels transcribed from supplied sources.
- **Reference blends:** the ten profile cards use made-up teaching mixes (100/40/30/6), labelled illustrative.
- **Shelf cards:** 48 print cards (ten profiles plus 38 terpenes). **Labels:** Avery 6464, six per US Letter sheet.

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
| `FS_COA_CLASSIFIER` | `flower-spectrum-coa-classifier`, the lab-report reader flowerspectrum.com builds on. The suite's name list (`coa-aliases.js`) came from it, and its `examples/` PDFs are the local lab-report test files. Leave it as it is. |

Other Flower Spectrum repos on GitHub with no folder here: `flower-spectrum-case-study`, `flower-spectrum-menu-generator`.

## Working rules
- Every change goes in through a branch and a pull request, never straight to `main`.
  Nothing merges without Spencer's say-so.
- Never touch flowerspectrum.com or the `the-flower-spectrum` repo unless Spencer asks for it by name.
- Never invent terpene values, lab results, strain genetics or business results. Anything
  illustrative is labelled as illustrative. No health or effects claims.
- Never edit the files in `source/`; they are the preserved originals. Change the matching file in `src/` instead.
- Never commit `.env.local` or any key.
- Run the app with `npm run dev` and open the address it prints (127.0.0.1).
  Run `npm run check` before opening a pull request.
- Deliverables that aren't code (posts, carousels, exports) go in
  `~/Documents/Claude Outputs/<YYYY-MM-DD> Flower Spectrum .../`.
- Explain things in plain language; Spencer is a designer and photographer, not a developer.
- At the end of a session, add anything settled to `notes/decisions.md` and update `notes/todo.md`.

## How to check your change works
1. `npm run check` passes (26 checks plus a build). The first check fails if anything in `source/` changed.
2. Open the page you changed with `npm run dev` and use it. Then narrow the window to phone width (320px):
   nothing should spill sideways, and the browser console should show no errors.
3. If you changed the classifier, importer, catalog or CSV: add or update a test in `tests/`.
4. If the screen looks different: say so in the pull request; screenshots are refreshed at release time.
The full release procedure, including the browser scripts, is `.claude/commands/release-check.md` (`/release-check`).

## Gotchas
- **Some check scripts overwrite files in git.** Several `scripts/*.cjs` save screenshots and PDFs straight into
  `documentation/assets/`, `public/assets/` and `output/pdf/`. Only run them when refreshing those on purpose.
- **Browser scripts add test products** to the catalog in browser storage. Never run them in Spencer's everyday browser.
- **The scripts expect port 5178**, not the usual 5173; a few (`check-live*`, `verify-live.py`) test the live site.
- **Profile copy contains effect wording** ("relaxing", "uplifting") inherited from the supplied sources. Don't spread
  it into new copy; it needs editorial review before retail use.
- **Two classifiers, one answer.** Tests compare `classify()` with the original tools in `source/`. If a test fails
  after a scoring change, the change broke parity; don't "fix" the test.
- **Not deployed:** `portfolio/`, `documentation/`, `output/`, `scripts/`, `source/`, `tests/` (see `.vercelignore`).
  Anything a visitor downloads must be in `public/assets/`; `python3 scripts/package-assets.py` copies it there.
- **Menus, print and labels show flower only.** Older non-flower records stay stored but hidden; don't delete them.
- `scripts/check-real-pdf-v3.cjs` and `inspect-pdf-v3.cjs` read lab PDFs from `~/devOS/FS_COA_CLASSIFIER/examples/`
  and are kept out of git. Never copy those PDFs into this repo.
