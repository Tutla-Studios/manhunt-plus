---
title: "Getting started"
summary: "Install Manhunt+ on a Paper server, then add a speedrunner and a hunter, start the game and track with the compass."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

## Install

1. Download Manhunt+ from [Modrinth](https://modrinth.com/plugin/manhunt-plus).
2. Put the `.jar` in your server's `plugins` folder. The server needs Paper with API version 26.1.2 and Java 25 or newer.
3. Restart the server.

The plugin makes `plugins/ManhuntPlus/config.yml` the first time it starts. The defaults are fine for a first game. See [Configuration](/manhunt-plus/reference/configuration) for what each key does.

## Choose the sides

All players you add must be online. A player can be a speedrunner or a hunter, not both.

```text
/manhunt speedrunner add Steve
/manhunt hunter add Alex
/manhunt list                  shows both sides
```

Every player gets a message in chat when someone joins a side.

## Start

```text
/manhunt start
```

Everyone sees "Manhunt started!" and the timer begins. To let the speedrunner choose when it starts, run `/manhunt prepare` instead. The game then starts the moment a speedrunner hits a hunter.

## Track

Each hunter runs:

```text
/compass Steve
```

The hunter gets a compass named "Tracking Steve". It updates by itself every 10 seconds, and right clicking it updates it at once. With one speedrunner, `/compass` on its own is enough. The compass only works once the game has started.

## End

- The speedrunners win when the Ender Dragon dies.
- The hunters win when every speedrunner has died.
- `/manhunt stop` ends the game at any time.

## Next steps

- Set a time limit with `/manhunt countdown 60`. See [The game](/manhunt-plus/guide/game).
- Try a twist with `/manhunt twist PigOpLoot`. See [Twists](/manhunt-plus/guide/twists).
- See [all commands](/manhunt-plus/reference/commands).
