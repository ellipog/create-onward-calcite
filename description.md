The server side of [Create](https://modrinth.com/mod/create) 6.0.9 on a Calcite server: rotating machines, belts, fluids, contraptions, trains, packages, schematics and redstone parts.

It's an unofficial port. The Create team doesn't make or support it, so report problems [here](https://github.com/ellipog/create-onward-calcite/issues) and not to them.

## What players need

The mod [Create Onward](https://github.com/ellipog/create-onward) on Fabric for Minecraft 26.4.1. There's no jar to download, since Create's textures, models and sounds may not be shared. The mod's page says how to build it.

Players without the mod can join too. They see vanilla's blocks and items in place of Create's.

## Settings

The server writes `plugins/create/config.toml` on its first start, with the settings the mod has in `config/create/server.json`.

A data pack in the world can change or remove recipes, loot and tags of the plugin.

## Worlds

Don't use worlds made with Create for NeoForge: what's in their machines can get lost.

Back up the world before you remove the plugin. Create's blocks and items are gone without it.

## Differences from the mod

- Machines and contraptions neither take from nor change a place that another plugin guards, such as a land claim. Contraptions stop before it.
- Another plugin can stop or change what a machine does to a mob or a player.
- There's no `disableWorldGen`, so new chunks get zinc and the striated ores.
- Maps from a world of the Fabric mod lose their station marks. Use the map on the station again to get them back.
- Contraptions don't push leash knots.
- Mobs never go for a deployer that hits them.
- Minecart contraptions never go into shulker boxes, toolboxes or packages.
- `/restart` leaves players in play on Linux and macOS, also on trains. On Windows they join again.
