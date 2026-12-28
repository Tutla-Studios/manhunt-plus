---
title: "The game"
summary: "Choose speedrunners and hunters, start and stop a manhunt, start on the first hit, set a time limit and surround a speedrunner."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

## Sides

```text
/manhunt speedrunner add <player>       Make a player a speedrunner
/manhunt speedrunner remove <player>    Take them off the speedrunners
/manhunt hunter add <player>            Make a player a hunter
/manhunt hunter remove <player>         Take them off the hunters
/manhunt list                           Show both sides
```

The player must be online. A speedrunner can't be added as a hunter, and a hunter can't be added as a speedrunner. Remove them from one side first. Each change is announced to everyone, such as "Steve is now a speedrunner!".

`/manhunt list` shows three lists: Speedrunners, Hunters and Playing Speedrunners. Playing speedrunners are the speedrunners still in the running game. Before the game starts, that list is empty.

The sides are kept until the server restarts. You don't need to add them again for the next game.

In version 1.4.1, `/manhunt hunter remove` reads the wrong word of the command and answers "Player not found or not online.". To take a player off the hunters, restart the server and add the sides again.

## Starting

```text
/manhunt start
```

This starts the game at once:

- Everyone sees "Manhunt started!".
- Every speedrunner becomes a playing speedrunner.
- The timer starts at 0.
- The loot levels of every [twist](/manhunt-plus/guide/twists) are reset.

The plugin doesn't teleport anyone, clear inventories or change the world. Do that yourself before you start, if you want to. If a game is already running, you get "Manhunt already running.".

### Start on the first hit

```text
/manhunt prepare
```

Everyone sees "Manhunt will now start when speedrunner hits a hunter!". The game starts the first time a speedrunner hits a hunter with a melee attack. Arrows and other projectiles don't count. `/manhunt start` also works while it waits.

## Winning

| Side | Wins when |
| --- | --- |
| Speedrunners | The Ender Dragon dies while the game is running and at least one speedrunner is still playing. It doesn't matter who kills it |
| Hunters | Every playing speedrunner has died |

A speedrunner who dies is out. They respawn as usual, but they are no longer a playing speedrunner and can't win the game for their side. The winner is announced in chat, and the game stops.

## Stopping

```text
/manhunt stop
```

This ends the game: the timer stops, nobody is a playing speedrunner any more, and every tracking compass stops working. Everyone sees "Manhunt stopped at N minute(s)." and "Manhunt stopped!". If no game is running, you get "Manhunt is not running.".

## Timer and time limit

The timer counts the seconds since the game started. By default, everyone sees "Manhunt Timer: N minute(s)" every 30 minutes. Change this with `broadcast-time` and `broadcast-time-every` in the [configuration](/manhunt-plus/reference/configuration).

```text
/manhunt countdown <minutes>    Set a time limit, 0 turns it off
/manhunt countdown              Show the current limit
```

There is no time limit by default. When the limit is reached, everyone sees "Time's up! Speedrunners failed to win in N minutes." and the timer stops. The game itself keeps running, so end it with `/manhunt stop`. You can change the limit while a game runs, and the new limit counts at once. The limit is not saved, so it is off again after a restart.

## Surround

```text
/surround <speedrunner>
```

Teleports every hunter to a circle around the speedrunner, each one facing them. The hunters are spread evenly, `surround-radius` blocks away (3 by default), at the same height as the speedrunner. It works with or without a running game, and all hunters must be online.

## Help

`/manhunt help` lists the commands by section, with links to Modrinth, Discord, GitHub, the wiki and donations. Click a command in the list to put it in your chat box. `/manhunt donate` shows only the donation link.
