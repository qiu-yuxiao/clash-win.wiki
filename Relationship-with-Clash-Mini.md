# Relationship with Clash Mini · 与 Clash Mini 的关系

**Clash Win is the Windows-native C++ rewrite of [Clash Mini](https://github.com/qiu-yuxiao/clash-mini).**

## What "rewrite" means here

* **Feature-aligned (功能对齐)**: user-visible behavior matches Clash Mini 1:1 — layout is pixel-checked against Mini, workflows (subscription import, auto-switch, rule updates, mini-monitor, six skins, right-click routing) are all reproduced.
* **Implementation-independent (实现独立)**: zero shared code with Mini's Tauri/Rust/TypeScript stack. Clash Win is pure C++20 with Win32 + Direct2D, written from scratch.
* **Not an official replacement (非官方替代)**: Clash Mini continues on its own track. Clash Win does not supersede it.
* **Not an upstream fork (非上游分支)**: Clash Win is a separate repository, not a branch of `clash-mini`.
* **Independent versioning (版本独立)**: Clash Win versions from **0.1.0**; it does not track Mini's 3.x numbers.

## Coexistence on the same machine (同机共存)

Clash Win is explicitly designed to run alongside Clash Mini on one Windows machine:

| Resource | Clash Mini | Clash Win |
|---|---|---|
| Mixed proxy | `10801` | `10811` |
| SOCKS proxy | `10802` | `10812` |
| HTTP proxy | `10803` | `10813` |
| HTTP guard | — | `10814` |
| External controller | `9098` | `9108` |
| Single-instance / PAC | `33335` (Release) / `33336` (Dev) | `33337` |
| Core service | `clash_verge_service` | **shared** (same service, no double install) |
| Data directory | Mini's home | separate home |

**The one rule**: do not enable **TUN mode** or **system proxy** on both clients simultaneously — keep exactly one active proxy path.

## Lineage

Clash Mini is itself a derivative of [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev). Clash Win aligns with Mini's features and honors the same upstream lineage. License: GPL-3.0-only.
