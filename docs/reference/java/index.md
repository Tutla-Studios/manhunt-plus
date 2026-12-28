---
title: "Java API"
summary: "The Manhunt+ classes another plugin can use: registering its own twists, reading the sides and the game state, and building lootpools."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

Manhunt+ has no separate API module, but its classes are public and most of them are static. Another plugin can register its own twists, read who is playing, start and stop the game, and build lootpools in code.

Everything is kept in memory. Nothing you register or change is saved, so do it again in your plugin's `onEnable`.

## Setting up

There is no Maven repository for Manhunt+. Add the Manhunt+ jar to your project as a `compileOnly` file dependency, and load after it with this in your `plugin.yml`:

```yaml
depend: [ManhuntPlus]
```

## Your own twist

A twist runs while it is the active one, for the events that match its `trigger`. Extend `Twist`, set the trigger, and override `executeTwist`:

```java
import net.tutla.manhuntPlus.twist.Twist;
import net.tutla.manhuntPlus.twist.TwistContext;
import net.tutla.manhuntPlus.twist.TwistTrigger;
import org.bukkit.entity.Creeper;

public class CreeperLoot extends Twist {
    public CreeperLoot() {
        super("CreeperLoot", "Creepers drop loot", "Killing a creeper gives you OP loot");
        trigger = TwistTrigger.ENTITY_KILL;
    }

    @Override
    public void executeTwist(TwistContext ctx) {
        ctx.twist = this;
        if (ctx.cause != null && ctx.causingEntity instanceof Creeper) {
            lootForPlayer(ctx.cause, 2);
        }
    }
}
```

Register it when your plugin is enabled:

```java
TwistRegister.register(new CreeperLoot());
```

It then shows in `/twist list` and tab completion, and players turn it on with `/manhunt twist CreeperLoot`. `lootForPlayer` gives two items from the OP loot pool here, because the twist's `lootpool` is `default`. Give it a saved lootpool with `setLootpool` for levelled loot.

Overriding `executeTwist` is also the way to use `ENTITY_KILL`, which the built-in code doesn't act on in version 1.4.1. The plugin only calls twists for `BLOCK_BREAK` and `ENTITY_KILL`. `Manhunt.getStatus()` tells you whether a game is running, as twists also run without one.

## Classes

**Twists**

| Class | What it is for |
| --- | --- |
| [Twist](/manhunt-plus/reference/java/twist) | A twist: its identifier, label, description, trigger, effect, group and lootpool. |
| [TwistRegister](/manhunt-plus/reference/java/twistregister) | All twists by identifier, and the code behind each twist effect. |
| [TwistContext](/manhunt-plus/reference/java/twistcontext) | What happened when a twist was set off: the player, the block or entity, and the twist. |
| [TwistsHelper](/manhunt-plus/reference/java/twistshelper) | The torments of the milk twist and `TORTURE_HUNTER`. |
| [TwistTrigger](/manhunt-plus/reference/java/twisttrigger) | The events a twist can run on. |
| [TwistAction](/manhunt-plus/reference/java/twistaction) | The effects a twist can run. |
| [TwistAppliesTo](/manhunt-plus/reference/java/twistappliesto) | The groups of players who can set a twist off. |
| [TwistActionResponseTo](/manhunt-plus/reference/java/twistactionresponseto) | Who an effect is meant to happen to. Not used yet. |
| [DefaultTwist](/manhunt-plus/reference/java/defaulttwist) | The built-in twist `default`. |
| [PigOpLoot](/manhunt-plus/reference/java/pigoploot) | The built-in twist `PigOpLoot`. |
| [MilkHunter](/manhunt-plus/reference/java/milkhunter) | The built-in twist `MilkHunterOp`. |

**The game**

| Class | What it is for |
| --- | --- |
| [Manhunt](/manhunt-plus/reference/java/manhunt) | Whether a game is running, the active twist, and starting and stopping the game. |
| [ManhuntContext](/manhunt-plus/reference/java/manhuntcontext) | The speedrunners, the hunters and the speedrunners still playing. |
| [ManhuntCompass](/manhunt-plus/reference/java/manhuntcompass) | Tracking compasses: giving them, updating them and where they point. |
| [ManhuntTimer](/manhunt-plus/reference/java/manhunttimer) | The game timer and the time limit. |
| [PortalInfo](/manhunt-plus/reference/java/portalinfo) | The last portals a player went through. |
| [ManhuntPlus](/manhunt-plus/reference/java/manhuntplus) | The plugin's main class. |

**Lootpools**

| Class | What it is for |
| --- | --- |
| [LootPoolManager](/manhunt-plus/reference/java/lootpoolmanager) | The OP loot pool, the saved lootpools and the lootpool being made. |
| [LootPool](/manhunt-plus/reference/java/lootpool) | A list of items with weights, from which random loot is picked. |
| [LootPoolLevelling](/manhunt-plus/reference/java/lootpoollevelling) | One player's progress through the tiers of a lootpool. |
| [UninitalisedLootPool](/manhunt-plus/reference/java/uninitalisedlootpool) | A lootpool: its name, tiers and difficulty multiplier. |
| [UninitalisedTier](/manhunt-plus/reference/java/uninitalisedtier) | The tier being made with `/lootpool tier create`. |
| [TierBuilder](/manhunt-plus/reference/java/tierbuilder) | The ordered tiers of a lootpool. |
| [LootTier](/manhunt-plus/reference/java/loottier) | One named tier of a lootpool. |
| [LootPoolMapping](/manhunt-plus/reference/java/lootpoolmapping) | The saved lootpools by name. |
| [LevellingFactory](/manhunt-plus/reference/java/levellingfactory) | A ready-made set of seven tiers, from basic to god. |

The command classes, the text helpers and two classes the plugin doesn't use (`TwistSettings` and the enum `net.tutla.manhuntPlus.manhunt.DefaultTwist`) are left out.

## A lootpool in code

```java
LootPool early = new LootPool();
early.addLoot(new ItemStack(Material.IRON_INGOT, 8), 3);
LootPool late = new LootPool();
late.addLoot(new ItemStack(Material.DIAMOND, 4), 2);

UninitalisedLootPool ores = new UninitalisedLootPool("ores");
ores.getTierBuilder().addTier("early", early).addTier("late", late);
ores.setDifficultyMultiplier(1.0);
LootPoolManager.addLootPool(ores);

TwistRegister.getTwist("CreeperLoot").setLootpool("ores");
```
