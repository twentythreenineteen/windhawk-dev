# Agentic CLI Loop (`windhawk-cli.exe`)

Windhawk 2.0 ships `windhawk-cli.exe` (verified on `2.0.0-beta.1`) alongside `windhawk.exe` for headless compilation, validation, configuration, and automation.

## Core Loop: Validate -> Compile/Install -> Configure -> Verify

### 1. Pre-flight metadata and settings validation
Validate `.wh.cpp` syntax for metadata and settings before invoking the compiler:

```powershell
$cli = "C:\Program Files\Windhawk\windhawk-cli.exe"
& $cli source meta --strict .\my-mod.wh.cpp --json
```

- `--strict` validates the `WindhawkModSettings` YAML block too and rejects forward-compatibility escapes (`@_`, `$_`, unknown or inapplicable `$format`, or defaults that disagree with `$format`).
- Omit `--strict` when inspecting a source that intentionally uses forward-compatibility keys.

### 2. Local compile and install (with PCH acceleration)
Compile and install from a local file without touching the online repository:

```powershell
# Optional one-time PCH seed folder containing windhawk_pch.h
& $cli mod install --file .\my-mod.wh.cpp --strict --pch-folder .\pch-cache --json
```

Key flags on `mod install`:
- `--file <path|->`: reads local source (`-` for stdin) and always compiles locally. Passing `[id]` after options sanity-checks that it matches `@id` (bare or `local@<id>`).
- `--pch-folder <path>`: requires `windhawk_pch.h` inside the folder; builds per-target `.pch` files when stale and reuses them across compiles, cutting rebuild times on Windows/WinRT-heavy mods.
- `--disabled`: installs in disabled state (default is enabled) so you can configure settings or attach a debugger before injection.
- `--arch <auto|x64|arm64|all>`: overrides OS architecture detection (`all` builds x86, x64, and arm64 without common-process x64 skipping).
- `--app-root <path>`: targets an isolated portable Windhawk directory (the directory containing `windhawk.ini`) instead of the system installation.

To recompile an already-installed mod from its stored source:

```powershell
& $cli mod compile <mod-id> --json
```

### 3. Manage state, config, and runtime settings
Inspect and mutate mod state headlessly with JSON output:

```powershell
& $cli mod list --json
& $cli mod show <mod-id> --json
& $cli mod enable <mod-id>
& $cli mod disable <mod-id>
& $cli mod remove <mod-id> --yes
```

Configure target filters and debug options via `mod config`:

```powershell
& $cli mod config get <mod-id> --json
& $cli mod config set <mod-id> include explorer.exe notepad.exe
```

Manage runtime settings atomically via `mod settings`:

```powershell
& $cli mod settings get <mod-id> --json
& $cli mod settings set <mod-id> "OptionName=value" "Nested.Key=123"
& $cli mod settings defaults <mod-id> --json
& $cli mod settings options <mod-id> --json   # Inspect $dynamicSelect runtime options
& $cli mod settings write <mod-id> .\settings.json --dry-run
```

- `mod settings set` validates every `key=value` pair against declared initial settings before writing, applying the batch atomically or not at all.
- `mod settings write` replaces all runtime settings from a flat JSON object (`get --json` shape under `settings`), deleting omitted keys.
- `mod user-config status|enable|disable|delete <mod-id> [--yes]` isolates per-Windows-account config overrides.

### 4. Application settings, repo queries, and backups
- `app settings get [key]` / `app settings set <key> <value> [--confirm-app-restart]`: inspect or set dotted engine keys (e.g. `engine.injectIntoGames`); pass comma-separated values for lists or `""` to clear.
- `app capture-hotkey`: captures the next key press and prints it in `$format: hotkey` syntax (e.g. `ctrl+alt+84`).
- `repo list [--with-installed] [--external|--no-external]` / `repo versions <id>` / `repo show <id> [version]`: inspect published catalog or unreviewed external PR queue mods.
- `data export --out backup.whdata --offline` / `data inspect` / `data import --on-conflict skip|overwrite`: snapshot and restore full Windhawk state.

## Controlling the Running Daemon and Crash Recovery

`windhawk.exe` supports direct process control from scripts:

```powershell
$wh = "C:\Program Files\Windhawk\windhawk.exe"
& $wh -tray-only              # Start without opening main UI window
& $wh -exit -wait             # Stop running instance and wait for exit
& $wh -restart -tray-only     # Restart cleanly in background
& $wh -safe-mode              # Start with all mods disabled for crash recovery
```

## Debugging Loop

1. Add `--optimize=0 --debug` to `@compilerOptions` temporarily while debugging.
2. Enable detailed debug logs in the mod's Advanced tab (or config) and watch for:
   - Empty logs -> Windhawk engine failed to inject (check process exclusion list or antivirus).
   - `HTTP_STATUS_NOT_FOUND` -> Microsoft symbol server lacks PDBs for that Windows build yet.
   - `ERROR_INTERNET_CANNOT_CONNECT` -> Firewall or offline environment blocked PDB download.
3. In Windhawk editing mode (VS Code), install `vadimcn.vscode-lldb` (CodeLLDB) and attach by PID or launch target executable.
4. Remove `--optimize=0 --debug` and reset debug logging before final validation or submission.
