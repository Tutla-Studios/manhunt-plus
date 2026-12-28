---
title: "Compass tracking"
summary: "How the tracking compass finds a speedrunner, how it updates, and where it points when the speedrunner is in another dimension."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

## Getting a compass

```text
/compass <speedrunner>
/compass                  tracks the first speedrunner that was added
```

Anyone can run `/compass`. No permission is needed. The speedrunner must be online and playing, so the game must have started. Before that, you get a message that the player is not a playing speedrunner.

The compass goes into your inventory and you get "Tracking compass given for speedrunner Steve". With `name-tracking-compass: true` (the default), the compass is named "Tracking Steve". Each `/compass` gives a new compass, and every compass you get keeps tracking its own speedrunner.

## How it updates

The compass is a lodestone compass that points to a saved position. That position is updated in two ways:

- **By itself.** Every `auto-calibration-interval` seconds (10 by default), the plugin updates every tracking compass in every online player's inventory. Turn this off with `auto-calibration: false`.
- **By right clicking.** Right click the compass in your main hand to update it at once. You see "Compass calibrated to Steve.".

A compass is not updated while its speedrunner is sneaking. It keeps pointing to where they were before. Right clicking still shows the "Compass calibrated" message, but the needle doesn't move.

When the speedrunner is offline, right clicking says "Steve is offline.". After `/manhunt stop`, every tracking compass is cleared and right clicking says "Tracked player is offline or no longer being tracked.". Get a new compass in the next game.

## Other dimensions

When you are in a different dimension from the speedrunner, the compass points to the portal they used, in your dimension. Your action bar shows where they are, such as "Steve is in the Nether – pointing to portal".

The plugin remembers the portals each player goes through:

| The speedrunner went | The plugin remembers |
| --- | --- |
| From the Overworld to the Nether | Where they entered the portal in the Overworld |
| From the Nether to the Overworld | Where they entered the portal in the Nether |
| From the Overworld to the End | Where they entered the portal in the Overworld |
| From the End to the Overworld | Where they left in the End |

Where the compass points:

| You are in | The speedrunner is in | The compass points to |
| --- | --- | --- |
| The same dimension | | The speedrunner |
| The Overworld | The Nether | The Overworld portal they took to the Nether |
| The Overworld | The End | The Overworld portal they took to the End |
| The Nether | The Overworld or the End | The Nether portal they last took back to the Overworld |
| The End | The Overworld or the Nether | The spot where they last left the End |

The plugin always keeps the latest portal of each kind. If the speedrunner has never gone through a portal, the compass is set to their real position, which is in another world, so it doesn't point anywhere useful. If they went through portals but not the one the table needs, the compass keeps its last position.

Portals are remembered from the moment the server starts, whether or not a game is running, until the server restarts.

## On big servers

The automatic update checks the inventory of every online player for every tracking compass. On a busy server, raise `auto-calibration-interval` or turn `auto-calibration` off and let hunters right click. A change to the interval needs a restart. See [Configuration](/manhunt-plus/reference/configuration).
