# JakMods

Downloads for JakMods, a small family of Fabric mods for Minecraft. This repository holds the mod jars and
`manifest.json`, the version list the mods read to install and update each other. The source code is not public.

## The mods

| Mod | What it does | Where it runs |
| --- | --- | --- |
| **Astral** | Astral project into a creative copy of your survival world. Changes there are stored separately and shown in survival as a build guide when you return to your body. | client and server |
| **QualityMod** | Inventory quality-of-life tools: item search and same-item highlight, sort into shulker boxes, select & sort with undo, hand restock (also out of shulker boxes), pick from shulker boxes. | client and server |
| **ChunkSync** | Keeps flying machines whole across chunk loading: machine clock, group start, machine links. | server |
| **JakBak** | Automatic world backups on a schedule (every few hours or at set times), as zip files in a folder of your choice, such as a NAS. Dedicated servers and, when switched on, singleplayer worlds. | server, or singleplayer |

Every jar contains JakMods Core, the shared part: the JakMods menu (feature switches, installing and updating the
other mods). You don't download it separately.

## Requirements

- Minecraft 26.3
- Fabric Loader 0.19 or newer
- Fabric API
- Mod Menu is optional (it adds a button for the JakMods menu)

## Installing

1. Download any one of the jars above and put it in your `mods` folder (on a server: the server's `mods` folder).
2. Start the game. Open the JakMods menu (from Mod Menu, a key you can bind under Controls, or the `/jakmods` command),
   go to the **Mods** tab, and install or update the other mods from there. Changes apply when you restart the game.

On a dedicated server, an operator (permission level 4) uses:

```
/jakmods mods                     what is installed and what is newest
/jakmods update check             check for updates
/jakmods update install <mod>     install or update a mod, e.g. /jakmods update install chunksync
/jakmods update cancel            stop the restart countdown
```

By default, after an install the server counts down, saves and restarts itself. To change that, set
`restartAfterUpdate` in `config/jakmods.json` to `exit` (stop only, for hosts that restart the server themselves) or
`off` (apply at the next stop).

Every download is checked against the SHA-256 and size in `manifest.json` before it is used. Replaced jars are kept in
`jakmods/backups` for 14 days.

## Files here

- `<mod>-<version>.jar`: the mods. Older versions stay here.
- `<jar>.sha256`: the SHA-256 of each jar.
- `manifest.json`: the version list the JakMods menu and `/jakmods update` read.

The mods are provided as they are, without support or warranty. All rights reserved.
