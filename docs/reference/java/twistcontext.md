---
title: "TwistContext"
summary: "What happened when a twist was set off: the player, the block or entity, and the twist."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

What happened when a twist was set off. The plugin makes one for each event and passes it to `TwistRegister.runAllTwists`.

```java
import net.tutla.manhuntPlus.twist.TwistContext;
```

## Members

### `public Twist twist`

The twist being run. Set by `Twist.executeTwist`.

### `public Player cause`

The player who broke the block or killed the entity.

### `public Player target`

A player the effect is aimed at. The plugin never sets it, so `TORTURE_HUNTER` picks a random hunter.

### `public Block causingBlock`

The block broken, for `BLOCK_BREAK`. Null otherwise.

### `public Entity causingEntity`

The entity killed, for `ENTITY_KILL`. Null otherwise.

### `public void startResponding()`

Marks that a twist responded to this context. The base `executeTwist` calls it before running the effect.

### `public boolean isResponding()`

Whether a twist responded.
