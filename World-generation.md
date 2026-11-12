Waystones generate in these structures:

| Structure id | Where | `auto` variant |
|---|---|---|
| `village` | In the village, on a 5x5 platform of its path block. One per village. | See below |
| `temple_desert` | Above the blue wool in the middle. | Sandy |
| `temple_jungle` | Above the stairs. | Mossy |
| `stronghold` | On the slab platform of a crossing room, at most one within 96 blocks. | Stone brick or mossy stone brick |
| `fortress` | In an extra courtyard room, in place of its lava well. One per fortress. | Stone |
| `end_spike` | On a small obsidian pillar next to an obsidian spike. Once per world. | Stone |
| `world_spawn` | Within 48 blocks of world spawn. Once per world. | Stone |

Village waystones are mossy if the path block is in `mossyWaystonePathBlocks`, sandy if it is in `sandyWaystonePathBlocks` (sandstone by default), and stone otherwise.

`enableWorldgen=false` turns all of it off.

## Rules

`structureWaystoneRules` holds one rule per structure, as `key=value` parts separated by `;`:

| Key | Values | Default |
|---|---|---|
| `structure` | A structure id from the table above | Required |
| `chance` | 0 to 1 | `1` |
| `type` | `auto`, `stone`, `sandy`, `mossy`, `stonebrick`, `mossystonebrick`, `nether`, `end` | `auto` |
| `name` | A fixed name (see [[Names]]) | None |
| `forceGlobal` | `true` makes the waystones [global](Waystones#global-waystones). Needs `name`. | `false` |
| `autoActivateGlobal` | With `forceGlobal`. `true`: global when generated. `false`: global when first activated. | `false` |
| `dimensionWhitelist` | Dimension ids separated by commas, or `*` | `*` |
| `biomeWhitelist` | Biome ids separated by commas, or `*` | `*` |

The default rules:

```
structure=village;chance=1;type=auto
structure=temple_desert;chance=1;type=sandy
structure=temple_jungle;chance=1;type=auto
structure=stronghold;chance=1;type=auto
structure=fortress;chance=1;type=nether
structure=end_spike;chance=1;type=end
structure=world_spawn;chance=1;type=stone;dimensionWhitelist=0
```

A structure without a rule still generates waystones, with `chance=1` and `type=auto`. Use `chance=0` to turn one off.

Example:

```
structure=village;chance=0.35;type=auto;dimensionWhitelist=0;biomeWhitelist=2,17,35
```
