[![PtyXL Banner](https://ptyxl.com/og-image.png)](https://ptyxl.com)

# PtyXL

**Local-first SSH, SFTP, and Serial terminal client for infrastructure engineers.**  
Your keys, configs, and sessions never leave your machine.

---

## What is PtyXL?

PtyXL is a desktop terminal client built for engineers who work with real infrastructure - servers, network devices, legacy serial equipment, and air-gapped environments. It handles SSH, SFTP, and Serial/COM in one place, with no cloud sync, no telemetry, and no third-party servers involved in your workflow.

Built with Tauri and Rust. Available on Windows, macOS, and Linux.

→ **[ptyxl.com](https://ptyxl.com)** · [Download](https://ptyxl.com/download) · [Docs](https://ptyxl.com/docs) · [Changelog](https://ptyxl.com/changelog)

---

## Core features

**Local-first security**  
SSH keys, passwords, and session configs are stored in an encrypted local Vault. Nothing is uploaded. PtyXL works fully offline and is compatible with air-gapped networks and strict compliance environments.

**SSH Multiplayer**  
Share a live terminal session with a teammate over pure P2P - no relay servers, no screen sharing. The host controls read-only or read-write access per guest. Built for pair debugging production issues in real time.

**Session Recording**  
Record terminal sessions in asciinema v2 format, stored encrypted in your local Vault. Replay any session for postmortems, onboarding, or compliance audits - nothing leaves the machine.

**Local AI Copilot**  
Session-aware AI with full terminal and SFTP context. Run Ollama models locally or connect OpenAI. Your infrastructure secrets stay on your machine.

**Visual Provision Builder** *(New in v0.5.8)*
Automate servers visually by connecting tiles instead of writing shell scripts. Build execution pipelines with package management, file transfers, service controls, and firewalls—running entirely local and secure via SSH.

**High-density multi-grid layout**  
Manage multiple persistent connections simultaneously in a single window. Designed for engineers who live in the terminal.

**Serial/RFC2217 support** *(coming soon)*  
Native Serial/COM port access and RFC2217 (Serial-over-Ethernet) for industrial setups, legacy devices, and network equipment - no virtual serial bridges required.

---

## Repositories

| Repository | Description |
|---|---|
| [releases](https://github.com/PtyXL/releases) | Stable releases, changelogs, and bug reports |

The core application is closed source. Security-related documentation and audit reports will be published at [ptyxl.com/security](https://ptyxl.com/security).

---

## Pricing

| Plan | Price |
|---|---|
| Free | Forever — unlimited SSH/SFTP sessions |
| Pro | Coming soon — collaboration and safety tools |
| Team | Coming soon — shared infrastructure for teams |

→ [See full pricing](https://ptyxl.com/pricing)

---

## Get involved

- **Bug reports and feature requests** → [releases/issues](https://github.com/PtyXL/releases/issues)
- **Community** → [ptyxl.com/community](https://ptyxl.com/community)
- **RoadMap** → [roadmap](https://github.com/orgs/PtyXL/projects/1/views/1)
- **Security disclosures** → hi@ptyxl.com

---

[ptyxl.com](https://ptyxl.com) · [@eonixpl](https://x.com/eonixpl) · [discord](https://discord.gg/fsvUQRT968)
