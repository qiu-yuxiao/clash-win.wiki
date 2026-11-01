# FAQ · 常见问题

**Q: Can Clash Win and Clash Mini run on the same machine?**
A: Yes — they are designed to coexist. All ports are staggered (Clash Win mixed/SOCKS/HTTP `10811`/`10812`/`10813` + guard `10814` vs Mini's `10801`/`10802`/`10803`; controller `9108` vs `9098`; single-instance/PAC `33337` vs `33335`/`33336`) and both share the same `clash_verge_service` Windows service. **The one rule: do not enable TUN mode or system proxy on both at the same time.** Run exactly one active proxy path.

**Q: Is Clash Win a replacement for Clash Mini?**
A: No. It is a sibling native rewrite by the same author. Clash Mini remains the primary line with its own 3.x version track; Clash Win versions independently from **0.1.0**. See [Relationship with Clash Mini](Relationship-with-Clash-Mini).

**Q: Where does Clash Win keep its data?**
A: Under its own application home directory (separate from Clash Mini's), including `profiles/`, `icons/`, `logs/`. Open the log folder from the gear menu in the title bar.

**Q: Why is my node showing a timeout / high delay?**
A: Use the TEST button to re-measure. Auto-switch avoids failed nodes on its own. Delays are color-coded in five tiers (fast → timeout).

**Q: TUN mode won't start?**
A: TUN requires the `clash_verge_service` Windows service (its binary/installer file is named `clash-verge-service`). If both Clash Win and Clash Mini tried to install/manage the service, let one client own it — they share the same service, no double install needed.

**Q: How do I update Clash Win?**
A: The built-in updater checks the client update manifest; kernel (mihomo) hot-update is supported separately from the client update.

**Q: Does it need WebView2 / .NET / Visual C++ Redistributable?**
A: No web engine is required. Clash Win is a single native executable (standard MSVC runtime applies).
