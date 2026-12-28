---
title: "Commands"
summary: "Every Manhunt+ command and subcommand, with its arguments, permission and what it does."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

`<...>` is required and `[...]` is optional.

All commands are for players in game. Run from the console, they do nothing. Every command except `/compass` needs `permission.node`, which operators have by default. See [Permissions](/manhunt-plus/reference/permissions).

Player names may be shortened: the server picks the online player whose name starts with what you typed. Twist and lootpool names are case sensitive.

A command with the wrong arguments answers "Incorrect Usage, Correct Usage is:" and the right form.

## Overview

| Command | What it does |
| --- | --- |
| `/manhunt start`, `stop` | Start or end the game |
| `/manhunt prepare` | Start when a speedrunner hits a hunter |
| `/manhunt speedrunner add <player>`, `remove <player>` | Manage speedrunners |
| `/manhunt hunter add <player>`, `remove <player>` | Manage hunters |
| `/manhunt list` | Show both sides |
| `/manhunt twist [twist]` | Show or choose the twist |
| `/manhunt countdown [minutes]` | Show or set the time limit |
| `/manhunt help`, `donate` | Help menu, donation link |
| `/compass [speedrunner]` | Get a tracking compass |
| `/surround <speedrunner>` | Teleport the hunters around a speedrunner |
| `/twist create`, `trigger`, `triggerblock`, `triggerentity`, `effect`, `appliesto`, `lootpool`, `description` | Make a [custom twist](/manhunt-plus/guide/custom-twists) |
| `/twist list`, `help` | List twists, show the steps |
| `/lootpool create`, `complete`, `cancel`, `difficultymultiplier` | Make a [lootpool](/manhunt-plus/guide/lootpools) |
| `/lootpool tier create`, `complete`, `cancel`, `list`, `remove` | Make its tiers |
| `/lootpool pool add`, `remove`, `list` | Fill a tier |
| `/lootpool list`, `delete`, `help` | Manage lootpools, show the steps |

## /manhunt

### `/manhunt`

Permission: `permission.node`

With no subcommand, or an unknown one, it answers "Incorrect Usage". Use `/manhunt help` for the list of commands.

### `/manhunt start`

Permission: `permission.node`

Starts the game. Every speedrunner becomes a playing speedrunner, the timer starts at 0 and the loot levels of all twists are reset. Everyone sees "Manhunt started!". If a game is running, you get "Manhunt already running.". See [The game](/manhunt-plus/guide/game).

### `/manhunt stop`

Permission: `permission.node`

Ends the game. The timer stops, nobody is a playing speedrunner any more and every tracking compass is cleared. If no game is running, you get "Manhunt is not running.".

### `/manhunt prepare`

Permission: `permission.node`

Makes the game start the first time a speedrunner hits a hunter in melee. Everyone sees "Manhunt will now start when speedrunner hits a hunter!".

### `/manhunt speedrunner add <player>`

Permission: `permission.node`

Makes an online player a speedrunner and tells everyone. A hunter can't be added. Remove them from the hunters first.

### `/manhunt speedrunner remove <player>`

Permission: `permission.node`

Takes an online player off the speedrunners and tells everyone. In a running game they stay a playing speedrunner until they die or the game stops.

### `/manhunt hunter add <player>`

Permission: `permission.node`

Makes an online player a hunter and tells everyone. A speedrunner can't be added. The player must be online, or the command fails with an error.

### `/manhunt hunter remove <player>`

Permission: `permission.node`

Meant to take a player off the hunters. In version 1.4.1 it looks up the word `remove` instead of the player's name, so it answers "Player not found or not online." and changes nothing.

### `/manhunt list`

Permission: `permission.node`

Shows the speedrunners, the hunters and the playing speedrunners. All players in the lists must be online, or the command fails with an error.

### `/manhunt twist [twist]`

Permission: `permission.node`

Without a twist, shows the current twist and its description. With one, makes it the active twist. Use the identifier, such as `default`, `PigOpLoot` or `MilkHunterOp`. Unknown names get "Unknown twist:". See [Twists](/manhunt-plus/guide/twists).

### `/manhunt countdown [minutes]`

Permission: `permission.node`

With a whole number, sets the time limit in minutes. `0` turns it off. Without one, shows the current limit. Tab suggests 0, 5, 10, 15 and 30. When the time is up, everyone is told and the timer stops, but the game keeps running.

### `/manhunt help`

Permission: `permission.node`

Lists the commands by section (Setup, Controls, Settings, Twist and Lootpool) with links to Modrinth, Discord, GitHub, the wiki and donations. Click a command to put it in your chat box.

### `/manhunt donate`

Permission: `permission.node`

Shows a link to donate to the project.

## /compass

### `/compass [speedrunner]`

Permission: none

Gives you a tracking compass for a playing speedrunner. Without a name, it tracks the first speedrunner added. The game must be running. See [Compass tracking](/manhunt-plus/guide/compass).

## /surround

### `/surround <speedrunner>`

Permission: `permission.node`

Teleports every hunter to a circle `surround-radius` blocks around the speedrunner, facing them. The target must be an online speedrunner, and all hunters must be online. Works with or without a running game.

## /twist

### `/twist`

Permission: `permission.node`

With no subcommand, or an unknown one, shows the twist creation steps after "Incorrect Usage".

### `/twist create <name>`

Permission: `permission.node`

Makes a new custom twist. The name is one word and becomes its identifier and label. If the name is taken, nothing changes. Shows the creation steps afterwards.

### `/twist trigger <twist> <trigger>`

Permission: `permission.node`

Sets what the twist waits for: `NONE`, `BLOCK_BREAK` or `ENTITY_KILL`. See [Twist values](/manhunt-plus/reference/twist-values).

### `/twist triggerblock <twist> <block>`

Permission: `permission.node`

Sets the block that sets off a `BLOCK_BREAK` twist, such as `DIAMOND_ORE`.

### `/twist triggerentity <twist> <entity>`

Permission: `permission.node`

Sets the entity for an `ENTITY_KILL` twist, such as `CREEPER`. In version 1.4.1 this is saved, but `ENTITY_KILL` twists don't run an effect yet.

### `/twist effect <twist> <effect>`

Permission: `permission.node`

Sets what happens: `GIVE_LOOT` or `TORTURE_HUNTER`.

### `/twist appliesto <twist> <group>`

Permission: `permission.node`

Sets who can set the twist off: `HUNTER`, `SPEEDRUNNER` or `BOTH`. The default is `BOTH`.

### `/twist lootpool <twist> <lootpool>`

Permission: `permission.node`

Gives the twist a saved [lootpool](/manhunt-plus/guide/lootpools) for `GIVE_LOOT`. A name that isn't a saved lootpool gets the message "Trigger doesn't exist!".

### `/twist description <twist> <description>`

Permission: `permission.node`

Sets the description that `/twist list` and `/manhunt twist` show. In version 1.4.1 it must be one word.

### `/twist list`

Permission: `permission.node`

Lists the label and description of every twist, built-in and custom.

### `/twist help`

Permission: `permission.node`

Shows the steps to make a twist, with a link to the wiki.

`/twist delete` is in the code of version 1.4.1 but is not connected, so it answers "Incorrect Usage".

## /lootpool

### `/lootpool`

Permission: `permission.node`

With no subcommand, or an unknown one, shows the twist creation steps after "Incorrect Usage". Use `/lootpool help` for the lootpool steps.

### `/lootpool create <name>`

Permission: `permission.node`

Starts making a lootpool with this one-word name and shows the steps. Replaces any lootpool that was being made.

### `/lootpool tier create <name>`

Permission: `permission.node`

Starts a tier in the lootpool you are making. Fails with "You are already creating a tier!" if one is open.

### `/lootpool tier complete`

Permission: `permission.node`

Adds the open tier to the lootpool, after the tiers already added.

### `/lootpool tier cancel`

Permission: `permission.node`

Throws away the open tier.

### `/lootpool tier list`

Permission: `permission.node`

Lists the tiers already added to the lootpool you are making.

### `/lootpool tier remove <name>`

Permission: `permission.node`

Removes an added tier by its name.

### `/lootpool pool add <item> <amount> <weight>`

Permission: `permission.node`

Adds an item to the open tier. The item is its name in capitals, such as `DIAMOND`. The amount is 1 or more, and the weight is a whole number. Higher weights come more often.

### `/lootpool pool remove <number>`

Permission: `permission.node`

Removes an item from the open tier by its number in `/lootpool pool list`.

### `/lootpool pool list`

Permission: `permission.node`

Lists the items of the open tier with their number, amount and weight. Numbers start at 0.

### `/lootpool difficultymultiplier [decimal]`

Permission: `permission.node`

With a number, sets how fast players move up the tiers of the lootpool you are making. Without one, shows it. The default is 1.5. See [Levelling](/manhunt-plus/guide/lootpools#levelling). A lootpool must be in the making.

### `/lootpool complete`

Permission: `permission.node`

Saves the lootpool you are making. It needs at least one completed tier.

### `/lootpool cancel`

Permission: `permission.node`

Throws away the lootpool you are making. You see "Cancelled lootpool creation!", followed by an "Incorrect Usage" line that can be ignored.

### `/lootpool list`

Permission: `permission.node`

Lists the saved lootpools.

### `/lootpool delete <name>`

Permission: `permission.node`

Deletes a saved lootpool. Twists that use it stop working until they get another one.

### `/lootpool help`

Permission: `permission.node`

Shows the steps to make a lootpool, with a link to the wiki.
