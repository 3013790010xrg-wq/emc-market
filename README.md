# EMC Market

EMC Market 是 ProjectE 的 Minecraft Java 版附属模组。它提供独立的股票交易桌和 FX 交易桌，使用 ProjectE 转换桌的 EMC 余额交易。

## 安装

将对应版本的安装 JAR 和 ProjectE 放进实例的 `mods` 文件夹。升级时替换旧版 EMC Market JAR。

| Minecraft | 安装包 | 模组加载器 | Java | ProjectE |
| --- | --- | --- | --- | --- |
| 1.21.1 | [EMC Market 1.3.1](https://github.com/3013790010xrg-wq/emc-market/releases/download/v1.3.1/emc-market-1.21.1-1.3.1.jar) | NeoForge 21.1.119 或更高的 21.1.x | 21 | [PE1.1.0](https://www.curseforge.com/minecraft/mc-mods/projecte/files/6611984) |
| 1.20.1 | [EMC Market 1.3.0](https://github.com/3013790010xrg-wq/emc-market/releases/download/v1.3.0/emc-market-1.20.1-1.3.0.jar) | Forge 47.x | 17 | [PE1.0.1](https://www.curseforge.com/minecraft/mc-mods/projecte/files/4901949) |

1.21.1 的 1.3.1 修复了开启菜单背景模糊时，交易桌和银行界面文字及图表发糊的问题。

## 使用

合成并放置交易桌后右键打开。股票交易桌的底排中间需要暗物质，FX 交易桌同一位置需要红物质。有指令权限时可以用 `/give @s emcmarket:trading_desk` 和 `/give @s emcmarket:fx_trading_desk` 取得。

界面右上角可切换 1× 现货、2×、3× 或 5× 杠杆。杠杆开仓扣除保证金和手续费，平仓所得优先偿还融资。

打开任意一张交易桌，点击「银行」即可存取 EMC。两张桌共用个人储蓄账户。存款每个主世界游戏日计息 1%，向下取整。钱包成为负数时，银行优先用存款还债。

若余额持续为负，每过一个主世界游戏日，系统会从穿戴和手持装备中移除可回收 EMC 最低的一件，并用其价值抵债。若没有可抵债装备，生命上限降低 30%，每秒刷新挖掘疲劳 I 和缓慢 I。还清欠款或装备上可抵债物品后，生命上限恢复，效果自然消退。

本模组代码由 Codex 实现。项目许可为 All Rights Reserved。
