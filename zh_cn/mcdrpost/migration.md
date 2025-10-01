# MCDRpost Migration

## 介绍

这是 MCDRpost 2.x -> 3.x 的升级工具

由于 Minecraft 1.20.5 使用新的 components 系统替换了原来的 tag 标签，
导致 MCDRpost 2.x 无法执行 `item replace` 命令，因此 xieyuen 在 3.3.0 版本的更新中重构了数据文件结构，
这使得旧版与新版出现不兼容的问题

> [!IMPORTANT]
> 此迁移脚本不能够改变原有的数据结构
> 
> 如果您需要将自己的 Minecraft 服务端从 1.20.5 以下升级到 1.20.5 或以上，
> 需要让玩家清空中转站，否则**未领取的物品将由于标签结构错误导致*无法获取***

## 使用

把 `migration.py` 放到 MCDR 的根目录，双击打开或者在命令行中输入 `python migration.py` 并运行均可

接着在命令行中跟着提示输入订单数据文件的路径（通常是 `config/MCDRpost/PostOrders.json` 中，如果你没有改过配置的话），然后等待完成即可

> [!NOTE]
> 如果你没有改过配置，那么在填入订单数据文件的路径时可以留空
