---
title: "Twists"
summary: "Choose a twist for the game, and what the built-in twists Pigs drop OP Loot and Milking hunters is OP do."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

A twist changes the rules of the game. One twist is active at a time.

```text
/manhunt twist                Show the current twist
/manhunt twist <twist>        Choose a twist
/twist list                   List all twists
```

You can change the twist before or during a game. You get "Twist set to:" with its name and description.

The name you type is the twist's identifier, and it is case sensitive: `PigOpLoot` works, `pigoploot` doesn't. Press Tab to see the identifiers. `/twist list` shows the label and description of each twist, which can differ from the identifier.

## Built-in twists

| Identifier | Label | What it does |
| --- | --- | --- |
| `default` | Default Manhunt | No twist. This is the twist when the server starts |
| `PigOpLoot` | Pigs drop OP Loot | Pigs killed by a speedrunner drop OP loot |
| `MilkHunterOp` | Milking hunters is OP | Speedrunners milk other players with a bucket. Drinking the milk torments that player |

You can also [make your own twists](/manhunt-plus/guide/custom-twists).

## Pigs drop OP Loot

When a playing speedrunner kills a pig, its normal drops are replaced by two to four items from the OP loot pool below. Pigs killed by hunters, by other players or by anything else drop as usual. The speedrunner must be playing, so the game must have started.

The config file has a key `pig-drop-op-loot-for`, but version 1.4.1 doesn't read it. Only speedrunners get the loot.

### The OP loot pool

Each item is picked by weight: the higher the weight, the more often it comes.

| Item | Weight | Chance per item |
| --- | --- | --- |
| Totem of Undying | 0.1 | 1.9% |
| Diamond Sword, enchanted | 0.3 | 5.7% |
| Diamond Chestplate, enchanted | 0.3 | 5.7% |
| Netherite Axe, enchanted | 0.2 | 3.8% |
| Netherite Helmet, enchanted | 0.2 | 3.8% |
| 4 Golden Apples | 0.4 | 7.6% |
| Enchanted Golden Apple | 0.1 | 1.9% |
| 2 Netherite Ingots | 0.3 | 5.7% |
| Diamond Block | 0.2 | 3.8% |
| 2 Gold Blocks | 0.3 | 5.7% |
| Netherite Block | 0.05 | 1.0% |
| 32 Bottles o' Enchanting | 0.5 | 9.5% |
| 12 Emeralds | 0.4 | 7.6% |
| 8 Ender Pearls | 0.3 | 5.7% |
| 16 Obsidian | 0.4 | 7.6% |
| Trident | 0.1 | 1.9% |
| Shield, enchanted | 0.25 | 4.8% |
| 32 Firework Rockets | 0.3 | 5.7% |
| 16 Golden Carrots | 0.5 | 9.5% |
| Elytra | 0.05 | 1.0% |

An enchanted item gets Protection I to IV, Unbreaking I to III and, half of the time, Mending. Swords and axes also get Sharpness I to VI, and the shield gets Unbreaking III. The levels are rolled once when the server starts, so every enchanted item of a kind is the same until the next restart.

This pool is also what [custom twists](/manhunt-plus/guide/custom-twists) give with the `GIVE_LOOT` effect when they have no lootpool of their own.

## Milking hunters is OP

While this twist is active, a playing speedrunner who right clicks another player while holding a bucket:

- uses up one bucket,
- gets a milk bucket named after that player, such as "Alex's Milk",
- and the other player sees "You have been milked!".

Any player can be milked this way, not only hunters.

When anyone drinks that milk, the player it came from is tormented. One of these happens, each as likely as the others:

| Torment | |
| --- | --- |
| Mining Fatigue V | For 2 minutes |
| Blindness V | For 2 minutes |
| Levitation I | For 1 minute |
| Weakness VIII | For 4 minutes |
| Sinkhole | Meant to open a hole under the player. In version 1.4.1 it removes no blocks, so only the sound plays |
| Launch | The player is thrown high into the air |
| Half inventory | Half of the filled inventory slots are emptied, chosen at random. The player sees "Half of your inventory has been cleared!" |
| Half health | Health is set to 10, which is five hearts |

Each torment plays the elder guardian curse sound at the player. The milk works whenever it is drunk, also after the twist has been changed.

The `TORTURE_HUNTER` effect of [custom twists](/manhunt-plus/guide/custom-twists) uses the same torments.
