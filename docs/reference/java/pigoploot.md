---
title: "PigOpLoot"
summary: "The built-in twist PigOpLoot."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The built-in twist `PigOpLoot`. One is registered by `TwistRegister.init`, so registering another does nothing. Its behaviour is built into the plugin's event listener, which checks `Manhunt.getTwist() instanceof PigOpLoot`. See [Twists](/manhunt-plus/guide/twists).

```java
import net.tutla.manhuntPlus.twist.def.PigOpLoot;
```

## Members

### `public PigOpLoot()`

Identifier `PigOpLoot`, label "Pigs drop OP Loot", description "Killing a pig drops OP loot", and `defaultTwist` set to `true`.
