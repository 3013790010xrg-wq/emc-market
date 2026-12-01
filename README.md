# EMC Market

EMC Market 是 Minecraft 1.20.1 Forge 的 ProjectE 附属模组。它提供独立的股票交易桌和 FX 交易桌，使用 ProjectE 转换桌的 EMC 余额交易。

## 安装

将 GitHub Releases 中的安装 JAR 和 ProjectE PE1.0.1 放进实例的 `mods` 文件夹。已有旧版时，用新版 JAR 替换它。本版本在 Forge 47.4.23 的单人存档中通过实测。

[ProjectE PE1.0.1 下载页](https://www.curseforge.com/minecraft/mc-mods/projecte/files/4901949)

## 使用

合成并放置交易桌后右键打开。股票交易桌的底排中间需要暗物质，FX 交易桌同一位置需要红物质。有指令权限时可以用 `/give @s emcmarket:trading_desk` 和 `/give @s emcmarket:fx_trading_desk` 取得。

界面右上角可切换 1× 现货、2×、3× 或 5× 杠杆。杠杆开仓扣除保证金和手续费，平仓所得优先偿还融资。若 ProjectE EMC 余额持续为负，每过一个主世界游戏日，系统会从穿戴和手持装备中移除可回收 EMC 最低的一件，并用其价值抵债。

本模组代码由 Codex 实现。项目许可为 All Rights Reserved。
