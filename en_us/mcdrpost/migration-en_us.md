# MCDRpost Migration

## Introduction

This is the upgrade tool for MCDRpost 2.x -> 3.x

Due to Minecraft 1.20.5 using a new components system to replace the original tag, 
MCDRpost 2.x cannot execute the `item replace` command. Therefore, xieyuen重构了数据文件结构 in the 3.3.0 version update,
which causes incompatibility issues between the old and new versions.

> [!IMPORTANT]
> This migration script cannot change the original data structure
> 
> If you need to upgrade your Minecraft server from below 1.20.5 to 1.20.5 or above,
> players need to clear the transit station, otherwise **unclaimed items will be *unobtainable* due to tag structure errors**

## Usage

Place `migration.py` in the MCDR root directory, double-click to open or enter `python migration.py` in the command line and run it.

Then follow the prompts in the command line to enter the path of the order data file (usually `config/MCDRpost/PostOrders.json`, if you haven't changed the configuration), and wait for completion.

> [!NOTE]
> If you haven't changed the configuration, you can leave the order data file path blank when entering it