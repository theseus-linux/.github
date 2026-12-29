# Contributing to Theseus Linux

Thank you for your interest in contributing to **Theseus Linux**.

## Engineering Principles

- **Simplicity & durability (KISS / Occam's Razor)**: Prefer small, composable, explicit mechanisms over implicit magic or layered workarounds.
- **Fail-closed contracts**: Verification, ABI purity, cryptographic trust, and boot-chain invariants must never be weakened or mocked away.
- **Architecture Decision Records (ADRs)**: Non-trivial architectural or contract changes belong in an ADR (including rejected alternatives and negative knowledge) in the owning repository.
- **Reproducible verification**: Every change should include focused automated tests and pass the repository's local verification suite before opening a pull request.

## Repository Scope

| Change Type | Target Repository |
| --- | --- |
| Package manager, resolver, sandbox, `sync`, TUF binary client | [`wright`](https://github.com/theseus-linux/wright) |
| Target recipes (`plans/`), folios, release & trust tooling | [`theseus-repo`](https://github.com/theseus-linux/theseus-repo) |
| Live ISO assembly, QEMU/UEFI acceptance probes, recovery tools | [`theseus-live`](https://github.com/theseus-linux/theseus-live) |
| Wayland GUI installer & `signoffd` installation engine | [`signoff`](https://github.com/theseus-linux/signoff) |
| CI gates, blast-radius analysis, CDN sync, canary monitoring | [`theseus-infra`](https://github.com/theseus-linux/theseus-infra) |

## Pull Request Hygiene

1. Keep commits focused, self-contained, and free of generated artifacts, local overrides, or secrets.
2. Run the owning repository's test suite and linters (`cargo clippy`/`cargo test`, `unittest`, `shellcheck`, `docgov`) locally before submitting.
3. Describe the root cause, verification commands run, and any scope limitations clearly in your pull request.
