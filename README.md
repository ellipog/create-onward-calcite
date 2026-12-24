# Create Onward for Calcite

The server side of [Create Onward](https://github.com/ellipog/create-onward), an unofficial port of Create 6.0.9 to
Fabric for Minecraft 26.4.1, as a plugin for a [Calcite](https://github.com/ellipog/calcite) server. Players join with the
Fabric mod. The Create team doesn't make or support it, so don't report problems with it to them.

There are no textures, models, sounds or translations here: clients have them from the mod.

It needs a Calcite server with plugin API 1.22, which is on Calcite's `main` since 24 December 2026.

## Build

With a checkout of Calcite's `main` in `../calcite`:

```sh
calx run --release tools/host/host.calx -- ../calcite
calx build --plugin --plugin-interrupt --release create.calx -o create.so
```

The first gets the plugin SDK, and the server for the tests. Run it again when the checkout changes. Without `--release`
the plugin is about five times as slow. On Windows the file is `create.dll`, here and below.

## Install

In the server's `plugins/` folder:

| File | From |
| --- | --- |
| `create.so` | the build |
| `create.toml` | `create.toml` |
| `create/data/` | `pack/` |
| `create/pack.mcmeta` | `pack.mcmeta` |

The server writes `create/config.toml` on its first start, with the settings the mod has in `config/create/server.json`.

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
```

Each file in `tests/` is a script of commands, clicks and what's expected of them, which runs on a server of its own.
[PORTING.md](PORTING.md) says what's in them, how the code is written, and how `gen/` and `pack/` are made from the
Fabric mod.

## Differences from the mod

- Machines and contraptions neither take from nor change a place that another plugin guards against plugins, such as a
  land claim. Contraptions stop before it, and what one would put down inside it drops instead.
- Another plugin can stop or change what a machine does to a mob or a player, as with every other hit.
- Maps from a world of the Fabric mod lose their station marks. Use the map on the station again to get them back.
- There's no `disableWorldGen`. To keep zinc and the striated ores out of new chunks, leave
  `minecraft/worldgen/biome` out of the plugin's `data/` folder.
- Contraptions don't push leash knots.
- Mobs never go for a deployer that hits them, as with `ignoreDeployerAttacks = "ALL"`, whatever that setting is.
- `minecartContraptionInContainers` does nothing: minecart contraptions never go into shulker boxes, toolboxes or packages.
- `/restart` leaves players in play, and in their seats on trains and contraptions. On Windows their clients join again instead. The mod's server has no such restart.

## Licenses

The code is a translation of Create's and is under its license, MIT, in `LICENSE`.
