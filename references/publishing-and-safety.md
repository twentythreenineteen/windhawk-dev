# Publishing to `windhawk-mods` and Safety Rules

## `ramensoftware/windhawk-mods` Submission Rules

Enforced by `modSourceUtils.ts` and `.github/pr_validation.py`:

### File and PR Structure
- **One file per PR**: `mods/<mod-id>.wh.cpp` (only one added or modified file, nothing else).
- **Encoding & formatting**: valid UTF-8 without BOM; lines `<= 4096` chars; no control characters (except `\t`); avoid dense compacted lines (`>= 3` statements in `> 150` chars); format with the repo's `.clang-format`.
- **PR description**:
  - New mods: keep and fill out the `## Mod authorship` section from `.github/pull_request_template.md`.
  - Updates: place a non-empty changelog between `<!-- changelog:start -->` and `<!-- changelog:end -->`.

### Metadata Rules
- `@id`: lowercase alphanumeric + hyphens (`[0-9a-z-]+`, 6-48 chars), matching filename stem; immutable after publishing.
- `@github`: exact `https://github.com/<PR_AUTHOR>` (case-sensitive, no trailing slash, profile URL only); only original author can submit updates.
- `@author`: 3-28 chars; consistent across all mods by that GitHub account.
- `@name`: 6-68 chars, unique across catalog; `@description`: 30-250 chars; `@version`: numeric dot-separated (`1.0.1`), strictly higher than previous published versions.
- `@license`: valid SPDX identifier (`https://spdx.org/licenses/`); omitted defaults to `MIT`.
- `@include` / `@exclude`: avoid `/ " < > |`; tool mods must use exact Windhawk host sets (`windhawk.exe`, optionally with `windhawk-mod.exe`, `windhawk-mod-uiaccess.exe`, `windhawk-mod-elevated.exe`) and omit `@architecture`.
- `@compilerOptions`: `-l*`, `-DWIN32_LEAN_AND_MEAN`, `-ffp-exception-behavior=maytrap`, and `-fms-extensions` (with `wil/` include) pass automatically; other flags trigger manual review.

### Settings, Callbacks, and Keywords
- `WindhawkModReadme` is **required**.
- Windhawk 2.0 settings annotations (`$format`, `$float`, `$min`, `$max`, `$dynamicSelect`, `$showIf`, `$hideIf`) **must** use `#! ` line prefixes so mods still install on Windhawk 1.7.3; quote `$float` defaults (`"0.85"`).
- Callbacks (`Wh_Mod*`, `WhTool_Mod*`) must have exact signatures in global scope outside `extern "C"`.
- Avoid `InternalWh*`, `WindhawkUtils::detail`, `WH_EDITING`, `WH_MOD`, `Wh_SetFunctionHookT` (deprecated), `__ptr64`, `__try`, and raw `Wh_Find*Symbol` unless justified.

### PR Review Flow
1. Open PR -> labeled `waiting-for-author`.
2. Comment `/ai-review` -> labeled `waiting-for-ai-review` (typically 20-30+ minutes).
3. Fix valid findings and re-run `/ai-review` as needed.
4. Comment `/ready-for-reviewer` -> labeled `waiting-for-reviewer`. Briefly explain any intentionally unaddressed AI comments (false positive, out of scope, deferred) so the human maintainer avoids re-investigating them.

## Injection Safety and Recovery

- Windhawk excludes critical system processes (`csrss.exe`, `lsass.exe`, `dwm.exe`, `services.exe`, `wininit.exe`, etc.), VirtualBox, and well-known anti-cheat game paths by default. Pattern includes (`*`) also skip `svchost.exe`, `werfault.exe`, and `winlogon.exe`.
- Use `<windhawk_tool_mod.h>` instead of injecting into `explorer.exe` whenever a utility needs no target-process hooks.
- If a mod destabilizes Explorer or target apps, run `C:\Program Files\Windhawk\windhawk.exe -safe-mode` (or `-exit -wait` first) to recover without loading mods.

## Verification Checklist Before Reporting Done

1. `windhawk-cli.exe source meta --strict <file.wh.cpp> --json` exits `0`.
2. `windhawk-cli.exe mod install --file <file.wh.cpp> --strict --json` compiles and loads cleanly.
3. Unload/reload test: toggle `mod disable` / `mod enable` repeatedly and verify Task Manager Handles and Threads return to baseline.
4. Graceful host exit test: exit target cleanly (e.g. Ctrl+Shift+right-click taskbar -> Exit Explorer) and verify zero hangs or `WerFault.exe` crashes.
5. Check Windows/Windhawk version constraints and report any unverified scenarios explicitly.
