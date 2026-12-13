# Security Policy — Zelivon Labs

Zelivon Labs maintains a **zero-trust, zero-client-secrets** security standard across all repositories and deployed applications.

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, report suspected security issues privately via email:

* **Security Contact**: [zelivonlabs@gmail.com](mailto:zelivonlabs@gmail.com)
* **Subject Line**: `[SECURITY] <Repository Name> — <Short Summary>`

Please include:
1. Affected repository, endpoint, or Android APK version.
2. Clear steps to reproduce or proof of concept.
3. Potential impact (e.g., RLS bypass, SSRF, XSS, exposed secret, intent hijack).

We aim to acknowledge reports within **48 hours** and issue a fix or mitigation promptly.

## Architectural Guarantees Across Zelivon Labs Products

* Zero API keys, service role tokens, or signing secrets are committed to Git or bundled into client JavaScript.
* Database access enforces PostgreSQL Row Level Security (RLS) and server-verified JWT authentication where applicable.
* External URL fetchers and edge proxies enforce SSRF allowlists, strict `Content-Security-Policy`, `X-Frame-Options: DENY`, and `X-Content-Type-Options: nosniff`.
