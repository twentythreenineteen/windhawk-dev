# Windhawk Wiki, Lifetime, and Process Shutdown Research

Distilled from `ramensoftware/windhawk.wiki` (all 13 wiki pages) and `ramensoftware/windhawk/ARCHITECTURE.md`.

## Architecture and Injection

- `windhawk.exe` / `windhawk.dll` (32/64-bit) inject into most processes to intercept child process creation and load mods before process entry point.
- `windhawk-core.dll` (Rust) unifies mod compilation, installation, listing, and settings across `windhawk-ui.exe` (Tauri), `windhawk-cli.exe`, and the VS Code extension.
- Critical system processes (`csrss.exe`, `lsass.exe`, `dwm.exe`, `services.exe`, `smss.exe`, `wininit.exe`, etc.), VirtualBox, and well-known anti-cheat game directories are excluded by default.
- Pattern targets (`*`) skip mods-excluded system processes (`svchost.exe`, `werfault.exe`, `winlogon.exe`, plus critical list); explicit process names still match.

## Mod Lifetime & Early Startup Guard

- **Process startup load**: `Wh_ModInit` -> implicit `Wh_ApplyHookOperations` -> `Wh_ModAfterInit` on Main thread; subsequent `Wh_ModSettingsChanged` / `Wh_ModBeforeUninit` / hook removal / `Wh_ModUninit` on Windhawk Engine thread.
- **Already-running process load**: all callbacks run on Windhawk Engine thread.
- **Skip process-startup loading** (useful when developing on auto-restarting processes): check `NtCurrentTeb() + OFFSET_SAME_TEB_FLAGS` (`0x17EE` on `_WIN64`, `0x0FCA` on x86) `& 0x0400` (`isInitialThread`) in `Wh_ModInit` and return `FALSE`.

## Global Objects and Process Shutdown (`Global-objects-and-process-shutdown.md`)

- `Wh_ModUninit` runs on mod unload (disable, update, reload) and does NOT run on host process exit (`ExitProcess`, sign-out, Explorer restart).
- Globals and function-local `static` destructors run on **both** paths; on process exit they run after Windows kills all other threads without unwinding, under the loader lock, on an arbitrary thread.
- Three fatal destructor modes at process exit:
  1. Blocking (acquiring a lock held by a killed thread, waiting on an event, releasing out-of-process COM/WinRT proxy).
  2. Crashing or `std::terminate` (unjoined `std::thread` still `joinable()`, or calling torn-down COM/XAML/DirectX/GDI+).
  3. Thread affinity violation (releasing XAML `FrameworkElement`, STA COM, window, or timer off the owning UI thread).
- **Safe as-is (omit `[[clang::no_destroy]]`)**: scalars, raw pointers, `HANDLE`, `HWND`, `HMODULE`, `std::atomic<T>`, `std::mutex`, `SRWLOCK`, `CRITICAL_SECTION`, `std::wstring`, `std::vector<int>`, `WindhawkUtils::StringSetting`, `winrt::event_token`, `winrt::weak_ref<T>`, `std::unique_ptr` to heap-only structs.
- **Needs fix**: `std::thread`, strong COM/WinRT/XAML objects, containers of them, RAII wrappers calling teardown APIs (`CoUninitialize`, `GdiplusShutdown`, `UnregisterClass`, `DestroyWindow`).
- **Fix pattern**:
  - Bare `[[clang::no_destroy]]` for nullable/handle-like types (`Grid g_grid{nullptr};`, `std::unique_ptr<Overlay>`).
  - `[[clang::no_destroy]] std::optional<T>` for everything else (`std::thread`, `std::vector<ButtonState>`, `std::unordered_map`).
  - Explicitly release (`reset()`, `= nullptr`, `join()`, `CloseHandle`, `UnregisterClass`) in `Wh_ModUninit` on the owning thread; use `reset()` rather than `.clear()` so heap buffers don't leak across reloads.
- **Testing**: `taskkill /f` skips `DLL_PROCESS_DETACH`. Test shutdown with graceful exit (Ctrl+Shift+right-click taskbar -> Exit Explorer, or sign out), and test unload/reload by checking Handles and Threads counts in Task Manager.

## Debugging & Troubleshooting

- Debug build: `@compilerOptions --optimize=0 --debug` + CodeLLDB (`vadimcn.vscode-lldb`) in editing mode.
- Detailed logs: enable Detailed debug logs in Advanced tab (or inspect engine logs) — `HTTP_STATUS_NOT_FOUND` means Microsoft symbol server lacks PDBs for that build yet; `ERROR_INTERNET_CANNOT_CONNECT` means network/firewall blocked symbol download.
