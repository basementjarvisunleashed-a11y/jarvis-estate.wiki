# PR #87 + #88 — Epic current front door (2026-12-20)

Published to `main` on 2026-12-20 and announced in [Discussion #89](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/discussions/89). Tracked on the [J.A.R.V.I.S. Build-out project board](https://github.com/users/basementjarvisunleashed-a11y/projects/1).

## PR #88 — CI cleanup (merged first)

- [PR #88: fix: clean pre-existing gitleaks + lychee failures so PR #87 can merge green](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/pull/88)
- Merge commit `a722c55` · 6 checks passed
- `.gitleaksignore` allowlists 3 documented test-fixture fingerprints — no real secrets, no new exposures. Local gitleaks scan clean.
- Pre-existing lychee false positives / dead links fixed or excluded so link-check passes on `main`.

## PR #87 — README epic current front door

- [PR #87: README: epic current front door — J.A.R.V.I.S. estate 1.2.1, doctoral status, Academy 1.0, siblings, honest gaps](https://github.com/basementjarvisunleashed-a11y/jarvis-estate/pull/87)
- Merge commit `080bcf7` · 6 checks passed · README only (+239/−51)
- Replaces the stale v1.0 / pre-alpha front door with the current story:
  - **Estate 1.2.1** — 10-repo polyrepo, 10/10 green, 6/6 estate-health gates.
  - **Doctoral status** — cognition, physical, security, autonomy pillars complete; all four doctorates earned.
  - **Academy 1.0** — OPERATOR PRIME, 26 courses / 111 modules, `academy-v1.0.0`, Capstone 8/8.
  - **Siblings** — jarvis-android, jarvis-website, jarvis-home.
  - **Honest gaps** — voice live-capture pending, no public Pages deployment yet, estate-health not yet scheduled, gitleaks full-history sweep pending, single maintainer, hardware limits.
  - Fixed broken `docs/operations.md` link and stale paths; added a “Read next” map.

## Links

- Repository: https://github.com/basementjarvisunleashed-a11y/jarvis-estate
- Discussion #89: https://github.com/basementjarvisunleashed-a11y/jarvis-estate/discussions/89
- Project board: https://github.com/users/basementjarvisunleashed-a11y/projects/1