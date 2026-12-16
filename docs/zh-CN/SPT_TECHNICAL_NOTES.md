# SPT 4.1.6 技术笔记

这里记录实际开发快照中出现过的接口和问题，不是跨版本稳定 API。只针对本地单人游戏。未列入验收记录的行为不能视为已经全面验证。

## 1. 架构和边界

| 层 | 实际技术 | 职责 |
|---|---|---|
| 客户端 | BepInEx / Harmony / Unity / EFT | UI、操作入口、动画及本地状态 |
| 服务端 | .NET 10、SPTarkov.Server.Core、DI | 模板、商人、任务、物品事务、存档持久化 |
| 配置 | JSON、BepInEx ConfigFile | 经济、预设、布局、玩家偏好 |

客户端工程 `netstandard2.1`，服务端 `net10.0`。`BaseUnityPlugin.Awake` 注册 Harmony，`BepInPlugin` GUID 需要稳定且唯一，卸载时可 `UnpatchSelf()`。服务端使用 `IModMetadata` 声明版本、SPT 兼容和依赖，`IOnLoad.OnLoadAsync(CancellationToken)` 与 DI 注入获取所需服务。加载顺序与版本应实际核查。

Harmony 的 Prefix 用于前置拦截或受控替代；Postfix 用于扩展原行为；Transpiler 修改 IL，风险更高；Finalizer 可用于异常路径清理。通过 `AccessTools.Method(type, name, parameterTypes)` 指定精确重载。找不到目标时记录日志并禁用该功能，不能直接猜测。

## 2. 物品树和状态数据

存档中实例物品通常有 `_id`（实例 ID）、`_tpl`（模板 ID）、`parentId`、`slotId`、`location`、`upd`。模板定义类别、尺寸、允许槽位、属性；实例记录实际位置、耐久、数量和设置。不要把两者混用。复制一组物品时生成新的实例 ID，重写内部父引用，并保证根节点位置合理。弹匣等内部子项也需保持结构正确。

读取当前存档预设时，使用 JSON 解析，不用正则截取超长单行。按父子关系抽取完整子树；以现有运行配置的 schema 为准，不把人物私有数据写入公共仓库。常见状态：`Upd.FireMode`、`Upd.Light`、`Upd.Sight`；游戏客户端的组件和服务端的模型并非完全相同，字段类型需要分别检查。

## 3. PocketFirst：有限范围地改变候选顺序

实际实现保留原版快速换弹和手动拖动，普通换弹、卸弹匣及右键安装路径使用口袋优先、胸挂其次的候选顺序。不能只 Patch 一个入口就假定所有交互路径覆盖。

源码中使用的入口：

- `FirearmHandsInputTranslator.ReloadExternalMagazine(Weapon, bool)`、`UnloadMag()`、`LoadAmmoToChamber()`。
- `ItemUiContext.ReloadWeapon(Weapon, IEnumerable<CompoundItem>)`、`InstallMod(ItemContext, CompoundItem[])`；后者还涉及编译生成的状态机 `MoveNext`。
- `GamePlayerOwner.CG_SwitchMagazine(Item)`。
- `ItemManipulator.QuickFindAppropriatePlace(Item, ItemController, IEnumerable<CompoundItem>, EMoveItemOrder, bool)`。
- `InventoryEquipmentExtension.GetPrioritizedContainersForLoot(InventoryEquipment, Item)`、`GetPrioritizedGridsForLoot(InventoryEquipment, Item)`。

关键思路：只对 `Magazine` 调整，先按容器类型排序，再保留原排序键；找不到合适位置时回退原版。通过 ThreadStatic 深度标记和 Finalizer 清理限定作用域，避免修改全局拾取行为。反编译 async/迭代器外层方法与真实执行的 MoveNext 要区别对待。

## 4. AutoHotkeys：生命周期比高频轮询更可靠

`GameWorld.OnGameStarted()` Postfix 是该项目的触发点。检查 `InGameStatus.InRaid`、本地玩家 `IsYourPlayer`，排除 Hideout/Narrate；使用 `ConditionalWeakTable<GameWorld, object>` 做每局一次的标记。

从 `InventoryController.Inventory.Equipment` 的 `TacticalVest` 和 `Pockets` 获取候选物品，用 `IsAtBindablePlace(item)` 验证。通过 `FastAccess.GetBoundItem` / `BoundItems` 检查现有快捷键，再用 `BindResult.Run(controller, item, key, simulate: true)` 和 `TryRunNetworkTransaction(op)` 提交。保留已正确绑定的物品，避免抢占其他按键；配置为空或 off 时禁用该键。仅开局绑定，不在战局中反复重绑。

## 5. LocalBroker：数据驱动商人与任务

当前维护的 LocalBroker 源码包含以下功能边界：

| 源码模块 | 接口或责任 |
|---|---|
| Startup | DI 注入 TradersTable、TemplateTable、TraderConfig、RagfairConfig、LocaleService 等；补丁包括 TradeHelper.SellItem、TraderController.GetItemPrices、LocaleService.GetLocaleDb |
| BrokerBarters | TradeHelper.BuyItem、InventoryHelper.AddItemsToStash |
| BrokerKits / BrokerMedical | LootGenerator.GetRandomLootContainerLoot(RewardDetails) |
| BrokerKitsPreload / BrokerMedicalPreload | TemplateTable、CustomItemService、IOnLoad |
| BrokerWeeklyPilot | QuestController.AcceptQuest / CompleteQuest、QuestRewardHelper.ApplyMoneyBoost、RewardHelper.ProcessReward、QuestHelper.GetClientQuests / GetQuestsFromDb |
| RefAttachmentFilter / BrokerFleaExclusion | 模板、商人、库存及跳蚤市场相关配置 |
| RuntimeScan | 本地运行数据扫描，用于配置审查 |

当前配置快照存在 `alpha-equipment.json`、`barters.json`、`kits.json`、`manual-prices.json`、`materials.json`、`medical-kit.json`、`omega-loadouts.json`、`prices.json`、`weapon-presets.json`、`weekly-missions.json` 等。配置比硬编码更便于调整；更新武器预设不等于重写经济或任务机制。

维护者确认，当前 LocalBroker 仓库与本地运行版本所用代码一致，已在 SPT 4.1.6 中多次编译和实际测试，应作为有效的开发基线。新增改动仍需正常验证接口、编译及运行结果；不能仅从模块名推断全部行为。

## 6. QuickEquip：使用事务式库存操作

历史 v0.2.3 源码显示，客户端 Patch `InventoryItemContextInteractions` 的四参数构造函数 `(ItemContext, ItemUiContext, CompoundItem[], Action)`，仅在库存界面为指定装备箱添加菜单，通过 `method_2` 注册交互。该版本利用 `TagOperation.TagCommand` 的特殊标记与服务端桥接；服务端 Patch `InventoryController.TagItem(PmcData, InventoryTagRequestData, MongoId)`。普通标签操作继续走原逻辑。

这是一条历史兼容实现，不是推荐所有新项目使用的通用协议。新功能优先评估明确命名的自定义路由或正规 inventory 操作，避免与正常操作的语义混淆。

核心事务设计：先确认目标物品和装备槽；用 `ICloner` 克隆人物和响应；在试验副本执行 `OpenRandomLootContainer`，匹配新增物品；通过模板尺寸、网格名称、坐标、旋转、占用矩阵检查布局；全部成功后才替换正式 Inventory 和 ProfileChanges，失败则保持原库存及装备箱。`EventOutputHolder.GetOutput(sessionId)` 提供响应对象。检查副本是否真正隔离；仅比较外层对象引用并不保证所有嵌套对象独立。未来应增加失败注入和边界测试。

## 7. Stash Weapon Controls：客户端与服务端分工

基于 StashFireSelector 和 Dmnv 的 Better Tactical Devices Handling（本次集成快照为 1.1.1，MIT）。客户端检视 UI、状态同步和服务端持久化是三个不同问题。

已使用的真实路由（v0.2.1 源码）：

| 路由 | 功能 |
|---|---|
| `/leon/stashfireselector/set` | 快慢机状态 |
| `/dmnv/bettertacticaldeviceshandling/lights` | 战术设备状态 |
| `/leon/stashsightcontrols/set` | 瞄具内部模式和 FOV |

客户端使用 `SPT.Common.Http.RequestHandler.PostJsonAsync`，服务端使用 `StaticRouter` / `RouteAction<T>`，以 `ProfileHelper`、`ItemHelper` 等获取实际数据，并调用 `SaveServer.SaveProfileAsync` 持久化。返回业务状态后再更新客户端组件和 UI。接口由具体插件定义，不是 SPT 原生通用 API。

瞄具请求包含 `id`、`scope`、`mode`、`zoom`（实际是 FOV）、`modes`、`calibration`、`selected`。服务端检查 MongoId、数组长度、scope/mode 范围、有限浮点值、实际模板和玩家物品，并返回 `ok` 与 `reason`。客户端接受直接响应或 `data.ok` 包装。Busy 集合和服务端 SemaphoreSlim 用于限制并发；失败要释放锁，避免 UI 永久不可用。

### 7.1 UI 与设备控制

`ItemSpecificationPanel.Show/Close` 和 `WeaponPreview.SetPreviewMaskToChildrenLights` 为上游检视/预览补丁入口；`InspectPanel.Rebuild` 为火力模式和瞄具控件整合的关键入口。保持原有战局内设备轮盘，新增仓库独立的开关、模式按钮，关灯时仍可改模式。检查按钮回调实际绑定的索引，避免 UI 选中变化但底层没写入。首次检视枪械可能因插件增加几秒延迟，此为已公开的已知行为，未证明具体性能瓶颈。

### 7.2 单镜模式、变倍和组合镜是不同层

- `SightComponent.ScopesCount`、`GetScopeModesCount(index)`、`_template.Zooms`、`AdjustableOpticData` 描述瞄具能力。
- `ScopesSelectedModes`、`ScopesCurrentCalibPointIndexes`、`SelectedScope`、`ScopeZoomValue` 描述瞄具组件内部状态。`SetScopeMode(index, mode)` 设置模式。
- `Weapon.AimIndex` 与 `ProceduralWeaponAnimation.ScopeAimTransforms` 决定武器实际瞄准位置；不能把武器选镜等同于瞄具模式。
- UI 每个镜子按最大倍率排序；固定模式用按钮，连续倍率用端点和数字输入。固定单模式镜子仍参与选镜。PK-06 实测模式索引：0 点加线段，1 线段，2 单点。
- 变倍内部储存 FOV，而非直接存用户输入的倍率。实现用半角正切及倍率倒数插值，在最小/最大倍率之间夹紧；Vudu 的端点与中间输入经用户验收，不能据此保证其他所有镜子的光学模型完全精确。

### 7.3 靶场复制品与原物品映射

原生 `HideoutPlayer.UpdateHideoutPlayerInventory` 会将原始装备克隆至 `ShootingRangeInventory`。实例 ID 可能变化，因此不能直接拿原武器 ID 查询靶场复制品的偏好。

Fix02/03 的方法：用 `ShootingRangeInventory.Inventory.Equipment.GetAllSlots()` 找复制品所在槽位，以相同槽位 ID 在 `OriginalInventory` 找原武器，检查模板一致；再通过附件路径（每一层 slot ID + template ID）将原镜与运行时镜匹配，并对照实际瞄准位置顺序。Patch `ProceduralWeaponAnimation.InitTransforms()` Postfix，在游戏生成实际 AimTransforms 后执行。只作用于本地玩家。运行时位置不存在则回退，不强行设置错误索引。

### 7.4 已经验证的关键异常

| 阶段 | 表现 | 根因或处理 |
|---|---|---|
| Phase2 / Fix01 | HTTP SUCCESSFUL，但模式/倍率不生效 | 服务端实际返回 rejected；`ModesCount` 为 `ListOrT<int>`，不是普通 int[]，`SightModesCount` 为 null |
| Fix02 | 单镜准星与倍率保存成功，组合镜不生效 | 克隆映射已成功，读取 `AimIndex.Value` 反射抛出 `Get Method not found for 'Value'` |
| Fix03 | 组合镜通过用户测试 | `AimIndex.CurrentState` 读取，`AimIndex.Value = index` 写入；同索引时 `CycleScopes(index)`，增加回读日志 |
| v0.2.1 | 新购 AK-308 默认 DP 通过用户测试 | 没有有效手动偏好时选最低最小倍率的实际可用位置；已有手动偏好优先 |

Fix02 对 ListOrT 使用受限反射读取正整数集合/标量并做 JSON 回退，保留校验。这是兼容性处理，不是对所有包装类型可靠的通用解法。未来优先核对具体类型的真实定义，避免误把集合 Count 当成模式数。日志中的 `FireMode` 反射警告与该次组合镜异常不同，不要见到任何 Warning 就误判根因。

Fix03 的核心读写区别：`CurrentState` 是读，`Value` 是写；不要对只有 setter 的属性调用 `GetValue()`。这一点是典型的反编译/反射陷阱。

### 7.5 默认低倍镜的准确边界

v0.2.1 使用 `Sight defaults > Prefer lowest magnification`（默认开），优先选择 `Entry.Min`，同倍率按名称和索引稳定排序；运行时只考虑真实存在的瞄准位置。每个武器的手动偏好用 `Sight selection` 配置项保存 `itemId:position`。默认选择不会覆写显式选择或重新设置连续变倍镜的内部 FOV。该版本没有实现强制顶部红点优先于侧面，也没有宣称所有第三方瞄具已验证。实际验收为新购 AK-308，以及此前明确测试的设备。进一步测试应覆盖重新组装、更换附件、重新登录、不同位置的组合镜及战局内切换。

## 8. 通用故障排查手册

| 现象 | 首先检查 |
|---|---|
| 编译大量错误 | 引用路径、SDK、目标框架、缺失类型、反编译生成代码；先恢复基线 |
| DLL 安装后没有加载 | 游戏/服务端目录是否正确，重复插件、GUID、依赖及加载日志 |
| 找不到 Harmony 方法 | 精确类型、重载、版本、状态机、公开/非公开成员 |
| UI 变化但实际状态不变 | 回调索引、请求体、业务返回、客户端组件、服务端存档回读 |
| 重进靶场设置丢失 | 原始物品与克隆的身份映射、初始化时机、后续覆盖 |
| 字段反射出错 | 字段 vs 属性、getter/setter、类型包装、实际成员列表 |
| 配置更新导致其他功能回退 | 从当前安装快照做最小变更，比较 diff，保留无关数据 |
| 一键装备失败或丢失物品 | 先检查网格、装备槽、子树和响应；事务失败不得消耗原箱 |
| 发布包与本机不同 | 构建产物来源、安装路径、SHA256、是否重新编译了未测试版本 |

最终原则：把问题拆成输入、接口、业务验证、持久化、客户端回读和实际行为六层，逐层证明，而不是根据 UI 或 HTTP 状态猜测。

## 9. 依据与范围

整理时查阅的开发快照：`SPT-PocketFirst-github.zip`、`SPT-AutoHotkeys-github.zip`、`SPT-LocalBroker-QuickEquip-github.zip`、`LocalBroker-FullSource.zip`、`LocalBroker-Current.zip`、`SPT-LocalBroker-Publish.zip`、`StashWeaponControls-v0.2.1-RepoUpdate.zip`，以及 Fix01/Fix02 日志和会话验收记录。游戏原生接口来自本次开发中的本地反编译定位；这些原始程序集、源码和用户存档不随文档发布。未完整回放所有历史会话或重新运行游戏，记录以可确认的阶段和源码为准。
