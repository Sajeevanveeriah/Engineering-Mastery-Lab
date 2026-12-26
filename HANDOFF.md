# Engineering-Mastery-Lab handoff

Build engineering learning paths, practical labs and a learner portfolio across the web and desktop apps.

## 26 December 2026 | Rebalance Home opening viewport and visual tokens

- Reworked the new-learner Home opening screen in `src/pages/Home.tsx` and `src/styles/academy.css` into a balanced two-column desktop grid (`max-width: 1180px`) placing the intro (`h1` at `clamp(2.1rem, 3.3vw, 3.1rem)` instead of `6.2rem`) beside the ordered Academy pathway and above the Learn / Practise / Build strip, removing redundant pre-heading ALL-CAPS eyebrows and hiding the empty desktop workspace subbar on Home.
- Sharpened light-mode tokens in `src/styles/tokens.css` (`#f4f6f9` canvas, `#0f1e33` ink, `#1d4ed8` cobalt), converted `.eyebrow` to readable `0.85rem` sentence-case in `src/styles/global.css`, and fixed `.product-mobile-brand` badge alignment and visibility on `390px` viewports in `src/styles/product.css`.
- Verified `npm ci`, `npm run typecheck`, `npm run lint` (`--max-warnings=0`), `npm test` (83 files, 888/888 tests passed), `npm run build` (including 2,665-formula quality gate and offline manifest), and headless Chrome desktop (`1440x900`) and mobile (`390x844`) renders with zero console errors and zero overflow.

## 24 December 2026 | Patch Vite and the build dependency resolver

The web and desktop front ends share Vite 8.4.5 and the patched semver 6.3.2 dependency. Use npm ci at the repository root before building either target.

## Resume here

Exercise the affected lab with an existing learner workspace. Check that saved work survives reopening and separate browser coverage from desktop packaging.

## Files and checks

[README.md](README.md), [docs/Session-State.md](docs/Session-State.md), [docs/Known-Limitations.md](docs/Known-Limitations.md), [docs/Release-Readiness-Report.md](docs/Release-Readiness-Report.md).
