# Windhawk 2.0 CLI and Runtime Research

Observed on `windhawk-cli 2.0.0-beta.1` and `C:\Program Files\Windhawk\command-line.txt` (plus `windhawk.ini`).

## Executables and App Root

- `windhawk.exe`: main app/daemon controller.
  - `-tray-only`: start without opening main UI window.
  - `-exit [-wait]`: shut down running Windhawk instance (`-wait` blocks until terminated).
  - `-restart [-tray-only]`: restart Windhawk.
  - `-safe-mode`: start Windhawk without loading any mods (crash recovery).
- `windhawk-cli.exe`: headless CLI driving `windhawk-core.dll` for scripting, CI, and agent loops.
  - Global flags on every command: `--app-root <path>` (directory with `windhawk.ini`), `--json` (machine-readable stdout), `--yes` (skip destructive confirmations), `--quiet` (suppress non-essential stderr), `--arch <auto|x64|arm64|all>`.
- Installed `windhawk.ini` layout (`Portable=0`): `CompilerPath=Compiler`, `EnginePath=Engine\2.0.0_1`, `UIPath=UI`, `AppDataPath=%ProgramData%\Windhawk`, `RegistryKey=HKLM\SOFTWARE\Windhawk`.
- Dedicated tool mod hosts beside `windhawk.exe`: `windhawk-mod.exe`, `windhawk-mod-uiaccess.exe`, `windhawk-mod-elevated.exe`.

## CLI Command Surface (`windhawk-cli.exe`)

### `source`
- `source meta [--strict] <file>`: extracts metadata from `.wh.cpp`. `--strict` also validates the settings block and rejects forward-compatibility escapes (`@_`, `$_`, unknown/inapplicable `$format`, or defaults mismatching `$format`).

### `mod`
- `mod install [OPTIONS] [id] [version]`
  - Local file loop: `mod install --file <path|-> [id] --strict --pch-folder <dir> --json`
  - `--disabled`: install disabled; `--no-precompiled`: force local compile for repo installs; `--replace`: replace `<id>` <-> `external@<id>` keeping config/settings/storage.
  - `--pch-folder <path>`: requires `windhawk_pch.h` in folder; builds stale per-target `.pch` there and reuses it across compiles (requires `--file`).
- `mod compile <id>`: recompile installed mod from stored source.
- `mod list [--enabled|--disabled] [--update-available] [--json]`
- `mod show <id> [--json]`: metadata, README, initial settings.
- `mod enable <id>` / `mod disable <id>` / `mod remove <id> --yes` / `mod update <id> [--disabled] [--no-precompiled]`
- `mod config get <id> [field]` / `mod config set <id> <field> [values]...` (variadic for arrays).
- `mod settings get <id> [key]` / `mod settings set <id> <key=value>...` (atomic batch validation against declared settings) / `mod settings write <id> [path|-] [--dry-run]` / `mod settings defaults <id>` / `mod settings options <id>` (`$dynamicSelect` options).
- `mod user-config status|enable|disable|delete <id> [--yes]`.

### `app`, `repo`, `data`, `update`
- `app settings get [key]` / `app settings set <key> <value> [--confirm-app-restart]` (dotted keys e.g. `engine.injectIntoGames`; comma-separated lists, `""` to clear).
- `app capture-hotkey`: captures next key combination in `$format: hotkey` format (`ctrl+alt+84`).
- `repo list [--with-installed] [--external|--no-external]` / `repo versions <id>` / `repo show <id> [version]`.
- `data export [--out <path|->] [--force] [--offline] [--mods <scope>]` / `data inspect <path|->` / `data import <path|-> [--on-conflict overwrite|skip] [--offline] [--confirm-app-restart]`.
- `update status` / `update run --yes`.
