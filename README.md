![MX Bikes](./assets/hero.svg)

### [**📘 MX Bikes (v3.3.4) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# MX Bikes — Campaign Save Manager & Hotkey Suite (v3.3.4 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **MX Bikes** (`v3.3.4`).

> **🔗 Release Distribution (`v3.3.4`):** The verified Windows 10/11 (x64) package (`mx-bikes-win64-v3.3.4-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `mx-bikes-win64-v3.3.4-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./config/` and source bindings in `./core/`.

---

## Configuration & Save Modules (`MX Bikes` v3.3.4)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./config/` |

---

## Default Configuration Profile (`./config/mx_bikes_win64.json`)

```json
{
  "package": "mx-bikes-win64",
  "target": "MX Bikes",
  "version": "v3.3.4",
  "build_salt": "0xB381B8",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
mx-bikes-win64/
├── config/
│   └── mx_bikes_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── mx_bikes_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `MX Bikes` (`mx-bikes-win64`) |
| **Version** | `v3.3.4` (Build `0xB381B8`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `mx-bikes-win64-v3.3.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `501b4df945fd1332d96cd546...` |
| **License** | `Apache-2.0` |

---

## Runtime Interface & Telemetry (`v3.3.4`)

![MX Bikes Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`mx bikes` · `mx bikes trainer` · `mx bikes v3.3.4` · `mx bikes windows 11` · `mx bikes x64` · `mx bikes download` · `mx bikes github` · `mx bikes 2026` · `mx bikes portable` · `mx bikes setup` · `mx bikes config` · `mx bikes release`
