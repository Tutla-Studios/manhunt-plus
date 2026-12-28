---
title: "Configuration"
summary: "Every key in the Manhunt+ config.yml, its default and what it does."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The config is in `plugins/ManhuntPlus/config.yml`. It is made the first time the server starts with the plugin. There is no reload command, so restart the server after you edit it.

```yaml
auto-calibration: true
auto-calibration-interval: 10
name-tracking-compass: true
broadcast-time: true
broadcast-time-every: 1800

surround-radius: 3.0

pig-drop-op-loot-for: "SPEEDRUNNER"
```

| Key | Default | |
| --- | --- | --- |
| `auto-calibration` | `true` | Update every [tracking compass](/manhunt-plus/guide/compass) by itself. With `false`, compasses only update when right clicked |
| `auto-calibration-interval` | `10` | Seconds between the automatic updates. Raise it on large servers, as each update checks every online player's inventory |
| `name-tracking-compass` | `true` | Name each compass after the speedrunner it tracks, such as "Tracking Steve" |
| `broadcast-time` | `true` | Tell everyone how long the game has been running |
| `broadcast-time-every` | `1800` | Seconds between those messages. 1800 is every 30 minutes. The message shows the time played, such as "Manhunt Timer: 30 minute(s)", not the time left. Keep it above 0 |
| `surround-radius` | `3.0` | Distance in blocks between the speedrunner and the hunters after [`/surround`](/manhunt-plus/reference/commands). Write it as a decimal |
| `pig-drop-op-loot-for` | `"SPEEDRUNNER"` | Not used in version 1.4.1. The [Pigs drop OP Loot](/manhunt-plus/guide/twists#pigs-drop-op-loot) twist always gives loot to speedrunners only |

## Not in the config

These are set in game and are not saved. They are back to their defaults after a restart:

| Setting | Default | Set with |
| --- | --- | --- |
| Speedrunners and hunters | none | `/manhunt speedrunner`, `/manhunt hunter` |
| Time limit | off | `/manhunt countdown` |
| Active twist | `default` | `/manhunt twist` |
| Custom twists | none | `/twist` |
| Lootpools | none | `/lootpool` |
