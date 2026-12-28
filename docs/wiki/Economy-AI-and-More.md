# Economy, AI and more

> **For:** modders · **You need:** RUSE Studio 0.9.8.1 or later and a mod · **Takes:** as long as you like

These tools are in the Studio, each in your own mod: a change
is saved there at once, and the game's files are never touched.

## Rules of battle

Open **Battle Forge** and click **Rules of battle** in the bar under the tabs. The left side is **Every player**: what counts for you, your friends and the computer.
The right side is **The computer**: what only computer players do. The column between them says what it is about (**Money**, **Building**, **Limits, the end**,
**Fighting**, **Defending**, **Ruses, decoys**, **Seeing, hiding**, **Moving**, **Screen and the rest**): a click shows what belongs to it on both sides, and
**Find a rule** finds one by its name.

### Every player: money, depots, limits

Starting money and income, supply depots (money per truck, trucks per convoy, the time between convoys), production
limits, and the ruse cards each side starts with. A change counts for every game mode; where the Nuclear mode has a
value of its own, it gets a box of its own. Supply depots and administration buildings are buildings: their price, build
time and strength are on the **Units** tab.
Seen in the game: the starting money and the ruse cards at the start.

**Depots on the maps** (under Supply depots): give every supply depot more trucks, so more money, on **All maps** or
**One map:** you pick. Multiply each depot's trucks (**times their trucks**) or give them all the same number
(**trucks each**). The line above it says what a depot holds with your values. A depot you gave its own trucks in
Battle Forge (**Depots**) keeps them. Play mods with more than 1,000 trucks a depot with Launcher 0.4.8.4 or newer. Seen in the game
(D-Day's depots with 500 trucks; other maps three times theirs).

### Every player: the other rules

Every other rule the game keeps for all players: battle and surrender, population, movement and roads,
firing and targets, units on their own, damage and pinning, woods and sight, aircraft, ruse cards at work, the game
controller, placing buildings, online ranked play, outlines and arrows, effects on screen, the side and sector colours
(a colour picker each), and last a few values whose use isn't known yet. Each one says what it does and what the game
has. Not tried in the game yet.

### The computer

How the computer players play: when one starts attacking, how strong it waits to be, how it defends, the units it prefers, and its ruse cards.
**Values for** (below the two sides) says whose values the right side has, and each is saved by itself:

- **Every computer:** what counts for all of them, as long as their difficulty or personality says nothing else;
- a **difficulty** (Easy, Normal, Hard): only computer players on it;
- a **personality** (picked beside the difficulty in the game's lobby): only that kind, on every difficulty.

A value can be changed on every one of them: one that isn't listed there counts as 0 in the game, and giving it a number adds it to your mod.
Seen in the game: a ruse card taken out of the menu, one moved in it, a card's length, and when Easy starts attacking.
The rest not tried in the game yet.

**Mission scripts**: open a mission in **Battle Forge** and click **Script**: the scripts the game runs on its maps (the campaign's chapters, challenges,
Operations), shown as Python. **Copy** copies one.

## A unit's Upgrade and research box

On a unit's page: the unit it's an upgrade of (**Upgrade of**), its own upgrades, and its research price and time.
Pick another unit, or **None: a unit of its own**. See [[Edit units|Edit-Units]].

## All values and Files

Both are under **Files and settings**, at the top right of the Studio.

**All values:** any object and value of the game's, changed in your mod: add or take out a value, make or delete an
object, give a text value words of its own. Not tried in the game yet.

**Files:** any file inside the game's packs: pick a pack, then a file to see it as what it is (a picture, a text table,
a mission script...). **Save a copy…** saves it out; **Change it with a file of mine…** puts yours in your mod; **Add a
file of mine to this pack…** adds a new one. Your mod keeps only what you change, never a copy of the game's file. Not
tried in the game yet.

## Missions and maps

A mission's scripts can be changed, and the Studio checks whether it's in the menus, whether every file it needs loads,
and its texts; it can be moved up or down in its menu. On a map: town and hill names, named points and zones, and a
map item's name and facing. **Notes** can be kept on a unit, a value or a computer player. Not tried in the game yet.

## In the Launcher: Convert an old mod

An older mod that comes as the game's own packs, made to be copied into the game folder, becomes a mod your library
plays beside others: see [[Install and play|Install-and-Play]].

## If Test in game stops

- **"The test stopped on … mistake(s) in your mods":** each mistake is listed, with a button that fixes it where there is one. Fix it there and test again.
- **R.U.S.E. is still running from the last test:** close the game and test again. If you can't see it, **Troubleshoot** finds it.
- **The game closes by itself:** undo your last change and test again, to see whether that change did it.
- **An error code like `BLD-218`, or something else:** [[Error codes|Error-Codes]] and [[When something goes wrong|When-Something-Goes-Wrong]].
