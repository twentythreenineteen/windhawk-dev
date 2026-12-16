# Windhawk 2.0 Compiler Flags and Headers Research

Observed in `C:\Program Files\Windhawk\Compiler\compile_flags.txt`, `windhawk_api.h`, `windhawk_utils.h`, and `windhawk_tool_mod.h`.

## Compiler Toolchain (`compile_flags.txt`)

- Clang 20 (`llvm-mingw`, target `x86_64-w64-mingw32` / `i686` / `aarch64` per `@architecture`).
- Standard & defines: `-x c++ -std=c++23 -DUNICODE -D_UNICODE -DWINVER=0x0A00 -D_WIN32_WINNT=0x0A00 -D_WIN32_IE=0x0A00 -DNTDDI_VERSION=0x0A000008 -D__USE_MINGW_ANSI_STDIO=0 -DWH_MOD -DWH_EDITING -include windhawk_api.h -Wno-pragma-pack -Wno-pragma-system-header-outside-header`.
- `windhawk_api.h` is force-included automatically (`-include windhawk_api.h`).
- Predefined constants: `WH_MOD_ID` (wide string literal), `WH_MOD_VERSION` (wide string literal).

## `windhawk_api.h` Surface

- **Callbacks** (global namespace, C++ linkage):
  - `BOOL Wh_ModInit();`
  - `void Wh_ModAfterInit();`
  - `void Wh_ModBeforeUninit();`
  - `void Wh_ModUninit();`
  - `void Wh_ModSettingsChanged();` or `BOOL Wh_ModSettingsChanged(BOOL* bReload);` (returning `FALSE` unloads mod in process until next settings change; `*bReload = TRUE` triggers reload).
- **Logging**: `Wh_Log(message, ...)` — lazy-evaluated macro (`InternalWh_IsLogEnabled`), prefixes `[line:function]: `.
- **Local storage** (persisted per-mod, cleaned up on mod removal):
  - `Wh_GetIntValue`, `Wh_SetIntValue`, `Wh_GetStringValue`, `Wh_SetStringValue`, `Wh_GetBinaryValue`, `Wh_SetBinaryValue`, `Wh_DeleteValue` (v1.5+), `Wh_GetModStoragePath`.
- **User settings**: `Wh_GetIntSetting(fmt, ...)`, `Wh_GetStringSetting(fmt, ...)`, `Wh_FreeStringSetting(str)`.
- **Dynamic select options** (v2.0+): `Wh_SetDynamicSelectOption(path, val, label)`, `Wh_DeleteDynamicSelectOption(path, val)`, `Wh_ClearDynamicSelectOptions(path)`. Stored in local storage under `::wh_select_option::<path>::<val>`.
- **Hooking**: `Wh_SetFunctionHook(target, hook, original)`, `Wh_RemoveFunctionHook(target)`, `Wh_ApplyHookOperations()` (slow; prefer registering all hooks in `Wh_ModInit` where Windhawk applies automatically).
- **Symbols & Disasm & HTTP**: `Wh_FindFirstSymbol` / `Wh_FindNextSymbol` / `Wh_FindCloseSymbol` (`WH_FIND_SYMBOL_OPTIONS` with `optionsSize`, `symbolServer`, `noUndecoratedSymbols`), `Wh_Disasm(addr, &WH_DISASM_RESULT)`, `Wh_GetUrlContent(url, &WH_GET_URL_CONTENT_OPTIONS)` / `Wh_FreeUrlContent`.

## `windhawk_utils.h` Surface

- `WindhawkUtils::SYMBOL_HOOK`: type-safe constructors taking `std::initializer_list<std::wstring_view>`, `Prototype** originalFunction` (or `nullptr`), `Prototype* hookFunction`, `bool optional = false`.
- `WindhawkUtils::HookSymbols(HMODULE, const SYMBOL_HOOK*, size_t, const WH_HOOK_SYMBOLS_OPTIONS* = nullptr)`: caches symbol addresses per binary version; supports `WH_HOOK_SYMBOLS_OPTIONS` (`optionsSize`, `symbolServer`, `noUndecoratedSymbols`, `onlineCacheUrl`).
- `WindhawkUtils::SetFunctionHook(target, hook, original)`: strong-type wrapper around `Wh_SetFunctionHook` (prevents calling convention/signature bugs; `Wh_SetFunctionHookT` is deprecated).
- `WindhawkUtils::SetWindowSubclassFromAnyThread` / `RemoveWindowSubclassFromAnyThread` / `RemoveAllWindowSubclasses` (v2.0): cross-thread safe subclassing using `WH_CALLWNDPROC` + registered message + `SRWLOCK`-tracked array + automatic `WM_NCDESTROY` cleanup.
- `WindhawkUtils::StringSetting`: RAII `std::unique_ptr` calling `Wh_FreeStringSetting` (`StringSetting::make(L"Key")`).

## `windhawk_tool_mod.h` Surface (v2.0)

- Dedicated process callbacks: `WhTool_ModInit`, `WhTool_ModAfterInit`, `WhTool_ModBeforeUninit`, `WhTool_ModUninit`, `WhTool_ModSettingsChanged`, `WhTool_ModSettingsChanged(BOOL* bReload)`, `WhTool_ModEntryPoint`.
- Exports `InternalWhToolModMarker = true`; uses `Global\windhawk-tool-mod-pid=<pid>` and `windhawk-tool-mod_<id>` mutexes (waits up to 3000 ms for previous instance on reload).
- `#define WH_TOOL_MOD_HYBRID` before `#include <windhawk_tool_mod.h>` lets `Wh_*` callbacks run in non-Windhawk targets while `WhTool_*` run in the dedicated host; call `WhTool_LaunchProcess()` in `Wh_ModAfterInit` or later.
