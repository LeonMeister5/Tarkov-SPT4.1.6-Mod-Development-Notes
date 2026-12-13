# SPT Mod Development Notes

[简体中文](README.zh-CN.md)

Practical development notes and AI-assisted engineering workflows based on SPT 4.1.6, covering Windows PowerShell, C#, BepInEx, Harmony, SPT server development, debugging, and GitHub releases.


## Quick Start — For AI-Assisted Development

Using ChatGPT, Codex, Claude Code, or another coding agent? Copy the following prompt into your development session:

```text
Use https://github.com/LeonMeister5/Tarkov-SPT4.1.6-Mod-Development-Notes as a development reference.
Read AGENTS.md, DEVELOPMENT_WORKFLOW.md, and the relevant sections of
SPT_TECHNICAL_NOTES.md before implementing changes.
Follow the established development conventions and verify all APIs
against the actual installed SPT version.
Treat the documented paths as examples; adapt them to my environment.
Inspect the relevant open-source project linked below for implementation examples.
Wrap multi-step PowerShell commands in one & { ... } block; stop immediately on errors and check native exit codes.
Use SSH for Git operations when working in LeonMeister5's environment.
```

If your agent cannot access GitHub, download the repository and provide the three files directly. These notes are a reference, not a replacement for inspecting the actual game assemblies and project source.

## Open-source projects & implementation examples

These projects by [LeonMeister5](https://github.com/LeonMeister5) provide practical source-code references for developers and AI coding agents working with SPT 4.1.6. Use the implementation alongside the notes to understand real integration patterns, rather than relying on API names alone.

| Project | What to study |
| --- | --- |
| [Stash Weapon Controls](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-StashFireSelector) | Weapon inspection UI, client/server routes, persistent settings, optics and shooting-range clone mapping. |
| [LocalBroker / QuickEquip](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-LocalBroker-AutomaticEquipGearMedicine) | Data-driven traders, equipment boxes, weekly quests and inventory transaction patterns. |
| [PocketFirst](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-PocketFirst) | Scoped Harmony patches, magazine placement priorities and asynchronous game methods. |
| [AutoHotkeys](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-AutoHotkeys) | Raid lifecycle hooks, automatic item binding and inventory network operations. |

**For AI agents:** inspect the relevant repository's actual source files, project references, configuration and release history before adapting an implementation. Prefer the smallest relevant example; verify signatures against the installed game version, and respect each repository's license. Historical experiments and published versions may differ. If the notes or mods help your development, a GitHub star is appreciated.

## Documentation

- [Development workflow](DEVELOPMENT_WORKFLOW.md): requirements, reproducible builds, one-command installation, diagnostics, testing, releases, and session handoffs.
- [Technical notes](SPT_TECHNICAL_NOTES.md): observed APIs, data structures, project case studies, and troubleshooting.
- [AGENTS.md](AGENTS.md): concise instructions for AI coding agents. Read this first when using this repository as a development reference.
- [Original Chinese documentation](docs/zh-CN/README.md): preserved source notes.

These notes are based on development snapshots, logs, and user acceptance reports, not official API documentation. Recheck interfaces against the installed SPT version. Examples concern local single-player mods. No game assemblies, decompiled game source, private profiles, or credentials are distributed here. Proposed improvements are not necessarily implemented.
