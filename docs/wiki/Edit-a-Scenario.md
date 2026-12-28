# Edit a scenario

> **For:** modders · **You need:** RUSE Studio 1.1.0.0 and a mod · **Takes:** a few minutes

A **scenario** is what a map starts with: sectors, each side's starting point, and units and buildings already
on the field. One map has several: one for each way the game plays it.

## The game's three ways to play a map

These are the buttons on R.U.S.E.'s main menu:

| Button | What it is |
|---|---|
| **BATTLES** | A free game against the computer on one map, with the players you choose (other games call this a skirmish). |
| **OPERATION** | A short mission with set goals, on a ready-made setup. |
| **CAMPAIGN** | The story, chapter by chapter. |

## Open it in Battle Forge

**Battle Forge** (a tab of its own beside **Maps**) has everything that stands on a map at the start and all that happens on it. The ground, the houses, the trees and
the roads are the **Maps** tab's.

1. Click **Battle Forge**, then a map under **New battle: pick a map**.
2. Give your battle a name and click **Start it**: it gets a line of its own in the lobby, right under its map, and the map's own battle stays as it is.
   Or click **No, change (the map) itself**: then the map's own battle gets what you change.
3. Your battles stand on top of the list. An Operation or a campaign chapter of your own: [[Make a mission|Make-a-Mission]].

The side at the left is one army, the side at the right the other. The card on top has the tools: **HQs**, **Depots**, **Sectors**, **Names**, **Scenes**, **Script**
and **View**. For a finished battle to look at, see [[The example: D-Day|Example-D-Day]].

A battle is the same in every War mode. A click on its name opens the modes: pick one to give it a version of its own.

## Move a starting point

Drag an HQ on the map to where it goes. **Undo** (or Ctrl and Z) puts it back.

## Add units: one or a whole formation

1. Type how many and what in the box on top, **5 tiger** say, and press Enter. Or press **+** in a side's panel and pick from the list.
2. At the bottom stand their number and the formation: line, column, wedge, box or circle.
3. Click the map: they stand there from the start. **Comes later** gives them a time instead.

Several units placed together are a group. Pick one on the map, then right click where it goes: the arrow is its order. More right clicks add places on the way.
**Take out** (or the Delete key) takes away what is picked, **More** has the rarer things: your own version of a unit, turning, the other side.

## More players on a map (up to 8)

Each player starts at a **starting point** of their team, one per player: in a 3v3, teams 1 and 2 each have places
1 to 3. A 4v4 needs place 4 in both.

1. Open the map's battle in **Battle Forge** and click **HQs**.
2. **Players** shows the map's count, the game's marked *(game)*. Pick the new count, 8 at most. The line under it names each starting point that's still
   missing, e.g. *team 1, place 4*.
3. Pick the **team**, then click open ground where that player starts, away from the others. It takes the team's next place, and its camera and intro from a teammate.
4. When the line says **Every player has a starting point**, **Test in game** and open **BATTLES**: the map is listed
   with its new count, e.g. *(8) Cotentin (4v4)*.

More than 8: no, the game's lobby has 8 seats (tried 2026-10-02).

> [!NOTE]
> New, not yet checked in the game: tell us in [Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions)
> how an 8-player game goes.

## A blank map: place each player's HQ

A map started as **Blank Terrain** or **Blank Ocean** (the Maps tab's **Duplicate map**) has nothing of the copied map
on it, its HQs neither. **HQs** in Battle Forge lists every HQ the map needs: click **Place**, then
the ground where it goes. **Test in game** waits until every player has an HQ.

**Map size** (Studio 0.9.8.7) makes a new blank map bigger or smaller, a strip at a time: press **+** on a side to add
a strip of ground along it, or **−** to take one off, then **Make it this size**. Not tried in the game yet.

> [!WARNING]
> Both blank maps are still buggy: use them at your own discretion, and tell us what you find.

## Sectors

**Sectors** in Battle Forge has two sides: **Every match** (the zones ruse cards are played on) and **Conquest** (the areas both sides fight for in a Conquest match).

**An area to fight for.** **Draw an area** and pull a box on the ground: it can be taken right away. A click on one of the map's own sectors and **Make it
capturable** does the same with that one. Give it a name, how long it takes and who has it at the start. Not tried in the game yet.

**The map's sectors.** **Change the map's sectors …** opens their tools. A blank map starts with none: you make them.
- **Shapes:** drag a corner dot to move a border (the sectors that share it move together). Double-click a border to add
  a dot; right-click a dot to remove it. **New sector:** drag a box on the ground. **No sector:** drag a box where no
  sector should be. **Delete sector** gives all its ground to the sectors round it. Close to another sector, the corner
  you drag or the side of a new box goes onto its corner or border, so no gap is left between them. Hold Alt to keep a
  gap.
- **Paint:** pick a sector, then drag on the ground to paint it; "No sector" takes ground out of every sector.
- **Start from no sectors** or **Start from the map's sectors**; **Undo** takes back the last change.
- **Make sectors** cuts the whole map into sectors about as wide as **Sectors about** says (the game's own maps have
  sectors 1 to 3 km across), with wandering borders; **Another layout** cuts them another way. Then drag corners or
  paint to reshape them.

Seen in the game: painted sectors on a blank map, a new sector drawn on D-Day and lit up alone by a ruse card, ground
in no sector (a gap on the map table that no ruse card lights). The thin lines the Studio cuts so a sector stays one
piece haven't been tried in the game yet.

**Conquest.** Each area has a letter and a flag building. Drag the letter to move it, and give it the shape you like: round, square, or any shape, with corners you
pull as a sector's. **New point** adds one, **Place them by themselves** makes a first fair set. Two areas are the least, seven the most.

## Supply depots on this map

**Depots** in Battle Forge: click the map for a new one, drag the ones there are, **Delete** takes one out.

Pick a supply depot to give it more trucks (more trucks, more money in it), or use **Every depot here**: multiply
every depot's trucks (**times their trucks**) or give them all the same number (**trucks each**), then **Apply**.
**Back to the game's** undoes it. To change every map at once, use **Depots on the maps** on Battle Forge's page **Rules of battle**
([[Economy, AI and more|Economy-AI-and-More]]). Depots with more than 1,000 trucks need Launcher 0.4.8.4 or newer.

## A mission of its own

A new Operation or campaign chapter can play its own mission, with goals, events and camera moves:
[[Make a mission|Make-a-Mission]].

## See your units in the game

1. Click **Test in game** (at the top of the Studio). The Studio builds your mod into the modded copy of the game
   (`RUSE-Instances\Modded game` on your game's drive, or the folder you chose in Settings: one for the whole PC, the Launcher's too) and starts R.U.S.E. from it. The message at the bottom
   says what to open, for example **BATTLES > D-Day**.
2. In the game's main menu, click that button (**BATTLES** for a battle), then pick the map (**D-Day**).
3. Set up the game as usual and start. Your units appear where you placed them.

> [!NOTE]
> Starting R.U.S.E. from Steam starts the game without your mod. Use **Test in game** (or the launcher's **Play**).

> [!NOTE]
> Which starting point belongs to each lobby player in a battle is still being tested. Tell us what you find in
> [Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions).

## If Test in game stops

- **"The test stopped on … mistake(s) in your mods":** each mistake is listed, with a button that fixes it where there is one. Fix it there and test again.
- **R.U.S.E. is still running from the last test:** close the game and test again. If you can't see it, **Troubleshoot** finds it.
- **The game closes by itself:** undo your last change and test again, to see whether that change did it.
- **An error code like `BLD-218`, or something else:** [[Error codes|Error-Codes]] and [[When something goes wrong|When-Something-Goes-Wrong]].

**Next:** [[Export and share|Export-and-Share]]
