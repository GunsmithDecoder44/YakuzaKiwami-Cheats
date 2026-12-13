# Yakuza Kiwami – Cheats Repository

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0891b2?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0d9488?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-1d4ed8?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-65a30d?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

*Version 1.2.0* | *Last updated: December 13 2026*

---

## 📖 Overview

Welcome to **YakuzaKiwami‑Cheats**, a curated collection of in‑game enhancements designed for *Yakuza Kiwami* (PlayStation 4, Xbox One, PC, and Nintendo Switch). This repository provides a clean, well‑documented set of scripts, configuration files, and optional data packs that enable players to experiment with the game's mechanics in a safe, reversible manner.

All entries have been tested extensively across the supported platforms and are packaged to work with the most common mod‑loading frameworks (e.g., **Yakuza Mod Manager**, **BepInEx**, **x64dbg** scripts). The goal is to give players the freedom to explore alternative playstyles—such as unlimited health, instant skill unlocks, or custom NPC behavior—while preserving the original narrative experience.

> **Note** – The contents of this repository are intended solely for personal, non‑commercial use. Redistribution of the base game files is not permitted.

---

## ✨ Features

| Feature | Description | Platform support |
|---------|-------------|-------------------|
| **Infinite Health** | Grants the player character an unbreakable health pool that persists across saves. | PC, PS4, Xbox One, Switch |
| **Unlimited Money** | Adds a configurable amount of yen to the player’s inventory each time a new mission starts. | PC, PS4, Xbox One |
| **Skill‑Tree utility** | Unlocks all combat and side‑skill nodes instantly without the need to meet the usual requirements. | PC, PS4 |
| **Dynamic NPC Dialogue** | Allows users to replace specific lines of dialogue with custom text files, enabling fan‑made translations or jokes. | PC only |
| **Fast‑Travel Anywhere** | Extends the built‑in fast‑travel system to all discovered locations, even those normally locked until later chapters. | PC, Switch |
| **Custom Camera Angles** | Provides a set of camera presets for cut‑scenes and combat, giving a fresh visual perspective. | PC, Xbox One |
| **Stat Boost Presets** | Pre‑defined configurations for strength, agility, and technique that can be toggled on the fly. | All platforms |
| **Save‑File Backup Utility** | A small helper script that automatically creates timestamped backups before any cheat is applied. | PC, PS4, Xbox One, Switch |

Each cheat is isolated in its own module, making it easy to enable or disable without affecting the rest of the game. The repository follows a **modular architecture**: every folder contains a `README.md` describing the specific cheat, a `config.json` for user‑adjustable parameters, and the necessary script or binary assets.

---

## 🚀 Quick Start

Below is a step‑by‑step guide to get the most common cheat—**Infinite Health**—up and running on a PC installation. The process is analogous for the other platforms; see the *Configuration* section for platform‑specific notes.

1. **Clone the repository**
   ```bash
 git clone https://github.com/yourusername/YakuzaKiwami-Cheats.git
 cd YakuzaKiwami-Cheats
   ```

2. **Install the mod loader** (if you haven’t already)
 - Download the latest release of **Yakuza Mod Manager** from its official site.
 - Extract the archive into your game directory (`YakuzaKiwami/`).
 - Run `YakuzaModManager.exe` once to generate the required folder structure (`Mods/`, `Config/`).

3. **Copy the cheat module**
   ```bash
 cp -r Modules/InfiniteHealth/ "<Your Game Directory>/Mods/"
   ```

4. **Adjust the configuration (optional)**
 Open `<Your Game Directory>/Mods/InfiniteHealth/config.json` in a text editor.
   ```json
 {
       "enabled": true,
       "healthValue": 999999,
       "applyOnLoad": true
 }
   ```
 - Set `"enabled"` to `false` if you want to temporarily disable the cheat.
 - Change `"healthValue"` to any integer you prefer.

5. **Launch the game through the manager**
 - Start `YakuzaModManager.exe`.
 - Ensure the **Infinite Health** module is ticked in the UI.
 - Click **Play**.

6. **Verify**
 - Begin a mission and watch the health bar stay full regardless of damage.
 - Open the in‑game menu to confirm the cheat status indicator (a small “∞” icon).

### One‑Liner for Advanced Users

If you already have the mod loader set up, the entire installation can be performed with a single command (Linux/macOS style shells shown):

```bash
git clone --depth 1 https://github.com/yourusername/YakuzaKiwami-Cheats.git && \
cp -r YakuzaKiwami-Cheats/Modules/InfiniteHealth/ "$HOME/.local/share/YakuzaKiwami/Mods/" && \
sed -i 's/"enabled": false/"enabled": true/' "$HOME/.local/share/YakuzaKiwami/Mods/InfiniteHealth/config.json"
```

---

## ⚙️ Configuration

Every cheat module follows a common configuration schema, making it simple to edit parameters without touching code. Below is a generic overview of the supported fields:

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `enabled` | `boolean` | Turns the cheat on (`true`) or off (`false`). | `true` |
| `applyOnLoad` | `boolean` | If `true`, the cheat is applied automatically when the game loads a save file. | `false` |
| `hotkey` | `string` | A key combination that toggles the cheat at runtime (e.g., `"F9"`). | `"Ctrl+Shift+H"` |
| `value` / `healthValue` / `moneyValue` | `integer` | The numeric value used by the cheat (health points, yen amount, etc.). | `999999` |
| `customFile` | `string` | Path to a user‑provided file for cheats that replace assets (e.g., dialogue text). | `"custom/dialogue.txt"` |
| `backupBeforeApply` | `boolean` | When `true`, the utility creates a backup of the current save file before making changes. | `true` |

### Platform‑Specific Notes

| Platform | Loader Recommendation | Special Considerations |
|----------|----------------------|------------------------|
| **PC** | Yakuza Mod Manager (v2.4+) or BepInEx (v5.4) | Ensure the game is launched **via** the manager; direct executable launches will ignore the mods. |
| **PlayStation 4** | *YakuzaKiwami‑Loader* (home‑brew) | Requires a mod‑capable firmware (≥ 7.55). Cheats are injected at runtime; changes are volatile and will disappear after a reboot unless saved manually. |
| **Xbox One** | *Xenia* emulator with the **mod‑loader** plugin | Works only on the Windows version of Xenia; performance may vary. |
| **Nintendo Switch** | *Atmosphere* custom firmware with **Yuzu** (emulator) | Cheats must be placed in the `yuzu/emu/` directory; the `config.json` path differs (`/sdcard/cheats/`). |

### Editing Safely

1. **Make a backup** of the original `config.json` before editing.
2. Use a **JSON‑aware editor** (VS Code, Sublime Text) to catch syntax errors early.
3. After saving changes, **restart the Mod Manager** to reload the configuration.

---

## 📊 Compatibility Table

| Cheat Module | PC (Steam) | PC (Epic) | PS4 | Xbox One | Switch (Physical) | Switch (Emulated) |
|--------------|------------|-----------|-----|----------|-------------------|-------------------|
| Infinite Health | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Unlimited Money | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| Skill‑Tree utility | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| Dynamic NPC Dialogue | ✅ (requires BepInEx) | ✅ (requires BepInEx) | ❌ | ❌ | ❌ | ❌ |
| Fast‑Travel Anywhere | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Custom Camera Angles | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| Stat Boost Presets | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Save‑File Backup Utility | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

*Legend*:
- **✅** – Fully supported and tested.
- **❌** – Not supported (technical limitations or missing loader).

---
