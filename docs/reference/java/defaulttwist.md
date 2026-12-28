---
title: "DefaultTwist"
summary: "The built-in twist default."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The built-in twist `default`. One is registered by `TwistRegister.init`, so registering another does nothing. Its `configurable` is `false`. The base `executeTwist` does nothing for it. See [Twists](/manhunt-plus/guide/twists).

```java
import net.tutla.manhuntPlus.twist.def.DefaultTwist;
```

## Members

### `public DefaultTwist()`

Identifier `default`, label "Default Manhunt", description "No twist", and `defaultTwist` set to `true`.
