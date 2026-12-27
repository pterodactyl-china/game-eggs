# Nova-Life：昂布瓦斯

<!--Please remove these comments and irelevent parts for the server egg your adding before summiting a PR request-->
《Nova-Life： Amboise》是一款多人角色扮演模拟游戏。创建你的角色，开启你的第二人生！

## 安装/系统要求
<!--Make changes to reflect the server minimum/recommended hardware specs-->
| |最低限度 |推荐 |
|---------|---------|---------|
|处理器 |*仅限 AMD64,250% CPU* |*350% CPU* |
|RAM |*8GiB* |*9GiB* |
|存储 |*6GiB* |*8GiB* |
|网络 |*任何* |*/* |
|游戏所有权 |*不需要* |*如果你想上传自己的存档，必备* |

## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|---------|---------|
|游戏 |7777 |

### 注释

<!--Notes about the server ports.-->
7777 是默认端口，但可以使用任何端口。

预设在安装时基于 `Server Name` 变量在 `/home/container/Servers/<server_name>` 创建了默认服务器，并在配置文件中设置端口和最大玩家数。

因为目录会变，如果你上传了自己的 `life.db` 和 `/home/container/Servers/<server_name>/Config/server.json`，我们就无法解析端口，所以你必须手动把游戏端口设置为分配的端口，或者更改服务器名，点击重新安装，然后替换客户端生成的 `life.db` 文件。


### 变量解析

如上所述，客户端能看到并更改的所有变量只有在重新安装时才会生效。

### 错误

由于这款游戏和服务器还在开发中，主机上会出现许多错误，这些可以放心忽略。
