# How to read a Multiplayer check code

> **For:** players · **You need:** two join codes that aren't the same · **Takes:** 5 minutes

You never have to read a code yourself. Paste your friend's into **Multiplayer check**, click **Compare**, and the answer says what differs. This page is for when you want to see it with your own eyes.

This is the code of a game with two mods, R.U.S.E. Reforged 1.1.0 and Pinnacle Map Pack 1.0.0, made with Launcher 1.0.2.5:

```
RUSE2:0C0QGW2P58HKWCHABQBYFSPV08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000ZZ6CNGK4
```

Here it is again with a gap between its parts:

```
RUSE2: 0C 0QGW2P 58HKWCHABQBYFSPV 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z Z6CNGK4
```

## The parts, from left to right

| Part | Here | What it stands for |
|---|---|---|
| 1. The start | `RUSE2:` | This is a R.U.S.E. join code. |
| 2. The form, 2 characters | `0C` | How the code is written. `0C` is Launcher 1.0.2.5's. Codes of Launcher 1.0.2.4 start with `08`, `09`, `0A` or `0B`, and those can't be compared with yours. |
| 3. The game's version, 6 characters | `0QGW2P` | The version of R.U.S.E. that Steam installed, here 24670294. |
| 4. The stamp, 16 characters | `58HKWCHABQBYFSPV` | A check made from every file in your modded game that decides how it plays. **This part alone decides whether you have the same game.** |
| 5. The mods | `0887…2000` | How many mods there are, then each mod's name and version, in the order of your set. |
| 6. The version you picked in Steam | just before the end | Usually "public", the one everybody gets. |
| 7. The end, the last 7 characters | `Z6CNGK4` | Catches typing mistakes and codes that were cut off. |

The code is packed tightly, so parts 5 and 6 can't be read letter by letter: a mod's name isn't in there as a word, and one character can belong to two parts. Parts 1 to 4 always sit in the same places, so those you can compare by eye.

## Two codes side by side

Put one code under the other and look from the left:

| What differs | What it means | What Compare says |
|---|---|---|
| Nothing in the stamp | The same game, even if the mods part differs because your mods are in another order. | "Same game: you can play together." |
| The 2 characters of the form | One of you has an older Launcher. | "This join code was made by an older version of the app, so your friend needs to update the app, press Play once and send you the new code." |
| The 6 characters of the version | You have different versions of R.U.S.E. | "You have version 24670294 (public) of R.U.S.E., they have version 24687178 (compat-5). You both need the same one. In Steam: right-click R.U.S.E., then Properties, Game Versions & Betas, and both pick the same." |
| The mods part | Another mod, or another version of one. A different version changes only a character or two in that mod's stretch. | "r-u-s-e-reforged: you have 1.1.0, they have 1.0.3." or "They have ruse-pinnacle-map-pack-v1 1.0.0; you don't." |
| Only the stamp and the end | The same mods and the same version of the game, but at least one file isn't the same. | "Same mods and versions, but the games' files differ." |

For example, this code differs from the one above only in the stamp and at the end (made up to show it):

```
RUSE2: 0C 0QGW2P X2PT2NTMZ04AGTEJ 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z YTQTEK5
```

- **The same mods in another order can be another game:** where two mods change the same thing, the lower one wins. Put them in the same order first.
- **The stamp can't say which file it is.** One changed file changes the whole stamp. **Save my file list** and **Open my friend's file list** name the files: see [[Play with friends|Play-With-Friends]].
- **The end moves whenever anything before it does**, so a different end alone tells you nothing.
- **What isn't in a code:** your name, your Steam account, your PC's folders or your settings.
