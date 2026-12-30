# Technical Skills Evidence

Every row points to something a reviewer can open in the repositories. Skills without strong public evidence are listed separately as areas to grow.

## Languages

| Skill | Evidence | What I can discuss |
|---|---|---|
| TypeScript / JavaScript | ReelNest UI and contract tests, LeetNudge React app, PDForge, Insta-Unfollower-Tracker, profile automation | Modules, strict typing in ReelNest, Node test runner, DOM safety, Vite builds |
| Kotlin | ReelNest Expo module, native bridge, foreground service and storage governance | Android services, permissions, JNI boundary, Expo module structure |
| Rust | ReelNest native core with `librqbit`, scheduler, JNI exports, stream server; CI builds three ABIs | Ownership at the FFI boundary, Cargo lockfile updates, cross-compilation in CI |
| Python | shutdown-watch probes/simulator/CLI, DSA validator, Smart campus validator | Standard-library networking, binary packet parsing, unittest, CLI validation |
| Java / SQL / C++ | DSA-leetcode- solution files (104 Java, 36 SQL, 14 C++) | Data structures, SQL queries, basic C++ solutions |
| HTML / CSS | PDForge, Insta-Unfollower-Tracker, React/Tailwind UI in LeetNudge | Accessible static interfaces, responsive layout, safe DOM rendering |

## Frameworks and platforms

| Skill | Evidence | What I can discuss |
|---|---|---|
| React | LeetNudge `src/` components, views, stores | Component state, local demo data separation, Vite integration |
| Vite | LeetNudge `vite.config.js`, build output in `dist/` | Relative `base` for subpath deployment, production builds |
| React Native / Expo | ReelNest app, `modules/reelnest-engine` | Native module boundary, development vs release engine loading |
| Android | ReelNest Kotlin sources, foreground service, SAF storage rules | Foreground service types, permissions, file storage |
| Chrome Extension MV3 | LeetNudge `extension/` | Content script, background worker, storage-only permissions, manifest checks |
| PDF.js | PDForge HTML builds | Browser PDF rendering, `isEvalSupported`, avoid unsafe HTML |
| Cisco networking | Smart-University-Campus-Network configs, README, validator | VLANs, trunks, router-on-a-stick, DHCP relay, ACLs, static routes |

## Testing and quality

| Skill | Evidence |
|---|---|
| Unit testing | shutdown-watch 27 unittest cases; Insta tracker 9 Node tests; DSA validator 5 tests; LeetNudge 10 tests |
| Contract testing | ReelNest `scripts/test-*.js` suite including `test-p3-reality-contracts.js` and `test-settings-coverage.js` |
| Static security checks | PDForge `tests/verify.mjs`; LeetNudge credential/manifest tests; Insta tracker no-network assertions |
| Dependency auditing | ReelNest `npm audit` and `cargo audit` in CI; LeetNudge zero npm vulnerabilities after cleanup |
| Linting / validation | DSA validator, Smart campus config validator, profile workflow YAML validation |

## CI/CD and automation

| Skill | Evidence |
|---|---|
| GitHub Actions | CI workflows in ReelNest, LeetNudge, PDForge, shutdown-watch, DSA-leetcode-, Insta tracker, Smart campus, profile repository |
| Native Android CI | ReelNest multi-ABI Rust builds, APK build, artifact reuse on PRs |
| Static site deployment | LeetNudge GitHub Pages deploy from `dist/`; shutdown-watch dashboard Pages |
| Metrics automation | Profile `metrics.yml` using pinned `lowlighter/metrics` SHA with a PAT secret and SVG verification |
| Read-only reporting | Rolling daily health, weekly audit, and weekly open-source issue radar workflows in profile repo |

## Security and privacy

| Skill | Evidence |
|---|---|
| Secret handling | LeetNudge hardcoded admin credentials removed; PDForge API key in `sessionStorage` and header; no secrets printed in tickets |
| XSS prevention | PDForge `textContent` filename rendering; Insta tracker `textContent` username rendering |
| Least privilege | LeetNudge extension permissions reduced to `storage` + `leetcode.com`; workflow permissions scoped per file |
| Supply-chain care | ReelNest npm overrides and Cargo lockfile bump; pinned third-party action SHA for metrics |
| CSV injection | Insta tracker quotes cells and neutralizes spreadsheet formula prefixes |

## Documentation and communication

| Evidence |
|---|
| README files that separate working features, demo data, and limitations across all featured repos |
| Security policies (`SECURITY.md`) in LeetNudge and PDForge |
| License files in featured projects (MIT or GPL-3.0 for ReelNest) |
| This career pack and the portfolio transformation reports |

## Areas with limited or no public evidence yet

- No production backend service, multi-user database, or deployed API.
- No Docker or Kubernetes usage.
- No large-scale traffic, load testing, or observability stack.
- Rust work is centred on the ReelNest engine boundary; I have not yet shipped an independent Rust library.
- No formal accessibility audit with assistive-technology users.

## How to demonstrate skills in an interview

1. Open the repository and its latest green CI run.
2. Run the project's fastest test command live if the environment allows.
3. Walk through one file at the boundary the interviewer cares about (for example, ReelNest's Kotlin/Rust bridge or shutdown-watch's DNS parser).
4. End with one limitation and one concrete next step.
