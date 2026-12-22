---
title: "R.U.S.E. 2.0 Apps: Launcher and Studio 1.0.3.0, new nations and your own ruse cards"
category: Announcements
order: 39
---
**RUSE Launcher 1.0.3.0** and **RUSE Studio 1.0.3.0** are out. You can now add whole new nations to R.U.S.E., and give
every nation ruse cards of its own.

**New nations.** In the Studio, open **Nations**, then **Names and flags**, and click **Add nation**. Pick one of the game's
seven to copy, give it a name and a colour, and it stands in the lobby beside the USA and Germany. It starts with every
unit, building and card of the one you copied. Up to 9 new ones, so 16 with the game's seven. One mod of a set can add
nations, and only the last added one can be taken out again.

**Ruse cards of your own.** Under **Nations**, **Ruse cards**, build a card from up to 8 effects, with 15 kinds to pick
from, and give it a title, a picture and a price. Each nation has room for up to 3 of them. The game's own ruses can be
turned on or off nation by nation too. Played so far: an added nation against the computer, and an own card that pays
$1,000. If another effect doesn't do what its card says, tell us.

**Known bug:** more than 2 effects stacked on one card can go wrong in a match. Keep it to 2 for now, we're working on it.

**A ring that fills up.** Play and Test in game now show how far the build is, with a percentage and the step it is at.

The Launcher's update is a required one: it installs by itself the next time you open the Launcher, and Play waits until
it's in. Everyone in a match needs the same version. It also builds the mods we are re-issuing with today's game build in
their own files, Pinnacle Map Pack among them, exactly as before.

**Mods made in the Studio beside older mods.** Some mods in the list were made in RUSE Studio, like R.U.S.E. Reforged.
Others are older mods the apps converted. When one of each changes the same value, a unit's price for example, the Studio
mod's value is the one the game gets, wherever the mods are in your set. Before, the check before Play said nothing about
it. Now the set shows how many values are affected, names one of them, and says which mod wins. If you want the older
mod's values, play without the Studio mod. If part of a mod can't be compared, the check now says so instead of staying
quiet.

![RUSE Launcher: a mod set with R.U.S.E. Reforged and an older mod, and the warning that names what Reforged changes](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/launcher-1.0.2.6-studio-mod-warning.png)

**Play follows your language at once.** Pick another language in Settings and the Play button changes with it right
away, not only after you close Settings.

**Mods that take the same thing away play together.** Some mods in the list take a value out of the game's data. When two
of them took out the same one, like R.U.S.E. Field Manual and Separate Research Units, Play refused the set. Now both go
in, and Details under Play says which values were gone already and, where a mod took them, which one. Some pairs still go
in in one order only, for example when one mod renames or removes a thing the other one changes: Play names it, and most
often the other order in the list helps.

**Pinnacle Map Pack's own Battles maps** now load the unit models your other mods need, even when no player in the match
has that nation. Before, a French unit with an American model, for example, could be missing its model there.

**Your mod library loses nothing unasked.** Two mods can have the same id, and only one of them can be in the library. Adding
the second one used to delete the first without asking. Now the Launcher asks first, also when the one you have is a newer
version, and the copy that is replaced goes to the Recycle Bin. A mod could also vanish from the list when another program,
like a virus scanner, opened its files just while it was being replaced. That can't happen any more, and a mod that vanished
that way comes back by itself.

**Open in Blender works again in the Studio.** In an installed Studio, Open in Blender on a model or a squad showed only a
grey cube. Now Blender opens with your model or your soldiers, ready to change. A squad also opens much faster, and the
message stays on the page until Blender is there. When you bring your changes back, the big 3D view shows the soldiers
you changed, side by side with the others.

In the Studio, **Settings shows your username** again. The box was always empty, though your name was kept. The **?
help** is back on a unit's Weapons rows, its Upgrade rows and an ammunition's weapon class numbers, like on every other
row.

The installers are on [Releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases).
