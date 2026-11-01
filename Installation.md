# Installation · 安装与首次使用

## Get Clash Win

1. Download the latest zip from [Releases](https://github.com/qiu-yuxiao/clash-win/releases) (current line: **v0.1.0**).
2. Extract to any folder. Clash Win is **portable** — no installer, no registry writes.
3. Run `ClashWin.exe`.

## First Run

1. Click the **[Gear]** button in the upper right corner.
2. Paste your subscription link or node configuration (19 protocols supported) into the "Subscription Link / Node Config" field.
3. Click **[Import Node Info]** and wait for the node list to activate.
4. That's it — browsers work immediately; Clash Win auto-selects the fastest node.

## Manual Proxy for Other Apps

Most apps follow the system proxy automatically. For apps that don't, set their proxy manually:

| Protocol | Address | Port |
|---|---|---|
| SOCKS5 | `127.0.0.1` | `10812` |
| HTTP | `127.0.0.1` | `10813` |

> These ports deliberately differ from Clash Mini's `10801` / `10802` / `10803` so both clients can coexist. See [Relationship with Clash Mini](Relationship-with-Clash-Mini) for the full port map.

## Mini-Monitoring Mode

Drag the window to its minimum size and Clash Win turns into a compact traffic meter on your desktop. Restore at any time by dragging it back.
