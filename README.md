# Create Onward for Calcite

The server side of [Create Onward](https://github.com/ellipog/create-onward), an unofficial port of Create 6.0.9 to
Fabric for Minecraft 26.4.1, as a plugin for a [Calcite](https://github.com/ellipog/calcite) server. Players join with the
Fabric mod. The Create team doesn't make or support it, so don't report problems with it to them.

There are no textures, models, sounds or translations here: clients have them from the mod.

It needs Calcite from 25 December 2026 or later.

## Build

With a checkout of Calcite's `main` in `../calcite`:

```sh
calx run --release tools/host/host.calx -- ../calcite
calx run --release tools/bundle.calx -- --calcite path/to/calcite
```

The first gets the plugin SDK, and the server for the tests. Run it again when the checkout changes. The second builds
the plugin for this system and has the server program `calcite` pack it, as `run/bundle/create.calcite`.

The workflow `bundle.yml` packs it for Linux and Windows together, for the plugin store.

## Install

Copy `create.calcite` into the server's `plugins/` folder.

The server writes `plugins/create/config.toml` on its first start, with the settings the mod has in
`config/create/server.json`.

## Play

Join with a Fabric 26.4.1 client that has the mod, or start one with `./gradlew runClient` in `../create-onward`. That one has
no Minecraft account, so the server needs `online-mode=false` in `server.properties` for it.

Players without the mod can join too. They see vanilla's blocks and items in place of the mod's.

## Test

```sh
# All of them
calx run --release tools/test.calx
# Only some
calx run --release tools/test.calx -- tests/trains/*.txt
# With the plugin as it's packed
calx run --release tools/test.calx -- --bundle run/bundle/create.calcite
```

Each file in `tests/` is a script of commands, clicks and what's expected of them, which runs on a server of its own.
[PORTING.md](PORTING.md) says what's in them, how the code is written, and how `gen/` and `pack/` are made from the
Fabric mod.

## Differences from the mod

- Machines and contraptions neither take from nor change a place that another plugin guards against plugins, such as a
  land claim. Contraptions stop before it, and what one would put down inside it drops instead.
- Another plugin can stop or change what a machine does to a mob or a player, as with every other hit.
- Maps from a world of the Fabric mod lose their station marks. Use the map on the station again to get them back.
- There's no `disableWorldGen`, so new chunks get zinc and the striated ores.
- Contraptions don't push leash knots.
- Mobs never go for a deployer that hits them, as with `ignoreDeployerAttacks = "ALL"`, whatever that setting is.
- `minecartContraptionInContainers` does nothing: minecart contraptions never go into shulker boxes, toolboxes or packages.
- `/restart` leaves players in play, and in their seats on trains and contraptions. On Windows their clients join again instead. The mod's server has no such restart.

## Licenses

The code is a translation of Create's and is under its license, MIT, in `LICENSE`.
