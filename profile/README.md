> 项目里存在大量可复用的代码，是一种低效。

Open-source developer tools, zero-dependency CLIs, and self-hosted infrastructure kits.

## CLI Tools ([`iyowei/clis`](https://github.com/iyowei/clis))

Dual-runtime (Bun / Node.js) command-line tools with zero third-party runtime dependencies, decoupled programmable APIs, bilingual (`en` / `zh`) output, and `--json` support.

| Tool | What it does | Platforms |
| --- | --- | --- |
| [`fan`](https://github.com/iyowei/clis/tree/main/packages/fan-cli) | Control Apple Silicon / Mac fan speeds via AppleSMC IOKit with speed-floor ramping and sleep/wake persistence — no GUI app required | macOS |
| [`sweep`](https://github.com/iyowei/clis/tree/main/packages/sweep-cli) | Multi-toolchain workspace cleaner (`node` / `rust` / `python` / `java` / `cpp` / `os-junk` + custom rules) with safe cross-platform trash | macOS / Linux / Windows |
| [`codd`](https://github.com/iyowei/clis/tree/main/packages/codd-cli) | Template-driven MongoDB 9.0 provisioning generator for Podman and Kubernetes (Helm) with deterministic hardware sizing | macOS / Linux / Windows |
| [`wake`](https://github.com/iyowei/clis/tree/main/packages/wake-cli) | Subnet-aware Wake-on-LAN CLI with ordered SSH jump-host relay failover and TCP readiness polling | macOS / Linux / Windows |
| [`create-clis`](https://github.com/iyowei/clis/tree/main/packages/create-clis) | Monorepo scaffolding generator for dual-package TypeScript + Bun CLI collections with CI out of the box | macOS / Linux / Windows |

### Install via Homebrew ([`iyowei/homebrew-tap`](https://github.com/iyowei/homebrew-tap))

```shell
brew install iyowei/tap/fan     # macOS
brew install iyowei/tap/sweep   # macOS / Linux
brew install iyowei/tap/codd    # macOS / Linux
```

## Other Public Projects

- [`iyowei/homebrew-tap`](https://github.com/iyowei/homebrew-tap) — Official Homebrew tap for tools published under `iyowei`.
- [`iyowei/knuth`](https://github.com/iyowei/knuth) — Config-driven, security-hardened Verdaccio private npm registry deployment kit.
- [`iyowei/wpn`](https://github.com/iyowei/wpn) — WireGuard mesh networking scripts.
- [`iyowei/cli-fast-gitignore`](https://github.com/iyowei/cli-fast-gitignore) — CLI for generating and updating `.gitignore` files with bundled `github/gitignore` templates.
- [`iyowei/create-esm`](https://github.com/iyowei/create-esm) — Bundle and scaffold publishable ESM packages directly from source files.
- [`iyowei/pdf-viewer`](https://github.com/iyowei/pdf-viewer) — Out-of-the-box web PDF viewer.
