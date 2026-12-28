---
title: "ManhuntContext"
summary: "The speedrunners, the hunters and the speedrunners still playing."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The speedrunners, the hunters and the speedrunners still playing, by UUID. The lists are the live ones, not copies.

```java
import net.tutla.manhuntPlus.manhunt.ManhuntContext;
```

## Members

### `public static List<UUID> getPlayingSpeedrunners()`

Speedrunners still in the running game. Filled by `Manhunt.startManhunt`, emptied by `Manhunt.stopManhunt`. A speedrunner who dies is taken out.

### `public static List<UUID> getSpeedrunners()`

Players added as speedrunners, in the order they were added.

### `public static List<UUID> getHunters()`

Players added as hunters.

### `public List<Player> getPlayers(List<UUID> players)`

The players for the UUIDs, with null for players who are offline. Not static: call it on `new ManhuntContext()`.

### `public static void addSpeedrunner(Player player)`

Adds a speedrunner, unless they are one. Doesn't check the hunters.

### `public static void removeSpeedrunner(Player player)`

Takes a player off the speedrunners. They stay a playing speedrunner.

### `public static boolean isSpeedrunner(Player player)`

### `public static void removeHunter(Player player)`

### `public static void addHunter(Player player)`

Adds a hunter, unless they are one. Doesn't check the speedrunners.

### `public static boolean isHunter(Player player)`

### `public static void removePlayingSpeedrunner(Player player)`

Takes a player out of the running game. Doesn't end the game when the list becomes empty.

### `public List<Player> getOpponents(Player player)`

For a hunter, all speedrunners. For a speedrunner, all hunters. Otherwise an empty list. Not static.
