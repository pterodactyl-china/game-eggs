# Neos VR 无头客户端
## 来自 https://neos.com
正在开发 Neos，全名 neo spatium——新空间，一个高度协作的虚拟与增强现实元宇宙。

# 通知

要使用这个预设，你需要一个测试码和一个 Steam 账号。目前，测试版代码只能通过登录 Neos Patreon，订阅“Gunter”关卡，并将你的 Patreon 链接到 Discord 来获得。这样你就能看到 #headless 客户端通道，密码会在 -betapassword 之后的命令里被钉住。账号还需要在其游戏库中加入 Neos VR。如果你从未在这个 Steam 账号上安装过 Neos VR，可以通过在 steamcmd 里运行 `app_license_request 740250` 来实现这一点。
有关配置的更多信息请点击这里：https://wiki.neos.com/Headless_Client/Server

这款游戏不需要端口转发，而是在随机端口上使用 UDP NAT 打孔（和/或中继）。你可以在配置中强制设置某个端口用于直接连接，但大多数通信是通过使用 LiteNetLib（LNL）的 NAT 打孔完成的。