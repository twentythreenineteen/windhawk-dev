# Mod Structure, Settings Schema, and C++23 API

Every Windhawk mod is a single `.wh.cpp` file compiled by Clang 20 (`llvm-mingw`) with `-std=c++23`, `-DUNICODE`, `-D_UNICODE`, `-DWINVER=0x0A00`, `-D_WIN32_WINNT=0x0A00`, and `-include windhawk_api.h` automatically injected.

## Single-File `.wh.cpp` Blocks

### 1. Metadata (`// ==WindhawkMod==` .. `// ==/WindhawkMod==`)
Place starting at line 1:
- Required: `@id` (`[0-9a-z-]+`, 6-48 chars), `@name` (6-68 chars), `@description` (30-250 chars), `@version` (dot-separated integers, e.g. `1.2.0`), `@author` (3-28 chars).
- Optional: `@github`, `@twitter`, `@homepage`, `@donateUrl`, `@license` (SPDX ID), `@include`, `@exclude`, `@architecture` (`x86`, `x86-64`, `amd64`, `arm64`), `@compilerOptions`.
- Localizable keys: `@name`, `@description`, `@author` support `:xx` or `:xx-YY` suffixes (e.g. `@name:uk-UA`).
- `@include` / `@exclude`: support `*` / `?` wildcards and `%SystemRoot%`, `%ProgramFiles%`, `%ProgramFiles(X86)%`.

### 2. Readme (`// ==WindhawkModReadme==` .. `// ==/WindhawkModReadme==`)
Wrap Markdown inside `/*\n...\n*/` with newlines immediately after `/*` and before `*/`, and avoid inner `*/`. Embedded images are restricted to `https://i.imgur.com` and `https://raw.githubusercontent.com`.

### 3. Settings (`// ==WindhawkModSettings==` .. `// ==/WindhawkModSettings==`)
YAML array of single-key objects wrapped in `/*\n...\n*/`:

```yaml
- Enabled: true
  $name: Enable feature
  $description: Toggles the hook behavior
- Opacity: "0.85"
  $name: Opacity
  #! $float: true
  #! $min: 0
  #! $max: 1
  #! $format: slider
```

**Supported value types**: boolean, integer, string, array of numbers, array of strings, nested settings (array of objects), array of nested settings. Classic keys `$name`, `$description`, and `$options` (`>= 2` items) support `:lang` localization.

**Windhawk 2.0 annotations** (UI hints; read via `Wh_GetIntSetting` / `Wh_GetStringSetting` as usual, and clamp/validate in C++):
- `$format`: `colorRgb` (`#RRGGBB`), `colorArgb` (`#AARRGGBB`), `filePath`, `folderPath`, `fontFamily`, `hotkey` (`[ctrl+][alt+][shift+][win+]<decimal_vk>`, e.g. `ctrl+alt+84`), `slider` (requires both `$min` and `$max` with `$min < $max`).
- `$float: true`: decimal numbers stored as strings (read via `Wh_GetStringSetting` + `wcstod`).
- `$min` / `$max`: editor range bounds on integers, floats, or numeric arrays.
- `$dynamicSelect: true`: runtime-populated combobox via `Wh_SetDynamicSelectOption(path, value, label)`, `Wh_DeleteDynamicSelectOption`, `Wh_ClearDynamicSelectOptions` (v2.0+ API; pre-2.0 fallback uses `Wh_SetStringValue(L"::wh_select_option::<path>::<val>", label)`).
- `$showIf` / `$hideIf`: conditional visibility (`{Key: val}` or `{Key: [v1, v2]}`).

**1.7.3 compatibility (`#! ` marker)**:
- Prefix every line of any 2.0 annotation (`$format`, `$float`, `$min`, `$max`, `$dynamicSelect`, `$showIf`, `$hideIf`, and `$options` only when paired with `$dynamicSelect: true`) with `#! ` (one space after `#!`).
- Once any `#! ` appears in the settings block, mark every 2.0 annotation in that block, and write `$float` defaults as quoted strings (`"0.85"`) or integers (`1`).

## Lifecycle Callbacks and Core APIs (`windhawk_api.h`)

Define callbacks in the **global namespace** without `static`, `inline`, or `extern "C"`:
- `BOOL Wh_ModInit()`: runs before process entry point (or on Engine thread if already running). Set hooks here; returning `FALSE` unloads immediately.
- `void Wh_ModAfterInit()`: runs after `Wh_ModInit` and implicit `Wh_ApplyHookOperations()`.
- `void Wh_ModBeforeUninit()`: runs on unload before Windhawk removes hooks.
- `void Wh_ModUninit()`: runs on unload after hooks are removed.
- `void Wh_ModSettingsChanged()` or `BOOL Wh_ModSettingsChanged(BOOL* bReload)`: returning `FALSE` unloads until next settings change; setting `*bReload = TRUE` triggers full reload.

Key APIs:
- `Wh_Log(L"fmt %s", val)` (lazy macro; constants `WH_MOD_ID`, `WH_MOD_VERSION`).
- `Wh_GetIntSetting` / `Wh_GetStringSetting` / `Wh_FreeStringSetting` (or RAII `WindhawkUtils::StringSetting::make(L"Key")`).
- Local storage: `Wh_GetIntValue`, `Wh_SetIntValue`, `Wh_GetStringValue`, `Wh_SetStringValue`, `Wh_GetBinaryValue`, `Wh_SetBinaryValue`, `Wh_DeleteValue`, `Wh_GetModStoragePath`.
- `Wh_Disasm(addr, &res)` and `Wh_GetUrlContent(url, &opts)` / `Wh_FreeUrlContent`.

## Tool Mods (`<windhawk_tool_mod.h>` in Windhawk 2.0)

Mods that act as standalone utilities rather than process hooks run in dedicated host processes (`windhawk-mod.exe`, `windhawk-mod-uiaccess.exe`, `windhawk-mod-elevated.exe`):
- Include `<windhawk_tool_mod.h>` and define `WhTool_ModInit`, `WhTool_ModAfterInit`, `WhTool_ModBeforeUninit`, `WhTool_ModUninit`, `WhTool_ModSettingsChanged` (with optional `BOOL* bReload`), or `WhTool_ModEntryPoint` (runs on main thread).
- Target `windhawk.exe` (or exact host exe names, no wildcards/paths) in `@include`; omit `@architecture`.
- For hybrid mods that inject hooks AND run a dedicated tool process, `#define WH_TOOL_MOD_HYBRID` before `#include <windhawk_tool_mod.h>`, implement `Wh_*` callbacks alongside `WhTool_*`, and call `WhTool_LaunchProcess()` from `Wh_ModAfterInit` (after hooks are active).
