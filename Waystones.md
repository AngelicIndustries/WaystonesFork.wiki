## Placing

A waystone is two blocks tall and needs a free block above it. It can't be placed directly on or under another waystone. It faces the player who placed it.

Placing one opens the naming screen (see [[Names]]). Closing it leaves the waystone unnamed, and the screen opens again on the next right-click. With `creativeModeOnly`, only creative players get the screen.

## Activating

Right-click a named waystone to activate it. It is added to your list and the chat shows "Activated Waystone". Naming a waystone activates it too.

Right-clicking a waystone you activated opens the [waystone menu](Teleporting#the-waystone-menu). Sneak-right-clicking with an empty hand opens it at any waystone.

The last waystone you activated is your bound waystone. The [Return Scroll](Blocks-and-items#return-scroll) and the [inventory button](Teleporting#inventory-button) take you there.

With `setSpawnPoint`, activating or naming a waystone sets your spawn point next to it, in that dimension.

## Global waystones

Global waystones are in every player's list without being activated, shown in yellow. They can't be forgotten.

A creative player makes a waystone global by ticking "is Global" when naming it. [World generation rules](World-generation#rules) can also make waystones global.

`globalInterDimension` and `globalNoCooldown` apply to them instead of the normal settings.

## Ownership

With `Invulnerable Waystones`, the player who names a waystone owns it. Only the owner and creative players can break it, and explosions and other entities can't. Waystones without an owner can still be broken by players.

With `creativeModeOnly`, only creative players can break waystones.

## Breaking

Breaking either half removes the whole waystone. It drops itself unless `disableWaystoneDrops` is on. A global waystone stops being global.

Players who activated it keep it in their list until they try to teleport there. That fails with "The bound Waystone has been moved or destroyed." and removes it.

## Looks

Waystones you know glow and give off particles. With `showCooldownOnWaystone`, the glow fills up as your waystone cooldown runs out. Waystones give off light (`waystoneLightLevel`), dimmed while your cooldown runs. With `showNametag`, their names float above them.
