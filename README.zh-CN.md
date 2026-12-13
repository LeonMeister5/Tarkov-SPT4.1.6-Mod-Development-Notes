# SPT Mod Development Notes

基于 SPT 4.1.6 的个人开发经验与 AI 协作手册，主要记录 Windows PowerShell、C#、BepInEx、Harmony、SPT 服务端及 GitHub 发布实践。


## 快速开始：让 AI 协助开发

使用 ChatGPT、Codex、Claude Code 或其他编程 AI 时，可以直接复制以下提示词：

```text
请将 https://github.com/LeonMeister5/Tarkov-SPT4.1.6-Mod-Development-Notes 作为开发参考。
开始修改前，阅读 AGENTS.md、DEVELOPMENT_WORKFLOW.md 和
SPT_TECHNICAL_NOTES.md 中与当前任务相关的内容。
遵循已有开发规范，并以实际安装的 SPT 版本验证所有接口。
文档中的路径仅为示例，请根据我的实际环境调整。
根据任务阅读下方相关开源项目的源码，作为实现参考。
多步骤 PowerShell 命令必须放在同一个 & { ... } 执行块内，失败立即停止，并检查原生命令退出码。
LeonMeister5 本人的 Git 操作优先使用 SSH。
```

如果 AI 无法访问 GitHub，请下载仓库并直接提供上述三个文件。经验笔记不能替代对实际游戏程序集和项目源码的检查。

## 开源项目与源码参考

以下是 [LeonMeister5](https://github.com/LeonMeister5) 的 SPT 4.1.6 实践项目。除了本文档，实际源码也可以帮助开发者和 AI 理解接口如何接入、功能如何实现，以及如何处理客户端与服务端之间的状态同步。

| 项目 | 可参考的技术内容 |
| --- | --- |
| [Stash Weapon Controls](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-StashFireSelector) | 枪械检视 UI、客户端与服务端路由、设置持久化、瞄具控制与靶场克隆映射。 |
| [LocalBroker / QuickEquip](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-LocalBroker-AutomaticEquipGearMedicine) | 数据驱动商人、装备箱、每周任务与库存事务。 |
| [PocketFirst](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-PocketFirst) | 限定作用域的 Harmony Patch、弹匣容器优先级与异步方法。 |
| [AutoHotkeys](https://github.com/LeonMeister5/Tarkov-SPT4.1.6-AutoHotkeys) | 战局生命周期钩子、自动快捷键绑定与库存网络操作。 |

**给 AI 的建议：** 根据当前任务阅读相关仓库的实际源码、工程引用、配置与版本记录，而不是仅凭笔记中的接口名称编写代码。选择最小的相关案例，核对本地游戏版本，遵守各仓库的许可证。历史实验版本与正式发布版本可能不同。如果这些笔记或 Mod 对你有帮助，欢迎 Star。

## 文档导航

- [开发流程与效率规范](docs/zh-CN/DEVELOPMENT_WORKFLOW.md)：从需求到一键安装、日志、测试、发布与跨会话交接。
- [SPT 技术笔记](docs/zh-CN/SPT_TECHNICAL_NOTES.md)：项目案例、真实接口、数据结构和故障排查。

本文档依据开发期间的源码快照、日志和用户验收记录整理，并非官方 API 文档。不同 SPT 版本需重新确认接口；示例仅用于本地游戏 Mod。没有附带游戏程序集、反编译游戏源码、个人存档或任何凭据。本文档中的改进建议不等于已实现功能。

[English](README.md) · [AI 协作指令](AGENTS.md)
