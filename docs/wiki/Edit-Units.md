# Edit units

> **For:** modders · **You need:** RUSE Studio and a mod · **Takes:** as long as you like

## Find a unit

The **Units** tab lists every unit and building. Narrow it down with:

- the **search** box (code names or the names players see, in any of the game's ten languages: the language button at the top).
  Every word you type must match; **#tags** narrow it (`#us`, `#germany`, `#air`, `#armor`, `#new` for your mod's new
  units; type `#` to see them all), and your recent searches are kept;
- the **kind** and **nation** chips;
- the **type** menu: what it's for, like HQ, money, factories, forts and decoys for buildings, or the factory that
  builds a unit.

## Change a value

1. Click the unit. Its values are listed by section (price, armour, speed, weapons...).
2. Type a new value. It's saved in your mod at once; the game's value shows next to it.
3. **Undo** next to a value puts the game's value back.

## Change many units at once

On **All units**, pick more than one: **Ctrl and click** adds one, **Shift and click** takes all in between, the tick in a
card's corner does the same as Ctrl, and you can draw a box over the cards with the mouse. **Pick all of Germany** (or
**Pick all shown**) beside the search takes everything you see, so the chips and the search say which. **Esc** lets go of them.

The bar at the bottom then has what all units have in common: **Health**, **Speed**, **Damage**, **Range**, **Sight**,
**Price** and **Build time**, in percent of the game's own numbers. 100 is as the game has it, 150 is half as much again. A unit
without that value (a building has no speed) is left alone. **Undo**, or Ctrl and Z, gives every unit back exactly what it had.
What sits on one unit alone (its turret, its bones, which shells it fires) stays on its own page.

## Make your own version of a unit

**Make my own version…** on a unit's page (or in the bar, for all you picked) makes a copy that is yours, with everything your mod
changed on it so far. It asks for its name and where it can be built:

- **Only in one battle:** one side of a battle you made in **Battle Forge** gets it;
- **In all my battles:** every battle of your mod;
- **Everywhere:** every match with your mod.

And whether it **takes the place** of the normal one there, or you **keep both**. On the copy's page the first line says whose copy it
is and where it counts, with the same choices, still to change. Not tried in the game yet.

## Flags: what a unit is and what it can do

Flags are on/off switches, numbered 0 to 104, that tell the game what a unit is (a plane, a truck, infantry, a
building...) and what it can do (go into woods, see all around, fire only when ordered...). On a unit's page they show
as chips, each with its name: hover one to see exactly what it does, how to use it and how sure we are about it. The
cross takes one off; **Add a flag…** adds one, sorted by what the flags are for.

**Flag guide: every flag explained** (under the flags) opens the whole list, with a search box. For each flag it says:

- **what it is and what it does** in the game;
- **how to use it**;
- **how sure we are:** *tried in the game*, *from the game's units* (what the game's own units that have it have in
  common), *expected, not tried yet*, *the game sets it itself* (it turns these on and off while it runs: in a unit's
  list they do nothing), or *unused*.

**The Studio checks every unit's flags** each time you change them, and again before the game starts:

- **Known crashes stop the build**, so the game is never started with them. The unit's page says why and offers the
  fix (**Take 62 off**, **Add 100**):
  - 62 (truck) or 63 (construction truck) on anything that isn't a truck: the game crashes at match start;
  - 99 (recon plane) on a plane with weapons, without 100 (fighter): the game crashes when the plane is sent to
    attack. Use the **Role** box (Scout keeps its attacks) or add 100;
  - 59 (paratroop transport) on anything but a plane, or on a plane with no unit to drop.
- **What's expected to break a unit is a warning**, not a stop: 2 (aircraft) on a ground unit, 4 (building) or 49 on a
  unit, 6 or 76 on a unit that should move (it stands still), 42 (infantry) on a vehicle, or taking off 43 (its team
  counts it) or 22 (the player can order it).

Useful ones, tried in the game: take **11, 21 and 55** off together to let a vehicle into woods; **1** gives any unit
indirect fire; **71** sees all around; **77** fires only when ordered.

**Flag types of your own** (Studio 0.9.8.8): **Make or change flag types…** under a unit's flags makes a named set of
the game's flags, each turned **On** or **Off**, with a line on what it's for. **Give a flag type…** on any unit turns
those flags on and off in one go; taking it off puts the unit's flags back as they were. Change a type and every unit
that has it changes too. The game only acts on its own flags, so a type combines what they already do. Not tried in
the game yet.

## Make a new unit

A new unit starts as a copy of a game unit, with its own name, so you can change it without touching the original.
Click **New unit** at the top of the **Units** tab, pick the unit to start from, give it a name, a price and the building that
builds it, and click **Create**; then change it like any other. For a copy in the same place as the original,
**Make my own version…** on its page is quicker.

- **Checked as you make it:** a price below 0 is refused (as a research price is), and so is a second unit with exactly the same name, in any alphabet; a limit says its number plainly ("too big: the game takes at most 2,147,483,647"). The building that builds a new unit is picked from a list of the nation's own buildings, and a copy of an upgrade says so when it stops being an upgrade.

## Change how a unit looks

The unit's page shows its **3D model**: drag to turn it, scroll to zoom.

Under it, **Look and moves** holds everything about how the unit looks and moves, a row each, in the order you work:
**Model**, **Its soldiers** (a squad whose riflemen and heavy-weapon soldier have different models), **Sounds and
animation** and **Rides in**. Each row says what the unit has now and has one button for the usual thing; **More**
shows the rest of that row's options right there. Everything you change is saved in your mod at once: nothing to save,
no folder to pick. Repainting, its own copy of the model, a squad's uniform and a model of its own are on the
**Model** row; sounds and animations are changed in RUSE Decoy from the **Sounds and animation** row (**Change in RUSE
Decoy**): an animation for this unit only or for every unit that plays it, a sound for every unit that plays it.

- **Change it in Blender:** click **Open in Blender** (Blender is free; if the Studio doesn't find it, the page offers
  **Get Blender (free)** and **Choose Blender…** to show it where `blender.exe` is). The unit opens with its pictures,
  ready to paint on the model. Paint, then click **Bring my changes back**: your
  paint goes into your mod. Seen in the game, up close and from far.
  A unit of your mod opens whole, its model and its paint ticked under **What goes to Blender**: untick its model to
  paint only. Its whole model through Blender is not tried in the game yet. Step by step:
  [[Open in Blender|Open-in-Blender]].
- **Its card in the build menu:** turn and zoom the 3D model until it looks right inside the dashed frame, then
  **Use this view as the card**. **Game's card** takes it back. Seen in the game. On a new unit, the card is its own:
  the unit it copies keeps its picture.
- **Its own copy of the model:** a unit drawn with the game's model shares its paint with every unit drawn with it.
  **Give it its own copy of the model** (on its page) makes the same model with textures of its own: then **Open in
  Blender** paints this unit only. Works for new units and the game's own.
- **A squad's uniform:** the game's soldiers of a nation all wear one picture (the US's: its GIs, Rangers and
  paratroopers, and the crews of its guns and vehicles), so the **Default uniform** isn't repainted here. Pick
  **Custom uniform** to give the squad its own, then paint it in Blender. Seen in the game.
- **Rides in:** the truck a squad or a gun turns into on the roads: the game's, another nation's, or a copy of a truck
  you made and repainted. Seen in the game.
- **A model of its own (new units):** **Import model…** brings in a 3D model from Blender or any 3D tool. See
  [[Import a model|Import-a-Model]]. A game unit keeps its model: its page has **New unit from this one…** to make
  the new unit the model goes on.
- **Where its model is kept:** the **Model** row's **More** starts with where your mod keeps the unit's own model on your PC (or will, once it has one), with **Show in folder** to open that folder. A squad's **More options**, under its soldiers, says where your Blender files are kept, with a **Show in folder** of its own.
- **A new unit, start to finish:** **New unit (import a model)** at the top of the Units tab, pick the unit to start
  from (a tank for a tank, a squad for soldiers or a horse and rider), name it and click **Create**. Then work down
  **Look and moves**: its model, its soldiers, its animations, its sounds, its truck. Give it a card, set its price
  and values, and **Test in game**. A big mod with many new units is the same steps for each one: every unit keeps all
  of it in your mod under its own name.
- **A unit that carries its rider (a horse, a motorcycle):** one model with the rider and what he rides on one
  skeleton, with its own animations (stand, walk and run at least), imported onto a copied squad: see [[Import a
  model|Import-a-Model]], its part on a model with its own bones and animations. The Generic Horse was made this way in
  the Studio and played in the game (November 2026); nothing else made this way has been tried in the game yet.

## Armour

**Armour** on a unit's page picks one of the game's armour levels (tanks have 1 to 5, the number on the shield). The
unit fights with it, and its card and build menu show it. Changing a number inside the armour part itself made a unit
fight with one value while its card showed another, so that part can't be changed directly any more. Seen in the game.

## Research: what it's an upgrade of

A unit's page has an **Upgrade and research** box: the unit it's an upgrade of (**Upgrade of**), its own upgrades, and
its research price and time. Pick another unit of the same build menu, or **None: a unit of its own** to make it
buyable from the start. Research times can be typed in seconds or minutes (the picker beside them).

When you take out a unit that others are researched from, **Settings > Research** decides what happens: **Warn me
first** (the default), **Refuse**, or **Re-link them** to its own parent. A unit left researched from one that's gone
says so here and in the check bar, and the build stops on it until you pick another.

A unit shown in its build menu must be researched from a unit that's shown there too: the one you can build comes
first, the research after it. A unit shown at a battle date where the unit it's researched from is hidden stops the
game when that build menu opens (seen in the game), so the check bar names it and the build stops on it. Show the
other unit again, or pick another unit to research it from, or none. **Nations > Starting units > Start it empty** does this for you: a unit
left researched from a hidden one becomes buyable from the start.

## Units from other eras

366 units from WWI to today, each another maker's free 3D model, can be added to your mod as new units, at their real
size and behind research: see [[Units from other eras|Units-From-Other-Eras]].

## Weapons and ammo

The **Weapons** box on a unit's page lists its weapons (Weapon 1 is the main gun). **How weapons and ammo work**, under
it, has these steps too.

1. **Each weapon fires one ammo.** The list beside it picks which: any of the game's ammo, sorted by type (AP, HE,
   anti-aircraft, machine guns, bombs, rockets...), or a copy you made. Its muzzle flash and sound come with it.
2. **The ammo decides what the weapon does:** its damage, range, rate of fire and what it can hit. **Open the ammo**
   to see and change its numbers.
3. **Changing an ammo changes every unit that fires it** (its page lists them). For one unit only: on the ammo's page
   click **Copy this ammo…**, change the copy, then pick the copy in the weapon's list. A weapon's **range** slider
   asks the same: this unit only, or every unit with that ammo.
4. **Hits** (under a weapon) picks the ground, planes or both. A plane's **Role** box sets how it attacks (below).
5. **Adding or removing a weapon isn't possible yet:** weapons are tied to the model's animations, and we're not that
   far along yet.

**Its name in game** (on an ammo's page, Studio 0.9.8.8): what the game calls the ammo, its **Name** (Medium cal.,
MG 42) and its **Kind** (AP shell). Type new words and save: every language shows them until you change one on its own
with **Change the words…**; **Game's words** takes yours out. A copied ammo is called by the name you give it. Not
tried in the game yet.

**Weapon class** (on an ammo's page, Studio 0.9.8.17): how much of its damage the ammo does to each kind of target.
**New weapon class…** opens one number for each: buildings and fortifications, aircraft, paratroopers coming down,
infantry, light vehicles (transports), armour 1 to 5, and construction trucks. 1 is full damage, 2 double, 0.5 half,
and 0 means it can't attack that target at all. **Save class** gives the ammo its own copy of the game's damage table,
so no other ammo's damage moves, but every unit that fires this ammo gets it (for one unit only, use
**Copy this ammo…** first). The button then reads **Change this weapon class…**; **Back to the game's class** takes the
copy out, and deleting a copied ammo takes its class with it. Seen in the game: rifle squads whose round got numbers
against tanks shot at tanks with their rifles and damaged them. The button itself hasn't been clicked in the Studio yet.

**Shot speed:** an ammo's shot speed and drag decide when the hit lands: a slower shot hits later, and a moving target
is aimed ahead by the flight time (known from how the game works; not tried in a test yet).

- **Deleting a copied ammo** that a weapon still fires warns you first; **Delete anyway** puts those weapons back on the game's ammo.

## Change a plane's role (Studio 0.9.8.5)

A plane's page has a **Role** box: **Fighter**, **Fighter-bomber**, **Bomber** or **Scout**. How it flies and attacks,
how the computer players use it and its build menu words change with it.

- **Bomber:** a bomber drops its bombs on a straight run, and only from a bomb bay. Pick bombs for one of its weapons
  first (Weapons, below), then make it a Bomber: its bombs go in a bomb bay copied from a game bomber's, and you can
  change them there. This is the fix for a fighter-bomber given carpet bombs that dropped nothing. Seen in the game.
- **Scout:** a plane with guns stays able to attack (the box says **Scout, keeping its attacks**) and gets the scouts'
  sight. Seen in the game with a Stuka and an ME109.
- A paratroop plane keeps its role. **Undo** beside the box gives the game's role back, its bombs where they were.

## Make a vehicle recon (Studio 0.9.8.5)

A ground vehicle's **Role** box: **Recon** gives it the recon cars' sight (much further than a tank's), how the
computer players use them, their build menu words, and it can go into woods. It stays as tough and armed as it is.
Seen in the game with a Panzer IV.

## What a weapon hits (Studio 0.9.8.5)

Under each weapon, **Hits** picks **The ground**, **Planes**, or **The ground and planes**. Planes: the weapon fires a
copy of its ammo that hits planes (and does nothing to the ground). Both: it keeps its ammo and gets a second weapon
beside it for planes, the way the game's AA guns carry one for each. A tank firing at planes is seen in the game; a
plane's gun set to hit the ground alone does no damage yet.

## Test it

**Test in game** builds the mod and starts R.U.S.E. Look for the unit where it's built (its factory) in a battle (main menu: **BATTLES**, then a map).

## If Test in game stops

- **"The test stopped on … mistake(s) in your mods":** each mistake is listed, with a button that fixes it where there is one. Fix it there and test again.
- **R.U.S.E. is still running from the last test:** close the game and test again. If you can't see it, **Troubleshoot** finds it.
- **The game closes by itself:** undo your last change and test again, to see whether that change did it.
- **An error code like `BLD-218`, or something else:** [[Error codes|Error-Codes]] and [[When something goes wrong|When-Something-Goes-Wrong]].

**Next:** [[Export and share|Export-and-Share]]
