# 气压创伤

## 来自他们的 [Steam Description](https://store.steampowered.com/app/602960/Barotrauma/)

Barotrauma 是一款 2D 合作生存恐怖潜艇模拟器，灵感来自《FTL： Faster Than Light》、《Rimworld》、《Dwarf Fortress》和《Space Station 13》等游戏。这是一款科幻游戏，将布偶物理和外星海怪结合在一起，并融合了团队合作和存在主义恐惧。

## 服务器端口

以表格格式运行服务器所需的端口。

|端口 |默认 |
|------------|---------|
|游戏移植版 |27015 |
|查询端口 |27016 |

**警告
您必须编辑serversettings.xml文件中的端口和服务器设置，否则您的服务器将无法工作！**

## 没有控制台

Barotrauma 服务器目前没有服务器控制台，它只会刷出随机消息。你必须把自己添加为管理员，并在游戏内输入命令。管理员文件位于 Data/clientpermissions.xml，示例配置如下。

```<?xml version="1.0" encoding="utf-8"?>
<ClientPermissions>
  <Client
    name="YOUR INGAME NAME HERE"
    steamid="YOUR STEAM64ID here"
    preset="Admin" />
</ClientPermissions>
