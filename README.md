# SaveMyTerminal

**Project page:** https://savemyterminal-ai.sudarshantechlabs.com

[![crates.io](https://img.shields.io/crates/v/savemyterminal?logo=rust)](https://crates.io/crates/savemyterminal)
[![Downloads](https://img.shields.io/crates/d/savemyterminal?logo=rust)](https://crates.io/crates/savemyterminal)
![Rust](https://img.shields.io/badge/Rust-1.95+-CE412B?logo=rust&logoColor=white)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)
![Privacy](https://img.shields.io/badge/telemetry-none-success)

> Local, privacy-safe lifecycle and resource visibility for terminal-based AI agents — with a state-reactive Ghostty black-hole shader.

SaveMyTerminal adds local, privacy-safe lifecycle and resource visibility to terminal-based
AI agents. It works with any command through a universal wrapper and adds optional native
hooks and terminal presentation where supported. In Ghostty, an attached agent can drive a
state-reactive black-hole shader without exposing prompts, responses, or terminal output.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Run An Agent](#run-an-agent)
- [Native Agent Hooks](#native-agent-hooks)
- [Terminal Integrations](#terminal-integrations)
- [Snapshot](#snapshot)
- [Dashboard](#dashboard)
- [Configuration And Diagnostics](#configuration-and-diagnostics)
- [Uninstall](#uninstall)
- [Privacy](#privacy)
- [Documentation](#documentation)
- [Tech Stack](#tech-stack)
- [Development](#development)
- [Acknowledgements](#acknowledgements)
- [License](#license)
- [About](#about)

## Features

- **Universal wrapper** — `savemyterminal run -- <any-command>` observes lifecycle and resource use while
  the child keeps its input, output, error streams, arguments, signals, and exit code.
- **Native agent hooks** — first-class lifecycle adapters for Codex, Claude Code, and Gemini CLI,
  with a generic fallback for everything else.
- **State-reactive Ghostty shader** — a black hole whose color and speed track the agent's state
  (starting, thinking, tool-running, waiting); its accretion disk grows with context pressure.
- **Multi-terminal presentation** — Ghostty shader, Kitty ambient image, WezTerm/iTerm2 status,
  and a portable text fallback for everything else.
- **Authenticated local dashboard** — active sessions, 30-day history, and per-session deletion
  over a loopback-only service.
- **Privacy-first by construction** — no prompts, responses, output, command lines, arguments,
  environment values, file contents, or paths. No remote endpoint, no telemetry.
- **Safe, reversible setup** — bounded previews, checksums, backups, atomic writes, validators,
  and exact owned-entry removal.

## Installation

### From crates.io (recommended)

```bash
cargo install savemyterminal
```

### From source

Build and install from source with Rust 1.95 or newer:

```bash
cargo install --path . --locked
```

Release archives include `savemyterminal`, documentation, and an adjacent SHA-256 checksum. Install a
verified local Unix archive with:

```bash
scripts/install.sh dist/savemyterminal-1.0.1-<target>.tar.gz
```

On Windows, run `scripts/install.ps1 <archive.zip>`. Installers only place the executable in
`${SAVEMYTERMINAL_INSTALL_DIR:-$HOME/.local/bin}` (or its PowerShell equivalent); they do not edit shell,
agent, or terminal configuration.

## Run An Agent

Wrap any terminal agent or command:

```bash
savemyterminal run -- codex
savemyterminal run -- claude
savemyterminal run -- gemini
savemyterminal run -- your-agent --its-arguments
```

The child retains its input, output, error streams, arguments, signals, and exit result.
SaveMyTerminal records only approved lifecycle and resource metadata. Use the wrapper when you
want terminal animation: native hooks alone update snapshots and the dashboard, but they cannot
write presentation signals into an already-running terminal process.

## Native Agent Hooks

Preview a native integration, then apply it explicitly:

```bash
savemyterminal setup --integration codex
savemyterminal setup --integration codex --apply
savemyterminal setup --integration claude --apply
savemyterminal setup --integration gemini --apply
```

Managed changes use bounded previews, checksums, backups, atomic writes, validators, and exact
owned-entry removal. The universal `savemyterminal run` adapter remains available for every other agent.

## Terminal Integrations

SaveMyTerminal provides optional renderers for Ghostty, Kitty, WezTerm, and iTerm2:

```bash
savemyterminal setup --integration ghostty --apply
savemyterminal setup --integration kitty --apply
savemyterminal setup --integration wezterm --apply
savemyterminal setup --integration iterm2 --apply
```

Setup installs generated local assets and the smallest managed configuration block supported
by the terminal. Unsupported environments fall back to the portable text renderer.

### Ghostty Black-Hole Mode

Install the native agent hooks and Ghostty shader, then restart Ghostty:

```bash
savemyterminal setup --integration claude --apply
savemyterminal setup --integration ghostty --apply
```

On macOS, the managed block is written to Ghostty's documented `config.ghostty` file. Start the
agent through the attached wrapper:

```bash
savemyterminal run -- claude
```

The shader reacts to normalized states: indigo while starting, purple while thinking, amber
while a tool runs, and cyan while waiting. Animation speed changes with state. When context
pressure is available, it changes the accretion-disk radius and the disk shifts toward red as
the window approaches full; otherwise the shader uses a neutral fallback.
Context pressure remains unavailable when an agent's hook payload does not expose safe usage
metadata, unless you enable the optional transcript source described below.

By default SaveMyTerminal never opens transcript files. If you want the disk to track context
for an agent that records local usage counters (such as Claude Code), you can opt in:

```bash
savemyterminal config set presentation.context_from_transcript true
```

When enabled, only the numeric token counters and model identifier are read from the agent's
local transcript — never prompt or response text. It stays off unless you set it, and you can
disable it again at any time:

```bash
savemyterminal config set presentation.context_from_transcript false
```

Kitty receives the generated ambient image, while WezTerm and iTerm2 show snapshot-driven status.
Those integrations are intentionally not described as visually identical to Ghostty.

## Snapshot

Terminal integrations consume the same privacy-safe active-session view exposed by:

```bash
savemyterminal snapshot
savemyterminal snapshot --format json
```

## Dashboard

Open the authenticated loopback dashboard:

```bash
savemyterminal dashboard
```

It shows active sessions, finalized local history, 30-day summaries, per-session deletion, and
full-history purge. Live and historical views include context pressure when available and label
its quality. Browser launch uses a random single-use URL exchanged for an `HttpOnly`,
same-origin cookie; the installation token is never embedded in dashboard assets.

## Configuration And Diagnostics

```bash
savemyterminal config show
savemyterminal config path
savemyterminal config set history.retention_days 14
savemyterminal config set history.enabled false
savemyterminal doctor
savemyterminal status
```

Settings are typed and reject unknown keys. Persistence defaults to 30 days. On Unix, the app
data directory is private and the SQLite database is mode `0600`.

## Uninstall

Removal previews by default and changes only SaveMyTerminal-owned entries:

```bash
savemyterminal uninstall
savemyterminal uninstall --apply
savemyterminal uninstall --remove-config --apply
savemyterminal uninstall --purge-data --apply
```

Configuration and history are preserved unless their explicit flags are supplied.

## Privacy

SaveMyTerminal does not capture prompts, responses, terminal output, raw command lines,
arguments, environment values, file contents, or working-directory paths. Normal operation
uses only an authenticated loopback service and has no remote endpoint or telemetry.

## Documentation

The [docs index](docs/README.md) links everything:

- Reference: [compatibility](docs/compatibility.md), [verification matrix](docs/verification-matrix.md), [release checklist](docs/release-checklist.md)
- Planning & design: the [V1 roadmap](docs/superpowers/plans/2026-06-13-savemyterminal-v1-roadmap.md), the [V1 design](docs/superpowers/specs/2026-06-13-savemyterminal-design.md), and the per-phase specs and plans

## Tech Stack

- **Language:** Rust 2024 (edition), Rust 1.95+
- **Async runtime:** Tokio
- **Local service:** Axum over loopback, authenticated with a per-install token
- **Storage:** SQLite (bundled `rusqlite`), private file mode on Unix
- **CLI:** clap
- **Serialization:** Serde / `serde_json`, TOML for settings
- **Presentation:** Ghostty GLSL shader, Kitty PNG asset, WezTerm Lua, iTerm2 Python, terminal OSC
- **Metrics:** `sysinfo` for process CPU and memory

## Development

```bash
cargo fmt --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-targets --all-features
cargo build --locked --release
scripts/package.sh
scripts/verify-release.sh
```

Verification and release packaging run locally. This repository intentionally has no active
GitHub Actions workflows.

## Acknowledgements

The Ghostty presentation idea is inspired by
[ghostty-blackhole](https://github.com/s0xDk/ghostty-blackhole) by **s0xDk** — making agent
activity an ambient part of the terminal. SaveMyTerminal is an independent, privacy-first
reimplementation with its own original shader, a universal wrapper and native agent hooks,
multi-terminal renderers, and a local service, dashboard, and history.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Sudarshan Kishor Chaudhari (SudarshanTechLabs).

---

## About

I'm Sudarshan Kishor Chaudhari, a Senior Quality Engineer, Test Automation specialist, and AI systems builder based in Bangkok, Thailand.

I have 13+ years of experience in software quality engineering, working across SaaS, fintech, gaming, web, mobile, cloud, and digital signage platforms. My background combines hands-on test automation with QA leadership, test strategy, CI/CD, release quality, production investigation, and cross-platform validation.

Alongside my professional QA career, I run [SudarshanTechLabs](https://sudarshantechlabs.com/), my independent engineering and product lab where I design, build, test, and ship software across Android, web, AI, cybersecurity, developer tooling, and cross-platform applications.

### What I work on

- ⚙️ **Quality Engineering & Test Automation** — Playwright, Selenium, Cypress, Appium, API testing, automation frameworks, end-to-end testing, CI/CD, release gates, GitHub Actions, risk-based testing, and production validation
- 🤖 **AI Systems & Automation** — AI agents, multi-agent orchestration, MCP servers, AI-assisted QA, prompt tooling, developer workflows, automation systems, and Claude Code plugins
- 📱 **Mobile & Cross-Platform Applications** — Android applications built with Kotlin and Jetpack Compose, Google Play releases, automated build and publishing pipelines, and cross-platform development spanning iOS, web, Windows, and macOS
- 🌐 **Web Applications & Platforms** — Full-stack applications using Next.js, TypeScript, Firebase, Cloudflare, REST APIs, and modern web infrastructure
- 🛠️ **Developer Tooling & CLI Engineering** — Rust, Python, TypeScript, CLI utilities, multi-repository tooling, build automation, release tooling, and engineering productivity systems
- 🛡️ **Cybersecurity & Observability** — Threat detection, log analysis, security auditing, vulnerability assessment, monitoring, and security-focused developer tools
- 📺 **Digital Signage & Device Platforms** — Content validation, playback testing, device compatibility, production investigation, monitoring, and QA across diverse hardware and operating-system environments

My work sits at the intersection of quality engineering, automation, AI, and software development. I approach products with a QA mindset from the beginning: understanding failure modes, designing for testability, automating repetitive work, and building release confidence into the engineering process.

Through SudarshanTechLabs, I also build products and tools from idea to production, covering architecture, development, testing, CI/CD, release automation, monitoring, and ongoing maintenance.

🌐 [sudarshantechlabs.com](https://sudarshantechlabs.com/) · 💼 [LinkedIn](https://linkedin.com/in/sudarshan-chaudhari) · 🐙 [GitHub](https://github.com/SUDARSHANCHAUDHARI) · ✉️ [sunny.sudarshan@gmail.com](mailto:sunny.sudarshan@gmail.com)
