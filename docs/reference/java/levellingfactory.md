---
title: "LevellingFactory"
summary: "A ready-made set of seven tiers, from basic to god."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

A ready-made set of seven tiers. The plugin itself doesn't use it.

```java
import net.tutla.manhuntPlus.lootpool.LevellingFactory;
```

## Members

### `public static List<LootTier> createAllTiers()`

New tiers named `basic`, `iron`, `gold`, `diamond`, `enchanted`, `netherite` and `god`, from wooden swords and bread up to enchanted netherite and totems. The `enchanted` tier is empty, so `LootPoolLevelling.getLoot` returns null while a player is in it.
