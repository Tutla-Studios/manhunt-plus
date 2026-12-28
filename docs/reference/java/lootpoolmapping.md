---
title: "LootPoolMapping"
summary: "The saved lootpools by name."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The saved lootpools by name, in the order they were saved. Get it from `LootPoolManager.getMapping`.

```java
import net.tutla.manhuntPlus.lootpool.LootPoolMapping;
```

## Members

### `public UninitalisedLootPool get(String e)`

The lootpool with this name, or null.

### `public void put(String id, UninitalisedLootPool levelling)`

Saves a lootpool under a name.

### `public boolean levellingExists(String id)`

### `public void removeLevelling(String id)`

Deletes a lootpool. Twists that use it fail when they next give loot.

### `public List<String> getAllNames()`
