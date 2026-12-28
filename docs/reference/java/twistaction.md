---
title: "TwistAction"
summary: "The effects a twist can run."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The effects a twist can run. Set on `Twist.responseAction`. There is no way to add your own effects; override `Twist.executeTwist` instead.

```java
import net.tutla.manhuntPlus.twist.TwistAction;
```

## Members

### `public static final TwistAction GIVE_LOOT`

Gives `TwistContext.cause` loot from the twist's lootpool.

### `public static final TwistAction TORTURE_HUNTER`

Torments `TwistContext.target`, or a random hunter.
