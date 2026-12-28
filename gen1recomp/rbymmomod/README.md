# RBY MMO Hub（Gen1Recomp）

Pterodactyl 预设用于独立的**RBY MMO Hub**服务器，由Gen1Recomp和RBYMMOMod使用。

## 上游项目

- **Gen1Recomp：** https://github.com/pret/pokered
- **RBYMMOMod：** https://github.com/alamops/RBYMMOMod
- **RBY MMO Hub文档：** https://github.com/alamops/RBYMMOMod/blob/main/server/README.md

有关集线器、配置、网络、连接代码和可用命令的完整信息，请参阅上游 RBYMMOMod 服务器文档。

## 服务器配置

预设会暴露枢纽的主要环境变量：

|变量 |默认 |描述 |
|---|---:|---|
|`RBY_MMO_MAX` |`4` |最多玩家人数，2–64 |
|`RBY_MMO_LOG_LEVEL` |`info` |枢纽日志级别 |
|`RBY_MMO_GENERATION` |`1` |`1` = RBY， `2` = GSC |
|`SERVER_JOIN_CODE` |`(blank)` |可选的 6 字符字母数字连接代码。留空以自动生成代码 |

生成变量可编辑，因此同一预设可用于任一世代。

首次启动时，预设会自动初始化集线器配置，并在 SERVER_JOIN_CODE 空白时生成连接代码。

## 加入代码

将SERVER_JOIN_CODE设置为6个字符的字母数字代码，这样玩家连接集线器时必须使用该代码。留空，这样网关会自动生成代码。

要查看已配置的代码：

    节点服务器/bin/rby-mmo-hub.js 邀请列表 --揭示

有关更多集线器命令和配置选项，请参阅上游服务器文档。

## 服务器 端口

集线器使用单一 TCP 端口。

|端口 |默认 |协议 |必填 |
|---|---:|---|---|
|游戏 / 中心 |7788 |TCP |是的 |