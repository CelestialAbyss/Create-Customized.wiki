> [!IMPORTANT]
> This feature is only applicable to KubeJS on 1.19.2 and above.

If a mod is missing or you want a script to be ignored, it is easy to achieve this.

Here is an example of a script that is ignored.

```js
// ignored: true

ServerEvents.recipes(event => {
    event.shaped('minecraft:iron_sword', [
        'I',
        'I',
        'S'
    ], {
        I: 'minecraft:iron_ingot',
        S: 'minecraft:stick'
    }).id('minecraft:iron_sword')
})
```
Here is an example of a script that requires certain mods to load.

```js
// requires: kubejs_create
// requires: lootjs
// requires: morejs

ServerEvents.recipes(event => {
    event.recipes.create.haunting('minecraft:soul_campfire', 'minecraft:campfire').id('kubejs:campfire_haunting')
})

LootJS.modifiers(event => {
    event.addBlockLootModifier('create:zinc_ore')
        .randomChance(0.25).addLoot('create:raw_zinc')
})

MoreJSEvents.wandererTrades(event => {
    event.addTrade(1, [
        'minecraft:emerald'
    ], 'minecraft:emerald_block')
})
```