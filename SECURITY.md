# Security Policy

## Reporting a Vulnerability

If you discover a security issue in any workflow, script, or configuration in this repository, please **do not** open a public issue containing credentials or exploit details.

Instead, report it privately via:
- GitHub Security Advisories: `Security → Report a vulnerability` on this repository, or
- Email: `raghuvanshishivam2006@gmail.com`

## Secret Management

- Never commit API keys, personal access tokens, or `.env` files.
- `metrics.yml` uses `secrets.METRICS_TOKEN` (optional fine-grained PAT) with fallback to `github.token`.
- Repository health/audit workflows read `GROQ_API_KEY` (with legacy fallback `GEMINI_API_KEY`) strictly from GitHub Actions Secrets.
