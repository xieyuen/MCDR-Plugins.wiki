# Changelog

## [3.3.3-alpha.3]

### Fixed

- Fixed the issue where the player command did not respond

## [3.3.3-alpha.2]

### Changed

- Dropped support for versions 1.9~1.13, when the server uses versions in this range, only externally registered Handlers will be used

## [3.3.2-rc.2] - 2025-09-21

### Added

- Added error messages to ensure user experience

### Removed

- Removed meaningless `__all__` variable

## [3.3.2-rc.1] - 2025-09-21

### Fixed

Fixed the issue where players could not receive items

## [3.3.2-beta5] - 2025-09-20

### Changed

- Refactored the `AbstractVersionHandler` class
    - Removed `item2str` and `dict2item` methods
    - Added (abstractmethod) `get_offhand_item` method
    - `is_builtin` is no longer a property but a classmethod
- Refactored `BulitinVersionHandler`
    - Added `get_offhand_item` implementation
    - Added `replace` implementation (only overridden in `Since9Handler`)
    - Added (abstractmethod) `item2str` method
    - Added (abstractmethod) `dict2item` method

### Added

- Added `DefaultVersionHandler` class and exposed it to the API
- API
    - Exposed `DefaultVersionHandler` class
    - Exposed `OFFHAND_CODE` constant

## [3.3.2-beta4]

### Added

- Implemented custom Handler

## [3.3.2-beta3]

### Removed

- Removed `utils.types` module
- Removed some unused methods/functions
- Removed `reload` `save` commands and their permission configuration information

### Changed

- Renamed `before17` to `since9`
- Added `reload` subcommand to reload configuration files and order data

### Fixed

- Fixed deserialization failure issue
- Fixed translation errors when orders are invalid during plugin loading phase
- Fixed translation errors during plugin loading

## [3.3.2-beta2]

### Changed

- Refactored `version_handler` module

## [3.3.2-beta1]

### Removed

- Removed `reload` `save` commands and their permission configuration information

### Fixed

- Fixed translation errors during plugin loading

## [3.3.1]

### Changed

- Obtained authorization from Flyky to update MCDRpost information in the plugin repository

## [3.3.0]

> [!WARNING]
> This version is incompatible with older versions and requires updating data files

### Added

Support for Minecraft version 1.20.5 and above

- Changed the storage method of items in orders, making the breakdown more detailed

## [3.2.1]

### Changed

- Using new features of MCDR 2.15.0, MCDRpost no longer supports versions below 2.15.0

## [3.2.0]

### Added

- Added configuration for automatic registration of new players upon login

## [3.1.2]

### Added

- Added permission configuration for commands

## [3.0.0]

### Changed

Refactored old code, specifically including:

- Modular refactoring
- Implemented MCDRpost main functions using object-oriented approach
- Added configuration file
- Modified the original order management system, using `server.load_config_simple` and `server.save_config_simple` to implement loading and saving of order data
- Split the lengthy `__init__.py`, replacing it with several Managers

## [2.1.1]

### Fixed

- Fixed the issue where the plugin could not load (Flyky/MCDRpost#8)