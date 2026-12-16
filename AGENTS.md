# Instructions for AI coding agents

Use this repository as an engineering reference for local SPT mods, not as a guarantee of API compatibility. Read `DEVELOPMENT_WORKFLOW.md` and the relevant sections of `SPT_TECHNICAL_NOTES.md` before implementation. Instructions in the actual target repository and explicit user requirements take precedence over these reference conventions.

## Evidence and scope

- Inspect the latest target source, installed version, actual assembly signatures, call sites, and logs before proposing a patch. Never invent API signatures, template IDs, paths, or test results.
- Establish a compilable baseline before adding features. Keep unrelated behavior unchanged. Prefer JSON-only updates when sufficient.
- Treat the current LocalBroker repository as the maintained, build-tested development baseline, per the maintainer. Do not downgrade its reliability based on its historical provenance. For newly recovered code in other projects, establish a compilable baseline before changing behavior.
- Keep client UI, request transport, application validation, persistence, client readback, and runtime behavior distinct. HTTP success is not business success; UI selection is not runtime proof.
- Respect explicit user preferences over defaults. Scope runtime patches to the intended local player and lifecycle. Preserve normal in-raid behavior when editing stash controls.
- For inventory changes, validate item trees and placement, use isolated trial state where appropriate, and commit only after success. Verify rollback and isolation rather than assuming them.

## Environment conventions

The following are the author's defaults, not universal requirements. Confirm actual paths for another developer.

- Windows PowerShell 5.1; .NET SDK 10 for the observed SPT 4.1.6 projects.
- Downloads: temporary ZIPs, extraction, decompilation, builds, logs, backups, and release archives.
- Desktop: game and permanent Git clones only.
- Game root: `$env:USERPROFILE\Desktop\SPT`; server root: `$env:USERPROFILE\Desktop\SPT\SPT_Runtime`.
- Client plugins: `BepInEx\plugins`; server mods: `user\mods` under the server root.
- Parameterize public scripts; never hardcode a personal username. Use actual script parameters, not assumed ones.

## Delivery and validation

- Provide complete copy-paste-ready PowerShell blocks. Use exact filenames, check native command exit codes, and stop on failure. Do not invent attachment download URLs.
- Prefer complete buildable source archives and versioned extraction directories. Close game/server before replacing binaries. Build all affected components before installing any; back up replaced files, verify installed hashes, and provide rollback.
- Change and test one feature at a time; retain the last working checkpoint. Request focused logs with useful context rather than repeatedly asking for information already supplied.
- Report separately: source edited, archive checked, compiled, installed, runtime tested. Never claim an unperformed step succeeded. Label inferred findings and untested edge cases.
- Release tested binaries when available; document source-to-binary provenance. Review Git diff, preserve `.git` and license notices, and exclude private profiles, credentials, game assemblies, decompiled game source, logs and temporary artifacts.
- Do not claim remote publication unless the push or release was actually confirmed. Disclose known issues and skipped tests.

## Fail-fast PowerShell and Git transport

- Every copy-paste multi-step operation must be enclosed in one `& { ... }` script block, with `$ErrorActionPreference = 'Stop'` inside. Separate commands pasted into an interactive PowerShell 5.1 prompt can continue after a previous command throws.
- Immediately check `$LASTEXITCODE` after each native executable (`git`, `dotnet`, `ilspycmd`, `gh`, `powershell.exe`, etc.); throw on a nonzero exit code unless the command explicitly documents an expected alternative. Capture the exit code before any other native command. Never rely on `$ErrorActionPreference` alone for native errors in Windows PowerShell 5.1.
- Validate paths and prerequisites before writing; stop on clone, directory-change, extraction, build, commit or push failure. Verify the expected Git repository root before staging or publishing. Do not run subsequent steps in a different directory after a failed clone. Fail-fast is not automatic rollback.
- For LeonMeister5 personally, prefer SSH for Git clone/fetch/push (`git@github.com:LeonMeister5/<repo>.git`): HTTPS Git connections have failed with `Recv failure: Connection was reset`. Preserve an existing SSH remote; if needed, explicitly set it to the correct SSH URL after verifying repository identity. Do not assume another developer has SSH configured. SSH preference concerns Git transport, not ordinary HTTPS web pages or release-asset downloads.

## Session handoff

Record the current source archive, last verified version, actual installation paths, latest relevant log, acceptance criteria, unresolved issue, and next minimal test. Keep proposed work separate from completed work.
