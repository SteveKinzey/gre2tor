# Security Policy

## Supported Versions

Security fixes are applied to the latest release and the `main` branch. Older releases do not receive backported fixes.

| Version        | Supported          |
| -------------- | ------------------ |
| Latest release | :white_check_mark: |
| `main` branch  | :white_check_mark: |
| Older releases | :x:                |

Download the current version from the [Releases page](https://github.com/SteveKinzey/gre2tor/releases).

## Reporting a Vulnerability

**Please do not report security vulnerabilities in public issues, discussions, or pull requests.**

Report them privately through GitHub: [open a private vulnerability report](https://github.com/SteveKinzey/gre2tor/security/advisories/new).

Please include:

- The affected version or commit
- How you run GRE2Tor: packaged app, from source, or hosted (Docker or Fly.io)
- Steps to reproduce, or a proof of concept
- The impact you expect
- Any suggested fix

Remove real email addresses, sign-in links, passwords, and other personal data from logs and screenshots.

## What to Expect

These are targets, not guarantees:

- **Acknowledgment:** within 5 business days
- **Initial assessment:** within 10 business days
- **Updates:** at least every 14 days while an accepted report is open

If a report is accepted, we will work on a fix, release it, and publish a security advisory when appropriate. We will credit you unless you prefer to remain anonymous. If a report is declined, we will explain why.

Please keep the details private until a fix is released or we agree on a disclosure date. This project does not offer a paid bug bounty.

## Scope

Examples of issues we want to hear about:

- Bypassing magic-link sign-in or the `AUTH_ALLOWED_EMAILS` allowlist
- Reusing, guessing, or leaking magic links or sessions
- Accessing or changing another user's progress or data
- Injection, cross-site scripting (XSS), or cross-site request forgery (CSRF)
- Unsafe handling of PDF files during ingestion
- Tampering with release packages, the build workflow, or the update check
- A vulnerable dependency that can be exploited through GRE2Tor

Generally out of scope:

- Incorrect flashcards, answers, or explanations (please open a regular issue)
- Attacks that require existing control of the user's computer or account
- Automated scanner results with no demonstrated impact on GRE2Tor
- Denial-of-service testing, spam, or social engineering
- Vulnerabilities in third-party services such as GitHub, Fly.io, or an email provider

Test only against your own installation and data. Do not test against a hosted instance you do not operate without the operator's permission.

## Running GRE2Tor Safely

- Set a long, random `SECRET_KEY`. Never use the example value on a hosted instance.
- Set `FLASK_DEBUG=0` and keep `AUTH_ALLOW_DEV_MAGIC_LINK=0` on any hosted instance.
- Set `AUTH_ALLOWED_EMAILS` to limit who can sign in. If it is empty, any email address is allowed.
- Use HTTPS for hosted instances.
- Run the local app only on a trusted private network. Do not expose its port to the internet.
- Store SMTP credentials and other secrets in environment variables or your host's secret manager.
- Never commit `.env`, SQLite databases, or source PDFs.
- Download packages only from the official Releases page, and keep the app up to date.
