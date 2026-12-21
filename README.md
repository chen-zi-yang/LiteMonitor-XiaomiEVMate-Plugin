# LiteMonitor Xiaomi EV Mate Plugin

Xiaomi EV Mate车况监控插件，适用于 [LiteMonitor](https://github.com/Diorser/LiteMonitor) 项目，数据来自自部署的 [Xiaomi EV Mate](https://github.com/Ponyix/xiaomiev-mate) Open API。

## 安装方法

1. 将 `XiaomiEV.json` 复制到 LiteMonitor 的 `resources/plugins/` 目录
2. 重启 LiteMonitor
3. 在插件设置页找到「Xiaomi EV Mate插件」，勾选启用选项
4. 填写全局设置（服务地址(项目公网可访问的地址，地址最后不要添加斜杠)、API Key(个人中心-基本信息-开放API生成)、车辆序号(默认第一辆车为0，第二辆为1以此类推)），再添加目标选择要显示的项

### 刷新频率

- 默认每 5 分钟刷新一次，避免触发服务端限频
- 可在插件设置中调整，最低 60 秒
- 车辆列表缓存 60 分钟

## 开源协议

MIT License

## 相关项目

- [LiteMonitor](https://github.com/Diorser/LiteMonitor) - 桌面监控工具
- [Xiaomi EV Mate](https://github.com/Ponyix/xiaomiev-mate) - Xiaomi EV Mate 服务
