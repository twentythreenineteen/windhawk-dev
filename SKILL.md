---
name: windhawk-dev
description: Builds, tests, debugs, and publishes Windhawk 2.0 Windows mods (.wh.cpp) using windhawk-cli.exe, C++23 hooking APIs, WindhawkUtils::HookSymbols, YAML settings annotations, windhawk_tool_mod.h dedicated processes, and ramensoftware/windhawk-mods PR validation. Use for creating or updating Windhawk mods, headless CLI compile/install/settings loops, symbol hooking, or safe shutdown refactoring.
---

# Windhawk Dev

Author, compile, verify, and ship Windhawk 2.0 `.wh.cpp` mods using headless `windhawk-cli.exe` workflows and official Windhawk engine conventions.

## Agentic Workflow

1. **Scope target and architecture.** Identify target process(es) (`@include` / `@exclude`), whether the mod injects hooks or runs standalone via `<windhawk_tool_mod.h>`, and whether it must remain compatible with Windhawk 1.7.3 for `ramensoftware/windhawk-mods`.
2. **Validate metadata and settings early.** Run `windhawk-cli.exe source meta --strict <file.wh.cpp> --json` before compiling to catch invalid `@id`, metadata keys, or Windhawk 2.0 settings annotation mismatches. See [Agentic CLI loop](references/agentic-cli-loop.md).
3. **Author `.wh.cpp` cleanly.** Structure `WindhawkMod`, `WindhawkModReadme`, and `WindhawkModSettings` blocks per [Mod structure and API](references/mod-structure-and-api.md). Keep callbacks in the global namespace with C++ linkage, use C++23 (`Clang 20` / `llvm-mingw`), and guard non-trivial globals against host process exit with `[[clang::no_destroy]]` plus explicit `Wh_ModUninit` teardown.
4. **Hook symbols safely.** Prefer `WindhawkUtils::HookSymbols` and `WindhawkUtils::SetFunctionHook` over raw `Wh_SetFunctionHook` or manual symbol enumeration; match calling conventions (`WINAPI`) and handle multi-arch targets (`x86`, `x86-64`, `arm64`). See [Symbols and hooking](references/symbols-and-hooking.md).
5. **Run fast CLI compile-install-test loops.** Compile and install locally with `windhawk-cli.exe mod install --file <file.wh.cpp> --strict --pch-folder <pch_dir> --json`. Adjust runtime options via `mod settings set` / `write` and `mod config set`, enable debug logging when diagnosing hooks, and verify both unload/reload (handles/threads return to baseline) and graceful target exit.
6. **Prepare for publishing and safety.** For `ramensoftware/windhawk-mods`, enforce SPDX license, `#! ` prefixed 2.0 settings annotations, `SYMBOL_HOOK` naming rules, and `/ai-review` -> `/ready-for-reviewer` PR flow. Keep `windhawk.exe -safe-mode` ready for crash recovery. See [Publishing and safety](references/publishing-and-safety.md).
7. **Verify primary evidence.** Consult [Sources](references/sources.md) for pinned Windhawk 2.0 headers, CLI outputs, and wiki records when confirming version-specific behavior.

## References

| Guide | Purpose |
|---|---|
| [Agentic CLI loop](references/agentic-cli-loop.md) | `windhawk-cli.exe` commands, `--strict`, `--pch-folder`, `--json`, settings, safe mode |
| [Mod structure and api](references/mod-structure-and-api.md) | `.wh.cpp` blocks, YAML settings + 2.0 annotations, callbacks, `windhawk_tool_mod.h` |
| [Symbols and hooking](references/symbols-and-hooking.md) | `HookSymbols`, symbol cache, WinRT/XAML thread safety, shutdown hygiene, multi-arch |
| [Publishing and safety](references/publishing-and-safety.md) | `windhawk-mods` validator rules, PR commands, crash recovery, verification |
| [Sources](references/sources.md) | Official Windhawk 2.0 docs, headers, CLI snapshots, and `research/` index |

## Anti-Patterns

- DO NOT put `Wh_Mod*` or `WhTool_Mod*` callbacks inside a namespace or `extern "C"` block; Windhawk looks them up by global C++ mangled/unqualified names.
- DO NOT use `[[clang::no_destroy]]` on heap-only globals (`std::wstring`, `std::vector<int>`, `WindhawkUtils::StringSetting`), and NEVER omit explicit `Wh_ModUninit` cleanup on `[[clang::no_destroy]]` resource globals.
- DO NOT submit unprefixed Windhawk 2.0 settings annotations (`$format`, `$float`, `$min`, `$max`, `$dynamicSelect`, `$showIf`, `$hideIf`) to `ramensoftware/windhawk-mods`; prefix every line of 2.0 annotations with `#! ` for 1.7.3 compatibility.
- DO NOT rely on `taskkill /f` to test shutdown safety; terminating the process skips `DLL_PROCESS_DETACH` global destructors.
- DO NOT hand-roll `Wh_SetFunctionHook` casts or omit `WINAPI` on WinAPI hook detours; prefer `WindhawkUtils::SetFunctionHook` and `WindhawkUtils::HookSymbols`.
