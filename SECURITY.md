# Security Policy

## Reporting a vulnerability

Please do not open a public issue for security problems.

Report privately through GitHub: **Security tab > Report a vulnerability**
(https://github.com/Falah-Consultancy-Limited/FalahBrowserCE/security/advisories/new).

Include steps to reproduce, affected version, and impact. We aim to acknowledge
reports within 3 business days and to share a remediation plan within 14 days.

## Supported versions

| Version | Supported |
| ------- | --------- |
| 1.0.x   | Yes       |
| < 1.0   | No        |

## Scope notes

- Never commit credentials, tokens, or keys. Use `.env` (git-ignored) and
  `.env.example` for placeholders only.
- Docker deployments must set a strong `VNC_PASSWORD`; the stack refuses to
  start without one.
