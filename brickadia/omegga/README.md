# 布里卡迪亚（奥梅加）

[Omegga](https://github.com/brickadia-community/omegga) 是一个服务器封装器、自动化工具，并且
[Brickadia](https://brickadia.com/) 的插件跑道。它运行专用服务器，添加一个
API 插件，适用于 JavaScript、TypeScript 以及任何支持 JSON-RPC 并服务网络的程序
主机、玩家、插件和存档的界面。

Omegga 是一个运行并更新 Brickadia 本身的 Node 应用程序，所以安装脚本
将 node、Omegga、SteamCMD 和游戏安装到 Omegga 拥有的路径中。奥梅加接手
从那里更新：它保存服务器，停止服务器，更新，启动服务器，并恢复世界，
容器无需重启。

## 服务器 端口

Omegga需要**两份分配**。Brickadia 会向主服务器报告其已配置的 端口，
所以游戏端口必须是已发布的，网页界面无法共享它。

|姓名 |默认 |注释 |
|---------|---------|-------|
|游戏 |7777 |主要分配。Brickadia，UDP |
|Web UI |8080 |第二次分配。将 `OMEGGA_PORT` 设置为它 |
|指标 |9000 |第三次分配，仅在 `METRICS_ENABLED` 为真时 |

## 托管令牌

`BRICKADIA_TOKEN` 是必填的。在 <https://brickadia.com/account/tokens> 生成一个并粘贴
它被输入到“启动”选项卡上的**Brickadia托管令牌**中。奥梅加从环境里读出
每次启动并传递给服务器，因此它会留在面板中，永远不会写入
音量。

## 配置文件

|  文件 | 目的 |  路径 |
|-----------|---------|---------|
|omegga-config.yml |Omegga 配置 |/home/container/omegga-config.yml |
|GameUserSettings.ini |服务器常规配置 |/home/container/data/Saved/Config/LinuxServer/GameUserSettings.ini |
|RoleSetup2.json |服务器用户角色权限 |/home/container/data/Saved/Server/RoleSetup2.json |

The egg keeps `server.port` and `omegga.port` in `omegga-config.yml` in sync with the
分配。那个文件里的其他内容都可以由你编辑，包括 `server.steambeta` for a
Steam Beta 分支。

Omegga 的网页界面默认为 `https`，并附有自签名证书，因此浏览器会先发出警告
来看看。在分配前放置一个反向代理，以便使用真实证书。

## 注释

- **启动时更新 Omegga** 每次启动时都会从 npm 重新安装 `OMEGGA_VERSION` 中的版本。
  关闭它以将副本钉在 `node_modules` 中，这样服务器也能在 npm 启动时启动。
  无法触及。无论如何，Brickadia 的更新都是 Omegga 自己的。
- **节点版本**将在下一次重新安装时生效，因为该节点已安装到卷中。
- 插件通过 `omegga install <url>` 或 `/plugin install <url>` 安装
  控制台，进入 `/home/container/plugins`。`/plugin update` 会更新它们。两者都不需要
  图像中的 `git` 二进制，基于 Omegga 1.17.0。
- 仅限 amd64：Brickadia 没有 ARM 服务器构建。
