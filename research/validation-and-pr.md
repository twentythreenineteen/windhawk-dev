# Windhawk-Mods Validation and PR Workflow Research

Distilled from `ramensoftware/windhawk-mods` (`README.md`, `modSourceUtils.ts`, `.github/pr_validation.py`, `.github/workflows/pr_validation.yml`) and `Mod-submission-review-process.md`.

## Metadata & File Rules (`modSourceUtils.ts` + `pr_validation.py`)

- Single file per PR: `mods/<mod-id>.wh.cpp` (`A` or `M` status, `all_count == 1`).
- Valid UTF-8 without BOM (`\xef\xbb\xbf` rejected); no control characters (`Cc` except `\t`); lines <= 4096 chars; no dense compacted lines (>= 3 statements and > 150 chars).
- Metadata block (`// ==WindhawkMod==` .. `// ==/WindhawkMod==`) must start at line 1:
  - `@id`: required, matches filename stem, `([0-9a-z]+-)*[0-9a-z]+`, length 6..48. Immutable once published.
  - `@name`: required, 6..68 chars, unique across catalog; localizable (`@name:xx-YY`); no tabs.
  - `@description`: required, 30..250 chars; localizable; no tabs.
  - `@version`: required, `([0-9]+\.)*[0-9]+` (numeric dots only); must be strictly greater than latest published version (`parse_version`).
  - `@author`: required, 3..28 chars; must match author's existing record if returning; unique across GitHub accounts.
  - `@github`: required, `https://github.com/<PR_AUTHOR>` (exact case, no trailing slash, profile URL only). Immutable once published.
  - `@twitter`: optional `https://x.com/<handle>` or `https://twitter.com/<handle>`; requires DM verification to `@m417z` if new.
  - `@homepage`, `@donateUrl`: optional valid `http(s)://` URLs (RFC 3986 chars).
  - `@license`: optional valid SPDX identifier (`https://spdx.org/licenses/`). Defaults to MIT if omitted in repo.
  - `@include`, `@exclude`: multi-value, cannot contain `/ " < > |`.
  - `@architecture`: multi-value (`x86`, `x86-64`, `amd64`, `arm64`); omitted = `x86` + `x86-64`. Note `amd64`/`arm64` trigger manual review; tool mods cannot specify `@architecture`.
  - `@compilerOptions`: `-l...`, `-DWIN32_LEAN_AND_MEAN`, `-ffp-exception-behavior=maytrap`, and `-fms-extensions` (when `#include <wil/...>` present) pass auto-check; others trigger manual review.

## Settings YAML & 1.7.3 Compatibility (`pr_validation.py` + `Creating-a-new-mod.md`)

- Block markers `// ==WindhawkModReadme==` (required in `windhawk-mods`) and `// ==WindhawkModSettings==` wrap `/*\n...\n*/` (no inner `*/`; newline after `/*` and before `*/`).
- Settings YAML must be a non-empty array of single-key objects (plus `$name`, `$description`, `$options` with optional `:lang` suffix). `$options` requires >= 2 items.
- **Critical `windhawk-mods` rule**: bare Windhawk 2.0 annotations (`$format`, `$float`, `$dynamicSelect`, `$min`, `$max`, `$showIf`, `$hideIf`) fail `pr_validation.py`! Prefix every line of 2.0 annotations with `#! ` (one space after `#!`), mark every 2.0 annotation in that block once any is marked, and quote `$float` defaults (`"0.85"` or integer `1`).
- README images allowed only from `https://i.imgur.com` and `https://raw.githubusercontent.com`.

## Code Hygiene & Callback Checks (`pr_validation.py`)

- `WindhawkUtils::SYMBOL_HOOK` array variable must end in `_exe_hooks` / `DllHooks` / etc. matching a known Windows module, OR have a single comment line directly above listing comma-separated target modules (`// Taskbar.View.dll`).
- Callbacks (`Wh_Mod*`, `WhTool_Mod*`) must be in global namespace, outside `extern "C"`, with exact signatures and no `static`/`inline`/`extern` qualifiers.
- Keyword triggers for manual review: `InternalWh*`, `WindhawkUtils::detail`, `WH_EDITING`, `WH_MOD`, `GWL(P)_WNDPROC` (other than `GetWindowLongPtr`), `Wh_Find*Symbol`, `noUndecoratedSymbols`, `onlineCacheUrl`, `WH_HOOK_SYMBOLS_OPTIONS`, `Wh_SetFunctionHookT`, `__ptr64`, `__try`, `#define WH_*` (except `WH_WINRT_WINUI2`).
- Tool mods targeting Windhawk must use exact `@include` combinations (`windhawk.exe`, optionally plus `windhawk-mod.exe`, `windhawk-mod-uiaccess.exe`, `windhawk-mod-elevated.exe`) and define `WhTool_ModInit`; hybrid mods targeting Windhawk + non-Windhawk exes must `#define WH_TOOL_MOD_HYBRID`.

## PR Flow

- New mods: keep `## Mod authorship` section in PR template. Updates: include non-empty changelog between `<!-- changelog:start -->` and `<!-- changelog:end -->`.
- Open PR (`waiting-for-author`) -> comment `/ai-review` (`waiting-for-ai-review`, 20-30+ min) -> iterate -> comment `/ready-for-reviewer` (`waiting-for-reviewer`) with brief replies for any intentionally unaddressed AI comments.
