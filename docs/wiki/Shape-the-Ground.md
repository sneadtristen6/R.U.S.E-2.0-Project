# Shape the ground

> **For:** modders · **You need:** RUSE Studio 0.7.2 and a mod · **Proven in the game:** units drive on edited
> ground and take orders there

## Open the map

1. **Maps** tab, then a map in the list.
2. Look around: the middle button turns, the right button moves, the wheel comes closer (keys: [[Map view keys|Map-View-Keys]]).
3. The column at the right has the map in layers: **Layers**, **Map**, **Terrain**, **Paint**, **Trees**, **Roads**, **Buildings**, **Cover** and **Play**, with an
   eye that hides one, and the **Bin**. A click opens a layer's tools beside it, the keys 0 to 8 do the same.

## The tools

Click **Terrain**. Hold the left button: the land grows as long as you hold it. The right button does the opposite.

| Tool | Use it for |
|---|---|
| **Hill** | a round hill, or a round hollow |
| **Plateau** | flat on top with soft shoulders, or a flat basin |
| **Peak**, **Mountain** | a sharp point; spurs and gullies running down |
| **Ridge** | a long crest: turn it the way it should run |
| **Rolling hills** | soft hills side by side, as many as you sweep |
| **River bed** | a winding bed, or a winding bank |
| **Crater** | a round hole with a rim |
| **Level** | all of it to the height where you press |
| **Slope** | an even slope: click where it starts, then where it ends |
| **Smooth** | bumps go, hills stay. The right button makes it rough |

**Size**, **Strength** and **Stops at** (how far it goes at most) stand at the bottom (keys **[ ]** and **- =**).

## Water

**Water**, in **Terrain** too, fills a hollow: click in a river bed or a crater. On open land there is nothing to fill, so dig first. The right button takes water away.
A river or a lake of the map's own is taken away by a click on it and **Delete**: [[Place buildings and trees|Place-Buildings-and-Trees]].

## Paint the ground with a texture (Studio 0.9.8.5)

**Still buggy, use at your own discretion.** Click **Paint** in the column at the right, then its brush. Pick
where the texture comes from, click one, and drag on the ground:

- **Game textures:** the ground textures of the game's own maps (grass, fields, sand, snow, rock, roads...), by
  group, with a search. They're read from your game; nothing of them goes in your mod.
- **From a map:** pick a map, click a spot on it: a 320 m square of its ground becomes your texture.
- **Your pictures:** **Add a picture…** keeps a picture of your own in your mod (`files/ground`).
- **Online (free):** Poly Haven and ambientCG textures (CC0) and US aerial photos (public domain). A click downloads
  that one picture into your mod, with its credit. Not tried yet.
- **This map:** copies this map's own ground from a spot you pick.

**Size** lays it bigger or smaller (a quarter to 16 times). With a game texture, **Game detail up close** also lays
the game's own decals of it over what you paint. Not yet seen in the game.

## Undo and start over

**Undo** (or **Ctrl+Z**) takes back the last stroke; **Start over** takes back every stroke on this map.

## See it in the game

**Test in game**, then in the game's main menu click **BATTLES** and pick that map. The message at the bottom of
the Studio says which.

> [!TIP]
> Steep cliffs look jagged: the game's ground is a mesh of triangles, and a sharp edge falls between them. Wide,
> soft shapes look best.

## If Test in game stops

- **"The test stopped on … mistake(s) in your mods":** each mistake is listed, with a button that fixes it where there is one. Fix it there and test again.
- **R.U.S.E. is still running from the last test:** close the game and test again. If you can't see it, **Troubleshoot** finds it.
- **The game closes by itself:** undo your last change and test again, to see whether that change did it.
- **An error code like `BLD-218`, or something else:** [[Error codes|Error-Codes]] and [[When something goes wrong|When-Something-Goes-Wrong]].

**Next:** [[Cover and movement|Cover-and-Movement]]

If water, a cliff or a block for every unit ends up over the map's own starting point (a player's HQ), the build warns you and goes on: the game would build that HQ wherever it finds room. Move that player's HQ, or open the ground there.
