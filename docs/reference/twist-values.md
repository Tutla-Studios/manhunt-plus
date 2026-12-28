---
title: "Twist values"
summary: "Every trigger, effect, group and response target a Manhunt+ twist can have, and what each one does."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

These are the values you give to `/twist trigger`, `/twist effect` and `/twist appliesto`. They are not case sensitive in commands. See [Custom twists](/manhunt-plus/guide/custom-twists) for how they fit together.

## Triggers

Set with `/twist trigger <twist> <trigger>`. In Java, `TwistTrigger`.

### `NONE`

The default. The twist is never run by an event. The built-in twists `PigOpLoot` and `MilkHunterOp` use it, because their behaviour is built into the plugin.

### `BLOCK_BREAK`

Runs when a player breaks a block. The effect runs if the block is the twist's trigger block, set with `/twist triggerblock`. Without a trigger block, nothing happens.

### `ENTITY_KILL`

Runs when a player kills an entity. In version 1.4.1 no effect runs for this trigger, even with a trigger entity set with `/twist triggerentity`. A twist made in Java can use it by overriding `executeTwist`. See [Twist](/manhunt-plus/reference/java/twist).

## Effects

Set with `/twist effect <twist> <effect>`. In Java, `TwistAction`.

### `GIVE_LOOT`

Gives loot to the player who set the twist off. Without a lootpool, two items from the [OP loot pool](/manhunt-plus/guide/twists#the-op-loot-pool). With a [lootpool](/manhunt-plus/guide/lootpools), one item from the player's current tier.

### `TORTURE_HUNTER`

Torments a random hunter with one of the [milk torments](/manhunt-plus/guide/twists#milking-hunters-is-op). There must be at least one hunter, and the one picked must be online.

## Groups

Set with `/twist appliesto <twist> <group>`. In Java, `TwistAppliesTo`.

### `HUNTER`

Only players added as hunters can set the twist off.

### `SPEEDRUNNER`

Only players added as speedrunners can set the twist off.

### `BOTH`

The default. Every player can set the twist off, also players on neither side.

## Response targets

In Java, `TwistActionResponseTo`. There is no command for these, and version 1.4.1 doesn't use them yet.

### `TARGET`

Meant to make the effect happen to the player the twist was aimed at.

### `CAUSE`

Meant to make the effect happen to the player who set the twist off.
