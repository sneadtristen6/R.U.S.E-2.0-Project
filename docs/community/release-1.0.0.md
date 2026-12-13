---
title: "R.U.S.E. 2.0 Apps 1.0.0: RUSE Depot and Conquest Mode (Alpha)"
category: Announcements
order: 31
---
**RUSE Studio 1.0.0** and **RUSE Launcher 1.0.0** are out:
[Releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases). This is a required update.

![R.U.S.E. 2.0](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/ruse-2-0-brand.png)

This release is still early. It is not our full release, but the core of both apps has been rebuilt, and that is why
we are starting from 1.0.

**RUSE Depot, our new mod manager**
We rebuilt the mod manager from the ground up for Studio and Launcher. Across six sample mod sets, building the
modded game data took 8.1–8.4 seconds with Depot, down from 12.0–13.4 seconds. That's about a third less time for
that step. On first Play the Launcher also sets up a separate copy of the game.

**Groundwork for the map importer**
Parts of Depot are written in Lean. We used it to prove specific rules about our own map code and compared selected
map grids and terrain height output byte for byte with the game's files. The importer will bring terrain, water,
roads and scenery into Studio as editable parts of one map. If you move a road, the road, its crossing and where
units can move need to agree when the map goes back into the game. Checking the rules those parts share gives us a
way to catch mistakes before they spread across a map. The importer is still in development.

**Conquest Mode (Alpha)**
A new War mode in the R.U.S.E. 2.0 play. Hold more of the three zones than your enemy to drain their tickets, with
1945 units.
- It is currently on one map only, BATTLES > Face-to-Face, while we test it.
- It works in multiplayer as long as every player has this same build.
- It is in alpha. The computer opponent's behavior is a work in progress and may be a problem in some matches.
  Blitzkrieg, for one, goes for the zones quickly.

**The R.U.S.E. 2.0 Play**
This play includes Conquest Mode and uses our start screen by default. You can turn it off under **Settings → The game's
title**. The Vanilla play uses the original game and its original intro.

**Your Mods**
Mod files now end in .rdepot. Older .rmod mods still work: the Launcher remakes them when you add them, and your own
file is never changed. If a mod has a change the manager cannot make, Play stops, names the change, and offers "Play
without this mod".

**Known Issue**
After a Conquest game, the lobby can show War mode "undefined". Pick a War mode by hand before you start, or the
match will have no units.

**License**
With 1.0 the apps move to a more restrictive license: free to use, and you may make and share mods with them, but the
apps themselves may not be copied, changed or reused ([LICENSE](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/LICENSE)).
The terms of use are at version 6, so both apps ask you to accept them again.

Everything that changed:
[1.0 release and downloads](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/v1.0.0).
