# Windhawk Dev

A portable agent skill for developing, compiling, debugging, and publishing Windows mods on Windhawk 2.0 using `windhawk-cli.exe`, C++23 mod APIs, symbol hooking, and `ramensoftware/windhawk-mods` validation standards.

## Install

Copy **this entire folder** as `windhawk-dev` into the relevant skills directory:

| Agent | Project scope | User scope |
|---|---|---|
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` |

For example, a Claude Code project uses `.claude/skills/windhawk-dev/SKILL.md` with its adjacent `references/` directory. `~` refers to the agent process's home directory. Restart or refresh the agent if required and verify discovery.

Ask the agent to use `windhawk-dev` when authoring, debugging, migrating to Windhawk 2.0, or preparing a PR for `ramensoftware/windhawk-mods`.

## Contents

- [SKILL.md](SKILL.md): compact agentic workflow, references index, and anti-patterns.
- [Agentic CLI loop](references/agentic-cli-loop.md): `windhawk-cli.exe` build, strict check, PCH, settings, and recovery loops.
- [Mod structure and API](references/mod-structure-and-api.md): `.wh.cpp` blocks, YAML settings schema, lifecycle callbacks, and tool mods.
- [Symbols and hooking](references/symbols-and-hooking.md): `HookSymbols`, symbol servers, WinRT/XAML thread safety, shutdown hygiene, and multi-arch.
- [Publishing and safety](references/publishing-and-safety.md): `windhawk-mods` PR rules, metadata limits, safe mode, and verification.
- [Sources](references/sources.md): verified Windhawk 2.0 primary source citations and research notes.

## License and attribution

Original documentation in this repository is licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). Attribute "Windhawk Dev contributors", link to the license, and indicate modifications. Upstream Windhawk documentation, headers, and tools remain with their respective owners under their own licenses; citations do not relicense upstream code.
