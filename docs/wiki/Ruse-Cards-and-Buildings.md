# Ruse cards and buildings for them

> **For:** modders · **You need:** RUSE Studio 1.1.0.0 or later and a mod · **Takes:** about ten minutes

Ruse cards of your own, limits on how often a ruse can be laid, and buildings that change ruses or unlock them.
What has been seen in the game, and what hasn't been tried yet, stands at the end.

## Make a ruse

Open the **Nations** tab, then **Ruse cards**. Under **The mod's own ruse cards**, start **From a ready card…** or with
an **Empty card**, give it a name, and pick what it does with **Add effect**: search by a word, or
click a subject. A ruse can do up to 8 things. **Combine** makes a new ruse out of two of yours; the two old
ones stay. Each nation has room for three such ruses in one game, from all the mods together.

**Known bug:** more than 2 effects on one ruse card can go wrong in a match. Keep it to 2 for now.

## False markers and the decoy building

- **False markers**: enemy players see the counters of your units somewhere else in the sector. The units
  stay where they are, and you see the false counters too. It works for ground units; one the enemy has identified is
  shown where it is. Computer players aren't fooled.
- **Decoy administrative building**: a truck drives from your HQ and builds an administrative building that is only for
  show. It earns nothing, the enemy can take it, and it's gone when the effect ends.

Both need a small change to the game's program. The app puts it only into your modded copy of the game, never into the
game in your Steam folder.

## Limits

In a ruse, under **When can it be laid?**:

- **Times a battle**: how often one player can lay it in a battle.
- **Seconds between two**: how long the player waits before laying it again.

The table of the game's own ruse cards has the same two: **Times a battle** and **Wait (s)**. An empty box
means no limit.

## Buildings that change ruses

Further down the page, under **Buildings for ruses**: start with a **Ready building** or an **Empty building**. It's a
copy of each nation's administrative building, in the same build menu, but earns nothing by itself. You choose:

- its **Name**, **Price in $**, **Place in the menu** and **Most a side can have**;
- what it does while it stands, with **Add something it does**: **My ruse cards come sooner**, **The enemy's ruse cards come later** or
  **It earns money**, how strongly, and how many of them count;
- which nations can build it, and whether computer players do.

Click **Save building** when you're done.

## A ruse that needs a building

Save the building first. Then open the ruse, and under **When can it be laid?** pick the building at **Needs a building**,
and how many of them. The ruse shows up only while the player has them.

## What's been seen in the game

Seen, in matches against computer players on one PC: two such buildings built from the build menu, a ruse unlocked by
one of them and back after its wait, false markers, and the decoy building.

Not tried in the game yet: how much sooner or later the cards of a building come, the money of a building,
**No enemy ruses here**, **Ruse cards at once**, **Ruse cards sooner or later**, **Times a battle**, and any of it with two players on two PCs.
Test your mod before you share it.
