---
title: "Manhunt+"
summary: "A manhunt plugin for Paper servers: speedrunners against hunters, a tracking compass that works across dimensions, twists and lootpools."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

Manhunt+ is a manhunt plugin for Paper. One or more speedrunners try to beat the Ender Dragon while hunters chase them with a tracking compass. You choose who plays which side, start the game and the plugin keeps time, tracks the speedrunners and announces the winner.

New here? [Getting started](/manhunt-plus/getting-started) takes you from the download to your first game.

## What it does

| Feature | |
| --- | --- |
| [The game](/manhunt-plus/guide/game) | Add speedrunners and hunters, start and stop, a time limit, and a start on the first hit |
| [Compass tracking](/manhunt-plus/guide/compass) | A compass that points to a speedrunner, or to the portal they took when they are in another dimension |
| [Twists](/manhunt-plus/guide/twists) | Built-in twists, such as pigs that drop OP loot for speedrunners |
| [Custom twists](/manhunt-plus/guide/custom-twists) | Your own twists, made in game with `/twist` |
| [Lootpools](/manhunt-plus/guide/lootpools) | Your own loot for twists, in tiers that players level through |

## How a game goes

1. You add speedrunners with `/manhunt speedrunner add` and hunters with `/manhunt hunter add`.
2. You start the game with `/manhunt start`, or with `/manhunt prepare` so it starts when a speedrunner hits a hunter.
3. Hunters get a tracking compass with `/compass`.
4. The speedrunners win when the Ender Dragon dies. The hunters win when every speedrunner has died once.

## Requirements

| | |
| --- | --- |
| Server | Paper, API version 26.1.2 |
| Java | 25 or newer |
| Other plugins | None |

Players install nothing.

## Good to know

- Speedrunners, hunters, custom twists and lootpools are kept in memory only. They are gone after a restart.
- All commands are run by a player in game. The console can't run them.
- Every command except `/compass` needs the `permission.node` permission, which operators have. See [Permissions](/manhunt-plus/reference/permissions).

## Help and links

- Questions: [Discord](https://discord.tutla.net)
- Bugs and ideas: [GitHub issues](https://github.com/Tutla-Studios/manhunt-plus/issues)
- Download: [Modrinth](https://modrinth.com/plugin/manhunt-plus)
