---
title: "TwistRegister"
summary: "All twists by identifier, and the code behind each twist effect."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

All twists by identifier, in the order they were registered, and the code behind each `TwistAction`. Register your own twists here.

```java
import net.tutla.manhuntPlus.twist.TwistRegister;
```

## Members

### `public static void init()`

Called by the plugin when it is enabled. Registers `default`, `PigOpLoot` and `MilkHunterOp` and sets up the effects. Don't call it again.

### `public static void resetAllTwistLootPools()`

Calls `resetLootPool` on every twist.

### `public static void runAllTwists(TwistTrigger trigger, TwistContext ctx)`

Calls `executeTwist` with the same context on every active twist whose trigger is `trigger`. The plugin calls it with `BLOCK_BREAK` when a player breaks a block and with `ENTITY_KILL` when a player kills an entity.

### `public static List<Twist> getTwistsForTrigger(TwistTrigger trigger)`

The active twists with this trigger.

### `public static Consumer<TwistContext> getTwistActionConsumer(TwistAction act)`

The code that runs an effect. `GIVE_LOOT` gives `ctx.cause` loot through `ctx.twist.lootForPlayer(cause, 2)`. `TORTURE_HUNTER` torments `ctx.target`, or a random hunter when it is null.

### `public static boolean twistExists(String identifier)`

Whether a twist with this identifier is registered. Case sensitive.

### `public static void register(Twist twist)`

Adds a twist. If its identifier is taken, the call is ignored.

### `public static void unregister(String identifier)`

Removes a twist, built-in twists too. Make sure it isn't the active twist.

### `public static Twist getTwist(String identifier)`

The twist with this identifier, or null. Case sensitive.

### `public static List<String> getAllTwistNames()`

The identifiers of all twists.

### `public static List<String> searchTwists(String arg)`

The identifiers that start with `arg`, ignoring case. Used for tab completion.

### `public static Collection<Twist> getAll()`

All twists, as a view that can't be changed.
