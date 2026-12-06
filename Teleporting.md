## The waystone menu

Opens when you right-click an activated waystone, use the [Warp Stone](Blocks-and-items#warp-stone) or click the [inventory button](#inventory-button).

- The search box filters by the start of the name.
- The list shows five rows and scrolls with the mouse wheel or the scrollbar. The waystone you are at isn't listed.
- Waystones in other dimensions are listed only if teleporting there is [allowed](#other-dimensions). Creative players see all of them.
- Each entry shows its XP cost, green if you can pay it and red if not. Entries you can't use yet are greyed out.
- Hovering an entry shows its distance and coordinates, or its dimension. A name cut short in the list is shown in full above them.
- Global waystones are yellow. With [Antique Atlas](Compatibility), village waystones show its village icon.
- If no entry can be used yet, the menu shows "You cannot warp yet!" with a bar for the cooldown.

Hold Left Shift while hovering an entry to show its buttons:

| Button | Does |
|---|---|
| X | Forgets the waystone, after asking. Not for global waystones. |
| Pin | Pins or unpins the waystone. Pinned waystones come first, in the order they were pinned. |
| Waystone marker | With [Antique Atlas](Compatibility), adds the waystone to your atlases or removes it. Shown in place of the XP cost. Bright when the waystone is on your atlas, dim when not, dark without an atlas. |

Hold Left Shift at a waystone to show a Rename button for it, a Forget button unless it is global, and the waystone marker button right of its name. Renaming needs creative mode.

The waystone marker button isn't shown for global waystones while `antiqueAtlasGlobalMarkers` is on, since those are on every atlas already.

The buttons left of the list:

| Button | Does |
|---|---|
| Sort | Sorts by name or by distance. |
| Config | Opens the [[Configuration]] screen. |
| ? | Shows a short help. |

The "Close Warp GUI" key closes the menu. It is unbound by default. The inventory key closes it too, unless the search box is focused.

## Arriving

You arrive next to the waystone, on the side it faces, looking away from it. If that spot is blocked, another free side is used. World-generated waystones face north. You are blinded for a second.

## Ways to teleport

| From | Cooldown | XP cost |
|---|---|---|
| A waystone's menu | `waystoneCooldown` | yes |
| [Warp Stone](Blocks-and-items#warp-stone) | `warpStoneCooldown` | yes |
| [Inventory button](#inventory-button) | `teleportButtonCooldown` | no |
| [Return Scroll](Blocks-and-items#return-scroll) | none, the scroll is used up | no |

The cooldowns are separate from each other. They count real time, so they keep running while you are offline.

Creative players pay no XP and have no waystone or Warp Stone cooldown. With `globalNoCooldown`, teleporting to a global waystone has no waystone or Warp Stone cooldown.

## XP cost

The cost is in levels:

- `xpBaseCost` of -1: free.
- `xpBlocksPerLevel` of 0: `xpBaseCost`.
- To another dimension: `xpBaseCost` plus `xpCrossDimCost`.
- Otherwise: `xpBaseCost` plus one level per `xpBlocksPerLevel` blocks of straight-line distance.

## Other dimensions

`interDimension` allows teleporting to waystones in other dimensions, `globalInterDimension` to global ones. Creative players always can. No portals are built or searched for on arrival.

## Inventory button

With `teleportButton`, the inventory screen has a button at `teleportButtonX`, `teleportButtonY`. It needs a bound waystone (see [[Waystones]]). It opens the waystone menu without XP cost. With `teleportButtonReturnOnly`, it asks to return to the bound waystone instead. It is greyed out while its cooldown runs.
