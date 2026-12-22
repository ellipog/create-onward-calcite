# What the port changes in vanilla

The port's server mixins (`/home/elliot/Documents/Github/gearwright/src/main/java/com/zurrtum/create/mixin`) and how each comes to the
plugin. Whoever ports an area does the rows with its name and strikes nothing out: change the last column instead.

"Definition" means a key of the block's, item's or entity type's definition in `gen/definitions.bin`. "Hook" means a live call the server
makes at that moment, "field" one of `live_entity_set` and `LiveEntity`. What isn't there yet is in
`/home/elliot/.cache/gearwright-calcite/api2-wishlist.md`.

## Players and clicks

| Java | What it does | Area | Comes as |
| --- | --- | --- | --- |
| `ServerPlayerGameMode.useItemOn` start | `ServerClicks.rightClickBlock`: wrench, clipboard copying, casings and logs by hand, edges, linked controller, large cogs | core | live call `use_block`, there |
| `ServerPlayerGameMode.useItemOn` sneaking | Hand crank, analog lever, extendo grip and item hatch are used while sneaking; funnels, links and glue place without it | core | answer of `use_block`, there |
| `ServerPlayerGameMode.handleBlockBreakAction` | `ServerClicks.leftClickBlock`: zappers pick a block, clipboards paste, cardboard swords make a noise | equipment | live call `attack_block`: hooks in `equipment/worldshaper`, `clipboard`, `sword`, in that order |
| `ServerPlayerGameMode.destroyBlock` `onDestroyedByPlayer` | A factory gauge is taken from its block, which stays | packages | hook before a player's break takes the block away |
| `ServerPlayerGameMode.destroyBlock` after | `SymmetryHandler.onBlockDestroyed`; `ExtendoGripItem.postMine` | equipment | written, `w.hooks.broken` and `mined`; waits for the server: live call `block_mined` (wishlist, Hooks) |
| `ServerPlayerGameMode.destroyBlock` `hasCorrectToolForDrops` | A copycat drops by what its material needs | decoration | waits for the server: what a block entity counts as (wishlist, Hooks), with `getDestroyProgress` |
| `ItemStack.useOn` | A placed block: glue in the off hand (`glueListensForBlockPlacement`), the symmetry wand; `ExtendoGripItem.postPlace` | contraptions, equipment | hook after an item placed a block: where, the state |
| `BlockItem.useOn`, `.place`, `BlockPlaceContext` | Placement in a mirrored place, and the sound of tracks and packages as they're placed | equipment, trains | the plugin places those itself, nothing needed |
| `BlockTransformer.transformBlock` | Sandpaper's own sound as it takes wax and rust off copper; no other item has one | equipment | the plugin does it all, `equipment/sand_paper` |
| `Player.interactOn` | Minecart couplings; a wrench picks up a minecart contraption | contraptions | live call `use_entity`, there |
| `Player.attack` | A wrench kills a minecart at once | equipment | live call `attack_entity`: `equipment/wrench` |
| `Player.attack` sounds, damage | The cardboard sword knocks back and hurts nobody but arthropods, with its own sounds | equipment | live call `attack_entity`: `equipment/sword` does the whole attack |
| `Player.itemAttackInteraction` | `ExtendoGripItem.postDamageEntity` | equipment | written, `w.hooks.player_hit`; waits for the server: live call `entity_hit` (wishlist, Hooks) |
| `Player` save and load | `CreateToolboxData` | equipment | kept data of players |
| `LivingEntity.swing` | Potato cannons and worldshapers don't swing | equipment | waits for the server: definition `swings: false` (wishlist, Hooks) |
| `LivingEntity.collectEquipmentChanges` | Cardboard armor and netherite diving gear put on or taken off | equipment | `equipment/worn` looks at the end of each tick |
| `LivingEntity.baseTick` air | Diving helmets breathe under water and in lava; chocolate and honey take air as water does | equipment, fluids | field `air` for the helmets; honey and chocolate wait for the server: `physics` of a fluid (wishlist, Hooks) |
| `LivingEntity.travelInLava`, `Entity.isUnderWater` | Diving boots walk in lava and sink | equipment | players move on their own client, which waits for `live_entity_extra` on players to know of the boots; `isUnderWater` waits for the field `heavy` (wishlist) |
| `Entity.fireImmune` | A player in netherite diving gear | equipment | written, `equipment/worn`; waits for the server: field `fire_immune` on players |
| `Entity.refreshDimensions` | A player who hides in cardboard armor is a box | equipment | written, `equipment/worn`; waits for the server: fields `box_width` and `box_height` |
| `LivingEntity.getVisibilityPercent`, `ServerLevel.tickNonPassenger` | Mobs don't see who hides in cardboard armor | equipment | written, `equipment/worn`; waits for the server: field `unseen` |
| `ServerGamePacketListenerImpl.handleInteract` | Entities on contraptions are in reach | contraptions | live call `use_entity` before the reach check |
| `ServerGamePacketListenerImpl.handleMoveVehicle` | A player on a contraption who sends a vehicle's move isn't told off | contraptions | field on the entity type: the client doesn't steer it |
| `PlayerList.placeNewPlayer`, `ServerPlayer.tick` | `RAILWAYS.playerLogin`, tick of players | trains | live calls `player_join` and `tick_end`, there |
| `SmithingMenu.onTake` | Advancement for a trim on cardboard armor | equipment | the data pack: vanilla's trigger `recipe_crafted` with every trim recipe, `trims` in `tools/pack.calx` |

## Entities

| Java | What it does | Area | Comes as |
| --- | --- | --- | --- |
| `ServerLevel.tickNonPassenger`, `Entity.rideTick` | Minecart controllers, toolboxes; diving boots push players down, which their client does | contraptions, equipment | `live_entity_watch` |
| `Entity.startRiding` | Nobody gets on a cart that's coupled through a contraption | contraptions | field `closed` |
| `AbstractMinecart` save and load | The controller's data | contraptions | kept data of entities that aren't the plugin's |
| `Old-` and `NewMinecartBehavior.moveAlongTrack` | `onMinecartPass`: cart assembler, controller rail | contraptions, redstone | block callback `minecart` |
| `PersistentEntitySectionManager.addEntity` | A package or a blaze that's dropped as an item becomes its own entity; contraptions and carts are listed | packages, contraptions | live call `entity_load` with items, before clients see it |
| `PersistentEntitySectionManager.Callback.onMove` | A carriage enters a chunk that doesn't tick | trains | the plugin asks each tick |
| `ProjectileUtil.getEntityHitResult` | Whoever rides a contraption can hit what's on it | contraptions | nothing, or a field |
| `Projectile.hitTargetOrDeflectSelf` | Eggs and potions at a blaze burner | processing | hook `projectile_hit` |
| `LivingEntity.dropAllDeathLoot`, `.drop`, `.dropExperience`, `Entity.spawnAtLocation` | What a crushing wheel kills drops without a push; what a deployer kills goes to it, with no experience | processing, crafting | live call `living_drops`, there |
| `EnchantedCountIncreaseFunction` | Two levels of looting for what a crushing wheel kills | processing | hook on loot, or the damage type |
| `Mob.setTarget`, `StartAttacking` | Mobs leave deployers alone, by the config | crafting | nothing: a stand-in isn't an entity here. It has to be ruled out that mobs are told of it as their attacker |
| `LivingEntity.checkFallDamage`, `Entity.spawnSprintParticle` | No particles of the water wheel's structural block as someone lands or runs on it | kinetics | definition `landing_particles`, `running_particles` |
| `Entity.move` seat, bounce | Seats and sails bounce who falls on them, not who sneaks, and packages | contraptions | callback `fall_on`, definition `bounce` |
| `Entity.move` `onEntityMovement` | Belts, seats, saws, depots and more move or take who stands on them | many | block callback `land` |
| `EntityType.trackDeltas` | Contraptions never send their velocity | contraptions | definition `sync_velocity` |
| `WitherBoss`, `WitherSkull`, `EnderDragon` | They break a copycat by its material | decoration | waits for the server: what a block entity counts as |
| `Leashable`, `ExperienceOrb`, `AbstractBoat`, `ItemEntity`, `LivingEntity` friction | A copycat is as slippery as its material | decoration | waits for the server: what a block entity counts as |

## Blocks and fluids

| Java | What it does | Area | Comes as |
| --- | --- | --- | --- |
| `Level.updateNeighbourForOutputSignal` | `onNeighborChange`: a packager's container changed | packages | block callback `neighbor_changed_entity` |
| `MultiNeighborUpdate`, `DiodeBlock`, `DetectorRailBlock`, `ObserverBlock`, `ExperimentalRedstoneWireEvaluator`, `PistonHeadBlock`, `ServerLevel` | `neighborUpdate` with the place it came from | redstone, contraptions | where the change was, in `neighbor` |
| `SignalGetter.getSignal` | `shouldCheckWeakPower` | kinetics | definition `weak_power: false` |
| `RailState` | Controller rails make no slopes | contraptions | definition of the rail |
| `EnchantingTableBlock` | A copycat of bookshelves counts as them | decoration | waits for the server: what a block entity counts as |
| `ExplosionDamageCalculator` | A copycat resists as its material | decoration | waits for the server: what a block entity counts as |
| `BeehiveBlock` | Bees aren't angry at deployers | crafting | the plugin takes the honey itself |
| `Lectern` and `SignBlockEntity` | Keep a display link's target data | redstone | kept data of block entities that aren't the plugin's |
| `FlowingFluid.canMaybePassThrough` | Water on a water wheel only flows along its turning | kinetics | hook |
| `LiquidBlock.shouldSpreadLiquid` | Honey and chocolate make stone with lava | fluids | waits for the server: `turns_lava` in the fluid's definition (wishlist, Hooks) |
| `WalkNodeEvaluator`, `LivingEntity.travelInFluid`, `ItemEntity.tick` | Things swim and mobs walk in honey and chocolate as in water (`#create:water_physics`) | fluids | waits for the server: `physics` in the fluid's definition (wishlist, Hooks) |
| `LevelChunk` | Block entities load and go | core | live calls, there |
| `ChunkMap.lambda$scheduleUnload` | The same as a chunk goes | core | live call `chunk_unload`, there |
| `StructureTemplate` | Blocks from a structure start without their old network; entities on contraptions are turned | kinetics, schematics | schematics do both themselves (`schematics/placing.calx`, `schematics/template.calx`); vanilla's own structures wait for the server: a flag as NBT is put in (wishlist, Live functions) |
| `MapItemSavedData` | Stations on maps | trains | map markers |

## Data, nothing to do for an area

`BuiltInPackSource`, `ComponentSerialization`, `ConfigurationProtocols`, `Blocks`, `BuiltinRegistryBuilder`, `CreativeModeTab(s)`,
`DamageSources`, `DataFixers`, `DefaultAttributes`, `DimensionStorageFileFix`, `EntityDataSerializers`, `Fluids`, `GameProtocols`,
`HoneycombItem` (waxed copper: `api2-wishlist.md`), `Ingredient` (difference, extended and all-of ingredients: `core/recipes.calx`), `MappedRegistry`, `MenuProvider`,
`MinecraftServer`, `NetworkRegistryLoadTask`, `Registries`, `RegistryDataLoader`, `RecipeManager`, `ReloadableServerResources`,
`ReloadListener`, `ResourceManagerRegistryLoadTask`, `SavedDataStorage`, `SavedDataType`, `ServerConfigurationPacketListenerImpl` (the config
for clients), `SynchedEntityData`, `TagFile` and `TagLoader` (tags that take entries out: `tools/pack.calx` has to write them out),
`TooltipContext`, `Util`, `Direction` and `Direction.Axis`, `Container` and `WorldlyContainer` (helpers), `Architectury`, `MixinPlugin`,
`DedicatedServer`.
