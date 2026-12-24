# Install and play

> **For:** players · **You need:** R.U.S.E. on Steam, installed · **Takes:** 5 minutes

**The short version:** download **RUSE-Launcher-Setup** from the releases page, run it, open **RUSE Launcher**, tick
the mods you want in **All mods**, press **Add these to a mod set**, then **Play**. Each step below says exactly
where to click.

You only need **RUSE Launcher** to play mods. **RUSE Studio** is for making them (see the end of this page).

## Step 1: Download the Launcher

1. Open the [launcher releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/launcher-v1.0.4.0) page.
2. It is *RUSE Launcher 1.0.4.0*, the newest Launcher.
3. Scroll down to **Assets** under it and click **RUSE-Launcher-Setup-1.0.4.0.exe** (the version number changes; take
   the `.exe` that starts with `RUSE-Launcher-Setup`). Your browser downloads it.

The other files there (`RUSE-Launcher-notes.json`, *Source code*) aren't needed.

## Step 2: Install it

1. Open the file you downloaded (usually in your **Downloads** folder).
2. **"Windows protected your PC"?** Click **More info**, then **Run anyway**. The app is new to Windows' reputation
   check.
3. Click through the installer. Leave **Keep a clean copy of my game's files** ticked: the apps never change your game's
   folder unless you ask them to restore it from this copy, but other mod managers and hand edits can, and every modded
   game is built from those files. The copy is made the first time the app starts (a few minutes, about as much disk
   space as the game).
4. Start **RUSE Launcher** (Start menu, or the desktop shortcut). The first time, **Choose your language**: any of
   eleven, the game's ten and Persian (فارسی); **Language**, first behind the gear at the top right, changes it any time; every **Settings** step below starts at that gear. It finds R.U.S.E.
   by itself through Steam. If it says it can't: **Settings > Game folder > Choose folder…** and pick the folder that
   holds `RUSE.exe` (usually `C:\Program Files (x86)\Steam\steamapps\common\R.U.S.E`).

> [!IMPORTANT]
> **R.U.S.E. 2.0 works only with a copy of the game you own on Steam.** Before a modded game starts, the Launcher and
> the Studio check the game folder: Steam's record of R.U.S.E. installed there, Steam's own file in it, and no files
> that make the game run without Steam. If they can't confirm it, a box says why and what to do (Play stays off
> until then): see [[When something goes wrong|When-Something-Goes-Wrong]].

**The first time it opens**, the app shows our **terms of use and privacy notice**: read them and click **Accept and continue**. Read them again any time in **Settings > Terms, credits and licences**. If Windows lacks **Microsoft WebView2** (the app's own window needs it), it's offered, never forced: a ticked box in the installer, a Yes/No box when the app opens, and a card in **Settings**.

## Step 3: Get mods

**From our list (easiest):** every mod on our list is a row in **All mods**. Tick the ones you want and press **Add these
to a mod set**; with one of your mod sets picked at the top, the tick itself puts a mod in it. A mod not on your PC
yet is downloaded first and checked against the list.

**From a file someone shared:** click **Add a mod file…** and pick the file, or drag it onto the window. The Launcher
takes:
- `.rdepot`: made with RUSE Studio (a Studio mod from before 1.0 ends in `.rusemod` and is taken too);
- `.rmod`: an older mod, remade in the new form when you add it (your file isn't changed);
- `.zip`: a zipped mod folder.

It checks the file first: a file that isn't a mod, or that holds a program, is refused with the reason.

**An old mod that comes as the game's own files** (`.dat` packs you were told to copy into the game folder): click
**Convert an old mod…**, pick its folder, give it a name and click **Convert and add to the library**. Your game folder
isn't touched.

A download that comes cut off or loses its connection is tried once more, and one that fails doesn't stop the rest of an install of several mods.

## Step 4: Pick what to play

1. A **mod set** is the mods you play together, in order. Click **New mod set…** (in the list at the top), tick its mods in **All mods** and put
   them in order on the left (when two mods change the same thing, the lower one wins).
2. If two mods can't be played together, the Launcher says which and why, before you play.

## Step 5: Play

Pick your mod set and press **Play**. The first time, the Launcher builds a modded copy of the game (a minute or so);
after that only what changed. Then R.U.S.E. starts, with your mods.

**R.U.S.E. 2.0 in gold** is off unless you turn it on: until then your game keeps its own title and Eugen's logo video.
To turn it on, tick **Use the gold R.U.S.E. 2.0 title and intro** under **The game's title** in **Settings** (the
agreement the Launcher shows when it first opens has a box for it too). The game then opens on a battle scene, with mods
or without, and its main menu, menus and loading screens carry the gold title. It's made on your PC from your own game's
files and a picture that comes with the apps, the first time (a few minutes, once).

**Vanilla** (no mods) is our copy too: **Play** builds a plain copy of the game with RUSE Guard in it. To play R.U.S.E. without our apps, start it from Steam.

> [!NOTE]
> Starting R.U.S.E. from **Steam** starts the game **without** mods, as always. To play with mods, start it from the
> Launcher's **Play**. Play never changes your Steam install.

## Updates

The Launcher checks for a new version each time it starts: click **Update** when it offers one. If the update fails
with "certificate verify failed", download the newest `RUSE-Launcher-Setup` from Step 1 in your browser and run it: it
installs over the old one and keeps your mods.

**Required updates:** an update marked required (an important one, such as a security fix) can't be skipped. A box
covers the Launcher and the update installs by itself, then the Launcher opens again; until it's in, **Play** stays
off. Without the internet, the box says so: connect and press **Try again**. The Studio does the same, with **Test in
game**.

An update installs only when it carries our signature. If the Launcher or the Studio says a new version couldn't be
confirmed, don't install it by hand unless we say so on our Discord; wait for the next update.

**The update check** waits until you've accepted the terms. If a download fails three times, the app stops trying by itself and points to the release's page: download the Setup there (Step 1) and run it.

**Uninstalling** asks whether to delete the apps' settings and data too (the answer starts on No). While the other app is still installed, it asks nothing and deletes nothing.

## Problems?

| What you see | What to do |
|---|---|
| "Windows protected your PC" | **More info**, then **Run anyway** (Step 2). |
| The Launcher can't find R.U.S.E. | **Settings > Game folder > Choose folder…**, the folder with `RUSE.exe`. |
| "certificate verify failed: unable to get local issuer certificate" | Get Launcher 0.4.8.4 or newer (Step 1); see [[When something goes wrong|When-Something-Goes-Wrong]]. |
| "unable to get issuer certificate" or "this PC doesn't trust the site's security certificate" when installing mods | Get Launcher 0.4.8.9 or newer (Step 1), or download the mod in your browser and use **Add a mod file…**; see [[When something goes wrong|When-Something-Goes-Wrong]]. |
| The game starts without my mods | Start it with the Launcher's **Play**, not from Steam. |
| Friends can't join my game | Everyone needs the same mods in the same order: [[Play with friends|Play-With-Friends]]. |
| "PLAY waits: these mods run scripts inside the game" | Press **I trust this mod** beside each mod, only if you trust its maker. |
| "Play stopped on … mistake(s) in the set's mods" | The list names the mod. Untick it or update it, press **Play** again, and tell its maker. |
| An error code, like `PLAY-05` | [[Error codes|Error-Codes]] says what it means. |
| Anything else | [[When something goes wrong|When-Something-Goes-Wrong]], or ask in [Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions) or on the [Discord](https://discord.gg/h54t5baNsC). |

## Linux and Steam Deck (through Proton)

When an app's own window can't show its pages (under Proton it stays blue, because Microsoft's WebView2 doesn't start
there), the app opens in your web browser instead, and a small box says so: keep the box open while you play, and
close it to close the app. Not tried on Linux yet: please tell us how it goes in
[Discussions](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions).

## Making mods: RUSE Studio

1. Open the [studio releases](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/studio-v1.0.4.0) page. It is
   *RUSE Studio 1.0.4.0*, the newest Studio.
2. Under **Assets**, click **RUSE-Studio-Setup-1.0.4.0.exe** (the newest version), run it as in Step 2.
3. Start **RUSE Studio**, then follow [[Your first mod|Your-First-Mod]] (10 minutes).

**Next:** [[Play with friends|Play-With-Friends]]
