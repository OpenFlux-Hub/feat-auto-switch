# OpenFlux Auto Profile Switch Extension

> **OpenFlux Hub** 功能扩展包（Extension SDK v1）— 跨品牌跟随前台软件自动切换板载配置

## 扩展元信息

| 字段 | 值 |
| :--- | :--- |
| 仓库 | `OpenFlux-Hub/feat-auto-switch` |
| Extension ID | `feat-auto-switch` |
| 类型 | `feature` |
| SDK API Version | `1` |
| 权限 | `storage`, `notify`, `windowWatcher` |
| 依赖能力 | `cap:profile.slot@1` |

## 架构说明

- 纯跨品牌功能扩展，仅通过 Capability Bus 消费目标设备提供的 `cap:profile.slot@1` 能力，不绑定任何特定硬件协议。
- 支持切入指定游戏/应用自动切换板载槽位与切回桌面自动回退；停用或卸载时立即释放监听资源。

## 当前状态

> 仓库已完成初始化，待扩展源码与签名包验收后正式推送发布。

## 相关链接

- 主程序底座：[OpenFlux-Hub/openflux-hub](https://github.com/OpenFlux-Hub/openflux-hub)
- 官方扩展索引：[OpenFlux-Hub/extension-registry](https://github.com/OpenFlux-Hub/extension-registry)
- 开源协议：MIT License
