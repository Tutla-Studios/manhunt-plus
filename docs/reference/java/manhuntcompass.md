---
title: "ManhuntCompass"
summary: "Tracking compasses: giving them, updating them and where they point."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

Tracking compasses: giving them, updating them and where they point. Also keeps the portals each player went through. See [Compass tracking](/manhunt-plus/guide/compass).

```java
import net.tutla.manhuntPlus.manhunt.ManhuntCompass;
```

## Members

### `public static Map<UUID, UUID> trackedCompasses`

Compass id to the UUID of the player it tracks.

### `public static void giveCompass(Player target, Player player)`

Gives `player` a new compass that tracks `target`. Does nothing but send a message if `target` is not a playing speedrunner.

### `public static void calibrateAllCompasses()`

Updates every tracking compass in every online player's inventory. Run every `auto-calibration-interval` seconds.

### `public static void updateCompass(ItemStack item, UUID compassId, Player hunter, Player target)`

Points the item at `getTrackingLocation(hunter, target)` if it is the compass with this id. Does nothing while the target is sneaking or offline. Shows the hunter an action bar message when they are in another dimension.

### `public static Player getTarget(UUID compassId)`

The player a compass tracks, or null if the compass is unknown or the player is offline.

### `public static void removeTracking(Player target)`

Stops every compass that tracks this player. The plugin doesn't call it.

### `public static void clearAllCompassData()`

Stops every compass. Called by `Manhunt.stopManhunt`.

### `public static Location getTrackingLocation(Player hunter, Player target)`

The target's location in the same dimension. Otherwise the portal location from the target's `PortalInfo` for the hunter's dimension, which can be null, or the target's location if they never used a portal.

### `public static PortalInfo getPlayerPortalInfo(UUID id)`

The portals a player went through, or null.

### `public static void setPlayerPortalInfo(UUID player, PortalInfo info)`

Sets them. The plugin calls it each time a player goes through a portal.
