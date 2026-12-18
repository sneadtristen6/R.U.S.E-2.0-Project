---
title: "R.U.S.E. 2.0 Apps: Launcher 1.0.2.4 and Studio 1.0.2.5, a new look and fixes"
category: Announcements
order: 37
---
**RUSE Launcher 1.0.2.4** and **RUSE Studio 1.0.2.5** are out, with a completely reimagined design for both apps.
The Launcher is one screen now: pick a mod set, tick the mods you want, press Play. The Studio opens on a new home
screen, with every area in its own section across the top.

![R.U.S.E. 2.0](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/ruse-2-0-brand.png)

![RUSE Launcher 1.0.2.4: one screen, a mod set beside Play](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/launcher-1.0.2.4-one-screen.png)

![RUSE Launcher 1.0.2.4: mods ticked in the list, ready to add to a mod set](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/launcher-1.0.2.4-add-these-to-a-mod-set.png)

![RUSE Studio 1.0.2.5: the home screen](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/studio-home.jpg)

![RUSE Studio 1.0.2.5: the Units wall](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/studio-units-wall.jpg)

![RUSE Studio 1.0.2.5: a unit's page with its tabs](https://raw.githubusercontent.com/sneadtristen6/R.U.S.E-2.0-Project/main/docs/images/studio-unit-tabs.jpg)

We also fixed things players ran into. A new map copied from a Battles map that Pinnacle Map Pack adds an entry to
was refused, and that case builds now. Play was refused with some mod sets over the build report, and stopped after
the build when two mods change the same menu list. A damaged result kept from an earlier build stopped Play. A copied
unit or ammunition could get a number that a later line of the set gives to another, and now it can't. And a mod that
runs scripts is trusted with one click under Play.

When Play stops on a mistake in a mod, the Launcher now lists each mistake above the red line, with the mod it is in,
and Troubleshoot names them first. A building copied into another nation's build menu stops Play before the game can
crash on it.

The join code, now under Multiplayer check, is made from the modded copy as it is built: friends with the same
files get the same code, whatever the order of their mods. When a copy has no code, Multiplayer check now says why.

In the Studio, a model someone else made goes in under any licence, with a notice that what goes into your mod is
yours to answer for. Files a deleted unit left in a mod's folder stay out of Export, and opening the mod offers to
take them out. RUSE Depot no longer includes the GMP library, and the two scripts the Studio runs inside Blender are
under the GPL, as LICENSE now says.

On the mod list, R.U.S.E. Field Manual is updated to 1.1.4. R.U.S.E. Reforged by Valeria Cinderclaws is updated to
1.1.0, with seven new units (an M18 Hellcat among them), 19 units bought without research and no atomic units in
Nuclear mode. The group of cheats and test tools is now called Offline test tools. The list has 75 mods.

Where things are: 1.0 of both apps came out on December 13 and is the base we build on. The map importer, which makes
a real place into a map, is finally inside the Studio on our end, and we're working out the final details.

If you already have the apps, they offer the update the next time you open them. The installers are on
[Releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases).
