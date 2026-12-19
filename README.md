# LiteMonitor Xiaomi EV Mate Plugin

Xiaomi EV Mate车况监控插件，适用于 [LiteMonitor](https://github.com/Diorser/LiteMonitor) 项目，数据来自自部署的 [Xiaomi EV Mate](https://github.com/Ponyix/xiaomiev-mate) Open API。

## 安装方法

1. 将 `XiaomiEV.json` 复制到 LiteMonitor 的 `resources/plugins/` 目录
2. 重启 LiteMonitor，或在设置页点击「重载插件」
3. 在插件设置页找到「XiaomiEVMate插件」，添加插件实例
4. 填写全局设置（服务地址、API Key、车辆序号），再添加目标选择要显示的项

### 刷新频率

- 默认每 5 分钟刷新一次，避免触发服务端限频
- 可在插件设置中调整，最低 60 秒
- 车辆列表缓存 60 分钟

## 开源协议

MIT License

## 相关项目

- [LiteMonitor](https://github.com/Diorser/LiteMonitor) - 桌面监控工具
- [Xiaomi EV Mate](https://github.com/Ponyix/xiaomiev-mate) - Xiaomi EV Mate 服务
