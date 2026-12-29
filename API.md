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

### `create.kinetics`

All coordinates are block coordinates. There is no world argument in version 1. Create resolves a
position in the level it last ticked or heard of, preferring the caller's level during a live level
tick. In a single dimension that is the only level. In a multi-dimension server call during your
live level tick; calls made outside a level are ambiguous.

The external node has a shaft on both ends of `axis`: 0 is X, 1 is Y, 2 is Z. Stress and capacity
are per RPM, as Create's `calculateStressApplied` and `calculateAddedStressCapacity` return them;
Create multiplies them by the absolute speed or generated speed when summing the network.

#### Function 0: `state`

Arguments: `{x:i32, y:i32, z:i32}`.

Answer:

```text
found:bool, speed:f32, stress:f32, capacity:f32, overstressed:bool
```

`speed` is the effective speed, 0 while the network is overstressed or the world is frozen.
`stress` and `capacity` are the network's current totals in SU. `found` is false where no kinetic
block entity or external node is at the position.

#### Function 1: `set_consumer`

Arguments: `{x:i32, y:i32, z:i32, axis:i32, stress:f32}`.

Answer: `bool`.

Creates or updates an external kinetic consumer at the position. It joins adjacent Create shafts
and cogs along its axis, takes their rotation, and adds `stress * abs(speed)` to the network stress.
It returns false for an invalid axis or a position occupied by a Create block entity that is not an
external node.

#### Function 2: `set_generator`

Arguments: `{x:i32, y:i32, z:i32, axis:i32, speed:f32, capacity:f32}`.

Answer: `bool`.

Creates or updates an external kinetic generator at the position. `speed` is its signed generated
RPM in its axis frame, 0 while it generates nothing. `capacity` is its stress capacity per RPM, so
it adds `capacity * abs(speed)` to the network capacity and drives connected Create kinetics.
Returns false for an invalid axis or a position occupied by a non-external Create block entity.

Calling `set_generator` at an existing external consumer's position replaces it, and the other way
around. Calling it again with unchanged values is a no-op.

#### Function 3: `remove`

Arguments: `{x:i32, y:i32, z:i32}`.

Answer: `bool`.

Removes an external kinetic node and refreshes the network it left. Returns false where there is
no external node at the position, including a Create block entity's position.

### `create.heat`

#### Function 0: `set_heater`

Arguments: `{x:i32, y:i32, z:i32, level:i32}`.

Answer: `bool`.

Registers or updates an external heater at the position. `level` is Create's boiler heat shape:

| Level | Meaning |
| --- | --- |
| `-1` | none, remove the external heater |
| `0` | smouldering, passive boiler heat |
| `1` | fading or kindled, active heat |
| `2` | seething |

Returns true when the level was stored, updated or removed; false for an out of range level or
when clearing a position that had no external heater.

Create consults external heaters before the block's own state when a basin asks for heat and when a
boiler rescans the cells below it. Changing or clearing a heater marks the boiler above it to
rescan on its next tick.

## Calling from a live plugin

```calx
import calcite.{LiveCtx}
import create_api.{Heat, Kinetics}

struct MyMod {
    kinetics: Kinetics
    heat: Heat
}

fn start(ctx: LiveCtx) ! AbiError {
    let kinetics = try Kinetics.lookup(ctx)
    let heat = try Heat.lookup(ctx)
    return MyMod { kinetics: kinetics, heat: heat }
}

// An alternator-like block beside a Create shaft: read its speed and add stress.
fn tick_alternator(ctx: LiveCtx, api: MyMod, x: i32, y: i32, z: i32) ! AbiError {
    _ = try api.kinetics.set_consumer(ctx, x, y, z, 0, 64.0)
    let st = try api.kinetics.state(ctx, x, y, z)
    if st.found and st.speed.abs() > 0.0 and not st.overstressed {
        // produce energy from st.speed
    }
    return
}

// A motor-like block: write its current signed speed and capacity each time it changes.
fn drive_motor(ctx: LiveCtx, api: MyMod, x: i32, y: i32, z: i32, rpm: f32) ! AbiError {
    _ = try api.kinetics.set_generator(ctx, x, y, z, 0, rpm, 64.0)
    return
}

fn gone(ctx: LiveCtx, api: MyMod, x: i32, y: i32, z: i32) ! AbiError {
    _ = try api.kinetics.remove(ctx, x, y, z)
    _ = try api.heat.set_heater(ctx, x, y - 1, z, -1)
    return
}
```

The full example is the probe plugin in `tests/plugins/kinprobe/`, which uses a copy of
`api/kinetics.calx`. Its commands are in `tests/kinetics/api.txt` and `tests/fluids/api_heat.txt`.

## Wire format

A service call's input is the function index as four bytes little endian, then the caller's ID
length as one byte, the caller's ID, and the arguments. Arguments are one nameless NBT compound
holding one tag per named field, as Calcite's typed service calls encode them:

| Value | NBT tag |
| --- | --- |
| `i32` | `Int` |
| `f32` | `Float` |
| `bool` | `Byte` (0 or 1) |

Answers are one nameless NBT tag: `Byte` for `bool`, or for `state` a `Compound` with the fields
`found`, `speed`, `stress`, `capacity` and `overstressed`. Malformed arguments return
`bad_argument`; an unknown function index returns `not_found`.

When calling raw, the function index is 0 to 3 for `create.kinetics` and 0 for `create.heat`.
`state` and `set_heater` share index 0 and are told apart by the presence of the `level` field.

## Semantics and limits

- Calls made from a live plugin run in the live scope on the server thread. Attaching, updating
  and removing nodes changes Create's live memory at once. Like other live changes, it is not
  rolled back if the caller's outer call fails.
- Create does not read or write the foreign block's block entity NBT. External nodes are synthetic
  measures that exist only in Create's live world. The owning plugin attaches them on its block
  entity load or placement, updates them when generated speed or stress changes, and removes them
  when its block entity is removed or its chunk unloads. They are rebuilt on Create restart or
  plugin reload by the owner.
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

`calx build --plugin --plugin-interrupt --release create.calx` builds the plugin. The tests are the
scripts `tests/kinetics/api.txt` and `tests/fluids/api_heat.txt`, run with
`calx run --release tools/test.calx -- tests/kinetics/api.txt tests/fluids/api_heat.txt`.
