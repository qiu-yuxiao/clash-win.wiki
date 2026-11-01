# Developer Guide · 开发者手册

## Environment

* Windows 10/11 x64
* Visual Studio 2022 (or Build Tools) with "Desktop development with C++"
* CMake 3.20+

```powershell
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

Run the executable from `.\build\bin\Release\ClashWin.exe`.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | implementation (app, ui, core, enhance, util, monitor, updater…) |
| `include/clashwin/` | public headers, config constants |
| `tests/` | unit tests incl. offscreen pixel assertions |
| `docs/phase1` | Clash Mini frontend/backend census, PRD, clarifications |
| `docs/phase2` | C++20 architecture, task breakdown T01–T26, user rulings |
| `updater/` | client update manifest |
| `third_party/` | vendored dependencies (QuickJS etc.) |

## Conventions

* **One task = one compilable, linkable, smoke-tested commit** (T01–T26 history is the template).
* Tests must pass fully offline — country DB / geosite fixtures are pre-seeded; no network in CI-able tests.
* Pixel-level UI changes require offscreen assertions (see `test_root_layout` and skin tests).
* Port constants for same-machine coexistence with Clash Mini live in `include/clashwin/config/constants.h` — keep them staggered.

## Branches

* `dev` — active line.
* `main` — fast-forwarded mirror of `dev`.

## License

GPL-3.0-only.
