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
The mod manager has been rewritten from the ground up as our own. It builds your modded game in about a third less
time than before.

**Built with Lean**
Key parts of RUSE Depot are written in Lean. Lean is a programming language that checks its own work: every rule
written in it has to be proven correct before the program will even build, the same way a maths proof has to hold.
The parts we built in Lean are checked byte for byte against the game's own files.

**Conquest Mode (Alpha)**
A new War mode in the R.U.S.E. 2.0 play. Hold more of the three zones than your enemy to drain their tickets, with
1945 units.
- It is currently on one map only, BATTLES > Face-to-Face, while we test it.
- It works in multiplayer as long as every player has this same build.
- It is in alpha. The computer opponent's behavior is a work in progress and may be a problem in some matches.
  Blitzkrieg, for one, goes for the zones quickly.

**The R.U.S.E. 2.0 Play**
Our official vanilla: Conquest Mode and our own start screen, always on there. The Vanilla play stays the untouched
game.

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
