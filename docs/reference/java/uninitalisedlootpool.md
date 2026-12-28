---
title: "UninitalisedLootPool"
summary: "A lootpool: its name, tiers and difficulty multiplier."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

A lootpool: its name, tiers and difficulty multiplier. Despite the name, saved lootpools are this class too. The spelling is the one in the code.

```java
import net.tutla.manhuntPlus.lootpool.UninitalisedLootPool;
```

## Members

### `public UninitalisedLootPool(String id)`

A new lootpool with no tiers and a multiplier of 1.5.

### `public final String id`

The lootpool's name.

### `public String getId()`

### `public LootPoolLevelling generate()`

A new levelling at the first tier, with a copy of the current tier list and the multiplier.

### `public TierBuilder getTierBuilder()`

The tiers. Add tiers with `getTierBuilder().addTier(name, pool)`.

### `public void setUninitalisedTier(UninitalisedTier tier)`

Sets the tier being made with `/lootpool tier create`. Null means none.

### `public UninitalisedTier getUninitialisedTier()`

The tier being made, or null.

### `public List<LootTier> getTiers()`

The tiers in order, as the live list.

### `public List<String> getAllTierNames()`

### `public void removeTierByName(String name)`

Removes tiers with this name. Case sensitive.

### `public double getDifficultyMultiplier()`

### `public void setDifficultyMultiplier(double multiplier)`

Changes the multiplier for levellings made after this.
