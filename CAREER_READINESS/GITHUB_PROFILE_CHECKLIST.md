# GitHub Profile Checklist

Snapshot: 2026-12-30. Items marked **Done** were verified through the GitHub API or CI; items marked **Manual** cannot be completed with the current public API or token scope.

## Done

- [x] Rewrote profile `README.md` with clean sections: About, six featured projects, current work, technical toolkit, GitHub activity metrics, and contact links.
- [x] Replaced the animated header with a clean SVG at `assets/header.svg`.
- [x] Added `lowlighter/metrics` workflow pinned to v3.34 commit `65836723097537a54cd8eb90f61839426b4266b6` with daily schedule, manual dispatch, `plugins_errors_fatal: yes`, and an SVG verification step.
- [x] Added `METRICS_TOKEN` repository secret and verified generated metric SVGs are committed by the workflow.
- [x] Removed fake-commit generator from the `green-commit` fork and documented its retirement.
- [x] Closed dated bot issues and consolidated them under rolling issues (#80 daily health, #81 weekly audit); added rolling issue #83 for weekly open-source issue discovery.
- [x] Verified featured project links return HTTP 200: LeetNudge GitHub Pages, shutdown-watch dashboard, and LeetNudge Vercel URL.
- [x] Updated repository descriptions for accurate, non-marketing wording and added relevant repository topics.
- [x] Merged verified work across featured repositories through pull requests with green CI.

## Manual action required

- [ ] **Pin the six strongest repositories** (GitHub profile UI → Customize your pins). GitHub has no public API for a user's pinned repositories. Current pins are `LeetNudge`, `AOD-Display-Game`, and `WamDating`; replace with, in order:
  1. `ReelNest`
  2. `shutdown-watch`
  3. `LeetNudge`
  4. `PDForge`
  5. `DSA-leetcode-`
  6. `Insta-Unfollower-Tracker`
- [ ] **Update profile fields** (Profile → Edit profile). The authenticated `gh` token lacks the `user` scope, so `PATCH /user` returned 404/permission error. Suggested values:
  - Bio: `Information Technology student at MAIT, New Delhi. Building Android, web, and Python systems with tests, CI, and honest documentation.`
  - Location: `New Delhi, India`
  - Website: `https://www.linkedin.com/in/shivam-raghuvanshi-366669381/`
  - Social/X: `@NoShiwwam` (as already linked in README)
  - Hireable: enable if actively looking for internships.
- [ ] **Replace `METRICS_TOKEN` with a fine-grained PAT** limited to public read access for the metrics workflow. The current secret was set from the existing broad `gh` token (`gist`, `read:org`, `repo`, `workflow`); the token value was never printed or committed. Rotate from GitHub settings and update the secret after rotation.
- [ ] **Review other profile secrets** (`GEMINI_API_KEY`, `GH_AGENT_TOKEN`, `GROQ_API_KEY`) and remove or rotate any no longer needed by active workflows.
- [ ] **Optional LeetCode metrics:** add repository variable `LEETCODE_USER` with the public LeetCode username to enable the conditional `metrics.leetcode.svg` step. Until set, the step is explicitly skipped.
- [ ] Consider whether the ten open feature-brainstorm issues (#1–#12) from the old project template should stay open; they were not bot spam and were left untouched.

## Workflow status

| Workflow | Trigger | Output |
|---|---|---|
| `metrics.yml` | Daily + manual + workflow file push | `assets/metrics/metrics.base.svg`, `metrics.languages.svg`, `metrics.achievements.svg` |
| `groq-repo-status.yml` | Daily + manual | Updates rolling issue #80 |
| `groq-repo-audit.yml` | Weekly + manual | Updates rolling issue #81 |
| `open-source-radar.yml` | Weekly + manual | Updates rolling issue #83 with read-only issue candidates |
| `validate-workflows.yml` | Workflow file changes + manual | Parses every workflow YAML |
| `ai-coding-agent.yml` | Manual only | Proposes a PR from an issue using a separate token |

## Recommended ongoing habits

- Keep every "done" claim tied to a green check and avoid editing the contribution graph.
- Add tests for every bug fix and mention the test command in pull requests.
- Keep `main` deployable; do not merge red checks.
- Update the profile README's "Currently working on" line only when true.
- Add 2–3 genuinely useful external open-source contributions before listing "open-source contributions" as a strength.
