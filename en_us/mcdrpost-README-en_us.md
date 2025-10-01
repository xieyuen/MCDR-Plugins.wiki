 # MCDRpost

## Copyright Information

- Original author: [Flyky](https://github.com/Flyky)
- Original repository: [MCDRpost](https://github.com/Flyky/MCDRpost)
- Maintainer: [xieyuen](https://github.com/xieyuen)
- LICENSE: GPL 3.0

## Update Information

> [!WARNING]
> 1. Version `2.x` of the plugin has stopped updating and does not support Minecraft 1.20.5 or higher versions<a href="#fn1">[1]</a>
> 2. Version `3.x` of the plugin is incompatible with the old version (`2.x`). It is recommended to clear the transit station when upgrading to the new version or manually change the data structure

*Added on 2025 6th Sept.*: Automatic upgrade conversion of old version data files has been implemented, see [Migration Guide](mcdrpost-migration-en_us) or [release](https://github.com/xieyuen/MCDR-Plugins/releases/tag/mcdrpost-migration)

- If you load the new version directly, the old order data cannot be loaded, but the original data still exists, and a new empty file `orders.json` will be created to store order data

## Introduction

A MCDR plugin for post/teleport items  

[-> MCDReforged <-](https://github.com/Fallen-Breath/MCDReforged)

![MCDRpost help](https://s1.ax1x.com/2020/04/16/Jk8ysP.png)

## Dependencies

- Python >= 3.10
- MCDReforged >= 2.15.0
- [Minecraft Data API](https://github.com/MCDReforged/MinecraftDataAPI) any version
- Minecraft >= 1.13 (if not using custom Handler)<a href="#fn2">[2]</a>

> [!IMPORTANT]
> We highly recommend enabling RCON for the server

## Installation

Place the downloaded `.mcdr` plugin file from releases or catalogue into the plugins directory to load

> [!NOTE]
>
> In MCDR, you can directly use
>
> ```
> !!MCDR plugin install mcdrpost
> ```
>
> to install MCDRpost, which is also the recommended approach

## Features

**Using this plugin, you can send offhand items to other players**  
You can also send to offline players (but the player must have joined the server before)  
*You can't send to yourself~*

- After a player sends an item, the item (order) will be stored in the 【Transit Station】
- The recipient needs to collect the order to receive the item, after which the order will be deleted from the 【Transit Station】
- Orders that have not been collected can be cancelled, the item will be returned from the 【Transit Station】, and the order will be deleted
- There is an upper limit to the number of orders each person can store in the 【Transit Station】 to prevent abuse such as using mail delivery as storage
- If you wonder why we must use the offhand for sending and receiving, because:
    - Using `give` to transfer to any slot on the body, if there are many items on the body, it's troublesome to find the transferred item, and it's not easy to identify which item was transferred back
    - If the body is full, you can't get the item with `give`, preventing careless geniuses
    - The plugin checks and prompts for offhand items before transferring and receiving, so you don't have to worry about directly replacing the original offhand item
    - Why not transfer the currently held main hand slot? ~~Because lazy 2333~~

## Usage

|             Command              |        Abbreviation         | Description                                                 |
|:--------------------------------:|:---------------------------:|:------------------------------------------------------------|
|             `!!post`             |           `!!po`            | Show help information                                       |
| `!!post post <player> [comment]` | `!!po p <player> [comment]` | Send offhand item, comment optional                         |
|    `!!post receive <orderid>`    |     `!!po r <orderid>`      | Receive item of entered order ID to offhand                 |
|    `!!post cancel <orderid>`     |     `!!po c <orderid>`      | Cancel order, only when the other party hasn't collected it |
|        `!!post post_list`        |          `!!po pl`          | List sent items                                             |
|        `!!post list post`        |       `!!po ls post`        | List sent items                                             |
|      `!!post receive_list`       |          `!!po rl`          | List received items                                         |
|      `!!post list receive`       |      `!!po ls receive`      | List received items                                         |
|      `!!post list players`       |      `!!po ls players`      | List registered players                                     |
|   `!!post player add <player>`   |                             | Register a new player                                       |
| `!!post player remove <player>`  |                             | Remove a registered player                                  |

*In the commands above, `r` represents `receive`, `p` represents `post`, `l` represents `list`, `c` represents `cancel`*

*Added in version 3.1.0:* Support for full command names, e.g. `!!po post Flyky full-name-support`

*Added in version 3.1.0:* The `list` subcommand adds `post` `receive`, equivalent to `!!po pl` and `!!po rl`

## Configuration File

The MCDRpost configuration file (limited to v3.0.0 or above) is located at `config/MCDRpost/config.yml`
However, older versions (2.1.1 or below) do not have a configuration file, please modify `mcdrpost/__init__.py` in the plugin manually

**Click to jump quickly**

- [2.x](#211-and-below)
- [3.x](#300-version-or-above)

### 2.1.1 and below

For versions 2.1.1 and below, **Flyky did not provide a configuration file**, to configure you need to edit `mcdrpost/__init__.py`

In the `mcdrpost/__init__.py` file, Lines 13 ~ 17, there are the following five lines of code

```python
Prefix = '!!po'
MaxStorageNum = 5  # Maximum storage orders, set to -1 for unlimited
SaveDelay = 1
OrderJsonDirectory = './config/MCDRpost/'
OrderJsonFile = OrderJsonDirectory + 'PostOrders.json'
```

These attributes are the configuration, meanings shown in the table below

|     Attribute      | Type  |                Default                | Description                                           |
|:------------------:|:-----:|:-------------------------------------:|:------------------------------------------------------|
|       Prefix       | `str` |               `'!!po'`                | Plugin command prefix                                 |
|   MaxStorageNum    | `int` |                  `5`                  | Maximum storage orders per player, -1 for unlimited   |
|     SaveDelay      | `int` |                  `1`                  | Save once every `SaveDelay` new orders                |
| OrderJsonDirectory | `str` |        `'./config/MCDRpost/'`         | Folder where order data files are stored              |
|   OrderJsonFile    | `str` | `'./config/MCDRpost/PostOrders.json'` | Name of the order data file, should be a `.json` file |

> [!NOTE]
> Please don't touch `command_item = -2` at Line 18, this is used for automatic version detection

### 3.0.0 version or above

In version 3.0.0, [xieyuen](https://github.com/xieyuen) refactored the plugin modularly,
configuration is no longer hardcoded in the code, but placed in the configuration file `config.yml`

The following [Configuration Table](#configuration-table) shows the content of the latest version configuration file

#### Configuration Table

|     Attribute      | Python Type |       Default        | Description                                    |
|:------------------:|:-----------:|:--------------------:|:-----------------------------------------------|
|    allow_alias     |   `bool`    |        `true`        | Whether to allow aliases                       |
|      auto_fix      |   `bool`    |       `false`        | Whether to automatically fix orders            |
|   auto_register    |   `bool`    |        `true`        | Whether to automatically register new players  |
|    max_storage     |    `int`    |         `5`          | Maximum order storage, set to -1 for unlimited |
| receive_tip_delay  |   `float`   |        `3.0`         | Prompt delay                                   |
|  command_prefixes  | `list[str]` | `['!!po', '!!post']` | Command root nodes                             |
| command_permission |   `dict`    |          ~           | See [Permission Table](#permission-table)      |

> [!NOTE]
> After setting `allow_alias` to `false`, the `command_prefixes` configuration will be deprecated and locked to `!!po`<br>
> However, abbreviations for subcommands (such as `!!po ls`) are still valid

#### Permission Table

> [!NOTE]
> MCDReforged's permission system supports 5 permissions: `owner`, `admin`, `helper`, `user`, `guest`,
> When setting permissions, use 5 numbers 0~4 to represent permission levels,
> Where `0` represents `owner`, `1` represents `admin`, `2` represents `helper`, `3` represents `user`, `4` represents `guest`
>
>> Official documentation for this part can be found at https://docs.mcdreforged.com/en/latest/permission.html#overview

|  Attribute   | Default Permission | Description                                                       |
|:------------:|:------------------:|:------------------------------------------------------------------|
|     root     |         0          | Permission for root command                                       |
|     post     |         0          | Permission to send mail (also includes listing sent items)        |
|   receive    |         0          | Permission to receive mail (also includes listing received items) |
|    cancel    |         0          | Permission to cancel mail                                         |
| list_orders  |         2          | Permission to get all order information in transit station        |
| list_players |         2          | Permission to get all registered players                          |
|    player    |         3          | Permission for `player` subcommand                                |

[Configuration file demo](https://gist.github.com/xieyuen/36f3c272d05b59ac6d0fe9e8a690b312)

## Notes

- Some items with special complex NBT tags may not be transferable, and will prompt that no transferable item is detected, so just try it
- Without enabling RCON, the plugin may have some delays causing send/receive failures

> [!WARNING]
> ***DO NOT* transfer items with vanilla illegal stack counts!!!**<br>
> For example, using carpet mod to stack empty shulker boxes will cause the item to be unreceivable

> [!IMPORTANT]
> If your Minecraft server is upgrading from below 1.20.5 to version 1.20.5 or above, please have players clear the transit station,
> Because the order data nbt cannot be automatically converted to the new version's components, after upgrading the order items will be unobtainable due to tag structure changes

## Some Images

![po rl](https://s1.ax1x.com/2020/04/16/Jk0WnJ.png)<br>
![po r](https://s1.ax1x.com/2020/04/16/Jk0fB9.png)<br>
![po p](https://s1.ax1x.com/2020/04/16/Jk02X4.png)<br>

## API

> [!NOTE]
> This is custom content for advanced users. If you have no issues using the plugin, you can ignore this section

Click [here](mcdrpost-custom_handler-en_us) to go to the MCDRpost Custom Handler documentation

---

<a id="fn1">[1]</a> Minecraft 1.20.5 uses components instead of tag, causing commands to fail to execute, see Flyky/MCDRpost#10 for Minecraft error. <a href="#top">↑</a>

<a id="fn2">[2]</a> Theoretically, using custom Handler can adapt to any version, but the plugin **itself does not support** versions below 1.13, see [Custom Handler](mcdrpost-custom_handler-en_us) for reasons. <a href="#top">↑</a>
