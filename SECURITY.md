# Security Policy

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities in public issues or pull
requests.

Use GitHub's **Private Vulnerability Reporting** ("Report a vulnerability" under
the **Security** tab of the affected repository under `theseus-linux`). Include:

- Affected repository, commit or release ID, and target architecture (`x86_64` or `aarch64`)
- Minimal reproduction steps or proof-of-concept
- Impact assessment (e.g., sandbox escape, signature bypass, privilege escalation, boot-chain compromise)

## Security Boundaries & Trust Model

- **Sandboxed builds**: Wright executes package recipes inside strict Linux namespace sandboxes; sandbox escapes and host filesystem leaks are high-severity issues.
- **Cryptographic plan sync**: Remote Git repositories enforce HTTPS transport, native Rust OpenSSH `SSHSIG` (Ed25519) commit verification, and fast-forward ancestry checks.
- **Cryptographic binary channels (`theseus-tuf-v1`)**: Offline M-of-N Ed25519 trust roots, monotonic channel sequence anti-rollback, TTL anti-freeze bounds, and release revocations are enforced fail-closed by Wright without relying on GnuPG.
- **Offline keys**: Production signing keys are never stored in GitHub Actions, GitLab CI, mirrors, or any public repository.
