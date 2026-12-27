# Subnautica：氮氧改装

《深海迷航》是一款由Unknown Worlds Entertainment开发并发行的开放世界生存动作冒险电子游戏。
在游戏中，玩家可以在他们的飞船“极光号”坠毁在星球表面后，自由探索名为4546B星球的海洋。
多人游戏功能由模组“Nitrox”提供。这个模组目前还处于 alpha 版本，因此还没有完全稳定。

## 要求

- **Nitrox 1.8+** — 本预设不支持旧版本。
- 一个拥有Subnautica的Steam 账号。账户必须使用**基于电子邮件的**Steam Guard;SteamCMD 的 `+set_steam_guard_code` 流程不支持 Authenticator 应用。

## Steam Guard 安装流程

Steam Guard 代码为一次性使用且过期迅速。

1. 用 `STEAM_GUARDCODE` 空白触发第一次安装。SteamCMD 的登录失败，Steam 会把一个新的验证码发给账户持有人。
2. 将该代码粘贴到服务器启动页面上的 `Steam Guard Code` 变量中。
3. **重新安装**服务器** ——安装脚本会消耗代码并下载Subnautica。
4. 安装成功后清除 `Steam Guard Code` 字段;后续靴子就不需要了。

## 服务器端口

Nitrox 使用单一 UDP 端口。Pterodactyl 的默认分配会自动分配。

|端口 |默认 |协议 |
|--------|---------|----------|
|服务器 |任何 |UDP |

确保分配中包含 UDP。Nitrox 1.8 取消了以前必须是 ≥1024 端口的限制，所以节点允许的任何空闲端口都可以。

## 保存文件夹

存档文件夹被硬编码为 `nitrox_world`（在 `Save Name` 变量中只读显示）。文件托管在 `NitroxData/saves/nitrox_world/` 下。`Save Name` 变量被锁定是因为 Pterodactyl 的配置文件解析器不会在文件路径中模板化变量——更改它会破坏面板管理 `server.cfg` 的能力。

## 配置

预设通过变量管理这些 `server.cfg` 密钥（除非你想要预设不显示的选项，否则无需手动编辑）：

- `ServerPort`（来自面板分配）
- `SaveInterval`， `DisableAutoSave`
- `ServerPassword`， `AdminPassword`
- `GameMode`， `SerializerMode`
- `MaxConnections`、`DefaultPlayerPerm`、`DisableConsole`
- `AutoPortForward`

完整的 `server.cfg` 位于 `NitroxData/saves/nitrox_world/server.cfg`。服务器停止时可通过面板文件管理器编辑。其他未作为变量公开的 Nitrox 配置键可以直接在那里编辑。

## 已知局限

- **游戏内控制台无法通过面板控制台进行交互操作。** 在 Pterodactyl 的网页控制台中输入 `/op`、`/kick` 等信息将无法达到 Nitrox。这是上游——Nitrox的`ConsoleInputService`要求原始模式终端行为，而Pterodactyl Wings' TTY目前还不具备。在Pterodactyl社区中，一个基于 yolks 的封装方案正在跟进中。服务器本身运行良好;管理员命令目前必须由拥有管理员权限的玩家在游戏内下达。
- **优雅停止使用的是 SIGINT，而不是 `stop` 控制台命令。** 上述结果的后果。Pterodactyl 的“停止”按钮仍然有效——预设的停止配置设置为 `^C`，.NET Generic Host 会捕捉并转换成干净的保存+关机。

## 更新氮氧

将 `Nitrox Version` 变量设置为 `latest`（默认），然后重新安装以获取最新版本。如果需要锁定版本，请钉在特定标签上（例如 `1.8.1.0`）——有关标签的相关内容请参见 [Nitrox releases](https://github.com/SubnauticaNitrox/Nitrox/releases)。
