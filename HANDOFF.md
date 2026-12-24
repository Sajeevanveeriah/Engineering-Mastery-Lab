# Engineering-Mastery-Lab handoff

Build engineering learning paths, practical labs and a learner portfolio across the web and desktop apps.

## 24 December 2026 | Patch Vite and the build dependency resolver

The web and desktop front ends share Vite 8.4.5 and the patched semver 6.3.2 dependency. Use npm ci at the repository root before building either target. The updated npm lockfiles returned no known vulnerabilities in the 24 December audit.

The large STL cancellation check selects a real file instead of transferring 30 MB through the browser automation protocol. The five-second limit still includes generating the 600,000 triangles, writing the file, starting the import and cancelling it.

## Dependency update, 12 December 2026

The `fix/dependency-advisories-20261212` branch upgrades React Router to 8.5.4 and Tauri to 2.13. The lockfiles resolve cookie 0.18.4 and glib 0.22.11 and no longer match the ten open Dependabot alerts checked. The desktop toolchain now requires Rust 1.94 because of the resolved Tauri plugins.

The AC circuit export checker uses fixed-size magnitude and phase pairs and still rejects an unmatched final vector. This addresses the Clippy error reported by all three hosted Rust jobs. The Academy lazy-loader test still checks the exact glob and deferred import; it now accepts Windows CRLF as well as LF. Rust formatting and locked Windows dependency resolution passed. This Windows host lacks the MSVC linker, so it cannot verify Rust compilation, native tests or desktop packaging. The Linux desktop build and release were not run.

On Windows, the clean dependency install, type check, lint, all 888 unit tests and the web build passed. The build checked 2,665 formula expressions and generated the offline manifest for all 175 lessons. The npm audit found no vulnerabilities.

Twelve local Playwright checks passed for redirects, deep links, navigation, responsive shortcuts and recovery of invalid saved progress. The full browser and visual suites were not run.

## Work at 5 November 2026

Source baseline: [main at 2bf72138](https://github.com/Sajeevanveeriah/Engineering-Mastery-Lab/commit/2bf721383eac9f032b482331609efbda4f7c6aeb). Use the linked revision to distinguish these changes from later work.

- fix: patch vulnerable dependencies and pin third-party actions ([5e874cdd](https://github.com/Sajeevanveeriah/Engineering-Mastery-Lab/commit/5e874cdde266b81368888ad8f0ba512629ff4bba), 26 Oct 2026).
- feat: add paid-pilot synthetic readiness baseline ([318a2e45](https://github.com/Sajeevanveeriah/Engineering-Mastery-Lab/commit/318a2e45eddfed38cf73e3ae22a50299009b2a20), 08 Aug 2026).

## Resume here

Exercise the affected lab with an existing learner workspace. Check that saved work survives reopening and separate browser coverage from desktop packaging.

GitHub showed no open pull requests or issues at this revision. Check the [work queue](https://github.com/Sajeevanveeriah/Engineering-Mastery-Lab/pulls) and any local changes before choosing a task.

## Files and checks

[README.md](README.md), [docs/Session-State.md](docs/Session-State.md), [docs/Known-Limitations.md](docs/Known-Limitations.md), [docs/Release-Readiness-Report.md](docs/Release-Readiness-Report.md).

Local commands declared in [package.json](package.json): `npm run typecheck`, `npm run lint`, `npm run test`. Record the command and result against the revision tested.

Start with [.github/workflows/ci.yml](.github/workflows/ci.yml) for hosted check definitions. Confirm the run belongs to the commit under review.

At the source revision, GitHub reported success across 7 check or status entries. [View checks](https://github.com/Sajeevanveeriah/Engineering-Mastery-Lab/commit/2bf721383eac9f032b482331609efbda4f7c6aeb/checks).
