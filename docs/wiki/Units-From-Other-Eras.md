# Units from other eras

> **For:** modders · **You need:** RUSE Studio 0.9.8.2 or later and a mod · **Takes:** a minute or two per unit

366 units from WWI to today sit beside the game's own in the **Units** tab: WWI, WWII+, Cold War and modern
tanks and planes, all in one game. Each is another maker's free 3D model (CC BY), already fitted to the game and given its
nation's markings, and credited. None of them is in your mod until you add it.

## Get an era's units

1. On the **Units** tab, pick an era above the kinds: **WWI**, **WWII+**, **Cold War** or **Modern** (**Vanilla** is
   the game's own units, the list as always).
2. The first time, the Studio says how many units the era has and how big it is, with **Download the WWI units** (or
   that era's). It downloads them from the project's GitHub, checks every file before it's used, and lists them.

   | Era | Units | Download |
   |---|---|---|
   | WWI | 61 | 232 MB |
   | WWII+ | 32 | 198 MB |
   | Cold War | 149 | 996 MB |
   | Modern | 124 | 709 MB |

3. A downloaded era updates itself when newer units are put up: the Studio says so and fetches them.

The era's units are filtered like the game's: kind (ground or air), nation (China too), type, and the search box.

## Add one to your mod

1. Click a unit. Its page shows its model's picture and its maker: **Model by** the maker, the licence, and a link to
   where they shared it.
2. Fill in the form:
   - **Name of the new unit** (shown in every language).
   - **Start from**: the game unit whose values it starts with (speed, armour, weapons, how it plays). The suggested
     one is first; any unit of its kind can be picked.
   - **Price** (every battle date).
   - **Size**: 1 is as long as the start unit. The suggestion is its real size (its real width, a plane's wingspan,
     at the game's own scale); anything from 0.05 to 20. Drag the slider, or click one of its named points:
     **Tiny**, **Game size** (1: as long as the start unit, how big the game draws that kind of unit), **Real life**
     and **Huge**. Modern planes at real life are much bigger than the game's WWII planes (a J-16 is as long as a
     Lancaster).
   - **Build menu**: the nation and the factory it's bought at.
   - **Researched from**: the unit it's researched from, or **None: buyable from the start**, with its **Research
     price** and **Research time** (type the time in seconds or minutes: the picker beside it).
3. Click **Add to my mod**. It's a new unit of your mod now: **Open its page** to change any of its values, its model
   or its card, like any unit. **Take it out of my mod** deletes it again.

## Change its size later

On the unit's page, **Its own model** has the same slider: pick a size and click **Resize** (the model is fitted again
from its own file, nothing to pick). **All my mod's planes** (or ground units) does every one at once: **Game size**,
**Real life**, **Smaller** (a fifth) or **Bigger** (a quarter). The game reads a unit's model when it loads, so a size
can't change while you play: the new size shows from the next build (Test in game).

## Research chains

A unit can be researched from any unit of its nation's build menu, your mod's own era units too: add a Cold War tank,
then a modern one researched from it. WWI and WWII+ units can be bought straight away; Cold War and Modern ones start as
researched from a suitable unit (the form says which it suggests, and why).

When you take out a unit that others are researched from, **Settings > Research** decides what happens:

- **Warn me first** (the default): the Studio lists the units researched from it, with **Take it out anyway**.
- **Refuse**: the unit stays, and the message says how to change the others first.
- **Re-link them**: each is researched from the removed unit's own parent instead, at its own price and time (or
  becomes buyable from the start).

A unit left researched from one that's gone says so in its **Upgrade and research** box and in the check bar, and the
build stops on it until you pick another unit, or none.

## The Generic Horse

**WWII+** also lists the **Generic Horse**, made by sneadtristen6: riflemen and a heavy-weapon soldier, each on a horse of
his own. Nothing of it is downloaded, so it's there whether or not you've downloaded the WWII+ units. Like the era
units, it isn't in your mod until you add it.

1. Click it. Its page says who made it and what adding it does.
2. Fill in the form as for an era unit: its name, its price, its **Build menu**, its **Group** and the unit it's
   **Researched from**. **Start from** is always the game's G.I. squad (the US riflemen): its horses and riders are made
   for that squad's soldiers.
3. Click **Add to my mod**. The Studio makes its horses and riders on your PC from your own copy of the game, makes the
   unit, then gives its riflemen and its heavy-weapon soldier their horses. Each step shows under the button as it
   goes, with the time so far. If your game can't give what it needs, the Studio says why, and nothing is added.
4. It's a new unit of your mod now: **Open its page** to change any of its values, like any unit.
   **Take it out of my mod** takes it out again, with both its models and their animations.

Its maker, sneadtristen6, is credited in your mod's `CREDITS-era-units.md`, beside the era units' makers.

Seen in the game: these riders on their horses, made with **Import model…** on a copy of the G.I. squad. Not tried in
the game yet: the Generic Horse added from this list.

## Credits

Every era unit's maker is credited: on its page, and in your mod's `CREDITS-era-units.md`, which the Studio writes when
you add one. Keep that file with your mod: the models' licence asks for it. The full list of makers is on the
[era units release](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units).

## What's been seen in the game

Seen: they load at once, with their own cards in the build menus; the research tabs and a chain of upgrades; their
own models; their sizes. Not tried yet: towed
guns (the importer can't fit them yet, so they show the start unit's model), and whether the game counts research time
in seconds.

## If Test in game stops

- **"The test stopped on … mistake(s) in your mods":** each mistake is listed, with a button that fixes it where there is one. Fix it there and test again.
- **R.U.S.E. is still running from the last test:** close the game and test again. If you can't see it, **Troubleshoot** finds it.
- **The game closes by itself:** undo your last change and test again, to see whether that change did it.
- **An error code like `BLD-218`, or something else:** [[Error codes|Error-Codes]] and [[When something goes wrong|When-Something-Goes-Wrong]].
