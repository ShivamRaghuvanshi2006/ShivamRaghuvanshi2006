# Placement Portfolio

**Candidate:** Shivam Raghuvanshi  
**Program:** BTech Information Technology, Maharaja Agrasen Institute of Technology (MAIT), New Delhi  
**GitHub:** [ShivamRaghuvanshi2006](https://github.com/ShivamRaghuvanshi2006)  
**LinkedIn:** [shivam-raghuvanshi-366669381](https://www.linkedin.com/in/shivam-raghuvanshi-366669381/)  
**Email:** raghuvanshishivam2006@gmail.com  
**Snapshot date:** 2026-12-30

> This folder collects accurate, interview-ready material drawn from the public repositories. It does not promise a placement outcome. Every claim below points to code, tests, builds, or generated artifacts that can be inspected.

## 1. Portfolio at a glance

I build practical software across Android systems, browser tools, Python networking, and data-structures practice. My strongest work combines more than one language, automated checks, and documentation that states real limitations.

| Project | What it is | Stack | Strongest evidence |
|---|---|---|---|
| [ReelNest](https://github.com/ShivamRaghuvanshi2006/ReelNest) | Android download manager, web video saver, and torrent client | TypeScript, React Native, Expo, Kotlin, Rust, librqbit | Large contract test suite, CI building three Android ABIs plus APK, npm and cargo audits, security fixes in PR #2 |
| [shutdown-watch](https://github.com/ShivamRaghuvanshi2006/shutdown-watch) | Network shutdown detector and delay-tolerant mesh simulator | Python standard library, DNS/TCP/TLS/HTTP, HTML dashboard | 27 offline unit tests, live dashboard, validated probes and simulator |
| [LeetNudge](https://github.com/ShivamRaghuvanshi2006/LeetNudge) | DSA practice dashboard with a Manifest V3 study tracker extension | React 18, Vite, Tailwind CSS, Chrome Extension MV3 | 10 Node tests, CI that builds and deploys to GitHub Pages, live site verified HTTP 200 |
| [PDForge](https://github.com/ShivamRaghuvanshi2006/PDForge) | Client-side PDF editing prototype | HTML, JavaScript, PDF.js, optional Gemini API | Static security verifier in CI, XSS and API-key handling fixes, honest limitations |
| [DSA-leetcode-](https://github.com/ShivamRaghuvanshi2006/DSA-leetcode-) | Personal LeetCode solution archive | Python, Java, SQL, C++, JavaScript | 771 problem folders, 762 solution files, validator with 5 tests and CI |
| [Insta-Unfollower-Tracker](https://github.com/ShivamRaghuvanshi2006/Insta-Unfollower-Tracker) | Local-only follower comparison from an official Instagram export | JavaScript, HTML, CSS, Node tests | 9 tests, no network or storage calls, CSV injection protection, CI |

Supporting repositories: [Smart-University-Campus-Network](https://github.com/ShivamRaghuvanshi2006/Smart-University-Campus-Network) (documented Cisco Packet Tracer fork with a configuration validator), [WamOS](https://github.com/ShivamRaghuvanshi2006/WamOS), [WamDating](https://github.com/ShivamRaghuvanshi2006/WamDating), [AOD-Display-Game](https://github.com/ShivamRaghuvanshi2006/AOD-Display-Game), and [Smart-Queue-System-](https://github.com/ShivamRaghuvanshi2006/Smart-Queue-System-) are clearly labelled concept placeholders. [green-commit](https://github.com/ShivamRaghuvanshi2006/green-commit) is a retired fork whose fake-commit automation was removed.

## 2. How each project should be presented

### ReelNest
- **Lead with:** the three-language boundary (React Native/TypeScript UI, Kotlin Android module and services, Rust engine using `librqbit`).
- **Prove it with:** the contract tests under `scripts/`, the CI workflow building `arm64-v8a`, `armeabi-v7a`, and `x86_64` libraries plus the APK, and the dependency audit results.
- **Be honest about:** it is still beta, not on Play or F-Droid, and DRM-protected streams are not bypassed.

### shutdown-watch
- **Lead with:** a pure-Python, zero-dependency layered probe classifier plus a simulation comparing direct delivery with epidemic routing.
- **Prove it with:** `python -m unittest discover -s tests -v` (27 tests) and the live dashboard at `https://shivamraghuvanshi2006.github.io/shutdown-watch/`.
- **Be honest about:** a single vantage point cannot prove a nationwide shutdown; the simulator uses a bounded random walk, not real mobility traces.

### LeetNudge
- **Lead with:** the React/Vite app and the Chrome extension that stores accepted problems locally with `chrome.storage.local`.
- **Prove it with:** `npm test`, CI build, Pages deployment, and the extension requesting only the `storage` permission plus `leetcode.com` host access.
- **Be honest about:** users, leaderboards, and the admin panel are local demo data; there is no backend, authentication, payment, or production AI service.

### PDForge
- **Lead with:** a standalone browser PDF editor and the security hardening applied to untrusted filenames and API keys.
- **Prove it with:** `node tests/verify.mjs` in CI, which checks `textContent` rendering, `sessionStorage` key handling, `x-goog-api-key`, and `isEvalSupported: false`.
- **Be honest about:** the repository holds two versioned HTML snapshots rather than a build pipeline; export fidelity and large PDFs still need manual browser testing.

### DSA-leetcode-
- **Lead with:** consistency over time and tooling built around the archive.
- **Prove it with:** the validator counts (771 folders, 762 solution files, 750 folders with a solution, 21 README-only warnings) and the CI workflow.
- **Be honest about:** it is a personal practice archive; many solutions rely on LeetCode-provided `TreeNode`/`ListNode` types and are not standalone programs.

### Insta-Unfollower-Tracker
- **Lead with:** privacy-first design: it compares the user's own official export entirely in the browser, with no login, scraping, network calls, or persistence.
- **Prove it with:** the 9 Node tests, including assertions that `app.js` uses `textContent` and contains no `fetch`, storage, or cookie usage.
- **Be honest about:** it is not affiliated with Instagram or Meta, and export formats can change.

## 3. Engineering practices demonstrated

1. **Tests as evidence:** every featured project has an automated check that runs locally and in GitHub Actions.
2. **CI as compiler:** ReelNest builds native libraries and an APK in CI; LeetNudge deploys only after a successful build; Smart-University-Campus-Network validates exported Cisco configs.
3. **Security by default:** dependency remediation, Cargo lockfile bump for known advisories, CSV formula neutralization, DOM XSS fixes, minimal browser-extension permissions, and no hardcoded credentials.
4. **Honest documentation:** README files separate what works from what is demo data or a concept.
5. **Clean repository hygiene:** stale automation PRs and misleading automation were closed or removed; dated bot issues were consolidated into rolling reports.

## 4. Gaps to address before interviews

- ReelNest's PR #2 is verified in this work session; quote the PR and the CI run only after it is merged.
- There are no real users or production deployments for the web projects; describe them as personal projects and prototypes.
- Pin the six featured repositories on the GitHub profile manually (GitHub has no public API for profile pins).
- Replace the current broad personal token used for metrics with a fine-grained read-only token (see `GITHUB_PROFILE_CHECKLIST.md`).
- Practice a two-minute explanation and a live walkthrough of one test command for each of the six projects.

## 5. 60-second introduction

> I'm Shivam, a final-year BTech Information Technology student at MAIT. I like building tools that cross language boundaries and proving them with tests. My main project, ReelNest, is an Android download manager with a Kotlin bridge and a Rust torrent engine, built and tested through GitHub Actions. I also built shutdown-watch, a zero-dependency Python toolkit for measuring network blocking and simulating delay-tolerant messaging, and several browser tools with strong privacy defaults. I'm looking for an internship where I can work on real systems, write tests that matter, and learn from code review.
