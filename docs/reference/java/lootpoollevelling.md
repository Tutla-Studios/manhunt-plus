---
title: "LootPoolLevelling"
summary: "One player's progress through the tiers of a lootpool."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

One player's progress through the tiers of a lootpool. Made by `UninitalisedLootPool.generate`, one per player per twist. See [Levelling](/manhunt-plus/guide/lootpools#levelling).

```java
import net.tutla.manhuntPlus.lootpool.LootPoolLevelling;
```

## Members

### `public LootPoolLevelling(String id, List<LootTier> tiers, double difficultyMultiplier)`

A levelling at the first tier. `tiers` must not be empty.

### `public String getId()`

The lootpool's name.

### `public ItemStack getLoot()`

Counts one use, moves up a tier when the uses reach `ceil((level + 1) × multiplier × 5)`, then returns one item from the current tier. Null if that tier is empty.

### `public int getLevel()`

The current tier, counted from 0.

### `public String getTierName()`

The name of the current tier.

### `public void setLevel(int newLevel)`

Moves to a tier, counted from 0. Ignored if there is no such tier. The use count isn't reset.

### `public void reset()`

Back to the first tier with no uses.
