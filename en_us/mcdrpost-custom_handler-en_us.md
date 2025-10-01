# MCDRpost API: Custom Handler

Generally, MCDRpost can adapt to most servers, but for some special cases (such as adapting to version 1.9)<a href="#fn1">[1]</a>, MCDRpost may not meet the requirements.
Considering the compatibility of the plugin with Minecraft, the plugin exposes certain APIs for adapting to some special Minecraft servers.

## Core API Overview

MCDRpost provides the following core APIs:

- VersionHandler classes
    - [AbstractVersionHandler](#abstractversionhandler-abstract-class)
    - [DefaultVersionHandler](#defaultversionhandler-implementation-class)
- Functions
    - [register_handler](#register_handler-function)
- Data types
    - [Item](#item-data-type)
    - [Environment](#environment-data-type)
- Constants
    - [OFFHAND_CODE](#constants)

## Import Method

You can use the following method when importing:

```python
from mcdrpost.api import *
```

Of course, if you don't want to pollute global variables, you can also do this:

```python
from mcdrpost import api as mcdrpost
```

---

Below is a detailed introduction to the APIs

## AbstractVersionHandler Abstract Class

`AbstractVersionHandler` is an abstract class. By inheriting and implementing the internal methods, you can adapt to your own Minecraft server.

> [!NOTE]
> If you use a custom VersionHandler, MCDRpost always prioritizes your Handler,
> unless the Minecraft version does not support your Handler

This abstract class defines two abstract methods that must be implemented:

- [`replace`](#replace-abstract-method): Implement item replacement command
- [`get_offhand_item`](#get_offhand_item-abstract-method): Get player's offhand item information

### replace Abstract Method

Implement item replacement command

```python
@abstractmethod
def replace(self, player: str, item: Item) -> None: ...
```

**Parameters**

| Parameter | Type  | Description |
|:--------:|:----:|:-----------|
| player   | `str` | Player ID  |
| item     | `Item`| Item info  |

This method needs to implement the item replacement command, with parameters being the player's name and item information.

### get_offhand_item Abstract Method

Get player's offhand item information

```python
@abstractmethod
def get_offhand_item(self, player: str) -> Item: ...
```

**Parameters and Return Value**

| Parameter | Type  | Description |
|:--------:|:----:|:-----------|
| player   | `str` | Player ID  |
| Return   | `Item`| Item info  |

This is the method MCDRpost uses to get the player's offhand item information.

The API provides a constant `OFFHAND_CODE` representing the offhand position.

## DefaultVersionHandler Implementation Class

```python
class DefaultVersionHandler(AbstractVersionHandler): ...
```

This is a simple Handler provided by MCDRpost for `1.17 <= Minecraft version < 1.20.5`.

## register_handler Function

Register custom Handler

```python
def register_handler(handler: type[AbstractVersionHandler], 
                     checker: Callable[[Environment], bool]) -> None: ...
```

**Parameters**

| Parameter | Type | Description |
|:--------:|:---:|:-----------|
| handler  | `type[AbstractVersionHandler]` | Handler class to register |
| checker  | `Callable[[Environment], bool]` | MCDRpost will only use this handler when checker returns True |

When you implement a custom Handler, you need to register it with MCDRpost, otherwise the plugin won't use your Handler.

Note that the checker parameter is a function that determines whether your Handler is effective. The parameter is an [Environment](#environment-data-type) object, returning a boolean value.

## Item Data Type

This is the data structure MCDRpost uses to store item information, containing three attributes:

```python
class Item(Serializable):
    id: str
    count: int
    components: dict
```

| Attribute  | Type  | Description |
|:---------:|:----:|:-----------|
| id        | `str` | Item id, note to include namespace, e.g. `minecraft:diamond` |
| count     | `int` | Item quantity |
| components| `dict`| Item nbt/components information |

## Environment Data Type

Here is the environmental information read by MCDRpost. You can also get the PluginServerInterface instance through Environment._server.

```python
class Environment:
    server_version: Union[str, None]
    is_rcon_running: bool
    mcdr_handler: str
```

| Attribute/property | Type | Description |
|:-----------------:|:---:|:-----------|
| server_version   | `Union[str, None]` | Minecraft server version, `None` when MCDR fails to get version info |
| is_rcon_running  | `bool` | Whether RCON is running |
| mcdr_handler     | `str` | Handler used by MCDR (equivalent to server type) |

## Constants

```python
OFFHAND_CODE = 'Inventory[{Slot:-106b}]'  # Offhand position code
```

## Usage Example

We recommend using a plugin to define your Handler. Here is an example of a single-file plugin:

```python
PLUGIN_METADATA = {
    'id': 'example_handler',
    'version': '1.0.0',
    'name': 'Example Handler',
    'author': 'xieyuen',
    'description': 'An example of custom handler',
    'dependencies': {
        'mcdrpost': '>=3.3.2-beta5'
    }
}


def on_load(_server, _old):
    import minecraft_data_api as api
    from mcdrpost.api import AbstractVersionHandler, Item, OFFHAND_CODE, register_handler

    class ExampleHandler(AbstractVersionHandler):
        def replace(self, player: str, item: Item) -> None:
            self.server.execute(f'item replace entity {player} with {self.item2str(item)}')

        @staticmethod
        def item2str(item: Item) -> str:
            return f'{item.id}{item.components} {item.count}'

        @staticmethod
        def dict2item(item: dict) -> Item:
            return Item(
                id=item['id'],
                count=item['Count'],
                components=item.get('tag', {})
            )

        def get_offhand_item(self, player: str) -> Item:
            item = api.convert_minecraft_json(
                self.server.rcon_query(
                    f'data get entity {player} {OFFHAND_CODE}'
                )
            )

            return self.dict2item(item)

    register_handler(
        ExampleHandler,
        lambda env: '1.20.5' > env.server_version >= '1.17'
    )
```

> [!NOTE]
> Defining in the `on_load()` function is to ensure MCDR can load the plugin correctly,
> because MCDR needs to read Metadata first to know that the plugin depends on MCDRpost, and at this time MCDRpost may not have been loaded yet
> Placing it in the function without running it can avoid problems caused by not loading MCDRpost with priority
>
> **Note: If it's a multi-file plugin, there's no such problem, just define it outside**

If you're using a multi-file plugin, you don't even need to define `on_load`, just define the Handler and register it in the entry point

example_handler/entry.py

```python
import minecraft_data_api as api
from mcdrpost.api import AbstractVersionHandler, Item, OFFHAND_CODE, register_handler


class ExampleHandler(AbstractVersionHandler):
    def replace(self, player: str, item: Item) -> None:
        self.server.execute(f'item replace entity {player} with {self.item2str(item)}')

    @staticmethod
    def item2str(item: Item) -> str:
        return f'{item.id}{item.components} {item.count}'

    @staticmethod
    def dict2item(item: dict) -> Item:
        return Item(
            id=item['id'],
            count=item['Count'],
            components=item.get('tag', {})
        )

    def get_offhand_item(self, player: str) -> Item:
        item = api.convert_minecraft_json(
            self.server.rcon_query(
                f'data get entity {player} {OFFHAND_CODE}'
            )
        )

        return self.dict2item(item)


register_handler(
    ExampleHandler,
    lambda env: '1.20.5' > env.server_version >= '1.17'
)
```

---

<a id="fn1">[1]</a> Before 1.13, there was no `/data` command, to get player items you need to install plugins on the server, but MCDR's main point is not to modify the server, so this plugin does not consider supporting older versions. <a href="#top">↑</a>