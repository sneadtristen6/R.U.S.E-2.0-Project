# Export and share

> **For:** modders · **You need:** RUSE Studio and a finished mod · **Takes:** 5 minutes

## 1. Export

1. Open the **Mod** menu and pick **Export mod...**.
2. Fill in the **version** (three numbers, like `1.0.0`), your name and a line about what the mod does.
3. Pick where to save. The Studio builds the mod once on your game, to record the game build it was made on and its
   **fingerprint** (a short code that's the same for everyone with the same mods), then saves one file:
   `<your-mod>-<version>.rdepot`.

That file is all a player needs: they add it in RUSE Launcher ([[Install and play|Install-and-Play]]).

**Big map mods:** a map changed all over can take the build minutes to work out (where units can go on ground you
opened, for one). You wait for that once. The export puts what the build worked out into the file, so a player's
first build is shorter. It holds our own numbers only, never a file of the game's, and it's locked with the game's
own file for that map: it opens only on a PC that has the game. Movement only so far; not seen in the game yet.

When the export is done, the Studio opens **Share your mod** with the file's size, its SHA-256 checksum and its entry
for the list, ready to copy. You can open it again any time from the **Mod** menu (**Share your mod...**).

**What goes in:** your mod's README, credits, licence and `docs` folder are packed with it, and your whole Windows user name is taken out of the README. A mod too big for the Launcher is refused before anything is packed. If the export replaces a file, it says which. If a file of the mod's older copy in the Launcher's library is open in another program, the export still finishes, says the mod wasn't added to the library and names the file to close.

## 2. Share: add it to the supported mods

Made a mod? Add it to the list and become a contributor. RUSE Launcher's **Supported mods** tab shows the mods on
the list at [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods), and players install them in one
click (new players get them offered on the launcher's first start):

1. Upload the `.rdepot` (a GitHub Release is easiest: your own repository's, or the list's).
2. Open a pull request to [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods) that adds your mod's
   entry to `index.toml`: paste the entry Share your mod shows and put the file's link in `download`. The size and
   SHA-256 must be the ones the export showed: the launcher refuses a download that doesn't match, so nobody can swap
   your file for another.
3. Or post it in [Discussions > Mods & maps](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions) with a
   screenshot and what it changes (drag the `.rdepot` into the post), and it's added to the list for you.

A cheat or a test tool (free units, instant building...) gets the tag `"cheat"`: the launcher shows it in its own
group, "Offline test tools (optional)", and never ticks or downloads it unless the player does. A new version is a
new file with a new version number: a published file never changes.

The entry's exact format:
[MOD_FORMAT.md, section 15](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/docs/MOD_FORMAT.md#15-the-mod-index-supported-mods).

## Edit an installed mod

In the Studio's mod menu, **Edit an installed mod…** lists every mod the Launcher has (with a search box). Your own
opens its project. Someone else's becomes a copy of your own with a name of its own (it can't take the original's
name): your changes go into it, and an update of the original never wipes them.

## Show a mod's folder, or delete a mod

On the Studio's **Home**, **Show this mod's folder** opens the folder of the mod you're editing, and **Delete a mod…** lists your mods: **Delete** sends one to the Recycle Bin (you can bring it back from there) and, if you tick it, its copy in the Launcher too. A folder you opened from somewhere else is only taken off the list. **Settings → Where your files are** shows where everything is kept ([[Mod folders and files|Mod-Folders-and-Files]]). In RUSE Launcher, **Remove** sends a library mod to the Recycle Bin too, and **Show in folder** opens its folder.

## What a mod can hold

In some instances, game data may be changed, but that is with your copy of the game: a mod changes the data (numbers,
texts, maps, models, textures) of the modded copy the apps build, and some mods change the game's own scripts there,
like the mission scripts the Studio saves. Those scripts run inside the game and can do what it can, so the Launcher asks
before it plays such a mod. The mods on our own pages are fine; the question is there for mods from elsewhere ([SECURITY.md](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/SECURITY.md)).
Programs (`.exe`, `.dll`, scripts that run on a PC) are refused by both apps.

## Good practice

- Keep your mod folder: the `.rdepot` is for players, the folder is what the Studio edits.
- Say in your post what other mods yours needs or clashes with.
- Credit the people whose work you build on.

## If Test in game stops

- **"The test stopped on … mistake(s) in your mods":** each mistake is listed, with a button that fixes it where there is one. Fix it there and test again.
- **R.U.S.E. is still running from the last test:** close the game and test again. If you can't see it, **Troubleshoot** finds it.
- **The game closes by itself:** undo your last change and test again, to see whether that change did it.
- **An error code like `BLD-218`, or something else:** [[Error codes|Error-Codes]] and [[When something goes wrong|When-Something-Goes-Wrong]].
