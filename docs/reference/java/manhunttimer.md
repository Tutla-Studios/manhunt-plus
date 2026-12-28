---
title: "ManhuntTimer"
summary: "The game timer and the time limit."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The game timer and the time limit. The timer counts seconds on a repeating task while a game runs.

```java
import net.tutla.manhuntPlus.manhunt.ManhuntTimer;
```

## Members

### `public static int countdownLimitMinutes`

The time limit in minutes. 0 means none.

### `public static void startTimer()`

Starts counting from 0. Does nothing if the timer runs. Broadcasts the time played every `broadcast-time-every` seconds, and "Time's up!" when the limit is reached.

### `public static void stopTimer()`

Stops the timer and broadcasts "Manhunt stopped at N minute(s).". Doesn't end the game.

### `public static int getCountdownLimitMinutes()`

### `public static void setCountdownLimitMinutes(int mins)`
