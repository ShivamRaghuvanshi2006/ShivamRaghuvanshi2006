# Project Interview Guide

Use this guide to prepare explanations grounded in the actual repositories. Avoid claiming features, users, or scale that the code does not prove.

---

## 1. ReelNest

**Repository:** https://github.com/ShivamRaghuvanshi2006/ReelNest

### 30-second pitch
ReelNest is a beta Android app that combines a link download manager, a browser that detects playable media, a torrent client, subtitle search, and torrent search in one privacy-first app. The UI is React Native with Expo and TypeScript, Android services and native bindings are Kotlin, and the torrent and download engine is Rust using `librqbit`.

### Architecture
- **TypeScript / React Native:** screens, state, settings, and engine context.
- **Kotlin Expo module and Android service:** foreground service, storage access, permissions, native bridge.
- **Rust `reelnest-core`:** session management, scheduler, JNI exports, stream server, built for three Android ABIs.
- **Contract tests:** Node scripts verify bridge shapes, settings coverage, design tokens, ABI splits, and behaviour contracts.

### A real engineering problem I fixed
The dependency tree carried high-severity npm advisories through `domutils` and three RustSec advisories through an old `serde_json` in `Cargo.lock`. I added an npm `overrides` entry to pin a patched `domutils`, updated the lockfile to `serde_json` 1.0.157 with the crates.io checksum, and kept `npm audit --omit=dev --audit-level=high` and `cargo audit` green in CI. I also fixed two tests that assumed LF line endings but failed on Windows checkouts.

### How it is verified
- `npm run typecheck`
- `npm test` (large contract suite including `test-p3-reality-contracts.js`, `test-settings-coverage.js`, `test-design-system.js`)
- CI builds `arm64-v8a`, `armeabi-v7a`, and `x86_64` `.so` files and an APK, and runs npm and cargo audits.

### Likely questions
- **Why three languages?** React Native gives a fast cross-platform UI; Kotlin is required for Android services and permissions; Rust provides a memory-safe, reusable torrent engine with `librqbit`.
- **How do you stop mocks from shipping?** The mock engine only loads under dev/web; release builds show a real error if the native engine fails.
- **What is not done?** No Play Store listing, still beta, DRM-protected media is explicitly unsupported, and six moderate npm advisories remain in development tooling.

### Limitations to state
- Not on Google Play or F-Droid; distributed via GitHub Releases and Obtainium.
- Release APK signing depends on repository secrets and falls back to debug signing for forks.

---

## 2. shutdown-watch

**Repository:** https://github.com/ShivamRaghuvanshi2006/shutdown-watch  
**Live dashboard:** https://shivamraghuvanshi2006.github.io/shutdown-watch/

### 30-second pitch
shutdown-watch is a zero-dependency Python project for studying internet shutdowns. One part sends DNS, TCP, TLS, and HTTP probes to classify where connectivity fails; the other simulates direct versus epidemic routing in a delay-tolerant phone mesh.

### Architecture
- `dns_client.py`: builds RFC 1035 DNS queries and parses responses with safe hostname and transaction-ID validation.
- `probes.py`: sequential DNS/TCP/TLS/HTTP probes with socket cleanup on every path.
- `analyze.py`: pure classification of failures into `dns_tampering`, `tcp_blocked`, `tls_interference`, `http_blocked`, or `likely_outage`.
- `mesh_sim.py`: bounded random-walk mobility simulator with configurable nodes, steps, seeds, and message TTL.
- `cli.py`: validated command-line interface with UTF-8 output and clear errors.

### A real engineering problem I fixed
The simulator's default `ttl` was hardcoded to 200 while simulations could run for 300 steps, so messages expired early. I changed the default to the full simulation length. I also added hostname validation, transaction-ID validation, guaranteed socket closure, and CLI handling for invalid targets and missing files.

### How it is verified
- 27 offline unit tests using synthetic DNS packets and mocks: `python -m unittest discover -s tests -v`.
- Verified default 30-node, 300-step, 10-message simulation at seed 1: direct delivery 0.50 at 72.0 steps average vs epidemic 1.00 at 11.0 steps, with 5 vs 290 transmissions.
- GitHub Actions runs the same tests on pushes and pull requests.

### Likely questions
- **How do you distinguish blocking from an outage?** A selective block affects some targets/layers while others work; if almost every target fails together at DNS or TCP, `summarize()` labels it a likely outage.
- **Why stdlib only?** It makes the tool auditable and runnable anywhere without dependency risk.
- **Where would you take it next?** Aggregate measurements from multiple vantage points and add richer mobility models.

### Limitations to state
- A single local scan cannot prove a nationwide shutdown.
- The mobility model is a 2D bounded random walk.
- Only run probes on networks you own or have permission to measure.

---

## 3. LeetNudge

**Repository:** https://github.com/ShivamRaghuvanshi2006/LeetNudge  
**Live site:** https://shivamraghuvanshi2006.github.io/LeetNudge/

### 30-second pitch
LeetNudge is a React and Vite study dashboard for DSA practice, paired with a Manifest V3 Chrome extension that detects accepted LeetCode submissions and tracks focus time locally.

### Architecture
- **Web app:** React 18, Vite, Tailwind CSS, local stores for display-name profile and demo progress.
- **Extension:** `extension/logic.js` holds pure merge/format helpers; `background.js`, `content.js`, `overlay.js`, and `dashboard.html/js` handle tracking, a focus timer, typing-speed measurement, and CSV export.
- **Storage:** `chrome.storage.local`; no server.
- **CI/CD:** tests, production build, and GitHub Pages deployment of `dist/`.

### A real engineering problem I fixed
The previous admin screen contained hardcoded credentials in client code and the extension requested broad permissions for a large scraping script. I removed the credentials, made the admin view an explicitly labelled local demo, rewrote the extension to use only the `storage` permission on `leetcode.com`, deduplicated repeated accepted submissions with `mergeSolved`, removed a fake WPM display and fake hint button, and set Vite `base: './'` so the built site loads correctly from a repository subpath.

### How it is verified
- `npm test` runs 10 tests covering extension logic, credential scans, workflow checks, and manifest permissions.
- `npm run build` and CI succeeded; GitHub Pages deployed `dist/` and the live URL returned HTTP 200.

### Likely questions
- **How do you avoid duplicate progress entries?** Accepted submissions are merged case-insensitively by problem identifier; repeats increment attempts and update timestamps.
- **Why is the admin panel not secure?** Because it is not a real admin system; it is local UI demo data. A real one needs server-side auth and authorization.
- **What breaks easily?** LeetCode DOM selectors can change, so the content script should be re-verified against the live site.

### Limitations to state
- No backend, leaderboard, multiplayer arena, payments, or production AI.
- Progress shown in the web app is local/demo data.

---

## 4. PDForge

**Repository:** https://github.com/ShivamRaghuvanshi2006/PDForge

### 30-second pitch
PDForge is a client-side PDF editor prototype built with PDF.js. It supports page navigation, annotations, stamps, signatures, and export, with hardening for untrusted PDF filenames and optional Gemini API keys.

### Architecture
- Two standalone HTML builds: v3.0 (`PDForge (2).html`) and v2.0 (`PDForge (1).html`).
- PDF.js renders documents in the browser; edits remain client-side except optional Gemini calls.
- No build system; a static Node verification script guards security invariants.

### A real engineering problem I fixed
The editor rendered PDF filenames through unsafe HTML and passed the Gemini key in a URL. I switched filename rendering to `textContent`, stored the optional key in `sessionStorage`, sent it with the `x-goog-api-key` header, and set `isEvalSupported: false` on PDF.js document loads to reduce the impact of malicious PDFs.

### How it is verified
- `node tests/verify.mjs` parses both inline scripts and asserts the security invariants.
- GitHub Actions runs the verifier on pushes and pull requests.

### Likely questions
- **Why `sessionStorage` instead of `localStorage`?** The key clears when the tab closes, reducing persistence risk.
- **Why is the verifier not enough?** It is a static check, not a browser test with adversarial PDFs; real browser and export-fidelity testing is still needed.

### Limitations to state
- Undo/redo snapshots still capture editable text-layer HTML; do not paste untrusted content.
- PDF.js loads from a CDN in the current HTML files.
- Export fidelity and large-file performance are not yet automated.

---

## 5. DSA-leetcode-

**Repository:** https://github.com/ShivamRaghuvanshi2006/DSA-leetcode-

### 30-second pitch
A long-running personal archive of LeetCode solutions organized by problem ID, now with a validator and CI that keep the archive consistent.

### Architecture
- One folder per problem: `<problem-id>-<problem-name>/README.md` plus a solution file.
- `scripts/validate_solutions.py` checks folder naming, duplicate IDs, missing READMEs, empty solution files, unexpected nested folders, and Python syntax.
- Exit code stays 0 with README-only folders as warnings in normal mode; `--strict` turns them into errors.
- 5 unit tests cover validator behaviour; CI runs validator and tests.

### Verified snapshot
- 771 problem folders.
- 762 solution files: 604 Python, 104 Java, 36 SQL, 14 C++, 4 JavaScript.
- 750 folders contain a solution; 21 README-only warnings.

### Likely questions
- **Why not make every solution runnable?** LeetCode solutions use platform-provided types like `ListNode` and `TreeNode`; adding standalone drivers for every file would add noise. The README states this honestly.
- **What did the validator catch or prevent?** Duplicate IDs, bad folder names, missing statements, empty files, and Python syntax errors.

### Limitations to state
- It is a practice archive, not a packaged library.
- Solution quality varies and some problems remain README-only.

---

## 6. Insta-Unfollower-Tracker

**Repository:** https://github.com/ShivamRaghuvanshi2006/Insta-Unfollower-Tracker

### 30-second pitch
A local-only static web tool that reads your own official Instagram JSON export and compares followers and following in the browser. It shows people who don't follow you back, people you don't follow back, and mutuals, with no login, cookies, scraping, network requests, or uploads.

### Architecture
- `logic.js`: pure parsing and comparison functions usable in Node and browser; handles followers arrays and following objects, case-insensitive deduplication, and CSV escaping.
- `app.js`: file loading via the File API, safe DOM rendering with `textContent`, filter/copy/CSV export, no persistence.
- `index.html` and `styles.css`: simple accessible interface.

### Key security and privacy decisions
- Replaced a bundled 116 KB third-party scraping script with the official-export workflow.
- No `fetch`, `XMLHttpRequest`, `WebSocket`, `sendBeacon`, storage, or cookies in `app.js`.
- CSV cells quote values and neutralize formula prefixes to prevent spreadsheet injection.
- No loading of anything external; files stay in the tab and vanish on refresh.

### How it is verified
- 9 Node tests cover export shapes, deduplication, comparison cohorts, CSV escaping, absence of network/storage calls, safe rendering, and README claims.
- GitHub Actions runs `npm test` on pushes and pull requests.

### Likely questions
- **Why not log in or scrape followers directly?** That breaks platform terms, risks account lockouts, and requires storing credentials. Official exports are the user-controlled, safer path.
- **What if the export format changes?** The tool reports a clear parse error and README tells users which files and format to select.

### Limitations to state
- Not affiliated with Instagram or Meta.
- Export data is a snapshot, not live follower counts.
- Designed only for the user's own account exports.

---

## Cross-project questions

### "Tell me about a bug you fixed."
Pick one: the ReelNest `serde_json` advisory, shutdown-watch simulator TTL default, LeetNudge Vite `base: './'` deploy breakage, PDForge unsafe filename rendering, or the Insta tracker replacing scraping with local export parsing. Structure answers as: symptom, root cause, fix, test that prevents regression.

### "How do you use AI in engineering?"
These repositories use AI only where it is explicit and optional (PDForge's Gemini assistant) and otherwise rely on deterministic tests and CI. The workflow automation is read-only reporting or validated PR creation, not auto-merging unreviewed code.

### "What would you do with more time?"
- ReelNest: real-device test pass, release signing verification, and Play-ready `dataSync` variant.
- shutdown-watch: multi-vantage measurement aggregation and more realistic mobility.
- LeetNudge: optional backend with real auth if multi-user features are ever needed.
- PDForge: build pipeline, browser automation tests, local PDF.js bundling.
- DSA-leetcode-: fill or triage the 21 README-only folders.
- Insta tracker: support older HTML export formats as a separate parser with tests.
