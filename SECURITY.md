# Security Policy

Security reports are welcome and appreciated.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue. Use GitHub's private vulnerability reporting feature for this repository if it is enabled. Otherwise, contact the repository maintainer privately through a verified channel listed on the GitHub profile.

Include:
- A concise description and potential impact.
- Steps to reproduce, if safe to provide.
- Affected version, component, or commit.
- Suggested mitigation, if known.

## Secret handling

- Never commit API keys, access tokens, passwords, signing keys, or production environment files.
- Keep secrets in the deployment platform's secret/environment-variable settings.
- Use placeholder-only examples such as `.env.example`.
- Rotate any credential that may have been exposed.

## Safe agent behavior

Any feature that reads files, runs commands, or changes a project should use explicit permissions, least privilege, and confirmation for potentially destructive operations. The actual safeguards must be verified against the implementation before release.
