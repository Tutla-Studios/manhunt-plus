---
title: "Permissions"
summary: "The permission node of Manhunt+ and the commands it allows."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

| Node | Default | Allows |
| --- | --- | --- |
| `permission.node` | op | `/manhunt`, `/surround`, `/twist` and `/lootpool`, with all their subcommands |
| `permission.node.child` | given with `permission.node` | Nothing. No command checks it |

`/compass` needs no permission, so every player can get a tracking compass. It only works for playing speedrunners, so it is of no use before the game starts.

There is no separate permission for a single subcommand. A player with `permission.node` can use all of them, including `/manhunt help` and `/manhunt donate`.

To let a player who is not an operator run the game, give them `permission.node` with your permissions plugin, for example with LuckPerms:

```text
/lp user Steve permission set permission.node true
```
