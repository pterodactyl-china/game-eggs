# Valheim BepInEx

## 作者与撰稿人
|姓名 |GitHub 个人资料 |请我喝杯咖啡 |
| ------------- |-------------|-------------|
|gOOvER |https://github.com/gOOvER |[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B0B351D0Q) |

## 瓦尔海姆

一款残酷的探索与生存游戏，适合1至10名玩家，背景设定在一个受维京文化启发的程序生成炼狱中。战斗、建造、征服，踏上配得上奥丁庇佑的传奇！
https://store.steampowered.com/app/892970/Valheim/

## BepInEx

BepInEx 是一个用于 Unity 模组的通用框架。BepInEx 包含工具和库
- 在游戏启动时将自定义代码（以下插件）加载到游戏中;
- 在不触及原始游戏文件的情况下，修补游戏内的方法、类甚至整个程序集;
- 配置插件并将游戏记录到想要的输出，比如控制台或文件;
- 管理插件依赖关系。

BepInEx 目前是 GitHub 上 Unity 上最受欢迎的模组工具之一。

这个包是预先配置好的，可用于Valheim的模组制作。
特别是，与基础 BepInEx 版本相比的更改包括：

- 已添加启用控制台的预配置 BepInEx.cfg。
- 为当前版本游戏添加了未简化的 Unity + 单声道 BCL DLL。更多信息请参见本问题评论。
- 更新了 Doorstop 配置和 BepInEx，允许加载未剥离的 DLL，而无需覆盖游戏 DLL。
- 新增了在 Linux 机器上运行游戏和专用服务器所需的脚本

## 自动模组下载
可以通过在 https://valheim.thunderstore.io/ 输入模组包的“依赖字符串”，自动从 modpack 中下载 mod

## 服务器端口

|端口 |默认 |
|-------|---------|
|游戏 |2456 |
|查询 |2457 |

## 更新
因为 `DOORSTOP_CORLIB_OVERRIDE_PATH=./unstripped_corlib;` 已经在本次预设的最新更新中从启动中移除。如果您的服务器已经运行，请手动更新启动程序。