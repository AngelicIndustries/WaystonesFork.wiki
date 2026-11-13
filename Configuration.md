File: `config/waystones.cfg`. The config screen is in the mod list and in the [waystone menu](Teleporting#the-waystone-menu). Players get the server's values when they join, except for options marked client only, which each player sets for themselves.

## general

| Option | Default | Effect |
|---|---|---|
| `creativeModeOnly` | `false` | Waystones can't be crafted. Only creative players can name or break waystones, and open the menu at one. |
| `interDimension` | `true` | Teleporting to waystones in other dimensions. |
| `globalInterDimension` | `true` | Teleporting to global waystones in other dimensions. |
| `globalNoCooldown` | `false` | Teleporting to global waystones has no waystone or Warp Stone cooldown. |
| `waystoneCooldown` | `0` | Seconds between teleports from placed waystones. 0 for none. |
| `warpStoneCooldown` | `300` | Seconds between Warp Stone uses. |
| `teleportButton` | `false` | Adds the [inventory button](Teleporting#inventory-button). |
| `teleportButtonCooldown` | `300` | Seconds between inventory button uses. |
| `teleportButtonReturnOnly` | `false` | The inventory button only returns to the bound waystone. |
| `xpBaseCost` | `5` | XP levels every teleport costs at least. -1 for no cost (see [XP cost](Teleporting#xp-cost)). |
| `xpBlocksPerLevel` | `100` | Blocks of distance per extra level. 0 for no distance cost. |
| `xpCrossDimCost` | `5` | Extra levels to another dimension, instead of the distance cost. |
| `setSpawnPoint` | `false` | Activating a waystone sets your spawn point next to it. |
| `Invulnerable Waystones` | `false` | Only the player who named a waystone, and creative players, can break it. |
| `disableWaystoneDrops` | `false` | Waystones drop nothing when broken, even with Silk Touch. |
| `waystoneLightLevel` | `0.5` | Light given off by waystones, 0 to 1 of full light. |
| `allowWarpStone` | `true` | The Warp Stone can be crafted. |
| `allowReturnScrolls` | `true` | Return Scrolls can be crafted. |
| `Spawn Return Scrolls as loot` | `true` | Return Scrolls are found in chests. |
| `debugMode` | `false` | More logging. Read by each game from its own config. |

## naming

See [[Names]].

| Option | Default | Effect |
|---|---|---|
| `unnamedWaystoneNaming` | `suggest` | `prompt`, `suggest` or `auto`. |
| `customWaystoneNames` | empty | Names used before random ones. |
| `nameBeginnings` | 25 syllables | First part of random names. |
| `nameMiddles` | 20 syllables | Middle part of random names. |
| `nameEndings` | 13 syllables | Last part of random names. |
| `nameBiomeWords` | 17 entries | Word added to random names by biome, as `<biome dictionary type>=<word>` or `biomic:<tag>=<word>`. |

## worldgen

See [[World generation]].

| Option | Default | Effect |
|---|---|---|
| `enableWorldgen` | `true` | Waystones generate in structures. |
| `structureWaystoneRules` | one rule per structure | Where and how waystones generate. |
| `sandyWaystonePathBlocks` | `minecraft:sandstone` | Village path blocks that make the village waystone sandy. |
| `mossyWaystonePathBlocks` | empty | Village path blocks that make the village waystone mossy. |
| `villageNamesCompat` | `true` | Village waystones are named by [Village Names](Compatibility). |

## antiqueatlas

See [Antique Atlas](Compatibility).

| Option | Default | Effect |
|---|---|---|
| `antiqueAtlasMarkers` | `true` | Discovering a waystone marks it on your atlases. |
| `antiqueAtlasGlobalMarkers` | `true` | Global waystones are marked on every atlas. |
| `antiqueAtlasRequireItem` | `true` | Markers are only added to or removed from atlases you carry. Off: also on atlases you carried before. |

## client

All client only.

| Option | Default | Effect |
|---|---|---|
| `showNametag` | `false` | Names float above waystones you know. |
| `showCooldownOnWaystone` | `true` | The glow of a waystone fills up as your waystone cooldown runs out. |
| `disableParticles` | `false` | Waystones give off no particles. |
| `disableTeleportSound` | `false` | Teleporting plays no sound. |
| `flatInventoryIcon` | `false` | Waystones show as flat icons in the inventory. |
| `menusPauseGame` | `false` | The menus pause singleplayer games. |
| `sortingMode` | `0` | Sorting of the waystone menu. 0 by name, 1 by distance. |
| `teleportButtonX` | `60` | Position of the inventory button, from the inventory's left edge. |
| `teleportButtonY` | `60` | Position of the inventory button, from the inventory's top edge. |
| `overlayClipBounds` | one entry per variant | How high the glow reaches on each variant, as `variant=<name>;lower=<y>;upper=<y>` in model pixels. |

## journeymap

All client only. Needs [JourneyMap](Compatibility).

| Option | Default | Effect |
|---|---|---|
| `journeyMapWaypoints` | `true` | Activating a waystone adds or updates its waypoint. |
| `journeyMapWaypointRandomColor` | `true` | The waypoint color comes from the waystone's name. |
| `journeyMapWaypointColor` | `7FDBFF` | The color otherwise, as hex RGB. |
| `journeyMapWaypointYOffset` | `2` | Height of the waypoint above the waystone's base block. |

## xaerominimap

All client only. Needs [Xaero's Minimap](Compatibility).

| Option | Default | Effect |
|---|---|---|
| `xaeroMinimapWaypoints` | `true` | Activating a waystone adds or updates its waypoint. |
| `xaeroMinimapWaypointRandomColor` | `true` | The waypoint color comes from the waystone's name. |
| `xaeroMinimapWaypointColor` | `11` | The color otherwise, from Xaero's palette, 0 to 15. |
| `xaeroMinimapWaypointYOffset` | `2` | Height of the waypoint above the waystone's base block. |
