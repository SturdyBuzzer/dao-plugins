# Mod Organizer 2 Plugins for Dragon Age: Origins

> A suite of advanced plugins that bring full Mod Organizer 2 (MO2) virtualization to *Dragon Age: Origins (DAO)*, fixing long-standing limitations, and incorporating the best community tools into the MO2 environment.

---

# DAO Mod Organizer 2 Plugins

## Table of Contents

1. [Main Features](#main-features)
2. [Extra Tools](#extra-tools)
3. [Installation](#installation)

---

## Main Features

### Full Virtualization of the Dragon Age User Folder

* The *entire* **DAO** user folder at
  `%UserProfile%\Documents\Bioware\Dragon Age` is now included in MO2’s virtualization.
* Previously this was limited to `packages\core\override`.
* Now **any** file (Settings, AddIns, Offers, etc.) can be overridden.
* Makes full use of Mod Organizer’s mod priority and conflict detection systems.

### Full Install Support for DAO Mod Types

* Automatically detects and installs **.dazip** packages.
* Supports **.override** packages (the ones built from [DAO-Modmanager](https://www.nexusmods.com/dragonage/mods/277)).
* Triggers any `OverrideConfig.xml` install scripts included with `.override` packages.
* Auto-sorting and management for Overrides, Docs, Binaries, etc.
* Warns of duplicates in mods override dir

### FOMOD script framework

* Allows to add FOMOD scripts for certain nexus mods
* On download, it unpackages mod, injects FOMOD script, and repackages mod.
* So far includes scripts for:
* `Dain's Fixes`
* `Improved Atmosphere`

### Dynamic `Addins.xml` and `Offers.xml` Generation

*(Settings → Plugins → Dragon Age Origins Support Plugin → `build_addins_offers_xml`)*

* On **game launch**, the plugin detects all installed **DLC** and `.dazip` mods currently active.
* Generates new `Addins.xml` and `Offers.xml` files in the MO2 `%BASE_DIR%/Overwrite` directory.
* Files are fully removed when the game stops.
* Original files in the user directory remain untouched.
* No more worrying about mods and DLC not being loaded into the game!

### Dynamic `Chargenmorphcfg.xml` Generation

*(Settings → Plugins → Dragon Age Origins Support Plugin → `build_chargenmorphcfg_xml`)*

* On **game launch**, detects all installed cosmetic/chargen mods (Hair, Eyes, Beard, etc.).
* Generates a new `Chargenmorphcfg.xml` in the MO2 `%BASE_DIR%/Overwrite` directory.
* Competing `Chargenmorphcfg.xml` files are temporarily hidden.
* Restored when the game stops.
* No more manual consolidation of chargenmorph files!
* Ensures all cosmetic mods show up in character creation.

### Auto-Deploy Mod Added Binaries/Executables

*(Settings → Plugins → Dragon Age Origins Support Plugin → `deploy_bin_ship`)*

* `bin_ship` is now a special sub-folder in your mods.
* On launch, the plugin deploys any files in `%Mods_Path%\<mod name>\bin_ship` into the game’s `%GAME_DIR%\bin_ship`.
* Useful for DXVK, DAFix, script extenders, etc.
* Restores the `bin_ship` directory when the game stops.
* Warning: The Rootbuilder plugin is **Not Compatible** (and not neccessary) with this feature.

### Configurable Override Modes

*(Settings → Plugins → Dragon Age Origins Support Plugin → `flatten_override`)*
*(Settings → Plugins → Dragon Age Origins Support Plugin → `bucket_mode`)*

1. **Old-school (default):**

   * Keeps `packages\core\override` directory structure intact.
   * Manual conflict resolution by alphabetical order (e.g., `zzz_myFavoritemod...`).
   * For those who like it the *old fashioned* way.

2. **Flatten Override:**

   * Auto flattens all sub-directories in `packages\core\override`.
   * Select your desired override files at the install mods dialog then click "ok" to auto-flatten.
   * Enables full conflict detection and priority handling via MO2.
   * Optional "bucket" mode to split files into subfolders based on file extension.

### Save Game Management

* Extends MO2’s **profile-specific save games** to DAO saves.
* View DAO savegame metadata in MO2’s Saves tab.

### Settings file Management

* Extends MO2’s **profile-specific Game INI** to DAO config files.
* View DAO configs in MO2’s INI Editor.

---

## Extra Tools

*(Accessible from MO2’s **Tools** drop-down → puzzle piece icon)*

### DAODLCManager

*(Tools → Dragon Age: Origins – DLC Manager)*

1. **Download and Install Official DLC**

   * Detects currently installed DLC.
   * Lets you select, download, and install official DAO DLC.
   * Handles downloading, validation, and installation with proper metadata.
   * Archives stored in `%BASE_DIR%\plugins\dao_plugins\dlc_archive`.
   * Configurable option to delete archives after install.
     *(Settings → Plugins → Dragon Age: Origins – DLC Manager → `delete_archives`)*

2. **Manage DLC Install Location**

   * Choose where to store DLC files:

     * Game Directory
     * Data Directory (`%UserProfile%\Documents\Bioware\Dragon Age`)
     * Mods Directory
   * Selecting *Mods Directory* converts DLC into standalone MO2 mods for more control.
   * Enable/disable DLC like any other MO2 mod.
   * Easily revertible back to Game/Data directories.

3. **Fix DLC Item Transfer to Awakening**

   * Patches DLC items so they appear in the Awakening expansion.
   * Scans installed DLC and extracts only required files.
   * Creates a toggleable MO2 mod for the patch.
   * *Note: Items may require further modding for proper behavior.*

---

### DAOConflictChecker

*(Tools → Dragon Age: Origins – Conflict Checker)*

* Scans MO2’s virtual directory for file-name conflicts.
* Also checks inside Bioware’s `.erf` archives.
* Displays results in a **separate window** for reference while adjusting load order.
* Auto-refreshes after changes for **real-time conflict resolution**.
* Option to show full or relative paths.
* Option to show only conflicts in override directory.
* Paths can be copied to clipboard.
* Filterable columns
* Can select specific mods to ignore
* Customizable font size.
  *(Settings → Plugins → Dragon Age: Origins – Conflict Checker → `font_point_size`)*
* Context menu options:

  * Collapse All
  * Copy Path
  * Expand All
  * Ignore Mod
  * Refresh
  * Toggle Full Paths
  * Toggle Override Only

---

## Installation

1. Install **Dragon Age: Origins**

   * Follow [Step 00 and Step 01](https://www.nexusmods.com/dragonage/mods/5610).
2. Run the game once to create the `%UserProfile%\Documents\Bioware\Dragon Age` directory.
3. Download the latest [Mod Organizer 2](https://github.com/ModOrganizer2/modorganizer/releases) (e.g. `Mod.Organizer-2.5.2.7z`) and extract it.
4. Download the latest **DAO Mod Organizer 2 Plugins** (from Nexus or [GitHub releases](https://github.com/SturdyBuzzer/dao-plugins/releases)).
5. Extract the `.zip` into your MO2 `%BASE_DIR%/plugins` directory.

   * *Optional:* create a `game` directory inside `%BASE_DIR%` and copy your DAO install files there.
     (See [Wabbajack docs](https://wiki.wabbajack.org/modlist_author_documentation/Keeping%20the%20Game%20Folder%20clean.html#stock-game) for more info.)
6. Start `ModOrganizer.exe` and create a portable instance.
7. Point the instance to your **Dragon Age: Origins** install directory (where `DAOriginsLauncher.exe` is located).

---

## 🧪 Developer Setup

### Prerequisites

* [Git](https://git-scm.com/downloads)
* [Mod Organizer 2](https://github.com/ModOrganizer2/modorganizer/releases) 2.5.2+ (extracted, with a portable instance created)
* [Python](https://www.python.org/downloads/) 3.12+ (MO2 bundles 3.12, so 3.12 is recommended)
* [pipx](https://pipx.pypa.io/) and [Poetry](https://python-poetry.org/) 2.x

> The `.venv` is only used for editing, linting and type-checking (`mobase` and `PyQt6` stubs).
> At runtime, MO2 uses its own bundled Python.

### 1. Install Python, pipx and Poetry (once per machine)

```powershell
winget install Python.Python.3.12
pip install --user pipx
python -m pipx ensurepath
```

**Close and reopen VSCode / your terminal** (a new tab is not enough) so the updated `PATH` is picked up, then:

```powershell
pipx install poetry
poetry --version
```

> If several Python versions are installed, add `--python <path-to-python3.12>` to `pipx install`
> (e.g. `--python (py -3.12 -c "import sys;print(sys.executable)")` in PowerShell).

### 2. Clone the repo into MO2's `plugins` folder

The `plugins` folder is never empty, so `git clone` into it will fail. Initialise the repo in place instead.
The `.gitignore` is a whitelist, so MO2's own plugin files stay untracked.

```powershell
cd <MO2 install>\plugins
git init
git remote add origin https://github.com/SturdyBuzzer/dao-plugins.git
git fetch origin
git checkout -t origin/main
```

### 3. Create the virtual environment

From the repo root (`<MO2 install>\plugins`):

```powershell
poetry config virtualenvs.in-project true --local
poetry env use 3.12
poetry install
```

This creates `.venv` inside the repo and installs the runtime and dev dependencies from `pyproject.toml`.

### 4. Select the interpreter in VSCode

1. Open the repo folder in VSCode.
2. `Ctrl+Shift+P` → **Python: Select Interpreter** → choose `.venv\Scripts\python.exe`.

### 5. Format and lint

```powershell
poetry run poe format   # ruff import sorting + formatting
poetry run poe lint     # ruff, ruff format --check, pyright (strict)
```

Ruff and Pyright are scoped in `pyproject.toml` to this project's own code (`dao_plugins`, `basic_games\games\dao_game` and `basic_games\games\game_dao.py`), so MO2's bundled and vendored files are left alone.

### Building a release zip

```powershell
cd dao_tools
.\DEPLOY.BAT
```

The archive is written to `dao_release\`. The GitHub Actions workflow does the same on every push to `main`.

---

## 📁 File Structure

```
├── basic_games
│   └── games
│       ├── dao_game/
│       │   └── *.py
│       └── game_dao.py
├── dao_plugins/
│   └── *.py
├── dao_tools/
│   └── DEPLOY.BAT
├── .gitignore
├── pyproject.toml
├── README.md
```
