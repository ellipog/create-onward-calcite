# Plugin API

Create Onward exports two services for other Calcite plugins. They let a foreign plugin attach
kinetic consumers and generators to Create's live kinetic network, read rotation and stress at a
position, and provide heat to Create basins and boilers. They need no Create internals and no
Create block IDs.

Copy [`api/kinetics.calx`](api/kinetics.calx) into your plugin and call it from your live instance
with `LiveCtx`. It uses only the Calcite SDK and `std.nbt`.

The services need the `messaging` capability in the calling plugin's manifest.

## Services

| Service | Version | Functions |
| --- | --- | --- |
| `create.kinetics` | `1.0.0` | `state`, `set_consumer`, `set_generator`, `remove` |
| `create.heat` | `1.0.0` | `set_heater` |

Lookup is by plugin ID `create`, service name and a `^1` version requirement. The typed helpers in
`api/kinetics.calx` do that lookup and encode the fields below.

Every function takes `world: u64` as its first argument, the host world handle (`World.raw`, or
the world handle from a live call's input such as `LIVE_CALL_LEVEL_TICK` or a block callback).
Create resolves only that world. A missing or wrongly typed `world` returns `bad_argument`; an
unknown world handle returns `not_found`, with no lookup or mutation in another dimension.

## `create.kinetics`

All coordinates are block coordinates in `world`.

The external node has a shaft on both ends of `axis`: 0 is X, 1 is Y, 2 is Z. Stress and capacity
are per RPM, as Create's `calculateStressApplied` and `calculateAddedStressCapacity` return them.
Create multiplies them by the absolute speed or generated speed when summing the network.

The first caller that registers an external node owns it. Only that caller may update or remove
it; other callers get `false` for mutations (reads still work). Nodes are not persisted in Create
NBT: the owner attaches them on its block entity load or placement, updates them when speed or
stress changes, and removes them on block entity removal or chunk unload.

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

Arguments: `{world:u64, x:i32, y:i32, z:i32, axis:i32, stress:f32}`.

Answer: `bool`.

Creates or updates an external kinetic consumer. It joins adjacent Create shafts and cogs along
its axis, takes their rotation, and adds `stress * abs(speed)` to the network stress. Returns
false for an invalid axis, a non-finite or negative stress, a position occupied by a Create block
entity that is not an external node, or a node owned by another caller.

### Function 2: `set_generator`

Arguments: `{world:u64, x:i32, y:i32, z:i32, axis:i32, speed:f32, capacity:f32}`.

Answer: `bool`.

Creates or updates an external kinetic generator. `speed` is its signed generated RPM in its axis
frame, finite and at most Create's `max_rotation_speed` in magnitude, and 0 while it generates
nothing. `capacity` is its stress capacity per RPM, finite and non-negative, so it adds
`capacity * abs(speed)` to the network capacity and drives connected Create kinetics.

Returns false for an invalid axis, non-finite or out of range values, a position occupied by a
non-external Create block entity, a node owned by another caller, or a generator next to a source
turning the other way. A rejected update leaves the previous node as it was. Calling
`set_generator` at an existing external consumer's position replaces it, and the other way around;
calling it again with unchanged values is a no-op.

If propagation later detects a conflicting or excessive external node, Create detaches the
external node and reports failure rather than breaking its host block.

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

Returns true when the level was stored, updated or removed; false for an out of range level, when
clearing a position that had no external heater, or when another caller owns the heater.

Create consults external heaters before the block's own state when a basin asks for heat and when a
boiler rescans the cells below it. Changing or clearing a heater marks a boiler directly above it
to rescan on its next tick. Heat registrations follow the same ownership and lifecycle rules as
kinetic nodes.

## Calling from a live plugin

```calx
import calcite.{AbiError, LiveCtx}
import create_api.{Heat, Kinetics}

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
    _ = try api.kinetics.set_consumer(ctx, world, x, y, z, 0, 64.0)
    let st = try api.kinetics.state(ctx, world, x, y, z)
    if st.found and st.speed.abs() > 0.0 and not st.overstressed {
        // produce energy from st.speed
    }
    return
}

// A motor-like block: write its current signed speed and capacity each time it changes.
fn drive_motor(ctx: LiveCtx, api: MyMod, world: u64, x: i32, y: i32, z: i32, rpm: f32) ! AbiError {
    _ = try api.kinetics.set_generator(ctx, world, x, y, z, 0, rpm, 64.0)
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

The function index is 0 to 3 for `create.kinetics` and 0 for `create.heat`. The exported service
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
- The version 1 shape has only an axis, no facing, so a node has a shaft at both ends of its axis.
  If a generator or consumer needs a single shaft side, model the block as its axis and keep other
  sides clear, or add a facing field in a later service major version.

## Not yet provided

These Create-side hooks are not part of this API yet and stay for later slices:

- A fluid handler registration hook, so Create pipes, pumps, spouts and drains can fill or empty a
  foreign tank such as a liquid burner tank. The version 1 services cover kinetics and heat only.
- A block state replacement or placement hook, for changing a Create block into a foreign block
  while keeping or migrating Create's live state.
- Item and recipe integration hooks beyond normal Calcite registry calls.
- Contraption rotation and train coupling hooks.

## Checks

`calx build --plugin --plugin-interrupt --release create.calx` builds the plugin. Tests:
`tests/kinetics/api.txt`, `api_world.txt`, `api_errors.txt`, `api_owner.txt`, `api_scope.txt`,
`tests/fluids/api_heat.txt`, `tests/processing/api_heat_basin.txt`, and
`tests/contraptions/api_nbt.txt`.
