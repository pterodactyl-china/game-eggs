# Rust DepotDownloader

Rust 的唯一目标就是生存。为此，你需要克服饥饿、口渴和寒冷等困难。生火。建个避难所。为了肉而杀动物。保护自己免受其他玩家伤害，杀了他们当肉。与其他玩家结盟并组建城镇。为了生存，不惜一切代价。

这是基于 SteamCMD 的 Rust 预设的替代方案，该系统安装并更新服务器时使用 [DepotDownloader](https://github.com/SteamRE/DepotDownloader) 而不是 SteamCMD。在那些SteamCMD不可靠的主机上很有用。

* 安装时会自动将 DepotDownloader 下载到 `depotdownloader/` 中，并重试失败的 Steam 下载。
* 启动时的更新仍然通过 Rust 镜像的入口点进行：安装时会放置一个小型 `steamcmd/steamcmd.sh` 脚本，用来运行 DepotDownloader。更新失败绝不会阻止服务器启动。将 `AUTO_UPDATE` 设置为 0 以跳过更新。
* `EXTRA_FLAGS` 在安装时以及每次更新时都会传递给 DepotDownloader，例如 `-branch staging` 用于运行临时部署分支。
* 氧化物和碳通过`FRAMEWORK`变量支持，如常规Rust 预设。

## 最低内存警告

服务器至少需要 4096MB 才能正常运行。
这主要只在启动时需要，一旦启动（取决于你的世界大小），它应该会消耗更少的资源。

## 服务器端口

运行服务器所需的端口。

|端口 |默认 |
|---------|---------|
|游戏 |28015 UDP |
|查询 |27017 UDP |
|RCON |28016 TCP |
|Rust+ 应用 |28082 TCP |

### 有关服务器更新的信息可在 [here](https://steamdb.info/app/258550/depots/) 中找到
