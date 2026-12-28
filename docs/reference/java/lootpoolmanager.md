---
title: "LootPoolManager"
summary: "The OP loot pool, the saved lootpools and the lootpool being made."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The OP loot pool, the saved lootpools and the one lootpool being made with `/lootpool`. Everything is static and kept in memory only.

```java
import net.tutla.manhuntPlus.lootpool.LootPoolManager;
```

## Members

### `public static void init()`

Called by the plugin when it is enabled. Builds the OP loot pool with `LootPool.createDefault`.

### `public static void setUninitialisedLootPool(UninitalisedLootPool uninitalisedLootPool)`

Sets the lootpool being made. Null means none.

### `public static void cancelUninitalisedLootPool()`

Throws away the lootpool being made.

### `public static UninitalisedLootPool getUninitialisedLootPool()`

The lootpool being made, or null.

### `public static List<String> getAllNames()`

The names of the saved lootpools.

### `public static void addLootPool(UninitalisedLootPool levelling)`

Saves a lootpool under its id, replacing one with the same id. A twist can then use it with `Twist.setLootpool`.

### `public static UninitalisedLootPool getLevelling(String id)`

The saved lootpool with this id, or null.

### `public static LootPoolMapping getMapping()`

The saved lootpools.

### `public static LootPool getDefaultLoot()`

The OP loot pool used by Pigs drop OP Loot and by twists with the `default` lootpool.
