# Resonite 无头客户端
## 来自 https://resonite.com
潜入一个全新的数字宇宙，拥有无限可能，与世界各地的人们社交、闲聊，或者创造、开发任何东西。

# 通知

要使用这个预设，你需要一个测试码和一个 Steam 账号。目前，测试码只能通过访问Resonite Patreon(https://www.patreon.com/Resonite)并订阅“探索者”等级来获得。然后你就可以在游戏内给 Resonite 机器人发送“/headlessCode”，并收到测试版代码。账号还需要在库里包含 Resonite。如果你从未在这个 Steam 账号上安装过 Resonite，可以在 steamcmd 里运行 `app_license_request 2519830` 来实现这一点。
如需了解更多关于无头配置的信息，请在官方 Resonite Discord 询问：https://discord.gg/resonite

这款游戏不需要端口转发，而是在随机端口上使用 UDP NAT 打孔（和/或中继）。你可以在配置中强制使用`forcePort`指令实现直接连接的特定端口，但大多数通信是通过LiteNetLib（LNL）的NAT打孔完成的。