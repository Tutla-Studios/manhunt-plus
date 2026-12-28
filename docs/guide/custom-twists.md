---
title: "Custom twists"
summary: "Make your own twist in game with /twist: a trigger, a block or entity, an effect, who it applies to and an optional lootpool."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

A custom twist runs an effect when a player does something, such as breaking a certain block. You build it with `/twist` and turn it on with `/manhunt twist`, like a [built-in twist](/manhunt-plus/guide/twists).

## Make a twist

```text
/twist create DiamondRush
/twist trigger DiamondRush BLOCK_BREAK
/twist triggerblock DiamondRush DIAMOND_ORE
/twist effect DiamondRush GIVE_LOOT
/twist appliesto DiamondRush SPEEDRUNNER
/twist description DiamondRush Diamonds_give_loot
/manhunt twist DiamondRush
```

Now every time a speedrunner breaks diamond ore, they get two items from the OP loot pool.

`/twist help` shows these steps in game.

## The parts of a twist

| Command | Sets | Default |
| --- | --- | --- |
| `/twist create <name>` | A new twist. The name is one word and is both its identifier and its label | |
| `/twist trigger <twist> <trigger>` | What the twist waits for | `NONE` |
| `/twist triggerblock <twist> <block>` | The block for `BLOCK_BREAK` | none |
| `/twist triggerentity <twist> <entity>` | The entity for `ENTITY_KILL` | none |
| `/twist effect <twist> <effect>` | What happens | none |
| `/twist appliesto <twist> <group>` | Who can set it off | `BOTH` |
| `/twist lootpool <twist> <lootpool>` | The loot for `GIVE_LOOT` | the OP loot pool |
| `/twist description <twist> <description>` | The text `/twist list` and `/manhunt twist` show | a reminder to set one |

Twist names are case sensitive. Triggers, effects, groups, blocks and entities are not: `block_break` works as well as `BLOCK_BREAK`. Press Tab to see the choices. After each change you see "Twist updated!".

Every value is explained in [Twist values](/manhunt-plus/reference/twist-values).

### Triggers

| Trigger | Fires when |
| --- | --- |
| `NONE` | Never. The twist does nothing |
| `BLOCK_BREAK` | A player breaks a block. The effect runs if the block is the twist's `triggerblock` |
| `ENTITY_KILL` | A player kills an entity. In version 1.4.1 no effect runs for this trigger yet, whatever `triggerentity` is set to |

The block must be exactly the one you set. `DIAMOND_ORE` and `DEEPSLATE_DIAMOND_ORE` are two different blocks, so make a second twist for the other one.

### Effects

| Effect | What happens |
| --- | --- |
| `GIVE_LOOT` | The player who broke the block gets loot. Without a lootpool, that is two items from the [OP loot pool](/manhunt-plus/guide/twists#the-op-loot-pool). With a [lootpool](/manhunt-plus/guide/lootpools), it is one item from the player's current tier |
| `TORTURE_HUNTER` | A random hunter is tormented with one of the [milk torments](/manhunt-plus/guide/twists#milking-hunters-is-op). There must be at least one hunter, and they must be online |

Always set an effect. A twist with a trigger and a block but no effect causes an error in the server console each time the block is broken.

### Who it applies to

| Group | Who can set it off |
| --- | --- |
| `BOTH` | Every player, also players who are on neither side |
| `SPEEDRUNNER` | Only players added as speedrunners |
| `HUNTER` | Only players added as hunters |

## When a twist runs

A custom twist runs only while it is the active twist, chosen with `/manhunt twist <name>`. It runs whether or not a game has started, so choose it just before you start, or right after.

With a lootpool, each player levels through the tiers on their own. The levels are reset at every `/manhunt start`. See [Lootpools](/manhunt-plus/guide/lootpools).

## Things to know

- `/twist create` with a name that already exists changes nothing, even though it says the twist was created.
- In version 1.4.1 the description must be one word. Use `_` between words, as in the example.
- `/twist lootpool` only accepts lootpools you finished with `/lootpool complete`. Once a twist has a lootpool, there is no command to put it back on the OP loot pool.
- There is no command to delete a twist in version 1.4.1.
- Custom twists are kept in memory only. They are gone after a restart, so make them again, or keep the commands in a text file to paste.
