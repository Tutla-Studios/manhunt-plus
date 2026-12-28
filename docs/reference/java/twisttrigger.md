---
title: "TwistTrigger"
summary: "The events a twist can run on."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The events a twist can run on. Set on `Twist.trigger`. See [Twist values](/manhunt-plus/reference/twist-values).

```java
import net.tutla.manhuntPlus.twist.TwistTrigger;
```

## Members

### `public static final TwistTrigger NONE`

Never run by an event.

### `public static final TwistTrigger BLOCK_BREAK`

A player broke a block. `TwistContext.causingBlock` is set.

### `public static final TwistTrigger ENTITY_KILL`

A player killed an entity. `TwistContext.causingEntity` is set. The base `Twist.executeTwist` does nothing for it, so override it.
