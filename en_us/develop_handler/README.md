# Develop Handler

This is a Handler for testing MCDR plugin interactions, allowing MCDR to recognize `say` output.

## Development Background

When I was developing [MCDRpost](../MCDRpost/README.md), I wanted to test if the interaction was working properly, but I didn't want to start the Minecraft client, nor did I want to look at the client information at the time. I wanted to use `execute as Test run say <command>` to directly replace fake players sending commands for testing, but MCDR does not recognize direct `say` commands.

Because the output is like this:

```log
[11:02:30] [Server thread/INFO]: [Not Secure] [Test] !!po pl
```

While the general player chat output from the vanilla Minecraft server is like this:

```log
[11:02:30] [Server thread/INFO]: <Test> !!po pl
```

This causes MCDR not to respond to commands, so I wrote this handler.

## Features

Allows MCDR to recognize `say` output.

## Dependencies

The Minecraft server should be a Carpet server~~otherwise where would the fake players come from~~

## Disadvantages

> [!WARNING]
> The output format on the MCDR terminal **will be changed**, which will cause the terminal output and log content to be inconsistent.
>
> The `say` part in latest.log still maintains the `[Not Secure] [Player]` form, but the display on the terminal will be `<Player>` <br>
> If you can't accept this, please don't use this plugin