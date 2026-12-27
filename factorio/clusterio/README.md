# Clusterio

## 引言

Clusterio(https://github.com/clusterio/clusterio)是一款集群的 Factorio 服务器管理器，提供实现 Factorio 跨服务器交互的工具。
它此前最为人所知的是实现跨服务器传输以及通过传送箱实现物品的云存储功能。
但这个功能已经从 Clusterio 中被移除，变成了它专门为 Clusterio 设计的插件，名为 [Subspace Storage](https://github.com/clusterio/subspace_storage)。

单独用 Clusterio 本身不会改变游戏玩法，你甚至可以用它来管理完全原版的 Factorio 服务器。
插件会对游戏中可见的变化进行模组处理，参见 [Plugins section](#plugins) 里的现成插件，你可以安装到 Clusterio 集群中。

## 特色

- 集群 Factorio 服务器管理允许您通过 Web 界面和命令行界面，管理 Factorio 服务器在物理服务器群中的运行。

- 用户列表管理，用于同步游戏内管理员、白名单用户以及封禁到集群中的所有服务器。

- 集成支持通过单一指标端点将整个集群的统计数据导出到 Prometheus。

- 广泛支持插件，利用 Clusterio 的通信骨干为 Factorio 添加您的跨服务器功能。

## 设置

Clusterio 采用控制器/主机系统架构，由控制器服务器运行 Web 界面，并控制哪些主机运行哪些实例。

控制器服务器运行一个 Web 服务器，该服务器需要被用户访问以便进行集群管理，其他节点也需要访问以管理他们。

主机服务器运行的是 Factorio 服务器，目前需要手动导入任何模组，包括 Clustorio Library(https://mods.factorio.com/mod/clusterio_lib)和 Subspace Storage(https://mods.factorio.com/mod/subspace_storage)的 Factorio 模组。

两者都只需要一个端口。

服务器模式控制服务器是控制器还是主机，每个变量都按需要标记为控制器、主机或全部。请确保填写所有必需变量。

先设置控制器服务器，然后生成主机服务器连接所需的控制器 URL 和控制器令牌。

其他配置选项可在 config-Controller.json 和 config-Host.json 中找到，视情况而定。

集群的更改仅会在优雅停止时写入数据库。

## 服务器端口

Clusterio 需要单一端口

|端口 |默认 |
|------------|------------|
|控制器 HTTP|8081 |
|主持游戏 |34197 |
