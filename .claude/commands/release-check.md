---
description: Run the Flower Spectrum Suite release checks and report what still needs doing
---

Run the release checks for Flower Spectrum Suite. Work on the current branch, never on `main`.
Report results to Spencer in plain language: what passed, what failed, and what is left for a person.

## 1. Automatic checks (always run; safe, they change nothing in git)
1. If `node_modules/` is missing, stop and ask before running `npm ci`.
2. `npm run check`. This runs `node --test tests/*.test.js` (26 checks in `core`, `import` and `production`)
   and then `vite build` into `dist/` (ignored by git). Every check must pass and the build must succeed.
   - The first check compares every file in `source/` with `source/manifest.json` (SHA-256 and size).
     If it fails, something edited an original: restore it from git, don't update the manifest.
   - The classifier checks compare `src/lib/classifier.js` with the original tools in `source/`.
     A failure means scoring changed; report it, don't edit the test to match.
3. `git diff --check main...HEAD` (no stray whitespace) and `git status --short` (nothing unexpected,
   nothing under `source/`, no `.env*` file).

## 2. Browser checks (only when something on screen changed)
Start the app with the `suite` launch configuration (port 5178; the scripts expect it).
Use a fresh, throwaway browser profile: these checks add test products to the catalog in browser storage.
- At 320, 390, 768 and 1440px wide, open every page in the navigation. No sideways scrolling of the
  whole page (scrolling menu rows are intentional) and no errors in the console.
- Walk the changed tool end to end, e.g. upload `public/assets/example-terpene-panel.csv` in `#import`,
  review, save, then see it in `#menu`, `#print`, `#labels` and `#social`.
- The scripted versions are `scripts/check-*.cjs` and `verify-*.cjs`, run with the Playwright CLI.
  **Many of them overwrite screenshots and PDFs in `documentation/assets/`, `public/assets/` and `output/pdf/`.**
  Ask Spencer before running any of them, and list which files they would replace.

## 3. Refreshing the downloadable assets (only for a versioned release, with Spencer's go-ahead)
In order: `node scripts/build-profile-artwork.mjs` (profile SVGs) → browser capture scripts (PNGs, PDFs) →
`python3 scripts/make-case-study.py` (case-study page) → `python3 scripts/package-assets.py` (copies into
`public/assets/`, rebuilds both ZIPs and `portfolio/manifest.json`). Look at every regenerated image or PDF.

## 4. Paperwork for a versioned release
- Bump `version` in `package.json`; add an entry to `CHANGELOG.md` and "Recent updates" in `README.md`.
- Add a dated section to `documentation/RELEASE-VERIFICATION.md` saying exactly what was checked and what was not
  (physical printer alignment has never been tested; say so again if still true).
- Wording check: anything illustrative is labelled illustrative; no effects or health claims; no invented lab values.

## 5. After Spencer merges (the merge redeploys flower-spectrum-suite.vercel.app)
- `python3 scripts/verify-live.py` confirms every public file on the live site loads and matches the local copy.
  It rewrites `documentation/live-http-verification.json`; commit that on a follow-up branch.
- Open <https://flower-spectrum-suite.vercel.app> and spot-check the changed page. This never touches flowerspectrum.com.

Finish with a short summary and add anything settled to `notes/decisions.md` / `notes/todo.md`.
