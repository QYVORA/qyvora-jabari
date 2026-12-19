<p align="center">
  <img src="assets/jabari.png" alt="JABARI" width="240">
</p>

# JABARI — Android Security Assessment Framework

**Android Security Research, Assessment & Attack-Surface Framework**

JABARI is a modular Go framework for **authorized Android security
assessment**, attack-surface analysis, vulnerability validation, and
evidence-driven reporting across **USB-connected** and **specified-network**
Android targets.

> The CLI is `jabari`, published under the alias `androidsec`. The local
> `bin/androidsec` entry is an intentional relative symlink to `jabari`,
> created by `make build` so the alias survives moving the checkout; `bin/` is
> a gitignored build-output directory.

---

## Readiness

**BETA.** JABARI assesses authorized Android targets over USB or a specifically named IP; it never sweeps a subnet or auto-discovers targets. Implementation exists for exploration/testing but has not received final production-readiness approval. Its owner classification is `BETA` in the [Product Registry](../../../../knowledge/qyvora-docs/07-products/PRODUCT-REGISTRY.md); release tags do not promote it to `AVAILABLE`.

## What it is

A single interface for assessing an authorized Android device when you either:

- have the device connected over **USB** (via ADB), or
- know the device's **IP address** and are authorized to assess it.

JABARI is **Android-centric**, not a general network scanner. When a network
target is supplied, the framework assesses **that specific address only** — it
never auto-discovers or scans the surrounding subnet.

```
Discovery → Enumeration → Analysis → Validation → Evidence → Risk → Reporting
```

## What it is NOT

- Not a generic network scanner, Wi-Fi scanner, or mass IP scanner
- Not a malware or persistence-delivery framework
- Not an automated unauthorized-access tool

Every assessment requires **explicit target authorization**. All operations
are scoped, logged, and evidence-producing. JABARI is intended for use only
on systems you are authorized to test. See [SECURITY.md](SECURITY.md) and
[Security Model](docs/Security-Model.md).

## Status

**Foundation.** The core pipeline, data model, transports, rule engine,
evidence system, and reporting are implemented and tested. See
[Roadmap](docs/Roadmap.md) for what is planned (APK analysis, runtime
instrumentation, exploitation validation, ecosystem integration).

## Features

- **Two target modes** — USB (ADB) and known-IP network, with a transport
  abstraction so the pipeline is connection-agnostic
- **Assessment pipeline** — discovery, enumeration, analysis, validation,
  risk scoring, and reporting orchestrated by configurable profiles
- **Rule engine** — security checks are reusable, independently testable
  rules (initial set: `AND-001` … `AND-007`)
- **Evidence system** — every finding carries hashed, reproducible evidence
- **Risk scoring** — severity × confidence scoring per target
- **Reporting** — terminal, JSON, Markdown, and HTML
- **JSONL event stream** — `--events` emits a machine-readable run/stage/
  finding feed (stdout, stderr, or file) that agents and CI consume directly
- **Authorization gate** — explicit per-target confirmation, `--dry-run`
  friendly, non-interactive mode for automation
- **Profiles** — `quick`, `standard`, `deep`, `application`, `device`,
  `network`, `compliance`, `research`

## Install

The quickest way is the zero-config installer — it detects your platform
and installs the checksum-verified prebuilt binary plus the jabari icon and
desktop entry:

```sh
curl -fsSL https://raw.githubusercontent.com/QYVORA/qyvora-jabari/main/install.sh | bash
```

On Windows, use the PowerShell installer — it downloads the checksum-verified
binary under `%LOCALAPPDATA%\Programs\jabari\bin`, adds it to your PATH, and
installs the jabari icon with a Start Menu shortcut:

```powershell
irm https://raw.githubusercontent.com/QYVORA/qyvora-jabari/main/install.ps1 | iex
```

Building from source requires Go 1.26+ (project targets the toolchain in
`go.mod`) and, for USB or ADB-over-network targets, the Android platform-tools
(`adb`).

```sh
make build          # builds bin/jabari and the bin/androidsec alias
# or
go build -o bin/jabari ./cmd/jabari
```

Install `jabari` into your system so it appears in your commands and app
menu with the logo (see [Installation](docs/Installation.md)):

```sh
sudo make install          # system-wide (Linux/Unix), or:
make install-user          # per-user, no root
```

## Updating

```sh
jabari updates             # `jabari update` works as an alias
```

Checks the installed version against the latest official QYVORA GitHub
release, downloads the artifact for your platform, verifies its SHA-256
against the published `checksums.txt`, and swaps the binary in atomically.
Downgrades are refused, permission problems are reported clearly instead of
escalating on their own, and any failure leaves your current binary untouched —
no Go toolchain or Git required.

## Quick start

```sh
# Assess a connected device (interactive authorization)
jabari assess usb

# Assess a specific authorized device by IP
jabari assess ip 192.168.1.50

# Non-interactive (automation), deep profile, JSON report
jabari assess ip 192.168.1.50 -y --profile deep --json
```

The interactive console is retired and unavailable in this release. The
per-tool TUI is excluded from builds (`//go:build ignore`), and a bare `jabari`
invocation prints CLI usage; the console sources are disabled per Decision D1 (2026-12-19): frameworks are one-shot CLIs and the interactive TUI belongs exclusively to qyvora-ai.

Example terminal output:

```
ANDROIDSEC

Session
  ID:      sess-9f2c1e4b7a
  Target:  tgt-3a8d5b2c01
  Profile: standard

Findings
  Critical       0
  High           1
  Medium         2
  Low            4
  Informational  7
  Total          14

Key findings
  [HIGH] Debuggable Production Device (confirmed)
```

## Documentation

| Document | Purpose |
|---|---|
| [Architecture](docs/Architecture.md) | Package layout and pipeline design |
| [Installation](docs/Installation.md) | Building from source |
| [Getting started](docs/Getting-Started.md) | First assessment |
| [CLI reference](docs/CLI.md) | Every command and flag |
| [Targets](docs/Targets.md) | USB and network target modes |
| [Configuration](docs/Configuration.md) | Config file and environment |
| [Rules](docs/Rules.md) | Rule engine and the AND-xxx rule set |
| [PoC modules](docs/PoC.md) | Proof-of-concept module system, safety, and events |
| [Validation](docs/Validation.md) | How findings are confirmed |
| [Evidence](docs/Evidence.md) | Evidence collection and storage |
| [Reporting](docs/Reporting.md) | Report formats |
| [Security model](docs/Security-Model.md) | Trust boundaries and safety controls |
| [Development](docs/Development.md) | Contributing code |
| [Roadmap](docs/Roadmap.md) | Planned work |

## Project layout

```
cmd/jabari/            entry point
internal/cli/          cobra command tree
internal/core/         pipeline stage contracts
internal/config/       configuration loading
internal/discovery/    device metadata
internal/enumeration/  application inventory
internal/analysis/     rule evaluation
internal/validation/   non-destructive confirmation
internal/risk/         severity/confidence scoring
internal/reporting/    terminal/json/markdown/html
internal/rules/        rule engine + builtin AND rules
internal/evidence/     evidence store
internal/orchestration/ pipeline + profiles
internal/transport/    USB/network transport abstraction
pkg/adb/               minimal adb wrapper
pkg/models/            shared data model
pkg/utilities/         small shared helpers
```

## About QYVORA

**QYVORA is an African cybersecurity company — built in Tamale, Ghana, serving the
whole continent.** Its mission is to build Africa's strongest cybersecurity
ecosystem and develop the talent to run it.

Jabari is part of a fourteen-framework open-source offensive security toolkit. The
frameworks are unrestricted free software, published for defenders and researchers
across Africa and beyond.

- Company and services: https://qyvora.org
- All frameworks: https://github.com/QYVORA

## Contact

QYVORA OffSec — Tamale, Ghana
Website: https://qyvora.org · Security/Support: qyvorasec@gmail.com

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Report security issues per
[SECURITY.md](SECURITY.md).

## CI pre-push checks

Run these from the repository root before pushing (they mirror `.github/workflows/ci.yml`):

```sh
test -z "$(gofmt -l .)"
go vet ./...
go test ./...
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build ./...
```

CI needs the repository secret `QYVORA_CI_TOKEN` (fine-grained PAT or GitHub App token with read access to the private QYVORA Go module repositories). Without it the private-module preflight step fails with an explicit message.
