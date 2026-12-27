# 《无冬之夜：增强版》

在这款畅销的《龙与地下城》角色扮演游戏中重返被遗忘的国度。将《永夜之夜钻石版》的所有内容与全新增强功能结合在一起。包含100+小时屡获殊荣的冒险体验，以及打造自己作品的工具！

请注意，这是一个非常古老的32位应用程序。文档和支持有限。

> [!重要]
> 由于当前 Pterodactyl Wings 守护进程([git issue here](https://github.com/pterodactyl/panel/issues/3830))存在一个漏洞，你的 Wings 守护进程在运行此服务器时必须配置为使用 UID `1000`'。如果没有，那么服务器在打开时就会崩溃。总结：游戏默认当前用户存在，因为它用它来构建工作目录路径，默认情况下为容器创建的用户的UID为1000。

### 服务器端口

|端口 |默认 |
| ---- | ------- |
|游戏 |5121 |
|脚本调试器 |5122 |

## 内容与模块

这是一个基础服务器，没有任何内容。所有内容必须自给自足。你可以通过购买游戏并将数据复制到服务器来获取官方模块。你还可以从各个社区网站获取玩家自制的模块，其中最受欢迎的是 [Neverwinter Vault](https://neverwintervault.org/project/nwnee/module/land-thuul)。

### 安装官方数据

官方数据可以传输并在服务器上使用，但你必须拥有游戏副本才能获取数据。

1. 浏览到你本地安装的游戏。
2. 归档 `data/` 目录。
3. 在 Pterodactyl 中，导航到服务器视图并进入 `Files` 选项卡。
4. 将新的 `data.zip` 归档上传到服务器。
5. 将 `data.zip` 归档解封到 `data/` 目录中。

官方模块可在 `data/mod/` 找到

### 安装自定义模块

自定义模块是其他玩家制作并分发供玩家使用的模块。它们形态各异，而且在互联网上很容易找到。这方面最受欢迎的社区是 [Neverwinter Vault](https://neverwintervault.org/project/nwnee/module/land-thuul)。

假设你正在使用 [Neverwinter Vault](https://neverwintervault.org/project/nwnee/module/land-thuul)，找到你想下载的模块。下载相应文件并将其上传到服务器上的相应目录。所有自定义模块（以及一般自定义数据）都存放在 `user` 目录中。

下表显示了在自定义模块中可能找到的不同文件类型，以及它们需要放置在哪个目录中。有些模块可能会有所不同，要求将某些文件放入 `override` 文件夹中。务必阅读模块的描述和任何 README 文件，以确保它们的位置正确。

|文件类型 |文件夹 |目的 |
| --- | --- | --- |
|`.mod` |`user/modules` |模块主文件 |
|`.hak` |`user/hak` |额外游戏资源 |
|`.tlk` |`user/tlk` |讨论表（描述、名称等） |
|`.bic` |`user/localvault` |角色文件 |
|`.wav` / `.bmu` |`user/music` |音乐文件 |
