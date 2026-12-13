# Development Workflow and Efficiency Conventions

Scope: Windows PowerShell 5.1, SPT 4.1.6 and .NET SDK 10. These conventions also apply to other AI-assisted C# projects where appropriate.

## 1. Directories and deliverables

- Keep temporary ZIPs, extracted projects, decompiler output, logs, backups and release ZIPs in Downloads. Keep only the game and permanent Git repositories on the Desktop.
- The author's game root is `$env:USERPROFILE\Desktop\SPT`; server root is `$env:USERPROFILE\Desktop\SPT\SPT_Runtime`.
- Install client components under `BepInEx\plugins` in the game root, and server components under `user\mods` in the server root. Do not confuse them.
- Supply complete copy-paste-ready PowerShell blocks with exact names, paths, installation and necessary rollback. Avoid asking users to edit code line by line.
- Public scripts should accept configurable paths such as `-SptRoot`, `-ServerRoot` or `-SptServerRoot`, according to their actual parameters. Never hardcode a personal username.
- Prefer complete buildable source ZIPs over scattered snippets or DLL-only delivery. Small configuration patches can be packaged separately; state when DLLs are unchanged.

## 2. One-command installation

This template assumes the ZIP has been downloaded to Downloads and contains Install.ps1 at its root. Substitute the actual filename and parameters.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $dir = Join-Path $env:USERPROFILE 'Downloads'
    $name = 'ExampleMod-v0.1.0'
    $zip = Join-Path $dir "$name.zip"
    $src = Join-Path $dir $name
    if (!(Test-Path -LiteralPath $zip)) { throw "ZIP missing: $zip" }
    Expand-Archive -LiteralPath $zip -DestinationPath $src -Force
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File "$src\Install.ps1"
    if ($LASTEXITCODE -ne 0) { throw 'Installation failed' }
}
```

Use version-specific development directories. For retries, extract to a fresh directory to avoid stale files. Do not disable system-wide execution policy; Bypass here applies to one process only. Close the game and server first. For a confirmed public GitHub asset URL, use `Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $zip`. Chat attachments normally require downloading through the UI; never fabricate a URL.

## 2.1. Fail-fast command blocks (mandatory for multi-step operations)

Always wrap a complete copy-paste operation in `& { ... }`. In Windows PowerShell 5.1, a failed command or `throw` at the interactive prompt does not prevent subsequent separately submitted commands from running. `$ErrorActionPreference = 'Stop'` handles PowerShell errors, but native executables require immediate `$LASTEXITCODE` checks. Capture the exit code before another native command. Do not disable TLS verification to fix networking. Stop before extraction, installation, staging or publishing if a prerequisite fails; validate the actual target path and Git root. A stopped script does not undo completed actions: maintain backups separately.

Incident: an HTTPS clone failed with `Recv failure: Connection was reset`; subsequent `Set-Location` failed and `Get-ChildItem` listed `C:\Windows\System32`. No project was cloned. Avoid this failure cascade by using one invocation block.

For LeonMeister5, use SSH first for Git operations, since HTTPS Git connections have failed. Other developers should choose a transport appropriate to their setup. SSH does not replace ordinary HTTPS release downloads. Example (substitute the actual repository name):

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $name = 'YourRepository'
    $repo = Join-Path $env:USERPROFILE "Desktop\$name"
    if (Test-Path -LiteralPath $repo) { throw "Target already exists: $repo" }
    git clone "git@github.com:LeonMeister5/$name.git" $repo
    if ($LASTEXITCODE -ne 0) { throw 'Clone failed' }
    Set-Location -LiteralPath $repo
    $root = git rev-parse --show-toplevel
    if ($LASTEXITCODE -ne 0) { throw 'Not a Git repository' }
    if ((Resolve-Path -LiteralPath $root).Path -ne (Resolve-Path -LiteralPath $repo).Path) { throw 'Unexpected repository root' }
    git status --short
    if ($LASTEXITCODE -ne 0) { throw 'git status failed' }
}
```

An SSH clone sets `origin` to SSH automatically. For an existing HTTPS clone, verify `git remote -v` and repository identity before running `git remote set-url origin git@github.com:LeonMeister5/YourRepository.git`; check the exit code immediately. SSH requires a configured GitHub key. `ssh -T git@github.com` can confirm authentication (GitHub may return exit code 1 even on successful authentication because shell access is not provided). Do not publish or proceed after a failed push.

## 3. Build, backup and verification

- Verify the SDK with `dotnet --info`; build the specific csproj with `dotnet build -c Release`. Build client and server independently. Observed targets: client netstandard2.1, server net10.0.
- Reference local game assemblies rather than distributing them. Set `Private=false` where appropriate; publish only authorized mod DLLs.
- Build all affected DLLs successfully before replacing any. A client-only update should not reinstall the server. Back up previous DLLs and relevant configuration to a timestamped Downloads directory.
- Check `$LASTEXITCODE`; absence of a PowerShell exception does not establish native command success. Save complete output, stop on build failure, compare hashes after installation, and restore the backup if needed.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $dir = "$env:USERPROFILE\Downloads"
    $log = "$dir\ExampleMod-Build.log"
    dotnet build .\ExampleMod.csproj -c Release *> $log
    $code = $LASTEXITCODE
    Get-Content $log -Tail 35
    if ($code -ne 0) { explorer.exe /select,"$log"; throw "Build failed: $code" }
}
```

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath $builtDll,$installedDll
```

Check archive integrity, entry scripts and file manifest. Matching hashes establish byte identity, not functional correctness. Without a local .NET/SPT environment, report source and archive checks only; do not claim successful compilation or runtime tests.

## 4. Source recovery and API discovery

ILSpy CLI was used to recover existing mod source and inspect interfaces in the actual installed game version.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    dotnet tool install --global ilspycmd
    if ($LASTEXITCODE -ne 0) { throw 'Native command failed' }
    # If already installed: dotnet tool update --global ilspycmd
    ilspycmd --version
    if ($LASTEXITCODE -ne 0) { throw 'Native command failed' }
}
```

Recorded ilspycmd version: 11.2.0.10050. Inspect game assemblies locally; do not publish decompiled game source.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $root = "$env:USERPROFILE\Desktop\SPT"
    $out = "$env:USERPROFILE\Downloads\SPT-Inspection"
    New-Item -ItemType Directory -Path $out -Force | Out-Null
    $asm = Join-Path $root 'EscapeFromTarkov_Data\Managed\Assembly-CSharp.dll'
    if (!(Test-Path $asm)) { throw "Check actual assembly path: $asm" }
    ilspycmd -t 'EFT.Animations.ProceduralWeaponAnimation' $asm | Out-File "$out\ProceduralWeaponAnimation.cs" -Encoding utf8
    if ($LASTEXITCODE -ne 0) { throw 'Native command failed' }
}
```

Recover a project with `ilspycmd -p -o $out $dll`. First restore a compilable baseline retaining original behavior. Recovered source is not the original project: generated helper types, invalid identifiers, closures, generics and reference paths often need repairs. Fix related compiler errors together, retain each build log, and do not rewrite business logic at the same time.

Discovery order: actual assembly/local source → exact signature → callers → object lifecycle → minimal patch → runtime logs. Never guess an API based on a name or a different SPT version.

## 5. Phased development and testing

1. Specify user behavior, defaults, persistence, and unchanged legacy behavior.
2. Preserve the original buildable baseline.
3. Implement one category of change at a time with explicit test targets and expected results.
4. Test independently, then in combination. Retain modules that already pass.
5. Label iterations clearly (`Phase1`, `Phase2`, `Fix01`, etc.); never overwrite the only source snapshot.
6. Archive final source, tested DLLs, installer and changelog together.

Stash Weapon Controls example: independent tactical power/mode first, then individual reticles and magnification, then multi-optic selection and lowest-magnification defaults. Tested examples included Klesch-2P, three PK-06 modes, Vudu variable zoom, BRAVO4 + DeltaPoint selection in both directions, newly purchased AK-308 default selection and manual preference precedence. Do not extrapolate this to every possible combination.

## 6. Focused diagnostic feedback

Provide a one-command log extraction instead of requesting megabytes of unrelated logs or long screenshots. Preserve exception context during initial diagnosis.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $log = "$env:USERPROFILE\Desktop\SPT\BepInEx\LogOutput.log"
    $out = "$env:USERPROFILE\Downloads\WeaponControls-Debug.log"
    Select-String -LiteralPath $log -Pattern 'StashSightControls|stashsightcontrols' -Context 0,4 |
        Out-File -LiteralPath $out -Encoding UTF8
    explorer.exe /select,"$out"
}
```

Useful logs include operation names, actual parameters, business responses, exception stacks, intended state and readback. Never log secrets or whole private profiles. Distinguish HTTP success from application success and compilation from functional success. If focused logs are insufficient, request the relevant type definition or complete build log.

## 7. Configuration first, minimal changes

For LocalBroker preset changes, update specific files such as `weapon-presets.json`, `omega-loadouts.json` and `weekly-missions.json` rather than replacing DLLs or profiles wholesale. Start with the installed mod and preserve unrelated prices, quantities, exchanges and rewards. Extract item data from real local templates, saved presets or explicitly designated mannequins; never guess IDs. Compare diffs and validate parent-child references, duplicates and quantities.

Separate defaults from explicit user choices. Put general defaults in the general plugin instead of hardcoding every trader weapon. Expose meaningful options via F12 when Configuration Manager is installed. Avoid frequent polling or repeatedly overriding player actions.

## 8. GitHub and releases

- Use independent repositories for new projects; continue existing repositories even if the product name changes.
- Preserve `.git` and the user's existing LICENSE when updating a clone. Review `git status` and `git diff --stat`. `Expand-Archive` does not remove obsolete files.
- Publish only authorized source, sample configuration, README, installers and licenses. Exclude bin/obj, private profiles, logs, backups, game assemblies, credentials and machine-specific paths.
- Match release version, assets and notes. Prefer packaging tested DLLs when available; offer source builds separately. Never label untested rebuilt binaries as tested.
- Verify ZIP layout, client/server destinations, dependencies, duplicate-mod conflicts, first-load delay and known limitations. Preserve third-party notices and do not imply official upstream endorsement.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    Set-Location "$env:USERPROFILE\Desktop\YourRepository"
    git status --short
    if ($LASTEXITCODE -ne 0) { throw 'Native command failed' }
    git diff --stat
    if ($LASTEXITCODE -ne 0) { throw 'Native command failed' }
    # Review changed files before staging
    git add README.md CHANGELOG.md source Build.ps1
    if ($LASTEXITCODE -ne 0) { throw 'git add failed' }
    git commit -m "Release v0.2.1 - Describe the actual change"
    if ($LASTEXITCODE -ne 0) { throw 'Commit failed' }
    git push origin main
    if ($LASTEXITCODE -ne 0) { throw 'Push failed' }
}
```

Release notes should describe features, compatibility, installation, known issues and test coverage. If testing was skipped, say so. Use relevant search terms and proportionate upstream attribution without displacing the project's own identity or promising search ranking.

## 9. AI collaboration and handoffs

See [AGENTS.md](AGENTS.md) for copyable agent instructions. Use PowerShell 5.1 and the directory conventions above by default. Provide one complete command block for each install/build/log export/Git operation. Use the latest uploaded source and logs; confirm installed APIs, avoid repeated questions, and preserve the baseline. Deliver complete source ZIPs with actual verification scope and rollback instructions. Do not rewrite unrelated configuration or player profiles. Remove private data and game files from public distributions and preserve open-source licenses.

Before moving to a new session, retain the current buildable source ZIP, last passing version, latest logs, acceptance checklist, actual installation paths, unresolved issues and next single test. This avoids rereading hundreds of messages.

## 10. Future efficiency improvements (proposed, not all implemented)

- Shared PowerShell Build/Install/Export templates with consistent parameters, error handling and hash manifests.
- Offline JSON validation, parent-child checks, minimal reproducible fixtures and regression checklists.
- Separate Git baseline for recovered source, followed by ordinary diffs for behavior changes.
- Structured logs and version metadata; verify provenance between source commit and installed DLLs.
- GitHub Actions for Markdown, JSON and tests independent of proprietary assemblies. Actual builds requiring local proprietary references still need an appropriate local environment.
