# 开发流程与效率规范

适用：Windows PowerShell 5.1、SPT 4.1.6、.NET SDK 10；也可作为其他 AI 辅助 C# 项目的工作约定。

## 1. 固定目录与交付方式

- 临时 ZIP、解压工程、反编译输出、日志、备份、Release ZIP 全部放 Downloads，不在桌面制造临时目录。
- 桌面只保留游戏和正式 Git 仓库。游戏根目录默认 `$env:USERPROFILE\Desktop\SPT`，服务端根目录默认 `$env:USERPROFILE\Desktop\SPT\SPT_Runtime`。
- 客户端安装至游戏根目录的 `BepInEx\plugins`；服务端安装至服务端根目录的 `user\mods`。不要将两者混为一谈。
- 所有操作给出可以整块复制执行的 PowerShell，包含明确文件名、路径、安装和必要的回滚；尽可能不要求手工逐行改代码。
- 对外脚本允许 `-SptRoot`、`-ServerRoot` 或 `-SptServerRoot`（以实际脚本参数为准），不能硬编码个人用户名。
- 尽量交付完整可编译源码 ZIP，而不是零散代码片段或仅 DLL。小型配置更新可单独打包，明确不修改 DLL。

## 2. 一键安装的标准形式

以下模板假设 ZIP 已下载至 Downloads，且其根目录含 Install.ps1。真实交付时替换为准确的文件名和脚本参数。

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

开发版应使用独立版本目录；如果要重试相同 ZIP，最好解压到全新目录，避免旧文件残留。不要关闭系统全局执行策略；这里的 Bypass 仅作用于该次 PowerShell 进程。游戏与服务端先关闭。下载公开 GitHub 资产时可使用 `Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $zip`，其中 URL 必须为真实已确认的下载地址；聊天附件通常先通过界面下载，不编造 URL。

## 2.1. 多步骤命令必须失败即停止

所有可整块复制的多步骤命令必须使用 `& { ... }` 包裹，在块内设置 `$ErrorActionPreference = 'Stop'`。Windows PowerShell 5.1 交互式终端中，单独提交的命令即使抛出异常，后续命令仍可能继续执行。Git、dotnet、ilspycmd、gh、powershell.exe 等原生命令必须立即检查 `$LASTEXITCODE`，非零时抛出异常（明确有特殊退出码约定的命令除外）。不能只靠 ErrorActionPreference。操作前检查目标路径与仓库根目录；失败后禁止继续解压、安装、暂存、提交、发布。停止不等于自动回滚，仍需独立备份。

实际案例：HTTPS clone 报 `Recv failure: Connection was reset`，后续 Set-Location 失败，Get-ChildItem 意外列出了 `C:\Windows\System32`。这不是项目故障。将所有依赖步骤置于同一个执行块可避免这种连锁错误。

**LeonMeister5 本人的 Git 操作优先使用 SSH**，因为 HTTPS Git 连接曾失败。其他开发者按自身环境选择。普通网页与 Release 资产下载仍可用 HTTPS；不要通过关闭 TLS 校验解决网络问题。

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

SSH clone 会自动设置 SSH origin。已有 HTTPS 仓库先用 `git remote -v` 核对远程地址与仓库身份，再执行 `git remote set-url origin git@github.com:LeonMeister5/YourRepository.git`，立即检查退出码。SSH 需要事先配置 GitHub 密钥。`ssh -T git@github.com` 可用于验证身份（GitHub 不提供 shell，即使认证成功也可能返回 1）。Push 失败不得继续发布。

## 3. 构建、备份、校验

- `dotnet --info` 确认 SDK，`dotnet build -c Release` 编译具体 csproj；客户端与服务端分开构建。客户端目标 netstandard2.1，服务端 net10.0。
- 使用本地游戏程序集引用，而不是上传或发布游戏 DLL。项目引用设置 `Private=false`（适用时），只发布自己的 Mod DLL。
- 同一更新涉及多个 DLL 时先全部构建成功，再安装；仅客户端变更不要重装服务端。安装前复制旧 DLL 和相关配置到带日期的 Downloads 备份目录。
- 检查 `$LASTEXITCODE`，不能仅凭 PowerShell 未抛异常就当作编译成功。记录完整输出，失败时停止覆盖；安装后核对哈希，异常时恢复备份。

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

打包检查：ZIP 可解压，入口脚本存在，文件清单正确；哈希相同仅证明字节一致，不代表游戏逻辑正确。没有本地 .NET 和 SPT 环境时只能说明源码/ZIP 检查完成，不能声称编译或运行通过。

## 4. 源码恢复和接口定位

本次用 ILSpy CLI 从已有 Mod DLL 恢复源码，再对照实际安装版本的游戏程序集确定接口。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    dotnet tool install --global ilspycmd
    if ($LASTEXITCODE -ne 0) { throw 'Native command failed' }
    # 已安装时使用：dotnet tool update --global ilspycmd
    ilspycmd --version
    if ($LASTEXITCODE -ne 0) { throw 'Native command failed' }
}
```

本次记录的 ilspycmd 版本为 11.2.0.10050。以下仅在本机进行，反编译游戏程序集不作为公共仓库内容：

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

恢复项目可用 `ilspycmd -p -o $out $dll`。先恢复原功能的可编译基线，再新增需求。反编译不是原始工程：生成的辅助类型、非法标识符、闭包、泛型及引用路径经常需要修复。一次处理同类编译错误，保存每轮日志；不要同时重写业务逻辑。

定位接口的顺序：真实程序集/本地源码 → 方法签名 → 调用者 → 对象生命周期 → 最小 Patch → 运行日志。不要根据别的 SPT 版本或方法名字猜 API。

## 5. 分阶段开发和测试

1. 写清楚用户行为、默认值、保存规则和不应变化的旧行为。
2. 固定原版可构建源码作为基线。
3. 每次只做一类功能；有明确的测试对象和预期结果。
4. 先独立测试，再组合测试；失败时保留已通过模块。
5. 每次修复使用明确的 `Phase1`、`Phase2`、`Fix01` 等标记；不要不断覆盖唯一源码。
6. 最终完整源码快照、已测试 DLL、安装脚本、变更日志一起留档。

Stash Weapon Controls 实例：先做战术设备独立开关/模式；再做单镜准星和倍率；最后解决组合镜选择和默认低倍镜。每一层成功都保留。测试覆盖 Klesch-2P、PK-06 三模式、Vudu 连续倍率、BRAVO4 + DeltaPoint 的双向选择、新购 AK-308 默认选择与手动选择优先。其余组合不能自动视为全面覆盖。

## 6. 日志反馈要精确、尽量短

优先提供一键提取相关日志的命令，不要求用户上传几 MB 的全部日志或截图一长串错误。首次排查保留异常上下文。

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

好的日志包含：操作名、实际参数、服务端响应、异常栈、目标状态及回读状态；不要记录密钥或整份人物存档。HTTP 请求成功与业务成功分开，编译成功与功能成功分开。筛选日志仍不足时，再索取明确的类型源码或完整构建日志。

## 7. 配置优先与最小变更

LocalBroker 更新预设时优先更新 `weapon-presets.json`、`omega-loadouts.json`、`weekly-missions.json` 等具体文件，而不是整体替换 DLL 或存档。用当前正在运行的 Mod 做基准，保留价格、数量、兑换和奖励等无关配置。物品数据应从本地真实模板、保存的预设或明确指定的人体模型静态提取；不要猜 ID。对比版本差异，检查父子关系、重复 ID、数量和引用完整性。

默认行为与玩家显式设置分开。全局规则适合放在通用插件中，避免为每个商人武器硬编码。配置用 F12（装有 Configuration Manager 时）暴露有意义的开关；避免高频轮询和反复覆盖用户操作。

## 8. GitHub 与 Release

- 新项目独立仓库，已有项目继续原仓库，名称变化不必新建仓库。
- 本地正式 clone 更新源码时保留 `.git`，不覆盖用户自有 LICENSE；查看 `git status` / `git diff --stat`，注意 `Expand-Archive` 不会删除已移除的旧文件。
- 公开仓库仅放可公开的源码、配置示例、README、安装脚本和许可证。忽略 `bin/`、`obj/`、个人存档、日志、备份、游戏程序集、凭据和本机专用路径。
- Release 版本号必须与实际产物和说明一致。已有经过验收的 DLL 时优先直接打包这些 DLL；源码编译模式另外提供，不要用未经测试的新产物冒充已测试版本。
- 发布前检查 ZIP 根目录、分离客户端/服务端的安装路径、依赖、重复 Mod 冲突、首次加载延迟及已知限制。尊重第三方许可证，保留必要版权声明，不误称官方发布。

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

Release Notes 简洁列出新增功能、兼容版本、安装方式、已知问题及测试范围。若用户明确跳过测试，不能写成已验证。GitHub 搜索关键词放在功能描述、README 与适度的上游致谢中即可，不应抢占自己项目的定位或保证搜索排名。

## 9. AI 协作约定（可复制到新会话）

> 默认 Windows PowerShell 5.1。所有临时工程、下载、解压、日志、备份、Release ZIP 放 Downloads；游戏和正式 Git 仓库在桌面。游戏根目录 Desktop\\SPT，服务端 Desktop\\SPT\\SPT_Runtime。所有安装、构建、日志导出、Git 操作给一块可复制命令。优先使用已上传的最新实际源码和日志；先确认本地程序集 API，再修改，避免重复询问已知信息。先保留可编译基线，再分阶段改动；失败不破坏旧功能。交付完整源码 ZIP，写清楚实际验证范围和回滚方式。未经运行验证不得说已通过。修改配置时保留无关字段，避免重写用户存档。对公开发布清理个人数据及第三方游戏文件，保留开源许可证。

长会话切换前保留：当前可编译源码 ZIP、最后通过的版本、最新日志、需求验收表、实际安装路径、尚未解决的问题、下一步唯一测试。这样下一位开发者不用重新读数百轮对话。

## 10. 未来可进一步提升效率（建议，非全部已实现）

- 使用 PowerShell 通用 Build/Install/Export 模板，统一参数、错误处理和哈希清单。
- 添加离线配置校验脚本、父子关系测试、最小可复现数据和回归检查清单。
- 为反编译恢复工程建立独立基线提交，业务改动用普通 Git diff 审查。
- 每次修复自动产生结构化日志与版本信息，发布脚本验证源提交与已安装 DLL 的对应关系。
- GitHub Actions 可以检查 Markdown、JSON 和不依赖游戏程序集的测试；涉及专有本地引用的真实构建仍需合法的本地环境。
