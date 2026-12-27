# 反恐精英 1.6 ReHLDS

## 描述
Counter-Strike 1.6 ReHLDS（逆向工程半衰期专用服务器）是原始 HLDS 的优化升级版本，旨在实现稳定性、性能和安全。它为托管《反恐精英 1.6》服务器提供了现代化平台，并对自定义插件和模块的支持有所提升。

这款预设提供了你使用 ReHLDS、MetaMod-R、AMX Mod X 及其他流行工具搭建 Counter-Strike 1.6 服务器所需的一切。




## 系统要求

|组件 |最低 |推荐 |
|--------------|---------------------|--------------------|
|处理器 |-                   |-                  |
|RAM |1 GB |2 GB |
|存储 |2 GB |5 GB |


## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|---------|---------|
|游戏 |27015 |
|来源：电视 |27020 |
|客户 |27005 |
|Steam |26900 |


27015 是默认端口，但可以使用任何端口。
唯一需要的端口是游戏移植，服务器完全可以运行，不需要其他配置。


## 模块

- **ReHLDS**：性能提升、碰撞保护及扩展功能。
- **MetaMod-R**：用于自定义服务器修改的插件加载器。
- **AMX Mod X**：服务器插件的高级脚本平台。
- **ReAPI**：通过新的原生功能增强插件功能。
- **ReGameDLL**：更新游戏库以提升功能。
- **Reunion**：一款 Metamod 插件，允许协议 47 和 48 非 Steam 客户端连接到 ReHLDS 服务器


## 注释

- 服务器安装包含默认配置文件，如 `server.cfg`、`listip.cfg` 和 `banned.cfg`。

有关进一步配置或插件的信息，请参阅官方的 [AMX Mod X documentation](https://amxmodx.org/) 或 [ReHLDS GitHub repository](https://github.com/dreamstalker/rehlds)。
