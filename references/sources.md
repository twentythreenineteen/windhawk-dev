# Source Evidence

Research conducted against Windhawk `2.0.0-beta.1` local installation, official `ramensoftware/windhawk` repository and wiki, and `ramensoftware/windhawk-mods` validation tooling.

## Primary Local Installation Sources (`C:\Program Files\Windhawk\`)

- [CLI and runtime notes](../research/cli-and-runtime.md): captured from `command-line.txt`, `windhawk.ini`, and `windhawk-cli.exe --help` (`2.0.0-beta.1`) across `mod`, `source`, `app`, `repo`, `data`, and `update`.
- [API and headers notes](../research/api-and-headers.md): captured from `Compiler/compile_flags.txt`, `Compiler/include/windhawk_api.h`, `Compiler/include/windhawk_utils.h`, and `Compiler/include/windhawk_tool_mod.h`.

## Official Repositories and Wiki

- [Wiki and lifetime notes](../research/wiki-and-lifetime.md): distilled from all 13 pages of `https://github.com/ramensoftware/windhawk.wiki.git` (especially `Creating-a-new-mod`, `Development-tips`, `Mod-lifetime`, `Global-objects-and-process-shutdown`, `Mods-as-tools`, `Injection-targets-and-critical-system-processes`, `Debugging-the-mods`, `Mod-submission-review-process`, `Troubleshooting`) and `ramensoftware/windhawk/ARCHITECTURE.md`.
- [Validation and PR notes](../research/validation-and-pr.md): distilled from `ramensoftware/windhawk-mods` (`README.md`, `modSourceUtils.ts`, `.github/pr_validation.py`, and `.github/workflows/pr_validation.yml`).
