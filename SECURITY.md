# Security Policy

## Reporting a vulnerability
Please **do not** open a public issue. Use GitHub's private vulnerability reporting ("Security" → "Report a vulnerability") with steps to reproduce. We aim to respond within 7 days.

## Practices in this repository
- Secrets only in environment variables; `.env` files are git-ignored and `.env.example` holds placeholders only.
- The frontend never receives provider or LLM keys — only `NEXT_PUBLIC_API_URL`.
- bcrypt password hashing, JWT with a ≥ 32-character secret validated at start-up.
- Per-user data isolation on every query; input validation with Pydantic; rate limiting.
- Uploaded images are verified and re-encoded; served only to their owner.
- CI: `pip-audit`, `npm audit`, `gitleaks` secret scanning.

If you accidentally commit a secret: rotate it immediately at the provider, then remove it from history (`git filter-repo`) — deleting the file is not enough.
