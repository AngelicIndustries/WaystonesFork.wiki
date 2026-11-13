## The naming screen

Opens when you place a waystone or right-click an unnamed one. Enter confirms. Done is disabled for a name that is already in use.

Creative players can tick "is Global" to make the waystone [global](Waystones#global-waystones). Creative players can also rename waystones from the [waystone menu](Teleporting#the-waystone-menu).

## Unnamed waystones

`unnamedWaystoneNaming` decides how unnamed waystones get their names:

| Value | Effect |
|---|---|
| `prompt` | The name box starts empty. |
| `suggest` | The default. The name box holds a generated name, selected. Typing replaces it, Done keeps it. |
| `auto` | Like `suggest`, but right-clicking an unnamed world-generated waystone names and activates it without the screen. |

A waystone counts as world-generated unless a player placed it. Unnamed waystones placed before 1.0.17 count as world-generated.

Suggestions are made by each player's game. In `auto` mode the server names the waystone.

## Generated names

1. A name from `customWaystoneNames`, in random order, if one is free.
2. Otherwise one part each from `nameBeginnings`, `nameMiddles` and `nameEndings`, and the biome's word from `nameBiomeWords`. For example "Mjolslamarzur Forest".
3. If that name is taken, a Roman numeral is added, as in "Mjolslamarzur Forest II".

A name is taken if a global waystone or one of your own waystones has it.

`nameBiomeWords` entries are `<biome dictionary type>=<word>`, or `biomic:<tag>=<word>` for [Biomic](Compatibility)'s biome tags. The first entry that matches is used, so order matters. Modded biomes work if they are in Forge's biome dictionary. An entry without a word, like `NETHER=`, ends the search with no word. An empty list adds no biome words.

With Biomic, the biome is the one at the waystone's height, so waystones in caves and on sky islands get their own word. Forge has no types for these, so the defaults use Biomic's `CAVE` and `FLOATING_ISLAND` tags. Without Biomic, `biomic:` entries never match.

The default biome words, in order:

| Type | Word |
|---|---|
| `biomic:CAVE` | Caves |
| `biomic:FLOATING_ISLAND` | Skies |
| `OCEAN` | Ocean |
| `BEACH` | Beach |
| `RIVER` | River |
| `MUSHROOM` | Fungi |
| `SWAMP` | Swamps |
| `JUNGLE` | Jungle |
| `MESA` | Mesa |
| `SAVANNA` | Savanna |
| `SANDY` | Desert |
| `CONIFEROUS` | Taiga |
| `SNOWY` | Icelands |
| `MOUNTAIN` | Hills |
| `FOREST` | Forest |
| `HILLS` | Hills |
| `PLAINS` | Plains |

## Names from world generation

A [world generation rule](World-generation#rules) can give waystones a fixed name. If it is taken by a global waystone, " (2)", " (3)" and so on is added. With [Village Names](Compatibility), village waystones are named after their village. Other world-generated waystones start unnamed.
