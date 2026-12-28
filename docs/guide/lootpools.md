---
title: "Lootpools"
summary: "Make your own loot for custom twists with /lootpool: tiers of items with weights, and a difficulty multiplier that sets how fast players level up."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

A lootpool is the loot a [custom twist](/manhunt-plus/guide/custom-twists) gives with the `GIVE_LOOT` effect. It has one or more tiers, and each tier is a list of items with weights. Every player starts in the first tier and moves up as they get more loot, so you can make loot that gets better during the game.

## Make a lootpool

You build one lootpool at a time, and inside it one tier at a time.

```text
/lootpool create ores                    Start the lootpool "ores"

/lootpool tier create early              Start the tier "early"
/lootpool pool add IRON_INGOT 8 3        8 iron ingots, weight 3
/lootpool pool add BREAD 6 5             6 bread, weight 5
/lootpool tier complete                  Add the tier to the lootpool

/lootpool tier create late               Start the second tier
/lootpool pool add DIAMOND 4 2
/lootpool pool add GOLDEN_APPLE 2 1
/lootpool tier complete

/lootpool difficultymultiplier 1.5       Optional, 1.5 is the default
/lootpool complete                       Save the lootpool
```

Then give it to a twist:

```text
/twist lootpool DiamondRush ores
```

`/lootpool help` shows these steps in game, and `/lootpool create` shows them too.

## Items and weights

```text
/lootpool pool add <item> <amount> <weight>    Add an item to the tier you are making
/lootpool pool list                            List its items, with their numbers
/lootpool pool remove <number>                 Remove an item by its number from the list
```

- The item is its Minecraft name in capitals, such as `DIAMOND_SWORD`. Press Tab to see them. A name in small letters is refused with "Invalid item!".
- The amount is how many come in one stack, 1 or more.
- The weight is a whole number. Each time loot is given, one item is picked from the tier. An item with weight 4 comes twice as often as one with weight 2.
- `/lootpool pool list` numbers the items from 0.

Items are plain items. They have no enchantments or names.

## Tiers

```text
/lootpool tier create <name>     Start a tier
/lootpool tier complete          Add it to the lootpool
/lootpool tier cancel            Throw away the tier you are making
/lootpool tier list              List the tiers already added
/lootpool tier remove <name>     Remove an added tier
```

Tiers are used in the order you complete them. You can only make one tier at a time: finish or cancel it before you start the next. Give every tier at least one item. An empty tier can't give loot, and a player who reaches it gets an error instead.

## Levelling

Each player has their own level in each twist, and it starts at the first tier. A player moves up one tier after a number of uses in their current tier:

```text
uses needed = tier number × difficulty multiplier × 5, rounded up
```

The first tier is number 1. The use that reaches the number already gives an item from the next tier. After the last tier, players stay there.

| Multiplier | To tier 2 | To tier 3 | To tier 4 | To tier 5 |
| --- | --- | --- | --- | --- |
| 1 | 5 uses | 10 more | 15 more | 20 more |
| 1.5 (default) | 8 uses | 15 more | 23 more | 30 more |
| 2 | 10 uses | 20 more | 30 more | 40 more |

A higher multiplier makes players wait longer for better loot. A lootpool with a single tier never changes.

```text
/lootpool difficultymultiplier <decimal>    Set it for the lootpool you are making
/lootpool difficultymultiplier              Show it
```

Levels are reset for everyone at every `/manhunt start`.

## Finishing, listing and deleting

```text
/lootpool complete           Save the lootpool you are making
/lootpool cancel             Throw it away
/lootpool list               List the saved lootpools
/lootpool delete <name>      Delete a saved lootpool
```

`/lootpool complete` needs at least one completed tier. A tier you are still making when you complete the lootpool is not included.

## Things to know

- There is one lootpool in the making for the whole server. If another admin runs `/lootpool create`, the one you were making is replaced.
- Making a lootpool with the name of a saved one replaces the saved one when you complete it.
- Don't name a lootpool `default`. Twists treat that name as the OP loot pool.
- Before you delete a lootpool, give the twists that use it another lootpool. A twist whose lootpool is gone causes an error when it gives loot.
- A saved lootpool can't be changed. Make it again under the same name.
- Lootpools are kept in memory only. They are gone after a restart.
