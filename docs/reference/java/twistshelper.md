---
title: "TwistsHelper"
summary: "The torments of the milk twist and TORTURE_HUNTER, and a helper for the direction a player faces."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The torments of the Milking hunters is OP twist and the `TORTURE_HUNTER` effect. Make one with `new TwistsHelper()`.

```java
import net.tutla.manhuntPlus.twist.TwistsHelper;
```

## Members

### `public void tortureHunter(Player hunter)`

Applies one random torment to the player and plays the elder guardian curse sound: Mining Fatigue V for 2 minutes, Blindness V for 2 minutes, Levitation I for 1 minute, Weakness VIII for 4 minutes, a sinkhole (which removes no blocks in version 1.4.1), a launch upwards, half of the filled slots emptied, or health set to 10. The player must not be null.

### `public static CardinalDirection getCardinalDirection(Player player)`

The direction the player faces, from their yaw. Not used by the plugin.

### `public enum CardinalDirection`

`NORTH`, `SOUTH`, `EAST` and `WEST`.
