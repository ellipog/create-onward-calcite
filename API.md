# Plugin API

Create Onward exports three services for other Calcite plugins. They let a foreign plugin attach
kinetic consumers and generators to Create's live kinetic network, read rotation and stress at a
position, and provide heat to Create basins and boilers. They need no Create internals and no
Create block IDs.

Copy [`api/kinetics.calx`](api/kinetics.calx) into your plugin and call it with `LiveCtx` (or any
other `ApiCtx` context such as `GlobalCtx`, `RegionCtx`, `NetCtx` or `ServerCtx`). It uses only the
Calcite SDK and `std.nbt`.

The services need the `messaging` capability in the calling plugin's manifest.

## Services

| Service | Version | Functions |
| --- | --- | --- |
| `create.kinetics` | `1.0.0` | `state`, `set_consumer`, `set_generator`, `remove` |
| `create.heat` | `1.0.0` | `set_heater` |
| `create.displays` | `1.0.0` | `changed` |

Lookup is by plugin ID `create`, service name and a `^1` version requirement. The typed helpers in
`api/kinetics.calx` do that lookup and encode the fields below.

Every function takes `world: u64` as its first argument, the host world handle (`World.raw`, or
the world handle from a live call's input such as `LIVE_CALL_LEVEL_TICK` or a block callback).
Create resolves only that world. A missing or wrongly typed `world` returns `bad_argument`; an
unknown world handle returns `not_found`, with no lookup or mutation in another dimension.

## `create.kinetics`

All coordinates are block coordinates in `world`.

`shafts` says on which sides the node has a shaft, a bit for each: 1 down, 2 up, 4 north, 8 south, 16
west, 32 east. They have to be on one axis, so it's one side or two opposite ones, such as 48 for west
and east. It only joins what's on those sides. Stress and capacity
are per RPM, as Create's `calculateStressApplied` and `calculateAddedStressCapacity` return them.
Create multiplies them by the absolute speed or generated speed when summing the network.

The first caller that registers an external node owns it. Only that caller may update or remove
it; other callers get `false` for mutations (reads still work).

**A node lasts 100 ticks after its owner's last call.** Call `set_consumer` or `set_generator` again
as your block ticks: with the same values it only renews. So a node goes by itself where your plugin
stops, your chunk unloads or your block breaks without you noticing, and it's back by itself after
Create restarted. Ticks the world is frozen don't count. Create looks every 20 ticks, so a node can
stay up to 20 ticks longer. Still remove it as your block goes, so that nothing turns for those last
ticks.

**`true` means the node is there, `false` that you have none there.** One that can't turn with what's
next to it is taken out, whether the call finds that out or a block placed later does. Create never
breaks your block for it. `state` then says what's `found`.

### Function 0: `state`

Arguments: `{world:u64, x:i32, y:i32, z:i32}`.

Answer:

```text
found:bool, speed:f32, stress:f32, capacity:f32, overstressed:bool
```

`speed` is the effective speed, 0 while the network is overstressed or the world is frozen.
`stress` and `capacity` are the network's current totals in SU. `found` is false where no kinetic
block entity or external node is at the position.

### Function 1: `set_consumer`

Arguments: `{world:u64, x:i32, y:i32, z:i32, shafts:i32, stress:f32}`.

Answer: `bool`.

Creates, updates or renews an external kinetic consumer. It joins Create's shafts and cogs at its
sides, takes their rotation, and adds `stress * abs(speed)` to the network stress. False for `shafts`
that aren't on one axis, a stress that's negative or not finite, a position with a Create block
entity, or a node of another caller. These leave everything as it was.

### Function 2: `set_generator`

Arguments: `{world:u64, x:i32, y:i32, z:i32, shafts:i32, speed:f32, capacity:f32}`.

Answer: `bool`.

Creates, updates or renews an external kinetic generator. `speed` is its signed generated RPM in its
axis frame, finite and at most Create's `max_rotation_speed` in magnitude, and 0 while it generates
nothing. `capacity` is its stress capacity per RPM, finite and not negative, so it adds
`capacity * abs(speed)` to the network capacity and drives what it's joined to.

False as for a consumer, and where it would turn against another source, which leaves no node.
Calling `set_generator` where the caller has a consumer replaces it, and the other way around.

### Function 3: `remove`

Arguments: `{world:u64, x:i32, y:i32, z:i32}`.

Answer: `bool`.

Removes an external kinetic node and refreshes the network it left. Returns false where there is
no external node at the position, the position is a Create block entity, or another caller owns
it.

## `create.heat`

### Function 0: `set_heater`

Arguments: `{world:u64, x:i32, y:i32, z:i32, level:i32}`.

Answer: `bool`.

Registers or updates an external heater at the position. `level` is Create's boiler heat shape:

| Level | Meaning |
| --- | --- |
| `-1` | none, remove the external heater |
| `0` | smouldering, passive boiler heat |
| `1` | fading or kindled, active heat |
| `2` | seething |

Returns true where the heater is as asked now; false for an out of range level, a position with a
Create block entity, when clearing a position that had no external heater, or when another caller
owns the heater.

Create consults external heaters before the block's own state when a basin asks for heat and when a
boiler rescans the cells below it. Changing or clearing a heater wakes a basin or marks a boiler
directly above it to rescan on its next tick. A heater has an owner and lasts 100 ticks after its
last call, as a kinetic node does.

## Displays

A display link can read from another plugin's block and write to it. Two kinds of data pack file say so,
in the plugin's own namespace. The file's ID is the source's or the target's, as `DisplaySource` and
`DisplayTarget` are registered in Java, and the client's mod has to know a source by it to offer it.

`data/my_mod/create/display_source/charge.json`:

```json
{ "blocks": ["my_mod:battery", "#my_mod:meters"], "refresh": 100 }
```

`refresh` is `getPassiveRefreshTicks`, 100 if it isn't given. `data/my_mod/create/display_target/panel.json`
has only `blocks`. Create's own targets come first.

The plugin the namespace names exports a service `create.displays` that answers a version `^1`, and Create
calls it. The input and the answer are nameless binary NBT compounds. Each input has `id`, and `world` (long),
`x`, `y` and `z` (ints) of the block.

| Function | Input besides that | Answer |
| --- | --- | --- |
| 0: `text`, for a source | `rows` and `columns` of the target, `config`, what's set for the source | `lines`: a list of strings or of text components, at most 256 |
| 1: `stats`, for a target | | `rows`, at most 256, and `columns` |
| 2: `accept`, for a target | `line`, the first, and `lines`, a list of text components | Nothing |

Where a function fails or answers something else, the target stays as it is. Create keeps which link has
which line of a target and leaves out lines that are another link's or beyond its rows. It's in the middle
of its own call when it asks, so a service function can't call Create's services back.

### `create.displays`, function 0: `changed`

Has the links on a block read it again in the next tick, `DisplayLinkBlock.notifyGatherers`. Arguments:
`world`, `x`, `y`, `z`. Gives `true` if any link reads from it.

## Belts and depots

A block in the tag `create:belt_processing` works on the items two blocks below it, as one with a
`BeltProcessingBehaviour`. The plugin its ID's namespace names exports a service `create.belts` that answers
a version `^1`. As for displays the input and the answer are nameless binary NBT compounds.

| Function | Called |
| --- | --- |
| 0: `onItemEnters` | As an item gets to the middle of the belt or lies on the depot |
| 1: `whileItemHeld` | Each tick the item is held |

The input has `world`, `x`, `y` and `z` of the block, and `item`, the stack as `{id, count, components}`. The
answer has `result`: `pass` lets the item go on, `hold` keeps it there, `remove` takes it away. To make
something of it, `hold` it first, and then answer function 1 with `outputs` as well, a list of up to 64 stacks,
and `held`, the stack that's still to be worked on, if any is left. What isn't in either is used up, as in
`TransportedResult.convertToAndLeaveHeld`. With `outputs` or `held` in it function 0's answer counts as `hold`.

Where the function fails, or anything in the answer isn't what it should be, the item goes on as it is. So use up a fluid or
the like only as you answer.

## Wrench and goggles

A block in the tag `create:wrenchable` is as an `IWrenchable` with nothing of its own: the wrench turns it
about the side that's clicked, by its `facing`, `axis` or `face`, and takes it up while sneaking. One in
`create:wrench_pickup` is only taken up. Keep them out of both and answer the use yourself for anything more.

Goggles need nothing here: the client's mod reads what they show from the block entity's data, which its
plugin sends to clients.

## Calling from a live plugin

```calx
import calcite.{AbiError, LiveCtx}
import create_api.{Heat, Kinetics, shaft}

struct MyMod {
    kinetics: Kinetics
    heat: Heat
}

fn start(ctx: LiveCtx) -> MyMod ! AbiError {
    let kinetics = try Kinetics.lookup(ctx)
    let heat = try Heat.lookup(ctx)
    return MyMod { kinetics: kinetics, heat: heat }
}

// An alternator-like block beside a Create shaft: read its speed and add stress.
fn tick_alternator(ctx: LiveCtx, api: MyMod, world: u64, x: i32, y: i32, z: i32) ! AbiError {
    _ = try api.kinetics.set_consumer(ctx, world, x, y, z, shaft(4) + shaft(5), 64.0)
    let st = try api.kinetics.state(ctx, world, x, y, z)
    if st.found and st.speed.abs() > 0.0 and not st.overstressed {
        // produce energy from st.speed
    }
    return
}

// A motor-like block: write its current signed speed and capacity as it ticks (and when it changes).
fn drive_motor(ctx: LiveCtx, api: MyMod, world: u64, x: i32, y: i32, z: i32, rpm: f32) ! AbiError {
    _ = try api.kinetics.set_generator(ctx, world, x, y, z, shaft(5), rpm, 64.0)
    return
}

fn gone(ctx: LiveCtx, api: MyMod, world: u64, x: i32, y: i32, z: i32) ! AbiError {
    _ = try api.kinetics.remove(ctx, world, x, y, z)
    _ = try api.heat.set_heater(ctx, world, x, y - 1, z, -1)
    return
}
```

The full compiled example is the probe plugin in `tests/plugins/kinprobe/`, which uses a copy of
`api/kinetics.calx`. Its commands are in `tests/kinetics/api*.txt`, `tests/fluids/api_heat*.txt`
and `tests/contraptions/api_nbt.txt`. `tests/plugins/kinthief/` is a second caller for ownership.

## Wire format

A service call's input is the function index as four bytes little endian, then the caller's ID
length as one byte, the caller's ID, and the arguments. Arguments are one nameless NBT compound
holding one tag per named field, with `world` first:

| Value | NBT tag |
| --- | --- |
| `u64` | `Long` |
| `i32` | `Int` |
| `f32` | `Float` |
| `bool` | `Byte` (0 or 1) |

Answers are one nameless NBT tag: `Byte` for `bool`, or for `state` a `Compound` with the fields
`found`, `speed`, `stress`, `capacity` and `overstressed`. Malformed arguments return
`bad_argument`; an unknown world returns `not_found`; an unknown function index or a service call
aimed at the wrong exported service returns `not_found`.

The function index is 0 to 3 for `create.kinetics` and 0 for `create.heat` and `create.displays`. The exported service
handles are published in the load result and matched against the call's target, so wrong-service
calls do not run another service's function.

## Semantics and limits

- Calls made from a live plugin run in the live scope on the server thread. Attaching, updating
  and removing nodes changes Create's live memory at once. Like other live changes, it is not
  rolled back if the caller's outer call fails.
- Create does not read or write the foreign block's block entity NBT. External nodes live in a
  separate kinetic overlay map and are excluded from Create's ordinary capture and restore paths,
  so another block's host NBT is preserved across contraption or schematic capture and restore.
- External nodes are synthetic measures that exist only in Create's live world. They are rebuilt
  on Create restart or plugin reload by their owner.
- A node attached next to a Create source joins its network on the same call. Generator changes
  and node removal update the network immediately, including overload state.

## Not yet provided

These Create-side hooks are not part of this API yet and stay for later slices:

- A fluid handler registration hook, so Create pipes, pumps, spouts and drains can fill or empty a
  foreign tank such as a liquid burner tank. The version 1 services cover kinetics and heat only.
- A block state replacement or placement hook, for changing a Create block into a foreign block
  while keeping or migrating Create's live state.
- Item and recipe integration hooks beyond normal Calcite registry calls.
- Train coupling hooks, and a say for another plugin in how its block behaves on a contraption.

## On contraptions

Contraptions take another plugin's blocks along, with what their block entities hold, turn them and
put them down again. There's nothing to call. The block's definition says whether it can be moved
(`push`, or the tags `c:relocation_not_supported` and `create:non_movable`) and how it turns and
mirrors. Nothing there says how it tilts, so for that Create goes by the names of its properties, such
as `facing` or `axis`. A block with a block entity needs a server with API 1.173 or newer: an older one
can't ask its plugin for what it holds, so there it can't be moved.

## Checks

`calx build --plugin --plugin-interrupt --release create.calx` builds the plugin. Tests:
`tests/kinetics/api.txt`, `api_world.txt`, `api_errors.txt`, `api_owner.txt`, `api_scope.txt`,
`api_lasting.txt`, `tests/fluids/api_heat.txt`, `tests/processing/api_heat_basin.txt`, and
`tests/contraptions/api_nbt.txt`.
