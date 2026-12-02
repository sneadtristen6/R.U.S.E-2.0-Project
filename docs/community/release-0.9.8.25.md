---
title: "Studio 0.9.8.25 and Launcher 0.4.8.25: a fix for imported vehicle models"
category: Announcements
order: 30
---
**RUSE Studio 0.9.8.25** and **RUSE Launcher 0.4.8.25** are out:
[Releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases). Both apps offer the update when they open.

![R.U.S.E. 2.0](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/ruse-2-0-brand.png)

**A fix for imported vehicle models** (a report on Discord, with Bug Watch's crash reports): a 3D model rigged to
another vehicle's bones, a StuG III's for one, on a new unit copied from a unit like the Wurfrahmen, is now fitted to
the hull like a model with no bones, and a note says which of its bones weren't used. Before, the Studio could take it
as a model with bones of its own, and the game crashed. Checked by tests; not yet tried in the game.

**0.9.8.24 and 0.4.8.24**, out before it: an app opened by its installer or by an update could fail to read a game
folder reached through a folder link ("couldn't be read or written (error 448)"); the installer no longer causes it,
and **Troubleshoot** offers **Open the app again**. Studio 0.9.8.24 also brought everything in 0.9.8.23: the
[0.9.8.24 notes](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/.github/release-notes/studio.md) list it all.

Found a bug? Send it to XUL on Discord (XUL6x3) or post it on GitHub.
