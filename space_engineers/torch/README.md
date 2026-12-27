# Space Engineers 火炬服务器

### 作者与撰稿人
|姓名 |GitHub 个人资料 |
| ------------- |-------------|
|gOOvER |https://github.com/gOOvER |


## 描述
Torch 是 SE Server Extender 的继任者，为服务器管理员提供了保持 Space Engineers 服务器顺畅运行所需的工具。它配备了带有实时管理工具的用户界面和插件系统，让你能完全按照自己的喜好运行服务器。Torch 还处于早期开发阶段，所以可能会有 bug 和不完整的功能。

**注意**
由于安装 winetricks，安装过程可能会花费一些时间。同样，服务器的第一次启动也需要时间。

**特别说明**
安装后，服务器会从该仓库加载基础世界和配置。只有这个世界被支持。
所有未定义在变量中的内容都可以直接编辑到配置文件 /config/SpaceEngineers-Dedicated.cfg 和 config/Saves/World/Sandbox.sbc 里。

## 服务器端口

默认服务器端口如下所示，但主端口、Steam 和 API 端口可以是任意端口。

|端口 |默认 |
|-------|---------|
|游戏 |27016 |
|Steam |8766 |
|API |8081 |

## 最小服务器设置

### RAM

这台服务器大约需要 6GB。

根据开发者提供的信息：[See here](https://www.spaceengineersgame.com/dedicated-servers/)

### 磁盘

此服务器约占用 7GB 磁盘空间。

### 更新

因为这个预设里的一些逻辑发生了变化。已经建好的服务器需要手动更新。

**这必须为每个服务器手动完成！！**

1. 停止服务器。
2. 把已经要求的预设更新到新版。
3. 将已创建服务器的启动时间（在管理员侧的启动选项卡中）更改为：`export WINEDLLOVERRIDES="mscoree=n,b;mshtml=n,b"; wine /home/container/Torch.Server.exe -noupdate -nogui -console`
4. 在同一标签页（左下角）将 Docker 图像更改为：`ghcr.io/Ptero-Eggs/yolks:wine_latest`
5. 将变量 `WINETRICKS_RUN` 的相关条件更改为：`vcrun2022 corefonts dotnet48`
6. 删除 `.wine` 和 `.cache` 文件夹。
7. 重新启动服务器。
