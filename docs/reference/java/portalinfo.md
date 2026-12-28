---
title: "PortalInfo"
summary: "The last portals a player went through."
created: "2026-12-28"
updated: "2026-12-28"
isdoc: true
---

The last portals a player went through, one location of each kind. Any of them can be null. Kept by `ManhuntCompass`.

```java
import net.tutla.manhuntPlus.manhunt.PortalInfo;
```

## Members

### `public Location netherToOverworldPortal`

Where the player last entered a portal in the Nether to go to the Overworld.

### `public Location overworldToNetherPortal`

Where the player last entered a portal in the Overworld to go to the Nether.

### `public Location overworldToEndPortal`

Where the player last entered an End portal in the Overworld.

### `public Location endToOverworldPortal`

Where the player last left the End for the Overworld.
