# Editor installation and first launch

**English** · [Türkçe](Editor-Kurulum) · [Languages / Diller](Home)

> **Scope:** JSON API Forge 0.5.1 · **Source review:** 17 September 2026 · **Language:** English

JSON API Forge Editor is a native C++20/Qt 6 desktop application. Code, Visual and Graph modes work on the same Forge project documents. Launching the Editor does not start a Forge server. Local documents can be edited offline; remote work requires a separate runtime.

## Choose a package

| System | Architecture | Portable | Installer |
|---|---|---|---|
| Windows | x64 / ARM64 | `.zip` | `-setup.exe` |
| Linux | x64 / ARM64 | `.zip` | `-setup.run` |
| macOS | Intel x64 / Apple Silicon ARM64 | `.zip` | `-setup.dmg` |

The official v0.5.1 release lists ZIP and installer assets for all six targets. A source archive is different from a compiled desktop ZIP. The Linux server's musl/glibc matrix does not transfer directly to the Editor; evaluate its Qt and host dependencies separately.

Keep portable packages intact: the executable needs accompanying Qt plugins, platform libraries, launcher and notices. Installers include maintenance/uninstallation tooling and platform shortcuts. A compiled package is not necessarily digitally signed or notarized.

Linux `.run` files may need executable permission. The default per-user destination is `~/Applications/JSON API Forge Editor`. Do not replace system libraries with arbitrary bundled files.

## First local workspace

1. Select `File → Open local workspace…`.
2. Open a Forge deployment root, its `app/` directory or one project directory.
3. Select `app.json` or a `config/*.json` document.
4. Choose the mode appropriate for that document type.
5. Save, then run `forge validate` in the server environment.

Local save uses atomic file replacement. Editor structural checks do not cover every merged-project/runtime rule. Remote saving adds more extensive server-side staging validation.

## Settings and shortcuts

The reviewed UI uses **`Settings → Network and editor settings…`**. The older `Edit → Settings` path in EDITOR.md does not match this commit.

| Action | Shortcut |
|---|---|
| Open local workspace | Ctrl+O (platform standard) |
| Save | Ctrl+S (platform standard) |
| Connect to server | Ctrl+Shift+C |
| Validate project | Ctrl+Shift+V |
| Create project | Ctrl+Shift+N |
| New from template | Ctrl+Alt+N |
| New operation graph | Ctrl+Shift+G |
| Code / Visual / Graph | Ctrl+1 / Ctrl+2 / Ctrl+3 |
| Team workspace | Ctrl+4 |

Qt can adapt platform-standard shortcuts on macOS. UI labels in the reviewed source are English; the Wiki retains the actual menu names.

Preferences cover network timeouts, safe GET retries, JSON size, server history, layout, discard confirmation, right-button panning and zoom sensitivity. Passwords/sessions are not persisted in settings. See the [complete defaults](EN-Reference-Editor).


## Sources and verification

This page describes the behavior at the pinned commits below. Recheck these contracts when upgrading.

- [`Editor/EDITOR.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/a4b3bff9120442533da957621684f34a65fcf15a/EDITOR.md)
- [`Editor/editor/src/MainWindow.cpp`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/a4b3bff9120442533da957621684f34a65fcf15a/editor/src/MainWindow.cpp)
- [`Editor/editor/src/EditorSettings.hpp`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/a4b3bff9120442533da957621684f34a65fcf15a/editor/src/EditorSettings.hpp)
- [`Editor/.github/workflows/editor-build.yml`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/a4b3bff9120442533da957621684f34a65fcf15a/.github/workflows/editor-build.yml)

---

[English home](EN-Home) · [All English pages](EN-Contents) · [Version maintenance](EN-Wiki-Maintenance)
