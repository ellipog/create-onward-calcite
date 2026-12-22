# Porting guide

How the server side of Create is written here. Read all of it before you port anything.

The Java that's ported is `/home/elliot/Documents/Github/gearwright/src/main/java/com/zurrtum/create` (called "the port" below), not
upstream Create: it has the same behaviour on Minecraft 26.4.1, and its client is what joins the server. Vanilla's own source is in
`/home/elliot/.cache/gearwright-src/264/common/net/minecraft`, its data in `.../264/common/data/minecraft`.

## Goal

Everything the server does in Java happens here in the same order with the same numbers: states, NBT keys, sounds with volume and pitch,
particles, advancements, tick order, messages. A client that's built from the port can't tell the difference. Port what the Java does,
also where it looks wrong. Leave out only what runs on the client: rendering, `clientTick`, `level.isClientSide()` branches, goggle
tooltips, instanced flywheel code.

Port whole classes. Don't leave stubs, TODO comments or simplified versions. If something can't be done because the server doesn't offer
it, add it to `/home/elliot/.cache/gearwright-calcite/api2-wishlist.md`, write the code as it'll be once it's there (or leave the one
call out), and say so in your report.

## Folders

| Folder | Holds |
| --- | --- |
| `gen/` | Generated numbers and tables of every block, item, state, property. Never edit; `tools/gen.calx` writes it |
| `pack/` | The data pack, `data/` in the plugin's folder on a server, which `tools/pack.calx` writes. `pack.mcmeta` goes beside it, and has it lie below the world's own packs |
| `core/` | What every area uses. You may add functions; don't change what's there in a way that breaks others |
| `data/AREA.calx` | The structs an area keeps, with slabs of them, in `w.AREA`. No functions that take `World` |
| `AREA/` | The code. `AREA/area.calx` has `register(w)`, which calls the `register` of each of its modules |
| `tests/AREA/*.txt` | Test scripts. A folder with a script's name is a data pack of the world's for it |

Modules can't import each other in a circle. `core` can't import an area, so an area gives its functions to `core` through the tables in
`core/world.calx`. Where two areas need each other, the one that's imported less puts a function in `Links` in `core/world.calx`
(`w.links.name`), which its `register` fills in, and the other calls it if it's there. If the function you need belongs to an area that
isn't ported yet, add the `Links` entry with a comment on what it has to do, and call it that way.

## How a class is ported

- **A block**: a row in `w.blocks[usize(blocks.NAME)]`, a `BlockClass`. Read its doc comments in `core/world.calx`: each field names
  its Java method. Only what differs from a plain block is filled in.
- **An item**: `w.items[usize(items.NAME)]`, an `ItemClass`. A block item needs none.
- **A block entity type**: `w.kinds[usize(ids.BLOCK_ENTITY_NAME)]`, a `KindClass` with `known: true`. Its own fields are a struct in
  `data/AREA.calx` in a `Slab`; `create` adds one and puts its place in `w.bes[be].data`, `free` gives it back. `Be` is a handle that
  stays valid until the block entity goes: `alive(w, be)` tells. What all have is in `w.bes[be]` (`core/types.calx`).
- **Inheritance**: `super.x()` is a plain call of the function that has it. A kinetic block entity has `kinetic: true` and its state in
  `w.bes[be].kin`; `kinetics/network.calx` does the rest.
- **A behaviour**: `add_behaviour(w, be, BEHAVIOUR_..., at)` in `create`, its functions in `w.behaviours`. Scroll values and filters
  are in `core/values.calx`, tanks in `core/smart_tanks.calx`.
- **An entity type**: `w.entities[usize(entity_types.NAME)]`, an `EntityClass`. The handle is a `u64`; `core/entity.calx`.
- **A menu**: `w.menu_kinds[usize(MENU_...)]`, `core/menu.calx`.
- **A packet from the client**: `w.packets.insert("create:name", f)` with `f(w, player, bytes)`, read with `core.bytes.Reader` in the order of the
  packet's `StreamCodec`. `AllHandle.java` in the port has what each does. Packets to the client go out with `send_payload`.
- **Client NBT**: `write` with `client: true` has to give what the port's `read(view, true)` expects. Call `send(w, be)` for
  `sendData()`, `changed(w, be)` for `setChanged()` and `notify(w, be)` for `notifyUpdate()`. It's written once, when the tick ends.
- **What a display link reads or writes to**: a `DisplaySource` in `w.display_sources`, a `DisplayTarget` in `w.display_targets`, with the port's
  ID. `redstone/lines.calx` has what most sources share, `redstone/sources.calx` how they're used. `notifyGatherers` is
  `w.links.displays_changed`.
- **Hooks** at fixed moments (every tick, a click before anything else, joining): `w.hooks`.

Good examples to read first: `kinetics/motor.calx` (small), `kinetics/relays.calx` (blocks, items and placing), `equipment/wrench.calx`,
`decoration/brackets.calx` (a behaviour).

## Core modules

| Module | Java |
| --- | --- |
| `pos` | `BlockPos` (`Pos`), `Vec3`, `AABB` (`Aabb`), `Direction` as 0 to 5 (down, up, north, south, west, east), axes `X` `Y` `Z` |
| `state` | Block states as numbers: `block_of`, `get(s, props.NAME)`, `with`, `on`, `default_state`, shapes, facts |
| `level` | `Level`: `state`, `set_block`, `break_block`, neighbour updates, signals, `schedule`, block entities, `load`, `write` |
| `placing` | Placing a block with an item, `canSurvive`, place sounds |
| `stack` | `ItemStack` as `Stack`, a value that's copied; components by ID as NBT |
| `inventory` | `Container` and the port's item helpers: `insert`, `extract`, `count`, with an `Inv` and a `Pick` |
| `tanks` | The same for fluids: `Tanks`, `Fluid`, amounts in droplets, a bucket is 81000 |
| `targets` | `InvManipulationBehaviour`, `TankManipulationBehaviour`, `VersionedInventoryTrackerBehaviour`, `DeferralBehaviour` |
| `multi` | `ConnectivityHandler`: tanks and vaults that join to one |
| `transported` | `TransportedItemStack`, what belts and depots do with items, `DirectBeltInputBehaviour`, `BeltProcessingBehaviour` |
| `recipes` | Every recipe, by `RECIPE_...` kind, with `recipe_for`, `apply_recipe`, `assemble` |
| `values` | `ScrollValueBehaviour`, `FilteringBehaviour`, their packets |
| `player` | The player by handle: hands, inventory, `give`, `tell`, `hint`, stand-ins for deployers |
| `entity` | Entities by handle: reading, spawning, moving, hurting, item entities |
| `flow` | `FluidState` of the block at a place: `flow`, `fluid_height`, `own_height`, `fluid_amount` |
| `effects` | Sounds, particles, level events, game events, explosions, loot, light, clipping |
| `sounds` | `AllSoundEvents` and vanilla's sounds by number |
| `awards` | `AllAdvancements`, `AdvancementBehaviour` |
| `menu` | `MenuBase`, `GhostItemMenu` and vanilla's click rules |
| `lerp` | `LerpedFloat` |
| `assist` | `IPlacementHelper` |
| `nbt`, `bytes`, `text` | NBT compounds (`Nbt`), packet bytes, text components |
| `config` | `AllConfigs.server()` as `w.config` |

`w.random(n)`, `w.random_f32()`, `w.random_f64()` and `w.random_bool()` are the level's random.

Level numbers from `VIRTUAL` up aren't worlds of the server's but blocks in memory: schematics and contraptions.

Rows of `w.inv_kinds` and `w.tank_kinds` (rules for inventories and tanks) are shared out; count up from the start of your range:

| Area | Rows | Area | Rows |
| --- | --- | --- | --- |
| core | 0-9 | contraptions | 250-299 |
| kinetics 10-39, belts 40-49 | 10-49 | trains | 300-349 |
| processing | 50-99 | equipment | 350-399 |
| items | 100-149 | redstone | 400-429 |
| packages | 150-199 | schematics | 430-459 |
| fluids | 200-249 | decoration, crafting, worlds | 460-511 |

## Stress

Impact and capacity of a block are `impact` and `capacity` in its `BlockClass`, from `AllBlocks.java`: impact 1 chain conveyor and
cuckoo clocks; 2 mechanical arm, weighted ejector, encased fan, mechanical crafter; 4 mechanical bearing, pistons, glass fluid pipe,
pump, rope pulley, millstone, saw, mixer, hose pulley, both backtanks, deployer, turntable, drill, clockwork bearing, elevator pulley;
8 press, crushing wheel. Capacity 8 hand crank and valve handles, 32 water wheel, 128 large water wheel, 512 windmill bearing,
1024 steam engine, 16384 creative motor.

## What the server does by itself

Blocks, items, sounds, block entity types and their properties, shapes, drops and tags are registered from `gen/definitions.bin` as the
port has them, so breaking, hardness, light, plain drops and outlines need nothing. The server tells the plugin about its blocks only if
the block's definition asks for it. For `neighbor`, `shape`, `tick`, `place` and `remove` the generator sets that from the port's class; the rest are in
`tools/callbacks.txt`, one line for each callback with the blocks or items that ask for it. If a callback of yours is never called, look there first.

The Java loads a chunk as soon as it reads a block there. Here a block in a chunk that isn't loaded reads as air, so ask `loaded` before you take
that for an answer. Around a chunk whose blocks tick, all chunks beside it are loaded, so this only matters for things longer than 16 blocks:
curves, belts, chains, poles. What broke while its other half wasn't loaded has to be put right when that is loaded (`belts/entity.calx`,
`look_around`; `trains/track.calx`, `is_ghost`).

A name that nothing has, such as that of a tag, sound or advancement, fails without a message. `tools/names.calx` finds those: run it after
adding any. It prints three that are right: two marks of the plugin's own and the path of a file.

What else the server does for the plugin, and the function to use:

| For | Use |
| --- | --- |
| A stack in a payload, with its components | `core.stack.stream` to write it, `unstream` to read it |
| Everything a player carries | `core.player.stacks_of`, one call for all 41 slots |
| `Level.mayInteract` | `core.player.may_change` |
| The game's own crafting, special recipes too | `core.recipes.crafted` |
| `BlockState.updateShape` of any block without setting it | `core.level.shaped` |
| `scheduleTick` of a fluid, or taking out those that wait | `core.level.schedule_fluid` |
| The rules `block_drops`, `water_source_conversion`, `lava_source_conversion` | `core.effects.conditions(w, l).flags`, bits 128, 256, 512; `pop` follows the first by itself |

Hoppers, droppers and crafters reach every block whose Java class is an `ItemInventoryProvider` through `items` of its kind, by side.
`/data`, `/setblock` with NBT and `/clone` go through `read`. Before a client gets a chunk, each of the mod's block entities in it is
written again with `client: true`, so what goes on by itself on clients needs no regular `send`.

Another plugin can guard a place, and then `set_block`, `remove` and `set` do nothing there. Anything that takes a block, an item or a
fluid and gives it out elsewhere asks `core.level.guarded(w, l, p)` first, or `core.entity.is_guarded` for an entity. `container_at`,
`item_of`, `destroy_as`, `may_change` and `movement_allowed` do so already.

Order in `set_block`: the state is set, the old block entity's `destroyed` and then `removed` run, then the old block's `removed`, then the
new block's `placed`, then the new block entity is made. What needs the block entity as its block goes belongs in the kind's `destroyed`.

## Calx

Docs are in `/home/elliot/Documents/Github/calx/docs`; start with `guide/from-python.md`. Load the `calx` skill. What trips people up here:

- `and`, `or`, `not`; mixing `and` with `or` needs parentheses. No implicit conversion: `usize(x)` widens, `i32.wrap(x)` narrows,
  `i32.saturate(f)` from a float, `f32.nearest(x)` to one.
- No shadowing: a local or parameter can't have the name of a function or import of the module.
- A parameter that's changed is `x: mut T` and passed as `mut x`. While `w` is passed as `mut`, it can't be used in the other arguments:
  work them out first (`let last = w.menus.len() - 1`, then `send_menu(mut w, last)`).
- A `mut` parameter that's never changed is an error, also in a function made for a table: call `w.same()`.
- An optional takes `some(x)`; functions in tables too: `tick: some(tick)`. `if let v = optional {`, `let v = optional else return`.
- At most one parameter may be named `_`; name others `_w`, `_p`. Unused imports, locals and `var`s that never change are errors.
- `match` patterns can't be `module.CONST`; import the constant by name or use `if`.
- `Copy` values aren't `.copy()`d; lists, strings, `Nbt` and maps are. A value can't be moved out of a field or a list.
- Loop over a copy when the loop changes the world: `for be in w.levels[l].ticking.copy()`.
- `Map.get` gives a copy of a `Copy` value; `find` gives a reference, only in `if let` or `let else`.
- `for i in 0..n` has the type of `n`; `0usize..6` for indexes.
- `calx check FILE` checks one file and what it imports, and says nothing when it's clean. `calx build` finds a few errors more.
- Something Calx is missing or gets wrong goes on the Calx board, as the `calx` skill says. Look for a card first.

## Style

- A `///` comment on each `pub fn` and struct, that says what it does or which Java it is: ``/// `getHorizontalDirection`.``. Comments
  inside only where the code can't say it. Plain words, no em dashes, no jokes, no notes about the port's progress.
- Names are short and plain English: `spread`, `take_out`, not `propagateNewSource`. Lines under about 160 characters.
- No attribution to an AI in code, commits or anywhere else.

## Working

- One worktree and branch an area: `git -C /home/elliot/Documents/Github/gearwright-calcite worktree add /home/elliot/.t3/worktrees/gearwright-calcite/AREA -b AREA main`.
- `bash /home/elliot/.cache/gearwright-sw/j.sh NAME...` prints classes of the port without imports.
- `bash /home/elliot/.cache/gearwright-sw/build.sh` in your worktree builds the plugin to `run/plugins/create.so`, a debug build. What
  a server runs and what's timed is built with `calx build --plugin --release create.calx -o create.so`: it's five times as fast.
- `bash /home/elliot/.cache/gearwright-sw/try.sh tests/AREA/*.txt` runs test scripts on a real Calcite server in one process, with the
  log of each in `run/logs/`.
- Everything the `World` keeps has `@marks` (`core/marks.calx`), which finds the components of stacks that are still used. A new struct
  or enum in `data/` needs it. A patch's number goes in a field named `patch`, never in one of another name or in a key.
- Commit small, on your branch, with a plain message ("Add the mechanical press"). To land: rebase on `main`, build, run your tests and
  those in `tests/core`, then `git -C /home/elliot/Documents/Github/gearwright-calcite merge --ff-only AREA`. If `main` moved, rebase
  again. Land whenever a piece works; don't hold everything back to the end. Never leave `main` not building. Nothing is pushed.
- Heavy jobs (a build of Calcite itself) go through `bash /home/elliot/.cache/gearwright-sw/heavy.sh LOG COMMAND...`. Checking and
  building the plugin and running scripts don't.
- Don't change anything in `/home/elliot/.t3/worktrees/calcite/cal-2676-create-plugin-api`, `/home/elliot/Documents/Github/calcite` or
  `/home/elliot/Documents/Github/gearwright`.

## Test scripts

Each line is one of these; `#` starts a comment. The world is flat, its ground at y -61, and new for each script.

| Line | Does |
| --- | --- |
| `tick N` | Runs N ticks |
| `until TEXT N` | Ticks till the plugin logs TEXT, at most N ticks |
| any console command | Runs it and keeps its answer: `setblock 0 80 0 create:shaft[axis=x]`, `data get block 0 80 0` |
| `expect TEXT`, `expect-not TEXT` | Fails if the last answer doesn't (does) contain TEXT |
| `join NAME` | A player with the mod joins, op and in creative, and is who the next lines are about; `as NAME` changes that |
| `look YAW PITCH`, `slot N`, `sneak on` | Turns them, picks a hotbar slot, sneaks |
| `use X Y Z SIDE [HX HY HZ] [off]` | Uses what they hold on a block's side, `up` or 1; where it hits is the side's middle or given from 0 to 1 |
| `use-item [YAW PITCH] [off]`, `release` | Uses what they hold in the air, and lets go |
| `hit X Y Z SIDE`, `mined X Y Z SIDE`, `release` | Hits a block, has mined it, lets go of it |
| `attack ID`, `interact ID` | Hits or uses the entity with that network ID |
| `click SLOT BUTTON INPUT`, `close` | Clicks in the plugin's open menu (inputs as in `ContainerInput`: 0 pickup, 1 quick move, ...) |
| `payload CHANNEL HEX` | Sends one of the mod's packets |
| `got NAME` | Everything they were sent since last asked by that packet name or payload channel, as hex |
| `claim X Y Z X Y Z`, `unclaim` | Keeps the mod from changing anything in a box, as a land claims plugin does (`tests/plugins/claims`) |

Put players near what they use first (`tp NAME 0 81 2`). Force the chunks loaded and let the world settle: `forceload add -16 -16 16 16`,
`tick 20`. `data get block` shows what's saved, with what clients are sent under `"calcite:client"`. A forced chunk
keeps the two around it loaded too, so for one that is to be unloaded, force none within three and have nobody near (`tests/belts/border.txt`).

The port's own game tests, `/home/elliot/Documents/Github/gearwright/src/gametest/java`, say what's expected of many machines: use them
as a source for your scripts. `tools/gametests.calx` turns them into scripts.

With `GW_PACKETS=FILE` the test server adds every packet its players are sent to FILE. `packets.sh FOLDER` beside `try.sh` reads all
`FOLDER/*.bin` with the port's own codecs and says which a real client couldn't read.
