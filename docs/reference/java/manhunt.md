---
title: "Manhunt"
summary: "Whether a game is running, the active twist, and starting and stopping the game."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

Whether a game is running, the active twist, and starting and stopping the game. Everything is static.

```java
import net.tutla.manhuntPlus.manhunt.Manhunt;
```

## Members

### `public static Boolean getStatus()`

Whether a game is running.

### `public static void setStatus(Boolean stat)`

Sets the running flag only. Use `startManhunt` and `stopManhunt` to start or end a game.

### `public static Boolean waitingForStart`

Whether the game starts on the next hit of a speedrunner on a hunter, as after `/manhunt prepare`.

### `public static Boolean getWaitingForStart()`

### `public static void setWaitingForStart(Boolean stat)`

### `public static Twist getTwist()`

The active twist.

### `public static void setTwist(Twist twist)`

Makes the twist the active one and the old one inactive. The twist doesn't have to be registered, but players can only choose registered twists.

### `public static void init()`

Called by the plugin when it is enabled. Sets the twist to `default`.

### `public static Boolean startManhunt()`

Starts the game as `/manhunt start` does and returns `true`. Returns `false` if a game is running. Always clears `waitingForStart`.

### `public static Boolean stopManhunt()`

Ends the game as `/manhunt stop` does and returns `true`. Returns `false` if no game is running.
