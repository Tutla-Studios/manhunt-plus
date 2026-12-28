---
title: "LootPool"
summary: "A list of items with weights, from which random loot is picked."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

A list of items with weights, from which random loot is picked. Make one with `new LootPool()`. Each tier of a lootpool is a `LootPool`.

```java
import net.tutla.manhuntPlus.lootpool.LootPool;
```

## Members

### `public void addLoot(ItemStack item, double weight)`

Adds an item. A higher weight makes it come more often.

### `public List<LootEntry> getEntries()`

The items, as the live list.

### `public ItemStack getRandomLoot()`

A copy of one item picked by weight, or null if the pool is empty.

### `public List<ItemStack> getSomeRandomLoot(int size)`

Between 2 and `size + 1` items, or 2 if `size` is 0. Not used by the plugin.

### `public List<ItemStack> getSomeLoot(int count)`

`count` items picked one by one.

### `public static LootPool createDefault()`

A new OP loot pool, with new enchantment rolls. See [the OP loot pool](/manhunt-plus/guide/twists#the-op-loot-pool).

### `public static ItemStack enchant(ItemStack item)`

Adds Protection I to IV, Unbreaking I to III, Mending half of the time, and Sharpness I to VI for swords and axes, to the item itself, and returns it.

### `public static class LootEntry`

One item and its weight. Its constructor is not public.

### `public ItemStack item`

On `LootEntry`: the item.

### `public double weight`

On `LootEntry`: its weight.
