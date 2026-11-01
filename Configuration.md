# Configuration · 配置指南

All settings live in the **Settings Drawer** — click the gear icon in the title bar. The drawer has five cards.

## Takeover (接管模式)
Choose how traffic is captured:
* **System Proxy** — standard proxy for browsers and well-behaved apps.
* **TUN Mode** — virtual network adapter that captures *all* traffic (games, terminals, apps that ignore proxy settings). Heavier; enable only when needed.
* The mode switch restarts the core automatically; a failed switch safely rolls back to the previous mode.

## Routing (路由)
* Rule / Fallback settings and clash_mode selection.
* **Right-click routing** (maximized window): right-click any domain in the connection list to force Direct / Proxy / Reject with highest priority.

## Basic (基础)
* **Allow LAN** and **IPv6** toggles.
* Mixed/SOCKS/HTTP port configuration (validated 1024–65535).

## Theme (主题)
* **Six skins**, each with light and dark variants, plus a **Depth** and **Vibrancy** slider pair — identical visual system to Clash Mini's 3D bevel style, rendered natively in Direct2D.
* Preferences persist across restarts.

## Language (语言)
* 13+ UI languages, hot-switchable, fallback to 简体中文.

## Subscriptions
* Import from URL or local file; auto-update on schedule (default every 1440 minutes) with retry on failure.
* Reorder, rename, and switch profiles from the drawer; switching triggers a silent speed test.

## Tray & Lightweight Mode
* Tray icon shows three states; double-click to restore.
* **Lightweight mode** unloads the UI when idle to keep memory at its minimum.
* Deep links: `clash://` URLs can import subscriptions directly.
