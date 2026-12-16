# SPT 4.1.6 Technical Notes

These are interfaces and issues observed in development snapshots, not stable cross-version APIs. Scope is local single-player mods. Behavior outside the recorded acceptance tests is not comprehensively verified.

## 1. Architecture and boundaries

| Layer | Technology | Responsibilities |
|---|---|---|
| Client | BepInEx / Harmony / Unity / EFT | UI, interaction entry points, animation and local state |
| Server | .NET 10, SPTarkov.Server.Core, DI | Templates, traders, quests, item transactions and profile persistence |
| Configuration | JSON, BepInEx ConfigFile | Economy, presets, layout and player preferences |

Client projects target `netstandard2.1`; server projects target `net10.0`. Register Harmony patches in `BaseUnityPlugin.Awake`. Keep `BepInPlugin` GUIDs stable and unique; use `UnpatchSelf()` on unload where appropriate. Server mods declare versions, compatibility and dependencies through `IModMetadata`, use `IOnLoad.OnLoadAsync(CancellationToken)` and obtain services through DI. Verify actual loading order and versions.

Harmony Prefix intercepts or selectively replaces behavior; Postfix extends it; Transpiler changes IL and carries more risk; Finalizer can clean up exception paths. Identify exact overloads with `AccessTools.Method(type, name, parameterTypes)`. If a target cannot be found, log it and disable the affected feature rather than guessing.

## 2. Item trees and state

Profile items commonly contain `_id` (instance ID), `_tpl` (template ID), `parentId`, `slotId`, `location` and `upd`. Templates define categories, dimensions, permitted slots and properties; instances describe actual position, durability, quantity and settings. Do not conflate them. When copying a tree, generate new instance IDs, remap internal parent references and ensure a valid root position. Preserve internal children, including magazine contents.

Use a JSON parser rather than regex on long single-line profiles. Extract complete subtrees by parent relationships and conform to the installed configuration schema. Do not publish private profile data. Common state fields include `Upd.FireMode`, `Upd.Light` and `Upd.Sight`. Client components and server models differ; verify their types independently.

## 3. PocketFirst: narrowly scoped candidate ordering

The observed implementation preserves vanilla quick reload and manual dragging. Normal reload, magazine removal and right-click installation paths prioritize pockets, then tactical rigs. Patching one entry point does not establish coverage of every interaction path.

Observed entry points:

- `FirearmHandsInputTranslator.ReloadExternalMagazine(Weapon, bool)`, `UnloadMag()`, `LoadAmmoToChamber()`.
- `ItemUiContext.ReloadWeapon(Weapon, IEnumerable<CompoundItem>)`, `InstallMod(ItemContext, CompoundItem[])`; the latter also involves generated state-machine `MoveNext`.
- `GamePlayerOwner.CG_SwitchMagazine(Item)`.
- `ItemManipulator.QuickFindAppropriatePlace(Item, ItemController, IEnumerable<CompoundItem>, EMoveItemOrder, bool)`.
- `InventoryEquipmentExtension.GetPrioritizedContainersForLoot(InventoryEquipment, Item)`, `GetPrioritizedGridsForLoot(InventoryEquipment, Item)`.

Change ordering only for `Magazine`: prioritize container type while preserving the existing secondary ordering keys. Fall back to vanilla behavior when no suitable placement exists. ThreadStatic depth markers and Finalizer cleanup restrict the scope instead of altering general looting behavior. Distinguish decompiled async/iterator wrapper methods from their executing MoveNext bodies.

## 4. AutoHotkeys: lifecycle hooks over frequent polling

The project uses a Postfix on `GameWorld.OnGameStarted()`. Check `InGameStatus.InRaid` and local-player `IsYourPlayer`, exclude Hideout/Narrate, and use `ConditionalWeakTable<GameWorld, object>` to mark one execution per raid.

Collect candidates from `TacticalVest` and `Pockets` in `InventoryController.Inventory.Equipment`; validate with `IsAtBindablePlace(item)`. Inspect current bindings using `FastAccess.GetBoundItem` / `BoundItems`. Submit with `BindResult.Run(controller, item, key, simulate: true)` and `TryRunNetworkTransaction(op)`. Preserve already correct bindings and avoid taking over unrelated keys. Empty/off configuration disables a key. Bind once at raid start rather than repeatedly rebinding during play.

## 5. LocalBroker: data-driven traders and quests

The maintained LocalBroker source contains the following boundaries:

| Module | Interface or responsibility |
|---|---|
| Startup | DI for TradersTable, TemplateTable, TraderConfig, RagfairConfig, LocaleService, etc.; patches TradeHelper.SellItem, TraderController.GetItemPrices, LocaleService.GetLocaleDb |
| BrokerBarters | TradeHelper.BuyItem, InventoryHelper.AddItemsToStash |
| BrokerKits / BrokerMedical | LootGenerator.GetRandomLootContainerLoot(RewardDetails) |
| BrokerKitsPreload / BrokerMedicalPreload | TemplateTable, CustomItemService, IOnLoad |
| BrokerWeeklyPilot | QuestController.AcceptQuest / CompleteQuest, QuestRewardHelper.ApplyMoneyBoost, RewardHelper.ProcessReward, QuestHelper.GetClientQuests / GetQuestsFromDb |
| RefAttachmentFilter / BrokerFleaExclusion | Template, trader, inventory and flea-market configuration |
| RuntimeScan | Local runtime data scanning for configuration review |

Configuration snapshots contain `alpha-equipment.json`, `barters.json`, `kits.json`, `manual-prices.json`, `materials.json`, `medical-kit.json`, `omega-loadouts.json`, `prices.json`, `weapon-presets.json`, `weekly-missions.json` and others. Configuration is easier to adjust than hardcoded behavior. Updating weapon presets does not require rewriting the economy or quest mechanism.

The maintainer confirms that the current LocalBroker repository matches the locally running codebase and has been repeatedly compiled and tested in SPT 4.1.6. Use it as the active development baseline. Verify new changes and actual API signatures as usual; do not infer complete behavior from module names.

## 6. QuickEquip: transactional inventory operations

Historical v0.2.3 source patches the four-parameter `InventoryItemContextInteractions` constructor `(ItemContext, ItemUiContext, CompoundItem[], Action)`. It adds a menu for designated equipment boxes only in the inventory UI, registering through `method_2`. This version bridges client/server with a special marker in `TagOperation.TagCommand`; server patch: `InventoryController.TagItem(PmcData, InventoryTagRequestData, MongoId)`. Normal tag operations retain vanilla behavior.

This is a historical compatibility approach, not a recommended general protocol. For new features, evaluate an explicitly named custom route or proper inventory operation instead of conflating operation semantics.

Transaction design: identify the target item and equipment slots; clone character and response with `ICloner`; execute `OpenRandomLootContainer` on trial state; identify newly added items; validate placement using template dimensions, grid names, coordinates, rotation and occupancy. Replace actual Inventory and ProfileChanges only after all operations succeed. Failure should preserve the original inventory and box. `EventOutputHolder.GetOutput(sessionId)` provides the response object. Verify that cloning truly isolates nested objects; comparing outer references alone is insufficient. Failure injection and boundary tests are proposed improvements.

## 7. Stash Weapon Controls: client/server separation

Based on StashFireSelector and Dmnv's Better Tactical Devices Handling (integrated snapshot 1.1.1, MIT). Inspection UI, state synchronization and server persistence are separate concerns.

Observed routes in v0.2.1 source:

| Route | Purpose |
|---|---|
| `/leon/stashfireselector/set` | Fire mode |
| `/dmnv/bettertacticaldeviceshandling/lights` | Tactical device state |
| `/leon/stashsightcontrols/set` | Internal sight modes and FOV |

Client uses `SPT.Common.Http.RequestHandler.PostJsonAsync`; server uses `StaticRouter` / `RouteAction<T>`, resolves data using services such as `ProfileHelper` and `ItemHelper`, and persists through `SaveServer.SaveProfileAsync`. Update client component and UI after checking application response. These are plugin-defined routes, not universal SPT APIs.

The sight request includes `id`, `scope`, `mode`, `zoom` (actually FOV), `modes`, `calibration`, `selected`. Server checks MongoId, array lengths, scope/mode bounds, finite floating-point values, actual template and player-owned item; returns `ok` and `reason`. Client accepts a direct response or `data.ok` wrapper. A busy set and server SemaphoreSlim restrict concurrency. Release locks on failure so the UI does not remain permanently disabled.

### 7.1 UI and tactical devices

`ItemSpecificationPanel.Show/Close` and `WeaponPreview.SetPreviewMaskToChildrenLights` are upstream inspection/preview hooks. `InspectPanel.Rebuild` is the integration point for fire-mode and sight controls. Preserve the existing in-raid tactical wheel; add independent stash power and mode buttons, including mode changes while off. Verify actual indices captured by callbacks; visual selection does not prove underlying state changed. First weapon inspection can take a few extra seconds because of the plugin. This is documented behavior; the specific performance bottleneck has not been established.

### 7.2 Internal modes, variable zoom and multi-optic selection

- `SightComponent.ScopesCount`, `GetScopeModesCount(index)`, `_template.Zooms` and `AdjustableOpticData` describe capabilities.
- `ScopesSelectedModes`, `ScopesCurrentCalibPointIndexes`, `SelectedScope` and `ScopeZoomValue` describe internal component state. `SetScopeMode(index, mode)` sets a mode.
- `Weapon.AimIndex` and `ProceduralWeaponAnimation.ScopeAimTransforms` determine the actual aiming position. Selecting an optic is not equivalent to changing its internal mode.
- UI sorts optics by maximum magnification. Fixed modes use buttons; continuously adjustable optics use endpoints and numeric entry. Fixed single-mode sights still participate in sight selection. Observed PK-06 indices: 0 = dot with line segments, 1 = line segments, 2 = dot alone.
- Variable zoom stores FOV, not the entered magnification. The implementation interpolates using half-angle tangents and reciprocal magnification and clamps to the minimum/maximum magnification. Vudu endpoints and intermediate values were accepted by the user; this does not establish exact optical accuracy for every other sight.

### 7.3 Mapping shooting-range clones to original items

Vanilla `HideoutPlayer.UpdateHideoutPlayerInventory` clones equipment into `ShootingRangeInventory`. Instance IDs can change, so the original weapon ID cannot simply identify a runtime clone's preference.

Fix02/03 approach: find the clone's slot through `ShootingRangeInventory.Inventory.Equipment.GetAllSlots()`, find the same slot ID in `OriginalInventory`, and verify matching templates. Map the original sight to the runtime sight by attachment path (slot ID + template ID at each level), then match actual aiming-position order. Patch `ProceduralWeaponAnimation.InitTransforms()` with a Postfix after actual AimTransforms have been created. Scope to the local player. Fall back when a runtime position is missing instead of forcing an invalid index.

### 7.4 Observed failures and fixes

| Stage | Symptom | Cause or treatment |
|---|---|---|
| Phase2 / Fix01 | HTTP SUCCESSFUL but mode/zoom unchanged | Server rejected the request: `ModesCount` is `ListOrT<int>`, not an ordinary int[]; `SightModesCount` is null |
| Fix02 | Single-sight modes/zoom saved; multi-optic selection failed | Clone mapping succeeded, but reflection on `AimIndex.Value` threw `Get Method not found for 'Value'` |
| Fix03 | Multi-optic selection passed user testing | Read `AimIndex.CurrentState`; write `AimIndex.Value = index`; call `CycleScopes(index)` when index is unchanged; log readback |
| v0.2.1 | New AK-308 defaults to DP in user testing | Without a valid manual preference, select an available position with the lowest minimum magnification; manual preference takes priority |

Fix02 uses bounded reflective inspection of positive integer collections/scalars plus a JSON fallback for ListOrT, retaining validation. This is a compatibility workaround, not a universally reliable wrapper decoder. Prefer inspecting the real type definition and avoid confusing collection Count with mode count. Separate the `FireMode` reflection warnings in the log from the actual multi-optic exception; not every warning is the root cause.

Fix03's key distinction: `CurrentState` reads, `Value` writes. Do not invoke `GetValue()` on a setter-only property. This is a common reflection/decompilation trap.

### 7.5 Exact limits of the lowest-magnification default

v0.2.1 uses `Sight defaults > Prefer lowest magnification` (enabled by default), prioritizing `Entry.Min`, then deterministic name and index ordering for ties. Runtime considers only actual available aiming positions. Manual preference per weapon is stored under `Sight selection` as `itemId:position`. Defaults do not overwrite explicit selections or reset the internal FOV of continuously adjustable optics. This version does not enforce top-mounted over offset reflex sights and does not claim all third-party optics are verified. Acceptance covers a newly purchased AK-308 and previously explicitly tested devices. Further testing should include rebuilding weapons, replacing attachments, relogging, different multi-optic positions and in-raid switching.

## 8. General troubleshooting

| Symptom | Inspect first |
|---|---|
| Many compilation errors | Reference paths, SDK, target framework, missing types and decompiled generated code; restore baseline first |
| Installed DLL does not load | Correct client/server destinations, duplicate plugins, GUID, dependencies and loading logs |
| Harmony target missing | Exact type, overload, version, state machine, public/nonpublic members |
| UI changes but actual state does not | Callback index, request body, business response, client component and server readback |
| Settings disappear on re-entering shooting range | Original/clone identity mapping, initialization timing and subsequent overwrites |
| Reflection fails | Field versus property, getter/setter, wrapped types, actual member list |
| Configuration update regresses other behavior | Start with installed snapshot; minimal change, inspect diff, preserve unrelated data |
| Quick equip fails or items disappear | Grids, slots, subtrees and response; failed transactions must not consume the original box |
| Release differs from installed build | Binary provenance, destination, SHA256 and whether an untested rebuild was used |

Final principle: prove input, interface, business validation, persistence, client readback and actual behavior separately rather than guessing from UI or HTTP status.

## 9. Evidence and scope

The original notes referenced `SPT-PocketFirst-github.zip`, `SPT-AutoHotkeys-github.zip`, `SPT-LocalBroker-QuickEquip-github.zip`, `LocalBroker-FullSource.zip`, `LocalBroker-Current.zip`, `SPT-LocalBroker-Publish.zip`, `StashWeaponControls-v0.2.1-RepoUpdate.zip`, Fix01/Fix02 logs and session acceptance reports. Native interfaces were located using local decompilation during development. The original assemblies, decompiled game source and private profiles are not distributed. The historical sessions were not fully replayed and the game was not rerun for documentation. These English notes translate the preserved Chinese source; they do not constitute new verification.
