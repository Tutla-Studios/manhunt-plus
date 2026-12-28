---
title: "TierBuilder"
summary: "The ordered tiers of a lootpool."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The ordered tiers of a lootpool. Every `UninitalisedLootPool` has one.

```java
import net.tutla.manhuntPlus.lootpool.TierBuilder;
```

## Members

### `public TierBuilder addTier(String name, LootPool pool)`

Adds a tier after the others and returns this builder.

### `public TierBuilder removeTier(String name)`

Removes tiers with this name, ignoring case.

### `public TierBuilder replaceTier(String name, LootPool newPool)`

Gives the first tier with this name, ignoring case, a new pool.

### `public List<LootTier> getTiers()`

The tiers, as the live list.

### `public Stream<String> getAllNamesStream()`

### `public LootPoolLevelling build(String name, double difficultyMultiplier)`

A new levelling with a copy of the tier list.
