# SuperTuxKart

SuperTuxKart 是一款 3D 开源街机赛车游戏，拥有多种角色、赛道和模式可供游玩。

## [Documentation](https://github.com/supertuxkart/stk-code/blob/master/NETWORKING.md)

本质上，这是常规 SuperTuxKart 客户端的标准版本，但在编译时带有一个特殊标志，生成一个无图形界面的二进制文件，针对体积和内存使用进行了优化。

## 安装说明

第一次安装会花点时间，因为游戏的源代码和资源需要下载，游戏可执行文件还需要编译。

## 安装/系统要求
| |最低限度 |推荐 |
|---------|---------|---------|
|RAM |1GiB |1GiB |
|存储 |3GiB |5GiB |

## 服务器端口

|端口 |默认 |
|---------|---------|
|游戏 |2759 |

### 注释

要更改服务器设置，请先停止服务器，然后编辑容器根目录中的“config.xml”文件。完成后保存文件并启动服务器。

2759 是默认端口，但可以使用任何端口。你需要在config.xml文件里手动更改它。

要更新服务器（只在游戏代码或资源更新时才需要进行），作为管理员，在面板中进入 SuperTuxKart 服务器>服务器>管理>重装。如果你是标准用户，请进入 SuperTuxKart 服务器>设置>重新安装服务器。这样会下载更新后的代码/资源（应该排除那些没有被更改的内容），并重新编译可执行文件。

目前这是为运行本地局域网服务器而设置的。要将其设为 WAN 服务器（可在 SuperTuxKart 在线大厅列表中获取），请阅读此链接中的文档并对 [startup command](https://github.com/supertuxkart/stk-code/blob/master/NETWORKING.md) 进行必要的修改。
