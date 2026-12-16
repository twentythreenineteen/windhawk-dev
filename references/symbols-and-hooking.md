# Symbols, Hooking, Thread Safety, and Shutdown Hygiene

## Function and Symbol Hooking

### Direct exports and WinAPI (`WindhawkUtils::SetFunctionHook`)
Prefer `WindhawkUtils::SetFunctionHook` over raw `Wh_SetFunctionHook` so the compiler verifies prototype and calling convention (`WINAPI` / `__stdcall` on x86) match:

```cpp
using FindWindowW_t = decltype(&FindWindowW);
FindWindowW_t FindWindowW_Original;

HWND WINAPI FindWindowW_Hook(LPCWSTR lpClassName, LPCWSTR lpWindowName) {
    return FindWindowW_Original(lpClassName, lpWindowName);
}

BOOL Wh_ModInit() {
    return WindhawkUtils::SetFunctionHook(
        FindWindowW, FindWindowW_Hook, &FindWindowW_Original);
}
```

Register all hooks in `Wh_ModInit` whenever possible so Windhawk applies them in one batch automatically; `Wh_ApplyHookOperations()` at runtime is slow.

### PDB symbol hooking (`WindhawkUtils::HookSymbols`)
Use `WindhawkUtils::HookSymbols` (from `<windhawk_utils.h>`) instead of manual `Wh_FindFirstSymbol` loops. It caches resolved RVAs per binary version:

```cpp
// Taskbar.View.dll
WindhawkUtils::SYMBOL_HOOK taskbarViewHooks[] = {
    {
        {LR"(public: void __cdecl winrt::Taskbar::implementation::TaskbarFrame::Update(void))"},
        &TaskbarFrame_Update_Original,
        TaskbarFrame_Update_Hook,
        false, // optional = false
    },
};

BOOL Wh_ModInit() {
    HMODULE mod = LoadLibraryEx(L"Taskbar.View.dll", nullptr, LOAD_LIBRARY_SEARCH_SYSTEM32);
    if (!mod) return FALSE;
    return WindhawkUtils::HookSymbols(mod, taskbarViewHooks, ARRAYSIZE(taskbarViewHooks));
}
```

Symbol hygiene rules:
- Use undecorated symbol names without `__ptr64` markers (`UNDNAME_NO_PTR64`).
- Use [Windhawk Symbol Helper](https://github.com/ramensoftware/windhawk-symbol-helper/releases/latest) to discover exact symbol strings.
- Name the `SYMBOL_HOOK` array after its target module (e.g. `user32DllHooks`) or place a single `// module.dll` comment line directly above it (required by `windhawk-mods` validation).
- Leave `WH_HOOK_SYMBOLS_OPTIONS` (`noUndecoratedSymbols`, `onlineCacheUrl`, custom `symbolServer`) as `nullptr` unless targeting massive non-Windows binaries such as `chrome.dll` where decorated lookup is necessary.

### Multi-Architecture Targets (`@architecture`)
- Omitting `@architecture` compiles for `x86` and `x86-64`.
- On ARM64 Windows, `x86-64` compiles `arm64` alone if targeting only common inbox shell processes (`explorer.exe`, `StartMenuExperienceHost.exe`, `SearchHost.exe`, `ShellExperienceHost.exe`, `ShellHost.exe`, `dwm.exe`, `notepad.exe`, `regedit.exe`), and both `amd64` + `arm64` otherwise.
- Guard architecture-specific calling conventions (`__thiscall` on 32-bit vs `__cdecl` on 64-bit) with `#ifdef _WIN64`.

## UI Thread, Subclassing, and XAML Hygiene

- **Cross-thread window subclassing**: Use `WindhawkUtils::SetWindowSubclassFromAnyThread`, `RemoveWindowSubclassFromAnyThread`, and `RemoveAllWindowSubclasses` (v2.0) instead of raw `SetWindowLongPtr(GWLP_WNDPROC)` or single-thread `SetWindowSubclass`.
- **Defer work off startup**: To skip loading when a crashing target auto-restarts, check `isInitialThread` via `NtCurrentTeb()` (`OFFSET_SAME_TEB_FLAGS`: `0x17EE` on `_WIN64`, `0x0FCA` on x86, mask `0x0400`) in `Wh_ModInit` and return `FALSE`.
- **WinRT/XAML thread affinity**: Create, mutate, and release XAML elements (`FrameworkElement`, `Grid`, `DispatcherTimer`) only on the owning UI thread; use `winrt::weak_ref<T>` when only observation is needed.

## Global Objects and Process Shutdown (`[[clang::no_destroy]]`)

`Wh_ModUninit` runs on **mod unload/reload**, whereas on **host process exit** (`ExitProcess`, sign-out, Explorer exit) Windows kills all other threads without unwinding and runs global/static destructors under the loader lock on an arbitrary thread.

1. **Leave safe globals alone**: scalars, raw handles (`HANDLE`, `HWND`, `HMODULE`), `std::atomic<T>`, `std::mutex`, `SRWLOCK`, `CRITICAL_SECTION`, `winrt::event_token`, `winrt::weak_ref<T>`, `WindhawkUtils::StringSetting`, and heap-only containers (`std::wstring`, `std::vector<int>`).
2. **Protect hazardous globals** (any destructor that can block, call `std::terminate`, or requires a specific thread):
   - `std::thread`, strong COM/WinRT/XAML objects, containers holding them, or RAII teardown wrappers (`GdiplusShutdown`, `CoUninitialize`, `DestroyWindow`).
   - Use bare `[[clang::no_destroy]]` for nullable/handle-like types (`[[clang::no_destroy]] Grid g_grid{nullptr};`, `[[clang::no_destroy]] std::unique_ptr<Overlay> g_overlay;`).
   - Use `[[clang::no_destroy]] std::optional<T>` for everything else (`[[clang::no_destroy]] std::optional<std::thread> g_worker;`), releasing with `.reset()` (not `.clear()`) in `Wh_ModUninit` on the owning thread.
   - Or keep globals trivially destructible (plain `ULONG_PTR` / `HANDLE`) and clean up explicitly in `Wh_ModUninit`.
3. **Window classes & threads**: Always call `UnregisterClass` and join every worker thread before `Wh_ModUninit` returns.
