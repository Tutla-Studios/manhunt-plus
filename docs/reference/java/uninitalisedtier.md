---
title: "UninitalisedTier"
summary: "The tier being made with /lootpool tier create."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The tier being made with `/lootpool tier create`, before `/lootpool tier complete` adds it to the lootpool.

```java
import net.tutla.manhuntPlus.lootpool.UninitalisedTier;
```

## Members

### `public UninitalisedTier(String id)`

A new empty tier.

### `public final String id`

The tier's name.

### `public LootPool getLootpool()`

Its items.

### `public String getId()`
