---
title: "MilkHunter"
summary: "The built-in twist MilkHunterOp."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The built-in twist `MilkHunterOp`. One is registered by `TwistRegister.init`, so registering another does nothing. Its behaviour is built into the plugin's event listener, which checks `Manhunt.getTwist() instanceof MilkHunter`. See [Twists](/manhunt-plus/guide/twists).

```java
import net.tutla.manhuntPlus.twist.def.MilkHunter;
```

## Members

### `public MilkHunter()`

Identifier `MilkHunterOp`, label "Milking hunters is OP", description "right click with a bukcet ;)", and `defaultTwist` set to `true`.
