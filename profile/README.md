<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/theseus-linux/.github/main/assets/brand/svg/theseus-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/theseus-linux/.github/main/assets/brand/svg/theseus-logo.svg">
    <img alt="Theseus Linux" src="https://raw.githubusercontent.com/theseus-linux/.github/main/assets/brand/svg/theseus-logo.svg" width="380">
  </picture>
</p>

<p align="center">
  <strong>A modern, reproducible LLVM + musl + systemd Linux distribution built around declarative, sandboxed package management.</strong>
</p>

---

## Architecture

Theseus Linux is built from first principles around strict ABI purity, cryptographic provenance, and firmware-verified boots:

- **Pure LLVM + musl userland** (`clang`, `lld`, `compiler-rt`, `libc++`, `musl` + `mimalloc`, ThinLTO) with zero glibc or GCC runtime linkage.
- **Unified Kernel Images (UKIs) & counted boot generations** via `systemd` + `systemd-boot`, with automatic 3-strike EFI rollback and paired offline root/ESP recovery.
- **Plans-first distribution with optional verified binaries**: users synchronize signed HTTPS Git recipes (`SSHSIG` Ed25519 + fast-forward) via Wright and build locally in strict sandboxes, or opt into `theseus-tuf-v1` Ed25519-signed binary releases with explicit `wright switch --source|--binary` transitions.
- **Dual-architecture targets** (`x86_64` and `aarch64`) maintained from one unified plan tree with per-architecture workspaces, binary indexes, trust roots, and real UEFI firmware boot verification.

## Repositories

| Repository | Purpose |
| --- | --- |
| [`wright`](https://github.com/theseus-linux/wright) | Pure-Rust declarative package manager, sandboxed builder, `SSHSIG` Git sync, `theseus-tuf-v1` binary delivery, and provenance ledger |
| [`theseus-repo`](https://github.com/theseus-linux/theseus-repo) | Official LLVM+musl plan repository (`x86_64` & `aarch64`), Minimal/Core/Desktop folios, reproducible release builder, and offline Ed25519 trust tooling |
| [`theseus-live`](https://github.com/theseus-linux/theseus-live) | Reproducible hybrid UEFI Live ISO builder, 4-layer QEMU/OVMF/EDK2 acceptance harness, and offline root recovery suite |
| [`signoff`](https://github.com/theseus-linux/signoff) | Optics Wayland GUI and privileged `signoffd` daemon installer for Theseus Linux |
| [`theseus-infra`](https://github.com/theseus-linux/theseus-infra) | Vendor-neutral anti-breakage CI gates, dependency-graph blast-radius classification, KVM upgrade orchestration, and two-phase CDN sync |

## Community & Assets

- **Brand & visual assets**: [`assets/brand/`](https://github.com/theseus-linux/.github/tree/main/assets/brand)
- **Contributing**: [`CONTRIBUTING.md`](https://github.com/theseus-linux/.github/blob/main/CONTRIBUTING.md)
- **Security policy**: [`SECURITY.md`](https://github.com/theseus-linux/.github/blob/main/SECURITY.md)
- **Code of Conduct**: [`CODE_OF_CONDUCT.md`](https://github.com/theseus-linux/.github/blob/main/CODE_OF_CONDUCT.md)
