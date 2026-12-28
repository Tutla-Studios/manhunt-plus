---
title: "Twist"
summary: "A twist: its identifier, label, description, trigger, effect, group and lootpool."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

A twist: its identifier, label, description, trigger, effect, group and lootpool. Custom twists made with `/twist create` are plain `Twist` objects. Extend it and override `executeTwist` to give a twist your own behaviour, then register it with `TwistRegister.register`.

The plugin calls `executeTwist` only while the twist is the active one and only for events that match its `trigger`.

```java
import net.tutla.manhuntPlus.twist.Twist;
```

## Members

### `public Twist(String identifier, String label, String description)`

Makes a twist. The identifier is what `/manhunt twist` takes, and it is case sensitive. The label and description are shown in `/twist list`.

### `public String identifier`

The name the twist is registered and chosen by.

### `public String label`

The name shown to players.

### `public String description`

The text shown under the label.

### `public boolean isActive`

Whether this is the active twist. Set by `Manhunt.setTwist`.

### `public boolean configurable`

`true` by default and `false` for the `default` twist. Nothing checks it in version 1.4.1.

### `public boolean defaultTwist`

`true` for the built-in twists. Nothing checks it in version 1.4.1.

### `public TwistTrigger trigger`

The event the twist runs on. `TwistTrigger.NONE` by default.

### `public Material triggerBlock`

The block that sets off the base `executeTwist`. Null by default.

### `public EntityType triggerEntity`

The entity set with `/twist triggerentity`. The base `executeTwist` doesn't use it.

### `public TwistAction responseAction`

The effect the base `executeTwist` runs. Null by default, and must be set when `triggerBlock` is.

### `public TwistActionResponseTo responseTo`

Not used in version 1.4.1.

### `public String lootpool`

The name of the lootpool for `GIVE_LOOT`. `"default"` means the OP loot pool.

### `public TwistAppliesTo settings`

Who can set the twist off. `TwistAppliesTo.BOTH` by default.

### `public void setLootpool(String lootpool)`

Sets `lootpool`. The name isn't checked here.

### `public LootPoolLevelling generateLootPool()`

Makes a new levelling at the first tier from the lootpool named in `lootpool`. Fails if no saved lootpool has that name.

### `public HashMap<UUID, LootPoolLevelling> getPlayerLootPoolLevellerMapping()`

The levelling of each player who got loot from this twist, by player UUID.

### `public void resetLootPool()`

Forgets every player's levelling. Called for every twist by `/manhunt start`.

### `public void lootForPlayer(Player player, int count)`

Gives loot to the player. With the `default` lootpool, `count` items from the OP loot pool. Otherwise one item from the player's levelling, and `count` is ignored.

### `public LootPoolLevelling lootPoolLevellingForPlayer(UUID uuid)`

The player's levelling for this twist, made with `generateLootPool` the first time.

### `public void setSettings(TwistAppliesTo settings)`

Sets who can set the twist off.

### `public void executeTwist(TwistContext ctx)`

Called by `TwistRegister.runAllTwists`. Sets `ctx.twist` to this twist. The base version does nothing for the `default` twist. Otherwise, when `ctx.causingBlock` is `triggerBlock` and the cause is in the `settings` group, it runs `responseAction`. Override it for your own behaviour, for example on `ENTITY_KILL`.

### `public boolean isActive()`

Whether this is the active twist.

### `public void setIsActive(boolean val)`

Sets `isActive`. Use `Manhunt.setTwist` to change the active twist instead, so only one is active.

### `public String getLabel()`

### `public String getIdentifier()`

### `public String getDescription()`
