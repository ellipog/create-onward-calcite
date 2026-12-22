# Gearwright for Calcite

The server side of [Gearwright](../gearwright), an unofficial port of Create 6.0.9 to Fabric for Minecraft 26.4.1, as a
plugin for a [Calcite](../calcite) server. Players join with the Fabric mod. It's a local test project. The Create team
doesn't make or support it, so don't report problems with it to them.

There are no textures, models, sounds or translations here: clients have them from the mod.

It needs a Calcite server with plugin API 1.18 and its `live` functions, which is on a branch for now (see
[PLAN.md](PLAN.md)). `calx.toml` names the folder with that version's plugin SDK.

## Build

```sh
calx build --plugin --release create.calx -o create.so
```

Without `--release` it's about five times as slow.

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

Join with a Fabric 26.4.1 client that has the mod, or start one with `./gradlew runClient` in `../gearwright`. That one has
no Minecraft account, so the server needs `online-mode=false` in `server.properties` for it.

Players without the mod can join too. They see vanilla's blocks and items in place of the mod's.

## Test

Each file in `tests/` is a script of commands, clicks and what's expected of them, which runs on a server of its own.
[PORTING.md](PORTING.md) says how to run them, how the code is written, and how `gen/` and `pack/` are made from the
Fabric mod.

## Licenses

The code is a translation of Create's and is under its license, MIT, in `LICENSE`.
