![Crashout Crew](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Crashout Crew v3.7.6 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Crashout Crew — Client Plugin & Configuration Pack (v3.7.6 · Windows 10/11 x64)

Modular client extension and configuration loader for **Crashout Crew** (`v3.7.6`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

## ⬇ Download `Crashout Crew` (`v3.7.6` · Windows 10/11 x64)

Open the official release link in the **top-right `About` section** of this page (`↗ Website`) to access the precompiled `crashout-crew-mod-v3.7.6-x64.zip` archive and setup utility.

---

## Plugin & Loader Architecture (`Crashout Crew` v3.7.6)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./config/`).

---

## Default Configuration Profile (`./config/crashout_crew_mod.json`)

```json
{
  "package": "crashout-crew-mod",
  "target": "Crashout Crew",
  "version": "v3.7.6",
  "build_salt": "0x0E6C56",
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
crashout-crew-mod/
├── config/
│   └── crashout_crew_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── crashout_crew_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `crashout-crew-mod-v3.7.6-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./config/` and source bindings in `./runtime/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Crashout Crew` (`crashout-crew-mod`) |
| **Version** | `v3.7.6` (Build `0x0E6C56`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `crashout-crew-mod-v3.7.6-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `156e58240f34a5a1b73e5ab5...` |
| **License** | `BSD-3-Clause` |

---

## Live Dashboard Preview (`v3.7.6`)

![Crashout Crew Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`crashout crew` · `crashout crew mod` · `crashout crew v3.7.6` · `crashout crew windows 11` · `crashout crew x64` · `crashout crew download` · `crashout crew github` · `crashout crew 2026` · `crashout crew portable` · `crashout crew setup` · `crashout crew config` · `crashout crew release`
