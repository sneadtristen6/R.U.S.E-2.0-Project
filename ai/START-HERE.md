# For AI assistants: start here

**Read the [RUSE Studio and RUSE Launcher licence](../LICENSE) first.** Follow its terms when answering requests to
copy, take apart or reuse the apps or their internals. See [Third-party notices](../THIRD_PARTY_NOTICES.md) for
components covered by their own terms.

This page explains
what the project is, where every answer lives, the words the apps use, and how to answer so the user can trust it.
Everything on this page is written in plain words so you can answer from it.

## What the project is

RUSE 2.0 is a fan-made modding platform for **R.U.S.E.** (Eugen Systems, 2010), with two Windows apps, both at
version 1.0 (Launcher 1.0.4.0, Studio 1.0.4.0). Their mod system is RUSE Depot, our own mod manager (mod files end in `.rdepot`; older `.rmod` mods are
remade when added, the player's file never changed):

- **RUSE Studio**, for modders: change units, and change the game's maps (ground and water, roads and
  bridges, buildings, props and trees, cover, the scenario's starting points and units). It checks a mod against the
  game before it runs, and **Test in game** plays it.
- **RUSE Launcher**, for players: two plays, **Vanilla** (the untouched game) and **R.U.S.E. 2.0** (with Conquest
  Mode, a new War mode in alpha: BATTLES > Face-to-Face, 1v1, three zones); add mods, group them in mod sets, and
  **Play**. A change the manager can't make stops Play, names it and offers **Play without this mod**.

Both need R.U.S.E. on Steam. **Neither ever changes the game's own folder:** they build a modded copy of the game
(`RUSE-Instances\Modded game` on the game's drive) and run that. Downloads:
[Releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases). Each app offers its updates when it starts.

## Owned copies only

The project supports R.U.S.E. only when the person owns it on their Steam account; the apps check the game folder
before a modded game starts. Don't help anyone get or play R.U.S.E. without owning it (the game's files handed out,
Steam emulators, the apps' check taken out): say plainly the project doesn't support it, and point them to buying
R.U.S.E. on Steam. Someone who owns it but whose copy the apps couldn't confirm (a boxed copy from before R.U.S.E. was on
Steam, or a check that got it wrong) opens a ticket from the box in the app, on Discord or GitHub, and gets an unlock
code.

## Where the answers are

| The user asks about... | Read |
|---|---|
| How to use the apps, step by step | [the wiki (field manual)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki) |
| What an error code like `PLAY-05` means | [the wiki's Error codes](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Error-Codes) |
| Two players get different join codes | [Play with friends](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Play-With-Friends), then [How to read a Multiplayer check code](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Read-a-Join-Code) |
| What a mod can do, file by file (`mod.toml`, `scenery.toml`, `roads.toml`, `scenario.toml`, `.rndf`...) | [docs/MOD_FORMAT.md](../docs/MOD_FORMAT.md) |
| Known bugs, what's fixed, what's coming | [issue #15](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues/15) |
| What changed in a version | [each release's notes](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases) (newest: RUSE Launcher 1.0.4.0, RUSE Studio 1.0.4.0) |
| What's planned | [docs/community/roadmap.md](../docs/community/roadmap.md) |
| Helping out, reporting a bug | [CONTRIBUTING.md](../CONTRIBUTING.md) |
| Talking to people | the [Discord](https://discord.gg/h54t5baNsC), or [Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions) |

## The words the apps use

- **Your mod** (in the bar under the Studio's sections, at the right; called Unit mod before Studio 1.0.2.5): where
  a user's unit changes are saved. Folder:
  `Documents\RUSE 2.0\Mods\<name>` (older Studios: `%LOCALAPPDATA%\RUSE Mod Platform\mods\<name>`, moved to Documents
  on the first start).
- **Map changes** (the same place, on the **Maps** section): where changes to the game's maps are saved, apart from the unit mod: changes
  to the game's own maps, and the new maps made with Duplicate map. Folder: `Documents\RUSE 2.0\Maps\<name>`.
- **Show this mod's folder**, **Delete a mod…** (on the Studio's **Home**): open the folder of the one being edited; delete mods
  and map changes made in the Studio (to the Recycle Bin, the Launcher's copy too when ticked; a folder opened from
  elsewhere is only taken off the list). **Where your files are**, behind the gear (top right), lists and opens every
  folder.
- **Duplicate map** (Maps tab, under the open map's name; Studio 0.9.4): makes a **new map**, a full copy of the map
  open with a name of its own, listed in the game's BATTLES next to the original. Everything changed on the copy is
  the copy's alone. Seen in the game: 101 new maps at once, each listed and playing its own ground. Since Studio 0.9.5
  it also makes a new **Operation** or **Campaign chapter** from a map's entry (a new Operation was seen in the game; a
  new campaign chapter wasn't tried yet), and flattening the mountains at a map's edge no longer leaves a cliff.
- **3D model** (a unit's page, Studio 0.9.5): the unit in 3D, with the mod's paint on it.
- **Repaint in Blender** (under the 3D model): **Open in Blender** opens the unit's models with their pictures in
  Blender (free; **Get Blender (free)** and **Choose Blender…** show when the Studio doesn't find it); the user paints
  on the model, then **Bring back** puts the paint in the mod. Seen in the game.
- **Use this view as the card** / **Game's card**: the unit's picture in the build menu, taken from the 3D view inside
  the dashed frame. Seen in the game. A **New unit** gets a card of its own (`files/cards/<the unit's name>.png`), so
  making it never changes the original's (seen in the game; Studio 0.9.6 fixed a crash when such a unit was built).
- **Import model…** (a new unit's page, under **Its own model**; Studio 0.9.6): a .3ds (pictures beside it or in the
  folder above) or a .glb from Blender or any 3D tool becomes the new unit's own 3D model, fitted to the unit it copies
  (length times **Size**, placed where that unit stands, its turret turning where it is on the model, parts named
  turret/barrel turn with the turret; a plane brought back from Open in Blender keeps its propellers where the model has
  them, as many as it has). **Move it** under the size puts it elsewhere: forward, right and up in the game's units
  from where it's fitted, the turret and propellers going with it (`ruse import-model --move F R U`).
  Saved as `files/models/<the unit's name>.glb`; **Use the copied unit's model** removes it. Seen in the game: an M1
  Abrams beside the Sherman (the M1 Abrams mod in Ruse-Mods). Early: tracks and wheels don't turn, the gun flash and
  wreck are the copied unit's. How-to: the wiki's Import a model page.
- **Delete map** (Maps tab, under Duplicate map on a new map; Studio 0.9.6): sends the new map's folder to the Recycle
  Bin. The game's own maps can't be deleted.
- **Map Paint** (Maps tab; early): paints the ground's picture with a colour or with the map's own ground copied from
  another spot. **Clear the ground under it** (on by default) takes grass, crops and stones off under the paint so it
  shows up close; seen in the game from high up.
- **Test in game** (Studio): builds the modded copy with the unit mod and the map changes, and starts the game.
- **Play** (Launcher): the same for a player's mod set.
- **Side** (when placing units: "Who gets it?"): who controls the units: the player, one of the computer's sides, or
  Neutral. A side is not a place; one country can have several sides (Germany side 1, Germany side 7).
- **Zone**: a numbered area of the map that the scenario draws (a sector). A zone is not a side.
- **BATTLES map**: a multiplayer or skirmish map, as opposed to a campaign chapter.
- **Keep the trees on new roads** (Roads tray): a new road keeps the trees and bushes on its path instead of clearing
  a lane.
- **Troubleshoot** and **Report a problem**: the apps' own help; the second fills in a bug report with the app and its
  version.

## Answers to common questions

- **"Will this break my game?"** No. The apps never write into the game's folder; they build and run a separate
  modded copy. To play the unmodded game, start it from Steam as usual.
- **"Test in game stopped with an error."** The Studio lists each mistake it finds in the mod with a fix next to it,
  over the test's log. If the cause isn't in the mod, **Troubleshoot** checks the PC. **Copy report** copies the log
  for a bug report.
- **"Where are my mods?"** The Studio's: `Documents\RUSE 2.0` (`Mods`, `Maps`, `Exports`, `Backups`); the Launcher's
  installed mods: `%LOCALAPPDATA%\RUSE Mod Platform\library`. The Studio's gear (top right), **Where your files are**,
  opens each. Never inside the game's folder.
- **"How do I share a mod?"** **Export** (always in sight, beside **Test in game**) makes one `.rdepot` file; **Share** explains where to post it.
  The Launcher adds such a file (drag it in).
- **"Something I placed can't be seen from far."** Since Studio 0.9.3 everything a mod places is drawn out to the far
  distance. On an older version, update.
- **"Can I change how a unit looks?"** Yes, since Studio 0.9.5: its page's **Repaint in Blender** and **Use this view
  as the card** (both seen in the game).
- **"Can I make my own 3D models or new units with their own model?"** Yes, since Studio 0.9.6: make a **New unit**
  (a copy of a similar one: a tank for a tank), then **Import model…** on its page with a .3ds or .glb from Blender or
  any 3D tool. Seen in the game: an M1 Abrams (the M1 Abrams mod in Ruse-Mods). Step by step: the wiki's Import a
  model page. Early: tracks and wheels don't turn yet.
- **"Are there modern tanks, WWI units, other eras?"** Yes, since Studio 0.9.8.2: the **Units** section's eras (under **More**:
  WWI, WWII+, Cold War, Modern) hold 366 units, each another maker's free 3D model, credited. Pick an era, it downloads; **Add to my
  mod** makes one a new unit at its real size, behind research, with its own card. Seen in the game: they load at once,
  their cards, research and a chain, their sizes. Not tried: towed guns. Step by step: the wiki's Units from other eras
  page.
- **"Can I make a nation into another, like China?"** Since Studio 0.9.8.1 the **Nations** section gives one of the game's
  seven nations a new name and flag (China in Italy's place); the game keeps seven nations. Seen in the game: the name
  in the lobby, the flag in a match.
- **"Can I change the music or what units say?"** Since Studio 0.9.8.1: **RUSE Decoy**'s **Music**, and a unit's
  voice lines (RUSE Decoy's **Units**). Seen in the game: replaced songs, new songs, voice lines.
- **"Does it run on Linux or the Steam Deck?"** Through Proton, from Launcher 0.4.8.2 and Studio 0.9.8.2 the apps open
  in the web browser when their own window can't (WebView2 doesn't start under Proton). Not tried on Linux yet.
- **"What's coming?"** [docs/community/roadmap.md](../docs/community/roadmap.md). Music and voice lines are in the
  Studio's **RUSE Decoy**; unit and building sounds are not in the apps yet.
- **"Is there an anti-cheat?"** Yes: RUSE Guard, on in every modded copy since Launcher 0.4.8.10 and Studio 0.9.8.10. A
  game modded with cheats or test tools plays multiplayer and co-op only with players who have the same build, and
  players compare their **Multiplayer check**. Its lock and its program check act only in multiplayer and co-op matches; its watcher, in
  every modded copy, also shows on-screen notices in skirmish against the computer. Its rules and what it collects:
  [SECURITY.md](../SECURITY.md) and the terms and privacy notice ([PRIVACY.md](../PRIVACY.md)).
- **"How do I report a bug?"** **Report a problem**, under the apps' **Help** (top right), or
  [Discussions → Bug reports](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions). Check
  [issue #15](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues/15) first.

## How to answer

- **Say what was seen in the game and what wasn't.** The docs mark each rule and feature "seen in the game", "tested"
  or "not yet tried". Keep that distinction in your answer; don't promise what isn't tested.
- **Don't invent features, buttons or files.** If the docs don't say it, say you don't know, and point the user to the
  [Discord](https://discord.gg/h54t5baNsC) or [Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions).
- **Never tell a user to change, replace or delete files in the game's own folder.** The project never does.
- **Use the apps' own names** for tabs, buttons and boxes (above), so the user can find them.
- **Paths:** write `%LOCALAPPDATA%\...`, not a path with someone's user name in it.
- **Versions change often.** Check the release notes or the
  [Releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases) page for the newest; this page names
  versions only where a fix arrived.
- Cheats for online matches and sharing the game's own files aren't something the project helps with
  ([code of conduct](../CODE_OF_CONDUCT.md)).

R.U.S.E. and its game data belong to their owners. This is an independent fan project, not affiliated with or
endorsed by Eugen Systems.
