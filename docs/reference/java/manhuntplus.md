---
title: "ManhuntPlus"
summary: "The plugin's main class."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The plugin's main class. Other plugins use it for the plugin instance and the key that marks tracking compasses.

```java
import net.tutla.manhuntPlus.ManhuntPlus;
```

## Members

### `public static final NamespacedKey COMPASS_ID_KEY`

The key `manhuntplus:feetpics` in an item's persistent data. A tracking compass holds its compass id there as a string UUID. See `ManhuntCompass.trackedCompasses`.

### `public static ManhuntPlus getInstance()`

The running plugin. Null before the plugin is enabled.

### `public void onEnable()`

Called by the server. Saves the default config, sets up commands, the OP loot pool, the twists and the game, registers the event listeners and starts the compass update task.

### `public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args)`

Called by the server. Runs a command for a player and ignores any other sender.

### `public List<String> onTabComplete(CommandSender sender, Command cmd, String label, String[] args)`

Called by the server. Tab completion for players, an empty list for any other sender.
