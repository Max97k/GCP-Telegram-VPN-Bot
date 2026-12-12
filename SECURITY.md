# Security Policy

## Reporting a Vulnerability

Please do **not** report security vulnerabilities through public GitHub issues.

Report vulnerabilities privately via GitHub Security Advisories:

- https://github.com/Max97k/GCP-Telegram-VPN-Bot/security/advisories/new

## Operational & Supply-Chain Security

- Follow least-privilege GCP IAM permissions for Cloud Functions and Compute Engine.
- Store Telegram bot tokens and authorized chat IDs strictly in GCP Secret Manager (never commit `.env` or keys).
- Dependencies in `requirements.txt` are version-pinned and monitored weekly via Dependabot.
