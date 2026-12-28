# When something goes wrong

Find what you see, and follow the fix.

## You got an error code, or the app stopped, and you don't know what to do

The apps say what went wrong in a sentence. Each failure also has a code, like `PLAY-05`, which we may name when we answer you. [[Error codes|Error-Codes]] has every code with its sentence: search that page for either one. These are the ones players meet most:

| What you see | Code | Why | What to do |
|---|---|---|---|
| "Play stopped on … mistake(s) in the set's mods" | `PLAY-20` | A mod in the set has a mistake, or doesn't fit this game. | The list names the mod. Untick it or update it, press **Play** again, and tell its maker. If **Play without this mod** shows, it leaves that mod out this once. |
| "PLAY waits: these mods run scripts inside the game" | `PLAY-05` | The mod changes the game's scripts, so the Launcher asks you first. | Press **I trust this mod** beside each mod, only if you trust its maker. |
| "Some of R.U.S.E.'s own files aren't right" | `PLAY-29` | A file in R.U.S.E.'s folder was changed or is missing. | Click **Let Steam put them back**. When Steam is done, press **Play** again. |
| R.U.S.E. is still running from the modded copy | `PLAY-10` | The last game is still open, sometimes with no window. | Close the game. If you can't see it, **Troubleshoot** finds it and closes it. |
| The game closes by itself, with no message | `CRASH-01`, `CRASH-05` | It ended and left no crash report, so the app can't tell why. | Start it once more. If it happens again, untick half of the mods and try, until you know which one does it. Then [[report it|Report-a-Bug]]. |
| "Steam didn't show us your games because your Steam profile's Game details are private. In Steam, set Game details to Public for a minute, then try again." | `SIGN-06` | Steam doesn't show the Launcher that you own the game. | Do as it says. Afterwards you can set it back. |
| "The mod list couldn't be loaded" | `LIST-01` | The Launcher can't reach GitHub. | Check your internet connection and open the Launcher again. The mods you already have still play. |
| "The test stopped on … mistake(s) in your mods. Nothing in the game was changed. Fix each one here, then press Test in game again." | `PLAY-20`, with a `BLD` code for each mistake | Your mod has something the game can't take. | Fix each mistake where it's listed, then test again. |

Two players get different codes in Multiplayer check? See [[Play with friends|Play-With-Friends]].

## Try Troubleshoot first

**Troubleshoot** checks in one go what can stop a test or **Play**: the game found, Steam running, R.U.S.E. left
running from a modded copy, the drive and its free space, leftover copies, read-only files, and whether the app can
write where copies go. Each problem it can fix has a button; the rest say what to do.

- In RUSE Studio: beside **Test in game**, and in **Settings > Help**. In RUSE Launcher: the bottom bar, and on every
  problem message (Studio 0.8.0, Launcher 0.3.0).
- **Copy report** gives a text to paste in a [[bug report|Report-a-Bug]] (your Windows user name is left out).

- The Launcher's **Troubleshoot** also says when the app's own files are missing (Play needs them to build the game) instead of saying you're good to go: reinstall the app from the [releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases).

## The game itself seems changed (by another mod manager or a hand edit)

**Settings > Clean game backup** keeps a clean copy of the game's files, checks them against it, and puts back what
changed. Files that aren't the game's are moved aside, never deleted. Or **Verify with Steam** lets Steam repair the
game. This is the only place the apps write into your game folder, and only when you ask.

## A red bar under the Studio's header

That's the **mod check**. The Studio reads every file of your mod the way the game build will, when you pick the mod
and again before **Test in game**. Each problem is said in plain words (what's wrong, on which map, what to do), with
a button that fixes it where one can: fill in a missing value, take out the one item or setting that's wrong, or set
the file aside. The file as it was is kept beside it. **Details** shows the build's own words, handy when asking for
help.

- **Set aside** (next to a broken map file) renames it `<name>.broken.toml` beside the original: nothing is lost, the
  mod works without it, and that map starts clean.
- A problem in `mod.toml` or the unit edits has no Set aside: open the file and fix the line the bar names, or ask in
  [Discussions > Help](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions).

> [!NOTE]
> Known case: RUSE Studio 0.7.0 and earlier saved **Water** strokes without their water level ("the water brush
> needs level"). 0.7.1 fixes it; **Set aside** clears an old file.

- **Set aside** is offered for a broken build-menu groups file (`menu_groups.toml`) and the animations files (`files/anim/units.toml`, `copies.toml`, `clips.toml`) too. Before you click, the line says what the build goes without (your groups in the build lists, or your units' own animations; their clip files stay), and the file is renamed `<name>.broken.toml`, never deleted.

## The app takes a long time to open

- **The first start after installing** with "Keep a clean copy of my game's files" ticked makes that copy (the whole
  game folder, about 5.3 GB): Settings shows how far it is, and the app can be used meanwhile.
- **RUSE Studio's game index** is built once per game version, and again when a Studio update changes it (about a
  minute; the Studio asks first). Meanwhile the Maps tab and Settings can be used, and the line at the bottom says
  when it's ready.
- Anything else: open **Troubleshoot** and **Copy report**. The report lists how long each of the app's last starts
  took at each step, in seconds: paste it in a [[bug report|Report-a-Bug]]. The same lines are kept in
  `%LOCALAPPDATA%\RUSE Mod Platform\logs\studio-start.log` (the Launcher's: `launcher-start.log`).

- Before the game index is built, the Studio's **Nations** tab says so, with a **Build the index** button.

## "Windows protected your PC"

The apps are new to Windows' reputation check. Click **More info**, then **Run anyway**.

## "certificate verify failed: unable to get local issuer certificate" (or "unable to get issuer certificate")

No mod downloads, or the update doesn't. Windows hadn't fetched the certificate GitHub is checked against yet; since
Launcher 0.4.8.4 and Studio 0.9.8.4 the apps ask Windows for it and try again. Since Launcher 0.4.8.9 and Studio
0.9.8.9 they also try with the list of certificates Firefox uses, which they carry, for a PC whose Windows can't fetch
it (its certificate updates turned off or blocked: "unable to get issuer certificate", or "the PC doesn't trust the
site's security certificate"). With an older app the update can't download either: get the installer from the
[releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases) in your browser and run it (it installs
over the old one, as the update does). A mod can always be downloaded in your browser from the mod list's
[releases](https://github.com/sneadtristen6/Ruse-Mods/releases) and added with **Add a mod file…** in the Launcher. If a new
app still says it: an antivirus that scans secure (HTTPS) connections, a school or work network, or a wrong date on
the PC can cause it; tell us in [Discussions > Help](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions).

## "[WinError 5] Access is denied" when testing or playing

Windows refused to remove a copy of the game the app made (in `RUSE-Instances`). Also: "An old modded copy at
`...\RUSE-Instances\<name>.old` can't be removed", on every second **Test in game** or **Play**.

- **Update first** (the apps offer it when they open): from RUSE Studio 0.7.6 and Launcher 0.2.11, a copy Windows
  won't delete never stops a test: it's moved into `RUSE-Instances\.trash` and removed there once nothing holds it.
- **R.U.S.E. still running from an earlier test?** The app says so, with the program's name: close the game (check
  the Details tab of Task Manager for `RUSE.exe`), then try again. **Troubleshoot** finds a game still running from
  a copy and leftover copies, and removes them for you.
- **With an older version:** delete the folder the message names (`...\RUSE-Instances\<name>.partial` or `.old`;
  Windows asks about read-only files: say yes; only the copy goes, never the game), then try again. If Windows
  refuses, restart Windows first.
- Still there? [[Report it|Report-a-Bug]] with the whole message.

## The app can't find R.U.S.E.

**Settings > Game folder > Choose folder...** and pick the folder that holds `RUSE.exe` (on Steam:
`steamapps\common\R.U.S.E`).

## "We couldn't confirm this copy of R.U.S.E."

R.U.S.E. 2.0 works only with a copy of the game you own. Until the game folder is confirmed, **Play** and **Test in
game** stay off, and this box says why: Steam has no record of R.U.S.E. installed in that folder; Steam's own file in
it (`steam_api64.dll`) is missing, changed, or not Valve's; or the folder has files that make the game run without
Steam (it names them).

- **You own it on Steam:** click **Check my files in Steam** (Steam puts back any of its files that are missing or
  changed), remove any files the box names, then click **Check again**. A game folder you picked by hand must be the
  one Steam installed.
- **You own it another way** (a boxed copy from before R.U.S.E. was on Steam), **or you think the check got it
  wrong:** the box shows **Your code** (made from this PC and the game folder). Click **Copy**, then **Open a ticket
  on Discord** or **Open a ticket on GitHub** and paste it. We send you an unlock code: paste it under **Unlock code**
  and click **Unlock**. It confirms that copy on that PC.

The check is the same on Windows, Linux and Steam Deck. This project never helps anyone play R.U.S.E. without owning
it: no game files handed out, no running it without Steam.

## "In an older mod format" or "saved by a newer RUSE Studio"

- **An older mod format:** the mod was made with an older Studio. **Update this mod** rewrites its files the way this
  Studio reads them, keeping what they mean; a zip of the whole mod goes into the Studio's `Backups` folder first.
- **A newer RUSE Studio:** update the Studio before changing that mod: an older one could drop what it doesn't know.

## Closing the Studio asks "Close RUSE Studio?"

Not everything is saved yet, and the box says what (a box with text typed but not entered, a change still being
saved, Test in game still building...). **No** keeps the Studio open; **Yes** closes it and loses that.

## The game starts, but without my changes

1. Was it started from **Play** (launcher) or **Test in game** (Studio)? From Steam, the game starts unmodded.
2. Map changes show only on that map: in the main menu click **BATTLES** and pick it (the Studio's message after
   Test in game says which button and map).
3. Is the mod in the set, and is a mod lower in the order changing the same thing?

## "Couldn't be read or written (error 448)" right after installing or updating

Windows' Redirection Guard blocked the game's folder: the app was opened by its installer or by an update, and the folder is reached through a folder link (a Steam library moved to another drive with a link). Since Launcher 0.4.8.24 and Studio 0.9.8.24 the installer no longer passes it on. If you still see it, **Troubleshoot** says so: click **Open the app again**, or close the app and start it from the Start menu.

## A file is in use (Delete, Export)

**Delete** waits up to 10 seconds for a file another program holds (Blender, an editor), then names it: close that program and **Delete** again. **Export** finishes even when a file of the mod's older copy in the Launcher's library is open in another program: it says the mod wasn't added to the library and names the file to close.

## The update won't install

Updates are signed: one installs only when it carries our signature and is exactly the signed file. If the app says a new version couldn't be confirmed, don't install it by hand unless we say so on our Discord: wait for the next update. If the download fails three times, the app stops trying by itself and points to the release's page: download the installer there in your browser and run it (it installs over the old one, as the update does).

## The game crashes

When a game started by **Play** or **Test in game** crashes, the app says so and gives a short **crash code**, with **Copy code**. Send the code and a screenshot to us on Discord or on GitHub ([[report it|Report-a-Bug]]), with what you did just before (which map, which order, what was on screen). With **Bug Watch** on, a crash we know is also explained: the unit the game was making and why. Crash reports on edited maps are how the map tools got solid.

- **A new map crashed the game on load** when the game folder held leftover revision folders (GitHub issue 25). Studio 0.9.8.23 and Launcher 0.4.8.23 build from the newest: update.
- **Crashes mended in Launcher and Studio 1.1.0.0:** a Nuclear unit built in a 1945, 1942 or 1939 battle; the mod Foreign Volunteers beside the Field Manual; a campaign chapter with Pinnacle Map Pack beside Endless Defence. Update both apps, then press **Play** again.

## Something else

[[Ask a question|Ask-a-Question]].
