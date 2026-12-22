# Plan

The server side of [Gearwright](../gearwright) (Create 6.0.9 for Fabric 26.4.1) as a Calcite plugin, written in Calx.
Task: CAL-2676. The Fabric client from `../gearwright` joins a Calcite server that runs this plugin. [PORTING.md](PORTING.md) says
how it's written.

There are no assets here. Nothing is pushed and no PR is opened until everything works. Calcite changes go on one branch:
`cal-2676-port-the-server-side-of-the-crea`, worktree `~/.t3/worktrees/calcite/cal-2676-create-plugin-api`.

## How it works

One instance of the plugin runs the whole mod. It keeps its state in memory between calls and runs on the server thread, as Create does
on Fabric. For that the Calcite branch adds the `live` scope to the plugin API:

- A plugin with the `live` capability gets a heap that lasts from load to unload.
- The server calls it a few times a tick: once a level at the block entity step, at the end of the tick, and as chunks load, save and
  unload. It never calls it once a block.
- What happened to the plugin's blocks, entities and items is queued. The plugin takes events from the queue with `live_event`, also
  right after its own `live_block_set`, so its blocks react before the call goes on, as they do in Java.
- Its functions change the world at once and read back what they changed.
- A fault ends the instance. It starts again from what the chunks last saved.

## Areas

| Area | Java | State |
| --- | --- | --- |
| core | `foundation`, `infrastructure` | done, not all of it tried |
| kinetics | base, relays, cranks, water wheels, gauges, gantry shaft, flywheel, clocks, turntable | all of it; wheels broken by hand wait for the server; reviewed against the Java |
| belts | belt | all of it; `entityInside`, `onEntityMovement` and the drops wait for the server's callbacks; reviewed against the Java |
| processing | basin, burner, mixer, press, millstone, crusher, saw, fan, drill, recipes made of others | all of it, reviewed against the Java; copying filters, schedules and clipboards in the crafting table waits for the server |
| crafting | crafter, deployer, mechanical arm, blueprint, toolbox | all of it; deployers using vanilla blocks and eating through the server's own code not connected yet |
| items | depot, ejector, funnel, tunnel, chute, vault, filters, crates | all of it, reviewed against the Java |
| fluids | tanks, pipes, pumps, spout, drain, hose pulley, boilers, steam engines, whistles | all of it, reviewed against the Java; honey and chocolate that flow, make stone with lava and are swum in like water wait for the server |
| redstone | links, displays, nixie tubes, contacts, controllers, logic | all of it; packets, minecarts on controller rails, wire connections and scores wait for the server; reviewed against the Java, but for the controller |
| contraptions | assembly, collision, actors, pistons, bearings, pulleys, gantries, elevators, carts, glue | all of it, compared with the Java; shears, flint and steel, bone meal, boats, armor and full buckets in moving dispensers wait for the next server |
| packages | packager, links, factory gauges, stock, requesters, table cloths, ports, chain conveyors | all of it, reviewed against the Java; packages from `/summon` wait for the server |
| trains | tracks, graph, stations, signals, observers, schedules, bogeys, carriages, maps | all of it; loading saved trains not run yet; stations on maps wait for the server; reviewed against the Java, and timed with 20,000 nodes and 50 trains |
| packages | packager, links, factory gauges, stock, requesters, table cloths, ports, chain conveyors | all of it; postboxes at stations and conveyors on contraptions not run yet; packages from `/summon` wait for the server |
>>>>>>> main
| equipment | wrench, armor, potato cannon, clipboard, symmetry wand, bells, zappers | all of it; reviewed against the Java, but for the toolbox and the blueprint |
| schematics | table, cannon, uploads, quill, printing | all of it; vanilla blocks that were renamed since an old schematic was saved wait for the server's data fixers; reviewed against the Java |
| decoration | copycats, doors, girders, placards, ladders, slabs, encasing | all of it, reviewed against the Java; what a copycat of hay, honey or slime does to a mob that falls on it waits for the server |
| worlds | world generation; the port has no commands of its own | zinc, from the pack alone, the same as in a Fabric world of the same seed; the layered ores (striated overworld and nether ores) are written and right by that world, and wait for feature types of plugins in the server |

Behaviour is checked with test scripts in `tests/`, with what the port's own game tests expect, and with the Fabric client joining the
server.
