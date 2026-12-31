# Mod Package Format: Draft Spec v0.1

Status: a working draft (2026-10-08): the format RUSE Studio 0.9.8.1 and RUSE Launcher 0.4.8.1 read and write.
Parts can still change before 1.0.

## 1. Goals

- **Readable and git-friendly:** text sources and standard asset formats, one thing per file.
- **Changes, not copies:** a mod describes what it changes, relative to names in the game, never byte offsets.
- **Composable:** many mods can be combined; conflicts are detected and reported.
- **Update-proof:** mods survive game updates, and anything that needs review is flagged.
- **Deterministic:** the same mods + the same game build produce the same result on every PC.
- **No Eugen files inside:** a package contains only the author's work and derived assets.

## 2. Package layout

```
ruse2-core/
  mod.toml                 manifest (required)
  src/                     text patches (.rndf), any folder structure
    units/marines.rndf
    balance/tanks.rndf
    studio.rndf            the Studio's changes (it rewrites this file; hand-written ones go in the others)
  text/                    localisation tables (.csv)
    units.csv
    studio.baseunite.csv   the Studio's new units' names (rewritten by the Studio; goes into the game's unit names)
  files/
    replace/<game path>    replaces an existing game file (cooked from a source format)
    add/<new path>         adds a new file (under mods/<mod id>/...)
    game/<pack>/<path>.rdelta  a game file changed whole, as a delta (the Studio's All values and files; see §7)
    game/<pack>/mods/<mod id>/<path>  a file added to a game pack (§7)
  maps/<MapId>/            map sources (see §8)
  menus.toml               where missions show in their menus (see §8)
  depots.toml              every supply depot's trucks, on every map or the ones named (see §8)
  menu_groups.toml         the group of a building's build list each unit bought from the start stands in (the
                           Studio writes it, the build reads it; see §7, groups in a build list)
  versions.toml            the mod's own units that aren't in every match, only in its battles (see §8)
  flag-types.toml          the Studio's flag types: names for some of the game's flags turned on and off, and what
                           giving each changed on its units (the build doesn't read it; the flags are in src/)
  scripts/<map>/<part>/    the game's mission scripts it changes, as the Studio saves them (see §9)
  maps/<MapId>/battle/     the own scripts of a map's battles, as the Studio saves them (see §9)
  README.md, LICENSE, CHANGELOG.md
  README*, CREDITS*, LICENSE*/LICENCE*, NOTICE*, COPYING*, AUTHORS*   the maker's own words, any text ending, go along
  docs/                    the maker's own guide and credits (text and pictures): packed as they are
```

A package is one file: the folder zipped, named `<id>-<version>.rdepot` (a plain zip inside, so it opens anywhere;
`rusemod.package`). The Studio's "Export mod…" makes it and the launcher's "Add a mod file…" installs it; a `.zip` of
the folder is accepted too. Built outputs are never part of the source package. An optional
`cache/` of cooked assets, keyed by tool version, can ship to speed up installs.

## 3. Manifest (`mod.toml`)

```toml
[mod]
id          = "ruse2-core"          # unique, lowercase, a-z 0-9 -
name        = "RUSE 2.0 Core"
version     = "0.1.0"               # semver
authors     = ["you"]
license     = "CC-BY-4.0"           # the mod content's license (author's choice)
description = "Balance, new units and tactics for RUSE 2.0."
text_prefix = "R2"                  # start of the text keys this mod creates (§6)
platform    = ">=0.1, <0.2"         # platform versions this mod works with

[game]
builds        = ["24687178"]        # Steam build ids the mod was tested on
data_revision = "190852"
fingerprint   = "K7Q2-M9XD"         # this mod alone on that build (§12); Export mod… writes these three lines

[made_with]                         # the tool that made it: Export mod… writes it; the mod list shows it
tool    = "RUSE Studio"
version = "0.9.8"
page    = "https://github.com/sneadtristen6/R.U.S.E-2.0-Project"
format  = 1                         # the mod format its files are in (rusemod.modformat); none means 0. The Studio
                                    # writes it on a new mod and when it opens or updates one; one a newer Studio
                                    # saved isn't opened without a yes, and Update this mod brings an older one up
                                    # to date, a zip of the whole mod kept first

[dependencies]                      # hard dependencies: id = version range
# "ruse2-assets" = "^0.3"

[optional]                          # load before this mod if present, no error if missing
# "better-ai" = "*"

[load]
after  = []                         # extra ordering hints
before = []

[conflicts]                         # mods that must not be combined with this one
# "some-other-overhaul" = "*"

[edited_from]                       # an edit of someone else's mod: what it was copied from (the Studio writes it)
# id      = "r-u-s-e-field-manual-v1"
# name    = "R.U.S.E. Field Manual"
# version = "1.0.0"
# authors = ["nickgit"]
```

`affects_gameplay` is **computed** by the builder (§10) and never declared by hand.

**Editing an installed mod.** The Studio's "Edit an installed mod…" opens any mod in the Launcher's library. A mod
this Studio made opens its own project. Anyone else's is first copied into the Studio as a mod of its own: a name the
modder gives it and an id made from that name, with `[edited_from]` saying what it came from. An edit never carries
the original's name or id: Export refuses it, and so does the Launcher when the file is added (`rusemod.package.
edit_problem`), so an update of the original can't wipe the edit and two different mods never share one name.

An older `.rmod` mod (§13) opens the same way, and its copy is converted (`rusemod.rmodconvert`): every value change
the Studio can show becomes a Studio change in `src/studio.rndf`, and the rest stays in the mod's RUSE Depot lines,
shortened: new objects, deletions, whole files, texts, map layers, and values the Studio can't spell yet. No old mod
file is written. The build applies those lines first and the mod's own changes on top (§10), so the copy plays as
the original did. Checked on five of the listed mods: the converted copy builds the
same unit data, value for value.

## 4. Addressing game objects

| Form | Example | Meaning |
|---|---|---|
| Export path | `$/GFX/Everything/Descriptor_Unit_M4_Sherman` | a named object, by the game's own names |
| Sub-object | `…Descriptor_Unit_M4_Sherman:WeaponManager.Turrets[0]` | a path from the nearest named owner: `.property`, `[index]` |
| Selector | `…:Turrets[class=TTurretTwoAxisDescriptor]`, `…:Weapons[Ammunition=$/GFX/…/Ammo_75mm]` | matches list items by class or a property value. More robust than an index across game updates |
| Map key | `…:SomeMap{'key'}` | an entry of an NDF map (planned) |
| Map entry | `…:GfxDescriptor.SousElements[39].v.BinderEffets[0].v` | an entry of an NDF map by its place: `[i].k` is its key, `[i].v` its value (the game index names map parts this way). A key or value can be set, not deleted. The Studio uses it to give a weapon another unit's shot |
| Mod-local | `~/Descriptor_Unit_R2_US_Marines` | an object declared in this mod |
| Found by a property | `@TAmmunition[AmmunitionId=1120]`, `@[ClassNameForDebug='Unit_M4_Sherman']` | the one object of that class (or of any class, `@[…]`) whose property has that value, named or an unnamed part of another object; an error unless exactly one matches. Works wherever an object is named: patch targets, clone sources, references. `:path` reaches a part of it. This is how older `.rmod` mods find things (§13) |
| Every match | `patch every TAmmunition [AmmunitionId=1120]` | every object of the class whose property has that value; at least one, or an error |

A reference to a part of a game object (`Ammunition = $/…/Descriptor_Unit_M4_Sherman:Weapons[0].Ammunition`, or
`@[ClassNameForDebug='Unit_Hotchkiss_H_39']:SoundMotorDescriptor`) makes that part a shared object: it keeps its
place in its file and gets a name of its own (`<file>#<index>`), and from then on a patch that reaches it through its
owner has to say `own` or `shared` (§10.5). Parts of objects a mod made can't be referred to that way yet.

New objects are created in the same NDF file as the object they are cloned from, unless `in "<ndf file>"` is given.
Names must be unique. Convention: include a short mod prefix (`Descriptor_Unit_R2_…`).

Mods can only instantiate classes the engine already knows. New behaviour comes from combining existing
classes or from scripts; truly new mechanics would take more than data, which is outside this project.

## 5. Text patches (`.rndf`)

The syntax is close to Eugen's NDF text (WARNO/Steel Division 2), plus patch operators.

```ndf
// Change an existing unit
patch $/GFX/Everything/Descriptor_Unit_M4_Sherman
(
    ProductionPrice = [30, 30, 30, 30, 30]   // set
    VitesseLineaire *= 1.10                   // multiply (element-wise on numeric lists)
    SeuilMort += 100                          // add
    delete SeuilPinned                        // remove property -> engine default
)

// New unit: deep-copies the objects owned only by the source; shared objects stay shared
Descriptor_Unit_R2_US_Marines is clone $/GFX/Everything/Descriptor_Unit_US_Rangers
(
    Name            = loc('r2.unit.us_marines.name')
    ProductionPrice = [15, 15, 15, 15, 15]
    ShowInMenu      = [1, 1, 1, 1, 1]
)

// Lists
patch $/GFX/Everything/SomeProductionList      // illustrative path
(
    Units += [~/Descriptor_Unit_R2_US_Marines]                       // append
    Units -= [$/GFX/Everything/Descriptor_Unit_Old]                  // remove matching items
    Units.insert(after=$/GFX/Everything/Descriptor_Unit_US_Rangers,
                 value=~/Descriptor_Unit_R2_US_Marines)              // positional insert
)

// Every object of a class at once, for balance passes (§10.2)
patch every TBatimentDescriptor
(
    ProductionPrice *= 0.9
)

// Something this unit shares with other units: say who the change is for (§10.5)
patch own $/GFX/Everything/Descriptor_Unit_M4_Sherman:Weapons[0].Ammunition   // `own`: only this unit
(
    Puissance += 10
)

// Found by a property, the way older .rmod mods find things (§4, §13): the one object that matches...
patch @TAmmunition[AmmunitionId=1120] ( NbTirParSalves = 40 )
// ...or every object of a class that matches
patch every TUniteAuSolDescriptor [Nationalite=1] ( SeuilMort += 10 )
// A copy of a part, and a reference to another unit's part (which makes that part shared, §4)
Ammo_R2_Rifle is clone @[ClassNameForDebug='Unit_Soldat_US_Leger']:WeaponDescriptor.TurretDescriptorList[0].MountedWeaponDescriptorList[0].Ammunition ( Puissance = 8 )
patch $/GFX/Everything/Descriptor_Unit_M4_Sherman ( SoundMotorDescriptor = @[ClassNameForDebug='Unit_Hotchkiss_H_39']:SoundMotorDescriptor )

// Replacing another mod's value on purpose: no warning (§10.4)
patch $/GFX/Everything/Descriptor_Unit_M4_Sherman
(
    override ProductionPrice = [25, 25, 25, 25, 25]
)

// Brand-new object from scratch (every property explicit)
Ammo_R2_Flamethrower is TAmmunition
(
    Puissance      = 120
    PorteeMaximale = 3000
)

delete $/GFX/Everything/Descriptor_Unit_Unwanted

// Runs after every mod's normal changes, so it reaches units other mods add too (§10.6)
final patch every TUniteAuSolDescriptor
(
    SeuilMort *= 1.1
)

// Only when another mod is in the set: a compatibility patch (§10.6)
when mod better-ai
(
    patch $/GFX/Everything/Descriptor_Unit_M4_Sherman ( ProductionPrice += 5 )   // +5 on each era's price
)
```

**Values**
- **Type follows the schema:** when you patch an existing property, the literal is converted to that property's
  type, so `ProductionTime = 10` just works. Explicit forms are spelled the way Eugen's own text NDF (WARNO) spells
  them wherever it has one: `Float2[a, b]`, `Float3[x, y, z]`, `Float4[a, b, c, d]`, `Int2[a, b]`, `RGBA[b, g, r, a]`,
  `GUID:{…}`. Ours cover the types WARNO's text doesn't tell apart: `int8() int16() uint16() uint32() int64() f64()
  str('…') wstr("…") path('…')`, and text keys `key(M_D_01)` (or `key(0x…)` for one that isn't a name).
- **A colour's four numbers are in the order R.U.S.E. stores them: blue, green, red, then how solid (0 to 255
  each)**, whatever the word `RGBA` says: the game's own player colour 1, "blue", is `RGBA[255, 66, 0, 255]`
  (seen in game, 2026-10-22). The Studio's tabs show and take colours red first and write them in this order.
- Lists are `[a, b]`, maps `MAP [ (k, v), … ]`, pairs `(a, b)`, booleans `true` / `false`.
- References are `$/…` export paths, `~/Name` for mod-local objects, and `nil`.
- `loc('key')` refers to a row in `text/*.csv` (§6).
- `export` in front of a new named object is allowed, as in WARNO; every named object a mod creates is exported anyway.
- Comments are `//`, `/* */` and `(* *)`. Files are UTF-8.

## 6. Localisation (`text/*.csv`)

Built: `src/rusemod/loc.py`, run by `ruse build`.

```csv
key,game_key,us,fr,ger,ita,spa,pol
r2.unit.us_marines.name,R2MARINE,US Marines,Marines US,US-Marines,Marines USA,Marines de EE. UU.,Piechota morska USA
```

- **The file name picks the game's text table:** `text/baseunite.csv` goes into the unit names (`baseunite`, in every
  language). A table the game doesn't have is an error. A file called `<anything>.<table>.csv` goes into that table
  too (`text/studio.baseunite.csv` is the Studio's, which it rewrites; a mod's hand-written `text/baseunite.csv` stays
  its own).
- **Using a text:** `NameInMenuToken = loc('r2.unit.us_marines.name')` in a `.rndf` file becomes that row's game key.
  A `loc()` that no mod in the set defines is an error.
- **Where it goes:** into the modded copy's texts, in every language. Texts are cosmetic: they don't change the
  fingerprint (§10.8). The `dev` language gets the `us` text.

- **Language columns** use the game's own language folders: `us fr ger ita spa pol cz ru jpn sc`
  (confirmed on the game). The usual codes are accepted too:
  `en de it es pl cs ja zh`. Missing cells fall back to `us`.
- **Text keys are readable names.** The game's keys pack a name of up to 10 characters (0-9, A-Z, _, a-z) into a
  number. Each row gets one: the `game_key` column sets it (`R2MARINE`), or when it's
  empty, the builder makes one from the manifest's `text_prefix` plus a number, assigned in sorted `key` order so it's
  the same on every PC (`R2000001`, `R2000002`, …). A key the game or another mod in the set already uses is an error
  that names both.
- Existing game texts can be overridden by name, `game:M_D_01`, or by number, `game:0x…`, for a key that isn't a name.
- The Studio keeps the game texts it changes (All values and files' "Change the words…", a town's name on the Maps tab)
  in `text/studio-words.<table>.csv`, a `game:<key>` row each with every language written: a missing cell would give
  that language the English words.

## 7. Assets

| Kind | Source format | Notes |
|---|---|---|
| Texture | PNG | a repaint of a game picture (below) |
| Model | glTF 2.0 (+ textures) | a new unit's own model (below) |
| Sound | WAV | a new song or sound in place of the game's (below) |

- `files/replace/<game path>.png` repaints an existing picture: the Studio's **Open in Blender** and
  `ruse export-model` write the pictures with their paths, so a repaint goes back where it came from.
- **Built for textures (2026-10-03, `rusemod.unitlook`; seen in the game):** the picture is the texture's own size
  (what `ruse export-model` and the Studio's Open in Blender write). Its alpha channel is never used: the texture keeps
  the game's alpha (on vehicles the player's side colour and shine) unless a grey picture of the same name ending in
  `.alpha.png` instead of `.png` is there too.
  Only the parts that were painted change; the rest stay the game's, byte for byte. A later mod's picture wins over
  an earlier one's. A repaint changes every unit drawn with that texture (one picture can serve a nation's whole
  infantry).
- **A unit's card** (its picture in the build menu, the unit's `TextureForInterface`) is replaced the same way, at the
  card's own size (360 x 184 for most units), everywhere the build menu shows it. Seen in the game.
- **A new unit's own card:** a copied unit starts with its source's card, so the two look alike in the build menu.
  `files/cards/<the new unit's name>.png` (`files/cards/Descriptor_Unit_R2_M4_Sherman_Tall.png`), the source's card's
  size, gives it a card of its own: the build points the new unit's `TextureForInterface` at a card of its own and
  adds it wherever the build menu shows the source's. The source's card is left as it is. A picture there for a unit
  no mod in the set makes is an error. The Studio writes it there when the card is made on a new unit's page, and
  removes it with the unit. Seen in the game.
- **A new unit's own model:** `files/models/<the new unit's name>.glb` (`files/models/Descriptor_Unit_R2_M1_Abrams.glb`)
  gives a copied unit a model of its own. The build points its model part (`GfxDescriptor.MeshDescriptor.FileName`) at
  a new model of its own, following the source's bones: the parts in the node called `chassis` move with the hull,
  those in `tourelle_01` turn with the turret. Each picture in the .glb becomes a texture of its own. The file is what
  `ruse import-model` (or the Studio's *Import model*) writes from a .3ds or
  .glb from any 3D tool: fitted to the source unit (its length, its ground, and its turret's turning point), in the axes
  `ruse export-model` writes, so it opens in Blender and can be changed there and saved over (keep the node names). The
  Studio's *Import model* lines the hull up on the source's hull middle instead of the turrets; the file's report then
  says where its turret is (`own_turret`, x and y in the game's model units), and the build gives the new model its own
  copy of the source's skeleton with the turret and what hangs from it moved there, in every skeleton pack holding the
  source's. Seen in the game (T63: a Sherman on a Semovente copy). A file without `own_turret` shares the source's
  skeleton, as before. *Move it* in the Studio, or `ruse import-model --move FORWARD RIGHT UP`, moves the fitted model
  that far in the game's units; the file's report says so (`moved`, `[forward, right, up]`) and `own_turret` is where the
  turret is after the move, the turret's bones also going up by the third number. A plane's file can say where its own propellers are (`own_propellers` in its report, each
  `[number, x, y, z]`): the build puts that propeller's two bones there in the model's own skeleton (`helice_ls_<number>`
  with the blades, `helice_hs_<number>` with the flat disc, adding the bones of a number the source hasn't got) and lists
  any number the unit doesn't in its `ListeHelice`, a copy of the list's first entry. Seen in the game (T64, T65).
  The source's wreck stays its own. A model there for a unit no mod in the set makes is an error. Seen in the game (the
  M1 Abrams, Studio 0.9.6).
- **A squad's soldiers by kind:** a model rigged to a soldier's bones takes the place of the game models its report
  names (`like`, and `also`). The Studio's *Import model* writes the riflemen's model alone there since 2026-11-11, so a
  squad whose heavy-weapon soldier the game draws with a model of his own (19 of the game's squads: the US rifle squad's
  bazooka man) keeps him as the unit it copies has him: a copy of a unit stays a copy of it.
  `files/models/<the unit's name>@<kind>.glb` gives one kind of its soldiers a model of his own: `@bazooka`, his figure
  being `GfxDescriptorBazooka` (`@fusilier` for `GfxDescriptorFusilier`); it must be rigged (else an error), and it
  takes the place of the game model its `like` names, written as `<the copied model's folder>\<the unit's
  name>__<kind>lod0`. The unit's main file then draws none of the models a kind's file claims; a main file whose models
  are all claimed draws nothing (a warning). The squad's other figures follow the model they draw: its fallen figure and
  its far-zoom figure (`GfxDescriptorIcone`'s) each draw one of the two (the US rifle squad's far-zoom figure draws its
  bazooka man's), and a third model no kind draws goes with the main file. A file made by an older Studio names every
  soldier model in `also` and builds as before. Not seen in the game yet.
- **A unit's own copy of its models:** `files/models/<the unit's name>.copy.toml` gives a unit its own copy of the
  models it draws: the same meshes, bones and moving parts, with textures of their own (named in the source texture's
  group, `TSCCombCS_<unit>_CombinedDSCTexture01`), so painting it changes that unit only. `of = ["<model>", ...]` lists
  the models (as the packs name them, `ww2\\res3d\\...\\x.ase2ndfbin`); every model part of the unit that names one of
  them (under its `GfxDescriptor*` links) names the copy instead, and a part it shares with other units is copied into
  it first, so they keep the game's. One model is copied as `<folder>\<unit>lod0`, several as
  `<folder>\<unit>_<model>lod0`, sharing the copied textures. A new unit's or one of the game's units'
  (`Descriptor_Unit_Soldat_US_Lourd.copy.toml`). Its paint is in `files/models/<the unit's name>/`, laid out as
  `files/replace/` (named for the source's textures). The Studio writes both: *Give it its own copy of the model* (a
  new vehicle) or *Custom uniform* (a squad: its soldiers, its bazooka man and its token's figure), then *Open in
  Blender* and *Bring back*. A unit can't have a copy and an imported `.glb` both: the build stops on that, and the
  Studio's *Import model* on a unit with a copy takes the `.copy.toml` out (its paint folder stays, for a copy made
  again). A file naming no model (the first ones) copies the model its `GfxDescriptor` draws.
- **A map asset of its own** (a rock or cliff, a prop, a bush or plant, a tree): `files/assets/<name>/asset.toml`
  beside its model (.glb, .gltf with its files beside it, or .3ds) becomes the scenery type `TypeWarrior/R2_<name>`
  (`<name>` its folder's name in letters and digits: `rock_face_01` is `R2_RockFace01`), placed like any type in a
  map's `scenery.toml`:

  ```toml
  kind    = "rock"            # rock, prop, plant or tree
  model   = "rock_face_01_2k.gltf"
  size    = 1.0               # times the model's own size, 0.01 to 100 (1: as modelled, a metre a metre)
  source  = "polyhaven.com"   # optional, kept for the credits: source, author, licence
  # optional:
  medium  = "rock_face_01_2k_medium.glb"   # its own middle and far versions (below)
  far     = "rock_face_01_2k_far.glb"
  two_sided = true            # every triangle also facing the other way: a scan with no back (a rock face) seen
                              # from behind too (twice its triangles)
  solid   = true              # units go around it where it's placed (below)
  ```

  Like the game's own small rocks, props and trees, units drive through a placed asset and knock it over: the rock
  and the prop types it copies have no broken look, so they vanish; the tree falls to the game's broken oak (seen in
  the game, 2026-10-18). With `solid = true`, every placed one becomes a `movement.toml`-style block (below) as wide
  as its model reaches from its middle, times its size and its placed size, so units go around it as around a placed
  building (`rusemod.sceneryasset.solid_blocks`); `solid = false` on a placed object leaves that one walk-through.

  The type is a copy of one of the game's of that kind (`RocherNormandie_01`, `TasPlanchesBois`,
  `BuissonSec03_France`, `Chene_01`) with the model ours; the model goes into every model pack holding that type's
  model, so it loads wherever that one does, at full detail up close (no size cap). A tree is its leaves (the
  see-through materials: glTF's `alphaMode` MASK or BLEND, the mask in the picture's alpha, or a
  `<name>_alpha_<size>.png` beside a `<name>_diff_<size>` picture as Poly Haven's come) and its wood (the rest). Each
  picture (PNG or TGA; at most 2048 a side) becomes a texture of its own in the game model's picture group.

  Further out it is drawn lighter, as the game's buildings are: by its **middle** and **far** versions (the game draws
  scenery in rings: close to 77 m, middle to 385 m, far beyond), 3D models all (a tree or bush too, not the flat
  picture the game draws its own of: of ours it showed only the trunk).
  Each placed one asks to be drawn at its type's rings, far included. The versions are the asset's own when its
  asset.toml names them
  (`medium = "rock_medium.glb"`, `far = "rock_far.glb"`: model files in its folder, sharing its pictures material by
  material); otherwise the build makes them from the model, each off by at most a pixel where its ring starts, so a
  big cliff keeps more than a small stone; see-through leaves are thinned, each kept leaf grown so the foliage covers
  what it did. Made ones can be saved beside the model (`<model>_medium.glb`, `<model>_far.glb`, named in asset.toml)
  to look at and change in Blender. Seen in the game (2026-10-17): with every model full at every distance, 8 fps;
  with the versions, loading at once and 150-200+ fps.

  The Studio makes all of this: the Maps tab's **Import model…** (in the Props and Trees lists) takes a model file,
  saves it as `files/assets/<name>/<name>.glb` with every picture inside it (a JPG turned into PNG), writes its
  asset.toml (kind, size, solid, two_sided, and source, author and licence: a model taken from others must be CC0 or
  CC-BY) and saves its middle and far versions beside it. The model then shows first in its list, marked as yours,
  drawn in 3D, and is placed like the map's own types; *Your model…* changes its size (a slider, 0.1 to 10 times, its
  size in the game in metres beside it; letting go saves it and the map shows it), whether it's solid, and its
  credit, replaces its file, or removes it (its folder to the Recycle Bin, and where it's placed, those too once
  asked).
- **A new building's look of its own:** a building's look is a layout of pieces the game puts down where it's built
  (a main hall, hangars, trucks, walls, ground stickers, and the markers for its construction and damage effects),
  named twice in its `GfxDescriptor`. `files/buildings/<the new building's name>/building.toml` beside its model makes
  one piece of the copied look the mod's own model:

  ```toml
  piece = "Prototype_building"   # the piece of the copied look the model takes the place of (its scenery type)
  model = "Descriptor_Building_R2_Foundry.glb"
  size  = 1.0                    # times that piece's size (its longer side on the ground), 0.01 to 100
  # optional, as a map asset's: medium, far (its own versions), two_sided, source, author, licence
  ```

  The build copies the building's look under the building's own name (`R2_<its name without Descriptor_>`) with
  every placing of that piece given a scenery type of our own (a copy of the piece's type: its close, middle and far
  models ours, its destroyed state the piece's), stands our model where the piece's stands, sized to it (its +x side
  faces the gate units come out of), and points the building's two look names at the copy; the building it copies
  keeps its own look. The model goes into the packs holding the piece's (a nation's base-building pack: loaded when
  that nation plays). A look the game's file doesn't have is refused (the game would stop with an error). The
  Studio's building page (Units tab) lists the copied look's pieces biggest first (for a factory or a headquarters the
  first is its main building) and makes all of this with *Import model…*; its *picture in the build menu* is a
  building's card, as a unit's (`files/cards/<name>.png` for a new one, `files/replace/` for the game's).
- **A new building's look, made of the game's pieces:** `files/buildings/<the new building's name>/layout.toml` puts
  pieces of the game's looks together into a look of the building's own (no model of the mod's needed; not beside a
  `building.toml`). Metres and degrees from where the building stands; +x is the side the game turns to the road.

  ```toml
  look     = "US_Batiment_Administratif"   # its markers (effects, the selection box) come from this look
  center   = [-11.4, -1.2]                 # where those markers go (left out: [0, 0])
  clearing = true                          # take its clearing zone along, or trees grow among the pieces
  # clearing = [[-30, -18], [18, -18], [18, 18], [-30, 18]]   # or an outline of your own: 3 or more corners
  select   = 2.3                           # the selection box's size (left out: as the look has it)
  sources  = ["US_Batiment_Administratif", "US_Tank_Factory"]   # the looks pieces are taken from

  [[part]]                                 # a region of a look, moved as it is (here the yard's dirt)
  look   = "US_Batiment_Administratif"
  region = [-60.0, -40.0, 40.0, 40.0]
  move   = [0.0, 0.4]
  only   = ["Champs_terre_base"]           # left out: everything in the region

  [[add]]                                  # one piece
  type = "Maintenance_Hangar_simple_ferme"
  at   = [-29.6, -8.8, 90.0]               # x, y, turn
  size = 0.5                               # times the piece's own model (left out: as the source places it)
  up   = 0.0                               # metres above the ground (left out: as the source places it)
  ```

  **Take only pieces the nation loads.** Each nation's buildings have their own models, loaded only when that nation
  plays (`gen_5\pack\basebuilding\<nation>.spk`); crates, barrels, wire and the like are shared. A piece from another
  nation's pack is left out of the match without a word, even when a building of this nation lists it (the UK's list
  the US's radio mast). `building_models.py` leaves such pieces out too, and names them.

  Seen in the game (2026-12-25, the US's two buildings of Intelligence War): the look is drawn, the gate on +x meets
  the road, and with the clearing zone no trees grow inside. `private/tools/building_models.py` writes such a look as a
  3D model for Blender, on your own PC from your own game.
- **A squad's uniform:** the game's soldiers of a nation wear one picture (the US's: its GIs, Rangers and paratroopers,
  and the crews of its guns and open vehicles), so a repaint of it in `files/replace/` changes them all. The Studio
  repaints a squad only as a custom uniform (its own copy, above). Seen in the game (T48: one squad repainted in
  `files/replace/` turned every US soldier and crew blue).
- **Units from other eras (Studio 0.9.8.2):** an era unit added to a mod is an ordinary new unit (above): its values,
  its model in `files/models/`, its card, and its research link (`UpgradeRequire`) like any unit's. The mod also keeps
  `era_units.json` (which era units it has: `{era unit key: its new unit's address}`) and `CREDITS-era-units.md` (each
  model's maker, title, licence and link, as CC BY asks; keep it with the mod). Seen in the game: loading, their cards,
  research and a chain, their own models, the sizes.
- **Groups in a build list (2026-11-01; not tried in the game yet):** a building's build list shows each group as one
  row: one of the game's lines (a unit and its upgrades, e.g. the Panzer IV and the Panther), its units and research
  cards together. A new unit goes into the group of its kind in its building (its card type: an era unit's own), or a
  group of its own when the building has none of that kind. A group holds at most 6 (units and research cards, every
  battle date together) and a building at most 10 groups (so the list fits on a 1080-pixel-high screen); the Studio
  refuses one more. An upgrade stands in the group of the unit it's researched from; where each unit bought from the
  start stands is in `menu_groups.toml`:
  ```toml
  [groups]
  "$/GFX/Everything/Descriptor_Unit_Leopard_2" = "$/GFX/Everything/Descriptor_Unit_Tiger"   # in the Tiger's group
  "$/GFX/Everything/Descriptor_Unit_C_17" = "$/GFX/Everything/Descriptor_Unit_C_17"         # a group of its own
  ```
  A unit not in the file stands in the group of the unit it was copied from (mods made before the file). With
  several mods, a later mod's line wins. A mod over the limits is still built, with a warning naming the group or
  the building.
- **The Studio's unit page** shows the unit's 3D model, turning, with the mod's paint on it (a .glb made once per game
  build in the Studio's cache). A dashed frame on it marks the card: *Use this view as the card* saves what's inside
  it, over a backdrop like the game's cards, as the mod's card; *Game's card* removes it. Under it, *Open in Blender* writes the unit's models and pictures to a work folder
  outside the mod and opens Blender with them in its Texture Paint workspace, each texture linked to its picture;
  *Bring back* asks that Blender to save the paint (it also saves on Ctrl+S, on its "Save paint" button and every
  10 seconds) and copies the pictures painted since into the mod's `files/replace`. The game's models never go into
  a mod.
- **Songs and sounds (2026-10-07, `rusemod.sound`; heard in the game: the main menu song, the songs of battle lists
  1 and 2 and a unit's voice lines, each replaced this way; the rest not tried yet):** `files/replace/<the sound's path in
  ZZ_Win.dat>.wav` plays in place of the game's sound, e.g.
  `files/replace/gen_sound/ww2/sons/atp_music/battle1.ess.wav` for the battle song "Battle 1". A 16-bit WAV, any
  length; one channel, two or six (as the game's own sounds have), at its own rate. The build makes the game's kind
  of file from it, once (the build cache keeps it), and updates what the game reads about the sound wherever the game
  keeps that. A later mod's WAV wins over an earlier one's. Any of the game's 17,462 sounds can be replaced this way
  (2026-10-21: the short effects too, guns, impacts, engines and the ruse cards; for those the build also makes the
  small loudness track the game keeps beside them, which only decides which sounds keep playing when too many play at
  once; heard in the game 2026-10-21: a ruse card's sound and a mission's lines replaced).
- **How loud each of the game's sounds plays (2026-10-21, `rusemod.sound`; heard in the game 2026-10-21: the menu
  song at 30%, a tank's sounds at 200%, guns at 0% near and as the game far away):**
  `files/sound/volume.toml` gives a sound its own volume, in percent of the game's (100 = as the game, 0 = silent, up
  to 200):

  ```toml
  [volume]
  "gen_sound/ww2/sons/sfx_ruse/sfx_tir/sfx_tir_obusap_leger_01.ess" = 150
  ```

  The build makes that sound again at its volume (above 100% the loudest parts are rounded off smoothly, so it never
  crackles), keeping its length and loop, and updates what the game reads about it. A sound the mod also replaces gets
  its volume on the mod's own sound. Every other setting the game has for the sound stays as it was (how far it's
  heard, its group, the game's own volume options): the game itself can't play a sound louder than its settings say,
  so the sound file is what changes. A later mod's volume for a sound wins.
- **RUSE Decoy (2026-10-21), the Studio's sound and animation designer**, is where all of this is done (it took the
  Music tab's place): every sound the game has by kind (weapons near and far, impacts and destruction, engines,
  surroundings, the maps' backgrounds, the interface, the ruse cards, unit voices, the HQ's and intelligence lines,
  radio, the missions' dialogue, music and jingles), each played, given a volume with a slider (or a whole kind at
  once) and replaced in a small editor: a sound file dropped or chosen (the Studio's window reads WAV, MP3, OGG and
  FLAC itself), cut with two handles, faded in and out, made louder or quieter (or as loud as the game's), heard, then
  *Use this* saves it in the mod as above, in the game sound's own format. Nothing to install. A mission's lines show
  what they say, in every language the game has, picked by mission and language: a whole campaign can be voiced
  again. Its music is the game's songs by where they play (the menus, the three lists battles play from, the end of a
  match, mission goals, the campaign chapters and Operations that name them, and the few no part of the game plays),
  with *Add a song* under each battle list. A unit's page has a **Sounds and animation** section: how many voice
  lines and engine sounds the unit has, and a button that opens RUSE Decoy on just those. A unit speaks the lines of
  its nation and kind, so a line changed there is heard from every unit that shares it; a copied unit speaks its
  source's. The same section lists the unit's animations, each opening RUSE Decoy's animation editor.
- **Animations (2026-10-21, `rusemod.baf`, `rusemod.anim`; seen in the game 2026-10-21: a clip in another's place,
  slower clips, a bone made bigger and turned):** the game's units, crews, horses and HQ figures move by animation
  clips (`.baf`, 351 of them in the `genanim_15` packs); a clip belongs to the skeleton it was made for, and one clip
  is often played by many units (the riflemen's run by all 30 kinds of infantry, every nation's). `files/anim/clips.toml`
  changes them, each named by its path in the game's packs:

  ```toml
  [clip."genanim_15/ww2/res3d/units/common/fusilier_courselod0.baf"]
  speed = 150                     # percent of the game's, 1 to 1000: the game plays a clip over its own length
  from = "genanim_15/ww2/res3d/units/common/fusilier_deroutelod0.baf"   # another clip of the same bones in its place
  [clip."genanim_15/ww2/res3d/units/common/fusilier_courselod0.baf".bone."bip01 head"]
  size = 2.5                      # the bone this many times its size all along the clip, 0.01 to 20
  turn = ["z", 30]                # and turned this many degrees about its own x, y or z
  ```

  `files/replace/<clip path>` (a `.baf` made elsewhere, or by RUSE Decoy's motion capture) takes a clip's place whole,
  and the toml's changes then apply on top of it. The build makes each clip once and writes it into every pack of the
  game that holds it (one clip can be in up to seven). RUSE Decoy's **Animations** list every clip by kind (infantry,
  gun crews, vehicles and guns, HQ figures, animals and scenery) with the names the game's models give it and how many
  units play it; *Watch and change* plays it in 3D on a model that uses it, as the mod makes it, with its speed, *Use
  instead* (only the clips of the same bones are offered) and a bone's size and turn.
- **Motion capture (2026-10-21, `rusemod.mocap`; seen in the game 2026-10-21: 100STYLE's waving as the riflemen's
  standing, every standing rifleman waving his rifle):** a real
  person's movement put on a soldiers' clip (the clips on the `bip01` skeleton: infantry, crews, drivers). The
  animation editor's **motion library** (`rusemod.motionlib`) lists 3,205 free moves by kind (walking and marching,
  running, standing still, crouching and crawling, falling, fighting and throwing, signals and gestures, jumping,
  climbing, carrying, everyday work, sitting and lying, sport, dancing, acting), searchable by what each move is (the
  sets describe them in English): the CMU database's 2,505 moves, each fetched from the internet the first time it's
  picked (most under 1 MB; the row says how big), and 100STYLE's 700 (100 walking styles, each forwards, backwards and
  sideways, walking and running, and standing still), which come as one 1.4 GB download (*Get the 100 walking
  styles*, in the background; its moves are kept, about 2.8 GB, and the download deleted). Whatever is fetched is kept
  in the platform folder (`library/motions/`) only when it is exactly the listed file (size and SHA-256), so a picked
  move opens at once the next time; a 100STYLE move opens on the stretch the set marks for its way of moving. Or,
  *Pick a motion capture file…* reads a `.bvh` of the modder's own (100STYLE's 100 walking styles and the CMU database's
  2,500 moves are free; Mixamo's, Blender's and most programs' exports work: the body's parts are found by their
  joints' usual names, and a file whose joints don't show them says which). *From* and *How long* pick the stretch
  (seconds), *Keep on the spot* holds the soldier where he stands (the game moves the unit itself), *Make it loop*
  eases the last pose into the first (ticked when the game's own clip loops). *Watch it* plays it on the soldier
  without saving; *Use it* writes it to `files/replace/<clip path>` with a sidecar beside it,
  `files/replace/<clip path minus .baf>.toml`, that keeps where it came from and its credit (filled in for 100STYLE,
  CC BY 4.0, and the CMU database; for any other file the modder writes who made it and its licence, and it can't be
  used without one):

  ```toml
  source = "Neutral_FW.bvh"
  start = 10
  length = 1.1
  in_place = true
  loop = true
  credit = "100STYLE dataset by Ian Mason, Sebastian Starke and Taku Komura (2022), CC BY 4.0, ..."
  ```

  How it is made: the file's axes turned into the game's, each body part's rest pose laid against the soldier's (a
  T-pose against arms down), every part's turn carried over frame by frame at the game's 30 a second, the hips made
  the soldier's size by the length of the legs and stood on the ground where the game's clip stands. The fingers, the
  weapons and the helper bones keep the game clip's own keys, so the rifle stays in the hand.
- **One unit's own animations (2026-11-10, `rusemod.anim`; built and checked offline, not tried in the game yet as the
  build makes them):** a clip changed in `clips.toml` or `files/replace` changes every unit that plays it.
  `files/anim/units.toml` gives one unit clips of its own instead, every other unit playing the clips as before. A new
  unit's or one of the game's units, named as the game's data names it:

  ```toml
  # a game clip changed for this unit alone: the same keys as clips.toml, and `file`, a whole clip of the unit's own in
  # its place (a path in the unit's folder, below)
  [unit.Descriptor_Unit_Generic_Horse.clip."genanim_15/ww2/res3d/units/common/fusilier_standlod0.baf"]
  speed = 150
  file = "genanim_15/ww2/res3d/units/common/fusilier_standlod0.baf"
  [unit.Descriptor_Unit_Generic_Horse.clip."genanim_15/ww2/res3d/units/common/fusilier_standlod0.baf".bone."bip01 head"]
  size = 2.5

  # an action (the name the unit's figures list a clip by: t_stand, b_course, idle1...) given a clip made elsewhere:
  # every figure of the unit that lists the action...
  [unit.Descriptor_Unit_Generic_Horse.action]
  b_stand = "horse_stand.baf"
  # ...or one figure, by its path from the unit (this wins over the table above)
  [unit.Descriptor_Unit_Generic_Horse.figure."GfxDescriptorBazooka".action]
  t_tir = "rider_bazooka_fire.baf"
  ```

  The clip files are in `files/anim/own/<the unit's name>/`. The build makes each of the unit's clips once (a clip
  changed for it starts from the game's clip, not from what `clips.toml` makes of it) and adds it to ZZ_Win.dat as a file
  of its own under a new name, beside the soldiers' clips: `genanim_15\ww2\res3d\units\common\own_<the unit's name
  without Descriptor_Unit_>_<the clip's or file's name>lod0.baf` (with `_2`, `_3`... when another clip has that name).
  The game's clips stay as they are, byte for byte. Then it points the unit's listings at it: every listing of the
  unit's figures (its `GfxDescriptor*` parts and the unnamed parts under them: a squad's soldiers, its bazooka man, its
  far-zoom figure and its fallen one, a gun's crew) that plays that game clip, or that lists that action. A part the
  unit shares with other units (every soldier's listings are shared by dozens of units) is copied into the unit first,
  so the others keep theirs. A clip the unit doesn't play, or an action none of its figures list, is a warning (nothing
  would play it). A unit no mod in the set makes, and the game hasn't got, is an error. A later mod's row for the same
  clip or action of a unit wins. The listing's other values (its mask, whether it loops, its events) stay as they were:
  a clip given to an action must move the bones of the model that figure draws (on 2026-11-09 a test copy stopped the
  game when a figure played a clip made for other bones); the build can't tell.
  Clips as files of their own under new names in that folder, with a unit's listings pointed at them, were seen
  playing in the game on 2026-11-09 in a test copy put together by hand; the build's way of making them is not tried
  in the game yet. An older Launcher builds such a mod without them: the unit plays the clips every unit plays.

  RUSE Decoy writes the clip tables: opened from a unit's page, the animation editor asks *Change it for*: **Only this
  unit** (its own copy of the clip, starting as the clip it plays now, as Copy this ammo starts from the ammo) or
  **Every unit that plays it** (the clip itself, `clips.toml`); its motion capture's *Use it* for one unit writes
  `files/anim/own/<the unit's name>/<the clip's path>` with its credit beside it. *Back to what every unit plays* takes
  the unit's copy out. Tools write the action tables with `rusemod.anim.add_unit_clip(mod, unit, action, clip_bytes,
  name, figure)` (and take a row out with `remove_unit_clip`); a unit deleted in the Studio takes its rows and folder
  with it.

  **A model's own animations, which one each action plays, and the ride (item 5, 2026-11-10; `rusemod.animactions`,
  `rusemod.anim`; built and checked offline, not tried in the game yet as the build makes them):** a new unit with a
  model of its own and that model's animations has them by name, the modder's picks, and how it goes on long moves:

  ```toml
  [unit.Descriptor_Unit_Generic_Horse]
  ride = "truck"                  # in its truck on long moves; without it, as itself (below)
  [unit.Descriptor_Unit_Generic_Horse.animation]   # the model's animations, in its order, each a clip file
  stand = "stand.baf"             # in files/anim/own/<the unit's name>/ (rusemod.anim.set_animations writes them)
  "Gallop fast" = "Gallop_fast.baf"
  [unit.Descriptor_Unit_Generic_Horse.plays]       # the animation picked for an action (the unit's page)
  course = "Gallop fast"          # the action as the game names it, without t_ / b_: course is t_course and b_course
  ride = "stand"                  # what it plays on long moves, as itself
  ```

  The build gives every listing of the figures that draw the unit's own model (the figures whose model part names
  `<the copied model's folder>\<the unit's name>lod0`: a squad's riflemen and the figures drawn with their model, and
  those drawing a kind's own model, `<the unit's name>__<kind>lod0`, when its file is on the same bones as the main one,
  names and parents; a kind's model on other bones plays what its figure played, and a warning says so when they're bones
  of its own) one of those animations, by one rule, the one the unit's page shows (`rusemod.animactions`): the animation
  picked for its action; else one named for it (its name, the action's, or the game's clip it played: `t_course`,
  `course`, `fusilier_course`), else one whose name says the action (stand or idle, walk, run or gallop, aim, fire or
  shoot, throw or grenade, reload, hit, die or death, flee, with back, left, right, explosion, bazooka and a number);
  else what the next action on its line plays (a walk the run, a run the walk, then the stand; a fire the aim, then the
  stand; a death of another kind the plain death, then the stand); else the model's first. A name starting `t_` or
  `b_` (after what all the model's names start with) is for that half of the body only. A row of the action tables
  above (RUSE Decoy's, a tool's) still wins for its action. A unit with animations but no model of its own in the
  build, or none of whose figures draws it, plays none of them: a warning (a clip made for one model's bones on a
  figure drawing another stopped the game on 2026-11-09).

  **The ride:** a squad goes on long moves as the truck its `TransportPourMorphe` names. A unit with a model and
  animations of its own goes as itself instead, unless `ride = "truck"`: the build makes `<the unit's name>_Ride`, a
  copy of that truck (its speed on the roads, its wreck and its far-zoom pile stay the truck's), whose look draws the
  unit's own model with no wheels, chassis or dust parts and one listing, `idle1`, playing the ride's animation on a
  loop (the `ride` pick, else the nearest: run, walk, stand), and points the unit's `TransportPourMorphe` at it. The
  owner's sixth and tenth Horse Squad copies did this by hand and played (2026-11-09). A unit that rides in no truck
  gets no ride.

  **Copies:** a unit the Studio copies (New unit, the board's copy, an era unit) takes along every row and clip file the
  unit it copies has here, so it plays the same; RUSE Decoy changes them for it alone after (the owner, 2026-11-10).

  An older Launcher that reads units.toml stops on these tables (it doesn't know them); one from before units.toml
  (0.9.8.19 and earlier) builds the mod without any of it.
- **Copies of an animation for the units and soldiers picked (2026-11-13, `rusemod.anim`; RUSE Decoy's Copy this
  animation…; built and checked offline, not tried in the game yet):** `files/anim/copies.toml` holds copies of the
  game's clips, each changed like a clip of `clips.toml` and played only by the units, or only some figures of a unit
  (its soldiers by kind: the riflemen, the bazooka man, the far-zoom figure; a gun's crewmen), ticked for it:

  ```toml
  [copy.fast_run]
  name = "Fast run"               # the modder's name for it (RUSE Decoy's list; the game never shows it)
  clip = "genanim_15/ww2/res3d/units/common/fusilier_courselod0.baf"   # the game's clip it is a copy of
  speed = 150                     # as in clips.toml: speed, from, bone; and
  file = "fast_run.baf"           # a whole clip in its place, in files/anim/copies/
  [copy.fast_run.bone."bip01 head"]
  size = 1.2
  [copy.fast_run.units]
  Descriptor_Unit_Generic_Horse = []                           # every figure of the unit that plays the clip
  Descriptor_Unit_Soldat_US_Leger = ["GfxDescriptorBazooka"]   # only these figures, by their paths from the unit
  ```

  The build makes each copy once, as a clip of its own beside the soldiers' clips
  (`own_copy_<the copy's id>_<the clip's name>lod0.baf`), and points the ticked units' listings of that clip at it, as it
  does for one unit's own (a part a unit shares with other units is copied into it first); every other unit plays the
  clip as before, and the game's clips stay as they are, byte for byte. A figure ticked for a copy of its own wins over
  its unit's tick for another copy of the same clip. What a unit has of its own still wins over a copy for the listings
  it names (an action row of `units.toml`, then its own copy of the clip), and the build says so. A figure the unit
  hasn't got, a unit that plays no such clip and a copy nothing plays are warnings; a unit ticked that no mod in the set
  makes, and the game hasn't got, is an error. A unit the Studio copies is ticked wherever the unit it copies is; a unit
  deleted in the Studio is unticked. RUSE Decoy writes the file: an animation's *Copy this animation…* (the copy starts
  as what the editor shows: from a unit's page, as that unit plays it), *Your copies* down the left, and *Who plays it*
  in a copy's editor, a tick for each unit that plays the clip and for each of its figures that do. A Launcher from
  before this builds such a mod without the copies: every unit plays the clip as before.
- **New songs (2026-10-07; heard in the game: a new song in battle lists 1 and 2):** `files/music/list1/<name>.wav` (and `list2`, `list3`) adds a
  song of the mod's own, with a name of its own, to that one of the three lists battles play from: the build makes
  the song (as above), adds it beside the game's songs with its description, and adds a new song object naming it at
  the end of the list. The name is letters, digits and `_`. RUSE Decoy's **Add a song…** under each battle list writes it
  there (the editor asks for its name); the song then shows in that list, marked New, with Change… and Remove.
- **A map's background sound (2026-10-07; not tried in the game yet):** under the battle each map plays one long
  sound over and over, made of three stereo layers played together (how loud the game plays each, and when, isn't
  known yet). Many maps share one. `maps/<map pack>/background_1.wav` (and `_2`, `_3`) puts a layer of the mod's own
  in place of that layer: a 16-bit stereo WAV at 48,000 a second, any length (a shorter one is repeated until the
  longest ends; the layers not given stay the map's). The build makes a background for that map alone from them, so
  the maps that shared the old one keep it. `maps/<map pack>/sound.toml` with `background = '<another background, as
  the Studio names it>'` starts the map from the one another map plays instead (its layers then come from that one).
  A new map gets its own the same way. The Maps tab's **Background sound…** shows the map's: what it starts from (its
  own, or the one another map plays), and its three layers, each heard and replaced in RUSE Decoy's editor; *Hear
  all three together* plays them as the build will put them together.
- **A nation given a new name and flag (2026-10-08, `rusemod.nations`; seen in the game: Italy made China, its new
  name in the lobby's nation list and its new flag beside the player's name in a match, no crash):** one of the game's
  seven nations made into another, China in Italy's place say (the game keeps seven). Its name in the lobby's nation
  list is the game text `NATION_<n>` (Japan's is `NATION_7`: `NATION_6` is the lobby's Random) and its army's name,
  where an Operation asks which army to take, `NAT_NAME_<n>` (Japan has none): changed as any game text (§6,
  `game:NATION_4`). Its flag is one small round picture (28 x 28) that every flag list of the game shows:
  `files/replace/gen/ww2/res2d/interface/flags/flag_ita.tgv.png` for Italy's, at that size. The picture's colour is
  used and the flag's round shape (its alpha) stays the game's, unless a grey `.alpha.png` beside it gives another; the
  build also changes the copy the game keeps inside a pack of its own. The Studio's **Nations** tab writes
  both, and more (the next point). Its units are changed as any units (New unit puts a copy of any unit in its build
  menus), and what they say on each unit's page (Voice, above).
- **Countries (Studio 1.0.4.0, `rusemod.countries`):** the game's seven (numbers 0 to 6) and the ones a mod adds (from 8
  on; 7 is the lobby's Random) take the same files, by the country's key: `usa germany uk france italy ussr japan`, or the
  `key` a country has in `nations.toml`.
  - `nations.toml`, beside `mod.toml`: the countries a mod adds, at most nine, each a whole copy of one of the seven:
    `[[nation]]` with `number` (from 8 on, no gap), `key`, `name` (1 to 24 letters), `from` (0 to 6) and `colour` (a name or
    `[red, green, blue]`, its flag's, or `"none"`: the flag and emblem of the country it is a copy of, as they are); and `[nation.names]`, its name in other languages (`fr = "..."`; a language left out
    shows `name`). The Studio makes `src/nations.rndf` and `text/nations.flash_txt.csv` from it. Only one mod of a set can
    add countries. Quick match and Ranked offer the seven only.
  - `files/nations/<key>.png`, 256 x 256: the country's own flag and emblem. The build makes both of the game's sizes from
    it, the flag (28 x 28: the loading screen, the plate over a headquarters, replays) and the emblem (64 x 64: the lobby and
    the end of a match), each with the game's own round shape. Of two mods with a picture for one country the later one's is
    used, and that is said. Without one, one of the seven keeps the game's, and an added country has its original's in its
    colour. The colour never changes a picture of the mod's own. An app before 1.0.4.0 doesn't know the file; for one of the seven the Studio also writes the flag to
    `files/replace` as above. Read back out of the built files; the emblem of a mod's own not seen in the game yet.
  - `files/nations/countries.toml`: what the Studio notes of the colour of a country's unit pictures (`[unit-pictures]`
    `germany = [30, 140, 40]`, or `"none"`). The pictures themselves are ordinary ones: `files/replace` for the seven's
    units, `files/cards/<unit>_N08.png` for an added country's. The build reads one thing from it: a colour is that country's
    alone, so a unit of another country that shows the same picture (a copy, a new unit made from it) keeps the game's.
  - The mod's format number is 4 with a `nations.toml`, and 5 when it also has new units made from an added country's own, a
    picture, a name in another language or no colour (`"none"`) for one: Studio and Launcher before 1.0.4.0 refuse a 5.
- **Ruses (`ruses.toml`, Studio 1.1.0.0):** a mod whose ruses have a building of its own (`[[building]]`), a card that needs one, how often a ruse
  can be laid or one of the effects new in 1.1.0.0 has the format number 6: Studio and Launcher before 1.1.0.0 refuse it and say to update.
- `files/add/mods/<mod id>/<name>.<source ext>` adds a new file, referenced from `.rndf` by its game path.
- **Any game file, whole (2026-10-08, `rusemod.gamefiles`; not tried in the game yet):** the Studio's **All values and
  files** tab (its Files part) shows every file in the game's packs; *Change it with a file of mine…* puts a file of the modder's in place of the
  game's, and *Add a file of mine to this pack…* adds a new one. The safeguards the owner asked for:
  - The game's packs are never written: the build puts the files into the modded copy only.
  - A changed file is kept in the mod as a **delta**, `files/game/<pack>/<its path in the pack>.rdelta`, never as
    the game's file: only the bytes the modder changed are in it, with a check of the game file it was made from.
    When the game's file isn't that one any more (a game update), the build stops and says so; the mod has to be
    made again from the new file.
  - Every file is checked as its kind before the game gets it, the changed file as the delta makes it as well as an
    added one: textures, PNG pictures, text tables, game data, scenarios, XML, fonts (TrueType and OpenType, one or a
    collection) and the menus made in Flash. A kind not on that list is refused (songs and sounds go through the Music
    tab, above). Changing the shaders and videos isn't offered yet. A file inside a pack inside the pack is changed the
    same way: `files/game/<pack>/<the inner pack's path>/<its path in it>.rdelta`.
  - No scripts or programs from outside: a menu's pictures (the textures beside it), layout, shapes and words can
    change, its code stays the game's (and a new menu holds none).
  - A file a mod adds goes in its own folder in the pack, `files/game/<pack>/mods/<mod id>/...`, so it never stands
    in for one of the game's.
  - At most 32 MB a file and 256 MB of game files a mod, for now. (Later, maybe: a higher limit for particular packs,
    for an overhaul.)
  - Two mods changing the same file: the lower one in the load order wins, the build says which, and the Launcher
    shows it before Play with *Use the one from <the other mod>*, which moves that mod just below (§10.4).
  - Value patches (`.rndf`) run on top of a changed game data file, the same as on the game's own.

## 8. Maps

```
maps/<map pack>/
  map.toml        # how many players; for a new map, the shipped map it copies and its name
  terrain.toml    # brush strokes on the ground
  scenery.toml    # objects placed, and areas cleared
  scenario.toml   # starting points, spawns and names moved or added
  cover.toml      # where units hide, and the AI's blocked ground
  movement.toml   # ground units can't use, or can again
  roads.toml      # new roads
  sound.toml      # the background sound it starts from (§7)
  background_<n>.wav  # a layer of its background sound of the mod's own (§7)
```

A map's files live in a folder named after the map's pack name (`TwoIslands` for Centre of Gravity,
`SuperCrossRoads4` for Blitz: the Studio's Maps tab names each map's); a mod holds only the files it needs. A mod can also make a **new map**, a copy of a
shipped one under a name of its own, which its other files then edit like any map (below), or a blank start with ground of
its own (`ground = "generated"`, below).

### A new map: `maps/<NewName>/map.toml` with `copy_of` (built: `rusemod.newmap`)

```toml
copy_of = "SuperCrossRoads4"   # the shipped map it starts from, by its pack name (this one is Blitz)
entry = "(2) Blitz"            # optional: which of its entries, by the map list's name: a BATTLES map (needed when it
                               # has several), or an Operation's or a campaign chapter's (the copy is then one too)
players = 4                    # optional: as on any map (below), for the copy
picture = "menu.png"           # optional: its own pictures in the menus, PNGs in this folder (below; any map can)
wide_picture = "menu-wide.png"
start_dots = true
ground = "generated"           # optional: its ground drawn as its own from its terrain strokes (below); "kept" (the
                               # default): the shipped map's ground, moved by the strokes

[name]                         # what the menus call it, or one name for every language: name = "Blitz Twin"
us = "Blitz Twin"              # English, which the languages left out fall back to
fr = "Blitz jumeau"            # us fr ger ita spa pol ru cz jpn sc (en de it es pl cs ja zh work too)
```

- The folder's name is the new map's pack name: a letter, then up to 39 letters, digits and `_` (`BlitzTwin`). The
  mod's other files in that folder (`terrain.toml`, `scenery.toml`, `scenario.toml`, `cover.toml`, `movement.toml`,
  `roads.toml`) edit the copy; the shipped map stays as it was.
- The build adds the copy's own map, its place in the map list and in BATTLES (after the maps of its size), its
  scenario, its cover and movement, and its name in every language: each a copy of the shipped map's, pointed at the
  copy.
- Everything else is the shipped map's, only read: its models, sounds, lighting, camera paths, menu pictures (unless
  `picture` or `wide_picture` gives its own: below) and in-mission texts. The copy plays the shipped entry's scenario
  (Blitz: `leveldesign_normal.scenario`), so its `scenario.toml` names that file; its sectors get a zone map of their
  own, so `[sectors]` can change them without changing the shipped map's.
- The ids come from the name, so every PC that builds the mod gets the same files: a multiplayer game needs the mod on
  both PCs, like any mod. The copy isn't offered in ranked games (the shipped map's ladder place stays its own).
- **An Operation or a campaign chapter:** `entry` names it (`"Challenge - 1v1 39 Blitz_2 (Anzio)"` for Anzio,
  `"M02_Tunisie_chapter1"` for Tunisia's first chapter). The copy is then a new Operation, last in OPERATIONS, or a
  new chapter, last in the campaign, with the shipped one's briefing, pictures, bonus times and population caps. Its
  mission script, cutscenes and dialog are the shipped one's until it has a mission of its own (`mission.toml`, below). It stands
  alone in a menu pack of its own: the game opens a chapter when the one before it in its pack is won, so ours is open from the
  start, and results are kept by pack and place, so they never mix with the game's. **Seen in the game:** a new Operation (Anzio
  Twin), and a new chapter with a mission of its own (2026-10-10).
- Refused, with the reason: `copy_of` a map the game hasn't got, or one BATTLES doesn't list (campaign and Operation
  maps); a name the game's map list already has, or one starting `flat_` (the game's test maps); a map with several
  BATTLES entries and no `entry`; two mods making maps of one name; `name` without `copy_of` (a shipped map's menu name
  isn't changed here).
- **The Studio makes one:** **Duplicate map** (Maps tab, under the open map's name) asks for the name, writes this
  file in the open mod (a new one is made when none is open) and copies the changes made to the map so far.
  The new map is listed right after the map it copies and opens like any map: the view reads the shipped map's files
  and shows the copy's own edits on top, which go to `maps/<NewName>/`. The folder name comes from the menu name
  ("Blitz at Dusk" → `BlitzAtDusk`, a number added when it's taken).
- **Seen in the game:** a new map is listed in BATTLES and plays its own ground (Blitz Twin
  flattened, with a hill in the middle); 101 new maps at once were all listed, the map row scrolling, and played.
  Names over about 35 characters are cut off in the menus. Copies of maps other than Blitz build but weren't tried in
  the game yet. Flattening the mountains at a map's edge left a wall along it (the outermost row of points kept its
  height); the edge now moves with the ground and the curtain hanging from it follows (built, not yet seen in the
  game).
- **Start blank:** **New map: start from scratch…** (Maps tab, before a map is open, and on the open map's panel) or
  Duplicate map's *Start from* Blank Terrain or Blank Ocean (a Battles map's copy; `rusemod.presets`; Blank Ocean's
  button warns that separate islands aren't ready for full-scale battles: a land unit ordered onto an island it can't
  reach crashes the game). The window
  says why a new map sits on a game map (the game can't load one made from nothing) and asks which one it's *Built
  on*: that map gives it its size and its player count, nothing else. It
  writes the copy's files from the shipped map's own: the whole map flat (land, or the sea over it), everything on it
  erased, its roads and bridges taken out, only the starting points kept, no sectors (`[sectors] no_sectors`: the
  modder paints them with the Sectors brush; a map made blank by Studio 0.9.8 to 0.9.8.2 has the sectors over the
  whole map instead), and its own menu pictures with `start_dots` (below). Seen in the game (both, 2026-10-05, with
  the sectors over the whole map; painted sectors since: § Sectors below). The starting points stay in its files but
  none is placed: the modder places each player's HQ (`blank`, below).
- **`blank = "terrain"`** or **`"ocean"`** (a blank start sets it; a map made blank by Studio 0.9.8 to 0.9.8.2 has
  `ground = "generated"` instead, which counts the same): the map started blank, so nothing of the copied map is on
  it. The Studio draws none of it (its objects, roads, items taken out, ground pictures), and none of its HQs until
  the modder places them (the owner, 2026-10-09: "the HQ shouldn't be there, the camera starting angle shouldn't be
  there"). Each starting point that seats a player (the map's player count, in each layout its entry offers: a team's
  players take its starting points lowest `AlliancePriority` first) counts as placed once the mod moves it
  (`[[move]]`) or adds it (`[[start]]`); its opening camera moves with it. The build stops until every one is placed,
  naming them (team, HQ); fewer players need fewer. That stop is the owner's call, not something the game asks: a
  blank map with HQs left where the copied map had them has never been tried in the game. Refused on a shipped map.
- **`built_on = "Flat_IA"`** (built: `rusemod.testmap`; the Studio's Real place import sets it, 2026-11-06): the map
  is made NEW on the game's own test map ("Tech: Flat IA Jouable") instead of being a shipped map's copy: its
  settings, scenario (two starting points, four depots, which `scenario.toml` moves and takes out), warm-up cameras,
  zone map and movement grid are the test map's own, written under the map's name and grown to its `size` (needed,
  with `blank`); `copy_of` then names the shipped map whose LOOK it takes: its decor set, its sun, haze, water and
  colour treatment, its HQ room fitted to the map (a shipped room of the map's shape, its table's top spanning the
  map, the room's camera distances scaled with it, with that map's room packs, and the look map's sky dome and room
  light (its mesh pack mounted beside the room's), the map's own end-of-load file with the game's room switch (the
  room above about 500 m of camera height, the sky dome below), and, in the build, the room camera's near plane in
  the game's scene file scaled with the smallest fitted room of the build (a half room, half the plane; one member
  of `ZZ_GladNotPatchableWin.dat`); `room = "out"` puts it out of sight, as a map bigger than any
  shipped table gets by default; `"kept"` keeps the theme's as it stands), its camera heights, and
  the map pack its own is grown from. The cloud layer is over the camera unless `clouds` names a height; the water's
  colour is the test map's generic one (`water.toml` changes it). Listed in BATTLES beside the first shipped map that
  seats as many players. Built and checked offline; not yet seen in the game.
- **`light_from = "M02_Tunisie"`** (the Studio's Map importer sets it, 2026-12-26), only with `built_on`: the shipped map whose
  sun, haze, water and colour treatment the new map takes, where that isn't `copy_of`. An imported place's scenery is all of one
  decor set, so `copy_of` names a map that loads that set, and the light comes from its own region: a place in Egypt loads
  D-Day's set under Tunisia's sun. Left out: `copy_of`'s own light, as before.
- **`free_for_all = true`** (the Studio's Map importer sets it, 2026-12-18), only with `built_on` and `players`: the
  map is listed and seated like the game's first BATTLES map of that many players that offers free-for-all, with
  every layout that map offers (8 players: teams of four, teams of two, or each alone), instead of like the test
  map's own two-player entry. Each seat of each layout needs a starting point (`scenario.toml` `[[start]]`).
  Refused on a copy and on a shipped map. Not yet seen in the game.
- **`scenery_base`, `road_network`, `house_set`, `buildings`**: files of the mod's own that a real place's prepared base brings
  (the Studio's Map importer writes them; `rusemod.placebase`). `scenery_base`
  (`files/terrain/<name>-ground.bin`): the scenery file the map's scenery starts from instead of the copied map's;
  the mod's own objects and erased areas go on top. `road_network` (`files/terrain/<name>-roads-network.bin`): the
  road network its units drive on. `house_set` (`files/terrain/<name>-houses/house-set.json`): its own houses'
  types, models and pictures. The game's own mesh packs those models go into are never in the mod: each is a patch file
  (`.rdelta`, as under `files/game/`) that only the player's own game makes whole. `buildings`
  (`files/terrain/<name>-buildings.npz`): where the game's own buildings stand in that scenery, and the streets between
  them, so units go round the houses and along the streets (`rusemod.towns`; a building you erase opens its ground). The
  last three only go with a `scenery_base`.
- **`parts = "files/terrain/<name>-parts.json"`** (built: `rusemod.mapparts`; the Studio's Map importer sets it, 2026-12-25): the
  list of the imported map's parts, each building, road, field, car park, hedge, wood, vehicle, river, ditch and pond a thing of its own with a number, its
  outline and what of the scenery and the far picture is its. Beside it lie its tables (`<name>-parts.npz`), the far picture of the
  bare land (`<name>-parts-bare.png`) and one for each crop a field can have. It only goes with a `scenery_base`, and the list is
  never edited: what a modder takes away, brings back or changes stands in `maps/<Pack>/parts.toml`:

  ```toml
  format = 1
  off = ["vehicle"]              # whole kinds that aren't on the map: building, road, car_park, field, crops, hedge, wood, tree, vehicle, river, ditch, pond, wall

  [[change]]                     # one part
  part = 3753                    # its number in the list
  kind = "field"
  at = [818.11, 1709.7]          # its spot in metres: a part is found again by it when the place is imported anew
  gone = true                    # taken away; false: kept though its kind is off
  look = "ploughed"              # or another crop: green, ploughed, stubble; a brought in hedge: tall, low, row; a wall: one of the list's (wall, lowwall, railing, fence, wire, white)

  [[area]]                       # a piece of the map everything is taken off (mod format 10)
  part = 2000001                 # its own number, from 2000001 up
  ring = [[2317.0, 2364.0], [3237.0, 2364.0], [3237.0, 3301.0], [2317.0, 3301.0]]       # its corners in metres, 3 to 400
  only = ["hedge", "tree"]       # these kinds alone; left out: everything

  [[change]]                     # a thing the import found and left out (the list's "found", each with the reason), put on the map
  part = 3290
  kind = "building"
  at = [1985.0, 1984.0]
  brought = true

  [[add]]                        # a thing the modder drew: a building, a field, a wood, a road, a hedge or a wall
  part = 1000001                 # its own number, from 1000001 up
  kind = "field"
  look = "stubble"               # a field's crop; `name` too, when it has one
  rings = [[[418.0, 705.0], [444.0, 710.0], [440.0, 778.0], [416.0, 770.0]]]    # its outline in metres; more of them are holes. A road, a hedge, a wall: line = [[x, y], ...]
  ```

  The build takes such a part out of the close-up scenery, lays the meadow that was under it, puts the bare land into the far
  picture, and opens its ground to units and takes its cover away. The ground's height stays as it is, but for water. Round a deleted road the roads
  it met are laid again without it, crossings and all (`rusemod.maproads`, `rusemod.roadlay`), and the units' road net loses its
  links, with what hung on it alone; a bridge the import placed goes with its road.

  An `[[area]]` takes every house and vehicle that stands in it, every field, wood, hedge, wall and road more than half of which lies in it, a river or a lake that lies in it
  whole, and every single tree and small thing. On a map of the game (`rusemod.gameparts`) the land's own goes too: the bushes, grass, kerbs and ground stickers that belong to no
  part, and the ground is laid anew from the map's commonest open ground (`rusemod.gameground`). What stays keeps the ground right beside it. A `[[change]]` with `gone = false`
  keeps one part of it. Without an area the land's own goes where it lies between things that go: the grass along the border of two deleted fields.

  On a map of the game a bridge goes with the last water it crosses when no road that stays runs over it; under a bridge that stays, the water stays within 30 m.

  A river, a ditch or a pond (from one junction to the next; the sea is no part) takes its bed and its banks along: the ground lies level between what was
  beside them, dry, with the meadow's grass on it, and units go there. The list's tables say which points of the ground's mesh (`<name>-mesh.npz`) are whose
  and how high each lies without the water. A bridge over it stays. A row whose part is no
  longer in the list does nothing, and the build says so.

  What is brought in or drawn is laid from its outline alone (`rusemod.bringin`). A building is a copy of the one on this map whose outline is
  the most like it in length and width, near ones first, its front to the nearest road; it is never stretched, and its ground is closed to units. A
  field gets rows of its crop's own piece, along its sides and in columns, and the crop's stones, and keeps off buildings, roads, car parks, woods,
  hedges, other fields and water. A road comes as the game's dirt track, and is a road for units and supply trucks too: joined to the roads it meets, cut where it
  crosses one, open through a wood and beside water, as the import's own roads are. It has no bridge: where a river or a ditch crosses it, it ends on either side. A
  stretch where units can't stand (between two houses, say) and one that touches no road are only drawn (`rusemod.roadnet.with_paths`). A wood, a hedge and a wall (`rusemod.bringgreen`): a wood is
  filled with the game's own squares of forest, the forest's floor round its trees, soldiers hide in it and vehicles stay out; a hedge is the foot of the game's own
  hedges along its line with trees like the map's own (`tall`), the foot alone (`low`) or the trees alone (`row`); a wall or fence is made of the game's own straight
  pieces from corner to corner, and units go through it, as through the game's own. Low plants and stones give way to all but a wall, trees to a building and a track. One that finds no room is left out, and the build says so.

  The place's own photo lies in the project's `photo` folder (`<name>.jpg`, and `<name>.json` with its square of the map and its credit): the Studio lays
  it over the map to trace from. No build reads it, and no exported mod holds it.
- **Every key a `map.toml` can hold**, and no other: `players`, `entry`, `copy_of`, `name`, `picture`,
  `wide_picture`, `start_dots`, `ground`, `blank`, `size`, `clouds`, `room`, `scenery_base`, `road_network`,
  `house_set`, `buildings`, `parts`, `built_on`, `free_for_all`, `light_from` (`rusemod.newmap.MAP_KEYS`; the build and the mod check read by it).
- **`ground = "generated"`** (a blank start sets it): the new map's ground is drawn as its own from its terrain
  strokes, starting from the map flattened all over, instead of the shipped map's ground being pushed about: the
  close-up and far ground on one grid cut exactly at the water, the ground units stand on the same as the ground
  drawn, and the water's look and the roads laid on the new ground. Shores come out round close up and from high up,
  with no dents in hilltops. Seen in the game (2026-10-07): buildings and tanks sit on the drawn ground. Refused on a
  shipped map (it keeps its own ground); when the strokes don't start by levelling the whole map, the build says so
  and makes the map the usual way.

### A map's pictures in the menus: `picture`, `wide_picture`, `start_dots` in `map.toml` (built: `rusemod.menupicture`)

Every map shows two pictures in the game's menus: a **big picture** (640 x 360, a view of its land or sea) and a **3D
map** (680 x 200, the map as a slab with a white dot where each player starts). A mod gives a map its own:

```toml
picture = "menu.png"           # the big picture: a PNG in the map's folder
wide_picture = "menu-wide.png" # the 3D map: a PNG there too (left out: the map keeps the one it had)
start_dots = true              # the build draws the start dots on the 3D map (needs `wide_picture`)
```

- Any PNG, any size up to 8192 a side: each is cut to its shape from its middle and scaled (see-through pixels, as
  round a 3D map, keep the edges they meet clean).
- **A new map** (`copy_of`) gets picture files of its own; the map it copies keeps its pictures. **A shipped map**
  (`map.toml` without `copy_of`) has the pictures its BATTLES entry shows replaced (or the entry `entry` names): a
  themed mod can picture every map its own way. A picture another of the map's entries shows too changes there as
  well; the build and the Studio say which.
- `start_dots`: the white dots aren't part of the picture: the build draws one on each place players start, where the
  map's starting points are once the mods' edits are in (`rusemod.menudraw`), so moving a starting point moves its
  dot. The 3D map must be drawn the way the Studio draws one: a blank map's, or one made in Blender from the Studio's
  scene. The game's own 3D maps have their dots drawn in, so `start_dots` needs `wide_picture`.
- **The Studio:** **Menu pictures…** (Maps tab, under the open map's name) shows both as the menus will, with **Pick a
  PNG…**, **Back to the game's own** and the start dots for each map, and **Make in Blender…**: Blender opens the
  map's own 3D model (its ground and water with its ground picture, or a blank map's flat sea or grass) as two scenes,
  *Big picture* and *3D map*, their cameras set like the game's; the modder changes anything, clicks *Save menu
  pictures* in Blender, then **Bring back** (the big picture framed like the game's own, start dots on). The scene is
  kept outside the mod and opens as it was left (**New scene** starts again). `rusemod.menuscene` writes it,
  `rusemod.blender_menu` builds it in Blender.
- **Seen in the game (2026-10-05):** Blank Ocean's and Blank Terrain's own pictures with the start dots the build
  drew, and a copy of D-Day with pictures made in Blender (**Make in Blender…**, **Bring back**) beside D-Day's own,
  on the Choose map screen: the big picture is the card in the middle, the 3D map the slab under the map's name. A
  shipped map's own pictures replaced (no `copy_of`) are built but not tried in the game yet.

### Where missions show in their menus: `menus.toml` (built: `rusemod.menuorder`; not tried in the game yet)

The OPERATIONS, the CAMPAIGN and BATTLES show their missions in groups by `CategoryId`, from 0 up, each under the
game's text for it (`CATCHAL_<n>`, `CATSOLO_<n>`, `CATMULT_<n>` in flash_txt: "1 vs 1", "North Africa", "2 players"…).
The game hands the menu its entries from the menu packs (globals.cpp: a TChallengePack's ChallengeList, a
TChapterPack's ChapterList, a TMultiPack's MultiList), pack by pack, each pack's list in its order, and a group shows
them in that order (the CAMPAIGN sorts a group's chapters by their pack and place in its list: the same order within a
pack). So a mission's place in its group follows its place in its pack's list. A mod gives the order of some missions
of one list, beside its `mod.toml`:

```toml
[[order]]
menu = "operation"                 # operation, campaign or battles
missions = [                       # each: its map's pack name, a /, its scenario file (any case)
    "Alpha/LevelDesign_BH.scenario",
    "TwoIslands/leveldesign_challenge.scenario",
]
```

- The build puts those missions in that order in the places they had in their list, after every other change to
  the menus (new maps' entries, player counts); an entry the order doesn't name keeps its place. Mods' orders apply
  in load order. A mission the game no longer has is left out with a note; missions of two lists are an error.
- **The Studio:** the Maps tab's **Menus, files and texts of this mission…**, *In the menus*: the menu as the game
  builds it, under its own headings, with **Move up** and **Move down** (among the missions of its group from its own
  list) and **Game's order** to take the mod's order out.

### Battles: `maps/<MapPack>/battle.toml` (built: `rusemod.battleplan`, `rusemod.battlelines`)

A battle plan belongs to one layout of a BATTLES map (the Studio's **Battle Forge**). Its sides are seats, each one of the
layout's starting points; what a side has at the start is the map's ordinary `[[spawn]]` in `scenario.toml` with `camp` = the
side's `number`. What is marked optional can be left out.

```toml
[[battle]]
file = "leveldesign_normal.scenario"

[[battle.side]]
number = 1                  # what the spawns name it by (1 to 16)
team = 1                    # the lobby's team
seat = 1                    # which of the team's starting points, in the order its players get them (1: the first)
country = "japan"           # optional: the country it plays whatever the lobby says (a country's key; nations.toml's too)
plays = "person"            # optional: person or computer. The lobby decides; the battle says so when it is otherwise
money = 500                 # optional: dollars on top of what every side starts with
orders = "hold"             # optional: what its units do when the computer plays it: attack (without the line), hold, computer
army = { speed = 120, damage = 100, armour = 70, rate = 100, sight = 110 }   # optional: its whole army in percent (25 to 400,
                            # 100 as the game has it): what it has and what it builds. armour 200: it takes half the damage
headquarters = false        # optional: it starts without one, a landing for example. It needs a unit that is there from the start (the game takes a
                            # side with no fighting unit and no building as beaten). The computer's side and Conquest have one all the same

[[battle.group]]            # optional: units with an order of their own, whoever plays their side (up to 60)
name = "west"               # the `group` of its units' [[spawn]] tables (all of one side)
do = "go"                   # go, attack, patrol, bomb, drop, hold, side
to = [[500000.0, 610000.0], [520000.0, 640000.0]]   # up to 8 places in turn, map units; hold and side have none
wait = 20                   # optional: seconds it rests at each place (0 to 600)
react = false               # optional: it drives on without fighting on the way
start = "near"              # optional: now (without the line), time (with after = seconds), near (with within = metres)
within = 400
arrive = 120                # optional: it comes that many seconds after the start, where its units are placed
parked = true               # optional: its planes start on their side's airfield, 8 on each; without room, in the air
level = ["hard"]            # optional: it is only there when the computer plays at one of these levels: easy, normal, hard
```

**What happens during the battle** (`[[battle.event]]`, up to 60): when something is so, its `[[battle.event.do]]` (up to 10)
are done in their order, once, or again with `every`.

```toml
[[battle.event]]
when = "place"              # time, place, hold, lost, hq, captured
after = 60                  # time: so many seconds after the start. The others: not before that (optional there)
every = 60                  # optional: again and again, so many seconds later
wait = 30                   # optional, not with time: what it does comes so many seconds after it happened (0 to 3600)
at = [500000.0, 610000.0]   # place, hold: where (map units) ...
within = 150                # ... and how many metres round it (10 to 5000)
side = 1                    # place: whose units (without it, anybody's). hold: who has it to itself. hq: whose. captured: who took it
seconds = 60                # hold: for so long without a break (3 to 3600)
group = "west"              # lost: the group that is gone to the last man
area = "cahir"              # captured: a sector that can be taken (below)
level = ["hard"]            # optional: only at these levels of the computer

[[battle.event.do]]
do = "message"              # message, money, bring, send, goal, reached, win
text = "They come!"         # message, goal: what it says, one line of up to 240 letters
side = 2                    # message, money, goal: whom; without it, everybody
unit = "Unit_Tiger"         # message, optional: this unit's picture and name beside it (a class name, below)
voice = "01vCAM_n1"         # message, optional: one of the game's own spoken lines by its key; each player hears it in the game's language
goal = "bridge"             # goal, reached: the goal's name. It stands in the Escape menu until it is reached
amount = 500                # money: dollars
group = "reserve"           # bring: a group that isn't there until now. send: a group that starts its order now
team = 1                    # win: the lobby's team that has won; the match is over
```

- `place`: a unit of the side is there. `hold`: units of the side or its allies stand there and no enemy does, for that long
  without a break. `hq`: the side's last headquarters fell. `lost`: a group that is still to come isn't lost.
- A group that an event `bring`s isn't there before; one it `send`s stands and waits for it.
- An event may only name a side, a group's name, a goal and a sector this battle has.

**Sectors that can be taken**, as Conquest's points are (up to 20; the sectors themselves are the map's, `scenario.toml`):

```toml
[[battle.capture]]
name = "cahir"              # events ask for it by this name
text = "Cahir"              # what players read when it changes hands (up to 40 letters)
at = [500000.0, 610000.0]   # a spot in the sector
seconds = 30                # how long one unit needs to take it from nobody (3 to 600)
side = 2                    # optional: who has it at the start; without it, nobody
```

The team with the most fighting units in it pushes it: another team's down to nobody's first, then up to its own, up to three
times as fast with three units more. As many of two teams: nothing moves. Nobody there: it goes back to who has it. What a side has from the
start was never taken, so `captured` only happens once somebody takes it.

**A battle with a line of its own in the lobby**, right under its map. The map's own line stays as it is. It shares the map's pack
(the ground, the scenery); only the small files a line names are made again.

```toml
[[battle]]
file = "battle_tipperary.scenario"      # battle_<id>.scenario, a layout the game hasn't got ...
base = "leveldesign_normal.scenario"    # ... made as a copy of this one of the map's
name = { us = "Road to Tipperary", fr = "La route de Tipperary" }   # what the lobby calls it, up to 60 letters
modes = ["1939", "totalwar"]            # optional: War modes with a version of their own (any plan may say it)
script = "tipperary.py"                 # optional: its own script (§9)
conquest = true                         # optional: whether Conquest is played on it. A battle with a line of its own stays out of it without this (below)
picture = "battle_tipperary.png"        # optional: the big picture the lobby shows for it, a PNG beside this file (as a map's `picture`,
                                        # above). Without it, the map's. The 3D map with the starting points is always the map's
```

Rows of `scenario.toml`, `items.toml` and `places.toml` name the battle's own layout (`battle_tipperary.scenario`), as they name one of
the game's. A battle's name stands once in the lobby.

**A War mode's own version** (`1945`, `1942`, `1939`, `totalwar`, `nuclear`, `conquest`) stands under the battle's name with the mode's
word behind it: `battle_tipperary__1939.scenario`. Everything that names that layout is that version's, in every file, and its
`[[battle]]` table has no `base`, `name`, `modes`, `script` or `picture` of its own. It is whole: nothing is worked out from the general battle by the
build (the Studio carries a change of the general one into the versions that still have the thing as it was). In the game the host's
War mode picks it; a mode without a version plays the general one.

**A setup of its own for a size** (`1v1`, `2v2`, `3v3`, `4v4`, `2v2v2`, `ffa`: free for all) is written the same way: the word among the battle's `modes`, and a
table and rows under the battle's name with it behind (`battle_tipperary__2v2.scenario`). It counts when exactly that many play: two teams alike, three teams of two,
or everybody for themselves; with anybody missing, the battle as it is for every size counts. It has its own sides, units, groups, events, money and own units, and its
`[[move]]` of a `StartingPoint` puts that side's headquarters elsewhere. The map itself (depots, sectors, names) is the battle's for every size, and so is its script. A War
mode with a version of its own keeps that for every size.

**Own units in a side's factories** (up to 40 for a side; which units those are: `versions.toml`, below):

```toml
[[battle.version]]
side = 1
unit = "Unit_Tiger_slow"    # the class name of a unit of the mod's own
instead = "Unit_Tiger"      # optional: it takes the place of this one, for this side in this battle only. Without it, both can be built
```

A unit's class name is the game's own for it (its `ClassNameForDebug`), for nearly every unit its address without `Descriptor_`:
`$/GFX/Everything/Descriptor_Unit_M4_Sherman` is `Unit_M4_Sherman`. A new unit's is made the same way.

What the build and the game do with it:

- A computer side's units with a weapon attack by themselves from the start: in groups, to the nearest enemy their side sees or
  else the nearest enemy headquarters, and they fight what they see on the way. `hold`: they stay where they stand and shoot at
  what comes. `computer`: the game's own computer has them; on Easy it starts no attack in the first five minutes.
- A saved battle goes on when it is opened again: each group gets a new order two seconds later (the build puts the script behind
  the game's own one for saved battles, `loadgame`, too). A replay plays the battle anew from its start.
- **A group with an order** does what its line says, and nothing else commands it. `go`: there, and stay. `attack`: what its side
  sees within 500 m of the last place, buildings only within 150 m of it. `patrol`: from place to place, back to where it stood, and round again. `bomb`: bombers
  unload on the last place, up to four times. `drop`: paratroop planes let their squads down at the first place, and the squads go
  on to the others. `hold`: it stays. `side`: what its side does, for a group that comes later or isn't there at every level. A
  person's group gets its order once and is theirs from then on. `near`: when its side sees an enemy unit that close to one of its own.
- **Planes** start in the air over their place, at the game's height for them, or on an airfield (`parked`). Fighters and scouts
  circle where they are sent; a scout is never told to attack. Without an airfield of its side a plane gets no new bombs.
- The game leaves a side's spawns out of a BATTLES match without a word (below), so the build takes a plan's spawns out of
  the map's file and gives them to a game script of ours, which makes them right after the headquarters stand. A depot
  (`DalleBatimentDepot`) of a side comes with the side's supply depot on it. A seat nobody sits in gets nothing.
- A spawn whose `camp` no plan's side has stays refused, as before. A side has at most 200 units and buildings.
- The countries a plan sets and the units it brings have their models loaded in every match, a set country's buildings too, whichever country
  the lobby has.
- Conquest plays a layout of its own on its maps. A battle's units, orders and events are in it. Without points of its own (`conquest/<its layout>.toml`) it
  plays the map's, and its sectors that can be taken are points beside them: a point of the map's under one goes, and as many as would be more than
  seven. What the plan builds stays, wherever it stands. A battle with a line of its own stays out of Conquest, unless its table has
  `conquest = true` or it has a version for `conquest`: in that War mode it plays as in 1945, its story whole, and the game says so. `conquest = false` does that
  for a plan on a map's own line. (The lobby's list of War modes is one for all maps.)
- A mod with a plan has mod format 7. One whose plans use what Battle Forge brought (a line of its own, versions, events, sectors
  that can be taken, own units, an army in percent, a level, a script) has mod format 9. An app that doesn't know the number says it needs a newer one.
- A base needs room for all of it (the circle in its `BatimentPaths`' `Radius`, 73 m for an Armor Base): the Studio puts it to the
  nearest place with room, and says when one is moved to where there is none. The build doesn't look.
- Seen in the game (2026-12-25): the units and the base of both sides, a computer side's units attacking, a saved battle opened
  again, a side's country against the lobby's, gun nests, groups that go, attack, patrol, rest at a place and come later, planes
  made in the air and parked, bombs on a place, a paratroop drop. Not seen yet: `start = "near"`, `react = false`, a saved
  battle with planes in it, and all that came with mod format 9.

### Units that aren't in every match: `versions.toml` (built: `rusemod.versions`; not seen in the game yet)

A new unit (§10.5) is in its factory in every match, unless the mod's `versions.toml`, beside its `mod.toml`, says otherwise. The Studio
writes it (**Make my own version**):

```toml
[[unit]]
class = "Unit_Tiger_slow"     # the new unit's class name
of = "Unit_Tiger"             # the unit it is a version of
where = "battle"              # battle: only in battles that name it for a side ([[battle.version]], above)
                              # battles: in every battle of this mod, for every side of its country
instead = true                # battles only: it takes the place of `of` there; without it, it stands beside it
```

- The unit keeps the original's place in the build lists and its research; only who sees it changes. A unit on this list is hidden for
  every side as its build list is made, missions too, and a battle opens it again for the sides that have it.
- A battle that names a unit of `battles` itself has it for those sides alone; the others have it as this line says.
- One that stands on the map from the start, or comes with a group, is there whatever its line says.
- A line whose unit the mod doesn't make any more stops the build, with the unit's name.
- The original can be any unit of the game's or of an added nation's; the mod's changes to the copy are in `src/`, as every new unit's are.

### Conquest on a map: `maps/<MapPack>/conquest/<layout>.toml` (built: `rusemod.conquest`, `rusemod.conquestmaps`)

Every way of playing the game's BATTLES maps has its Conquest from the apps. A mod's file of the same name takes its place for that line of the
lobby: `maps/Chess/conquest/leveldesign.toml` for the one whose layout is `leveldesign.scenario`. The Studio writes it (**Battle Forge**, War mode
Conquest). Places are whole metres from the map's north west corner.

```toml
title = "Face-to-Face"        # the line's name in BATTLES
trucks = 72                   # optional: what every supply depot holds there (0 to 500; without it, as the game has them)

[rules]                       # optional: the match's numbers, below, for every way of playing it
capture_seconds = 30
[rules_2]                     # only with two teams; [rules_3], [rules_4]: three, four; [rules_ffa]: everyone for themselves
bleed_per_minute = 12

[[point]]                     # what is fought for: 2 to 7 in play at once
letter = "A"
x = 3220                      # its middle
y = 2230
radius = 260                  # a round one: how far it reaches
flag = [3080, 2310]           # optional: where the flag building stands (without it, in the middle)
turn = 1.571                  # optional: its front, radians from east to south
teams = [2, 3]                # optional: only in these ways of playing it: 2, 3 or 4 teams, 0 for everyone for themselves

[[point]]
letter = "B"
x = 1500
y = 1500
corners = [[1300, 1300], [1700, 1300], [1700, 1700], [1300, 1700]]   # any other shape instead of radius: 3 to 64 corners in order round it

[[base]]                      # whose headquarters stands in it may build in it (up to 32)
corners = [[1650, 850], [3100, 850], [3100, 1500], [1650, 1500]]

[[depot]]                     # optional: one of the map's supply depots, another one here
at = [2110, 3060]             # the depot that stands there (within 60 m)
trucks = 40                   # optional: what it holds
move = [2300, 3100]           # optional: it stands here instead
turn = 1.571                  # optional, with move: its front there
neutral = true                # optional: it belongs to nobody

[[start]]                     # optional: a headquarters' place, the same way
at = [2400, 900]
move = [2450, 950]
```

- Two points or bases don't overlap, two flags stand at least 100 m apart, a border doesn't cross itself, and a point has at least 25 m round its
  middle on every side.
- The numbers of `[rules]` with the game's own values and what each does are in `rusemod.conquest`, `RULES`. A mod's file is whole: what
  it leaves out is the rule's own value, not the one of the apps' file.
- In the other War modes the map is as it was: Conquest has a layout of its own beside the game's.
- A battle with a line of its own has its Conquest in `conquest/<its layout>.toml` (`battle_tipperary.toml`), and needs `conquest` among its `modes`.

### A new Operation's or chapter's own mission: `maps/<NewName>/mission.toml` (built: `rusemod.mission`)

A new map copied from an Operation or a campaign chapter (`map.toml` `entry`) plays the mission it copies, unless its
folder has a `mission.toml`: then it plays a mission of its own, made by the build from this file (the Studio's
Scenario side: **Mission**, **Goals & events**, **Camera moves**). A copy started on Blank Terrain from an Operation
or a chapter gets one from the start (the copied mission needs the map's own items). BATTLES maps can't have one yet.

```toml
[mission]
time_limit = 30             # minutes on the clock (an Operation counts down); 0: no clock
time_up = "defeat"          # when it runs out: defeat, victory or nothing
win = "main_goals"          # main_goals (victory once every main goal is done) or events (an event's victory only)
opening = "Flyby"           # optional: a camera move played as the mission loads (a [[camera]], or the map's own)

[[side]]                    # the copied mission's sides, by number (its scenario's camps): never more or fewer
number = 1
nation = "Germany"          # optional: US, Germany, UK, France, Italy, USSR, Japan
difficulty = "hard"         # optional: easy, normal, hard
plays = "ai"                # optional, a computer side: script (only what the events say) or ai (the whole map)
money = 500                 # optional: its money at the start

[[goal]]
id = "reach"                # a name of its own (goals and events each need one)
text = { us = "TAKE THE BRIDGE", fr = "PRENEZ LE PONT" }   # or text = "TAKE THE BRIDGE": English everywhere
main = true                 # true: counts towards the win; false: a bonus goal
done = "zone"               # zone (a unit of the player's reaches it), destroyed (a group), time (seconds), event
zone = "zone_bridge"        # a round or square zone of the map (places.toml, or the map's own)
marker = "point_bridge"     # optional: a named point the goal's label sits on
start = "start"             # start (in the goals panel at the start) or event (shown by an event's goal step)

[[event]]
id = "column"
when = "time"               # start, time (at), zone (zone, side, count), destroyed (group), goal (goal)
at = 40                     # seconds after the start
repeat = 0                  # time only: again every this many seconds (at least 5); 0 once
wait = 0                    # seconds between being set off and the first step
do = [                      # in turn; a goal shown runs beside the steps after it
  { do = "message", text = "An enemy column is coming." },
  { do = "spawn", unit = "Unit_Carro_Armato_M15_42", count = 2, side = 2, at = "point_east", group = "column" },
  { do = "move", group = "column", to = ["point_way", "point_hill"] },
  { do = "hold", group = "column", zone = "zone_hill" },
]

[[camera]]
name = "Flyby"
seconds = 15
points = [[880000, 820000, 60000], [900000, 840000, 50000]]   # map units, z the height above the sea
look = [889143, 833073, 24000]                                 # the spot it looks at the whole way
```

- The steps: `message` (text), `spawn` (unit, count, side, at, group), `move` (group, to), `attack` (group, target:
  a group), `hold` (group, zone), `artillery` (group: its guns, on the map; at), `bombing` and `paradrop` (group:
  the planes, brought in first; at), `camera` (camera, seconds), `money` (side, amount: its money becomes that),
  `goal` (show a goal set to start by an event), `complete` (a goal set to be done by an event), `victory`,
  `defeat`, `wait` (seconds), `ai` (side: the computer plays it over the whole map from then on).
- The build makes the mission's script from the game's own mission blocks only, the way the game's own missions are
  made: nothing a mod brings runs. Its texts go into the game's ten languages (a language left out shows the
  English). Its camera moves go into the copy's own camera file. The mission goes in a menu pack of its own (the
  game keeps a mission's saved results by its pack and place, so it can't land on a shipped mission's), so a
  chapter is open from the start.
- Named points and zones, groups, goals, sides and camera moves are checked before anything is built; what isn't
  tried in the game yet is said as a warning (the Studio lists the same).
- Tried in the game: messages, units brought in, an artillery strike, moves and holding a zone, an attack, a bombing
  run, main and bonus goals, a goal on a zone or a group, a group of named units, victory in an Operation and in a
  chapter (T22, T30, T41); the mission's own camera move as it opens, the goals panel at the start, a goal done
  after a time, a repeating event, money given during a mission, a side handed to the computer (T45). Not yet: a
  paratroop drop (the game's own drop mission, which a community mod's airlift runs), a camera move played by an
  event, events on a zone or a group destroyed, a goal done by an event.

### Reshaping an existing map's ground (built: `rusemod.brush`, `rusemod.terrain_edit`)

```
maps/TwoIslands/
  terrain.toml    # brush strokes on that map's ground, applied in order (the Studio rewrites this file)
```

The folder's name is the map's pack name (`TwoIslands` for Centre of Gravity; the Studio's Maps
list shows it under each map). The file holds strokes, one dab of a brush each:

```toml
[[stroke]]
brush  = "hill"      # hill, raise, lower, crater, plateau, flatten, smooth, ramp, water, drain, cover, uncover, …
x      = 983040.0    # the centre, in world units: x grows east, y grows south
y      = 983040.0
radius = 60000.0
height = 12000.0     # hill, raise, lower, crater: how much (for crater, the bowl's depth)

[[stroke]]
brush  = "plateau"
x      = 700000.0
y      = 400000.0
radius = 40000.0
level  = 21000.0     # plateau, flatten: the height (world z) the ground goes to
weight = 1.0         # plateau, flatten, smooth, ramp: how far toward it, 0..1 (smooth: 0.5 when left out)

[[stroke]]
brush  = "ramp"
x      = 300000.0    # where the ramp starts, at height `level`…
y      = 500000.0
x2     = 520000.0    # …and where it ends, at height `level2`
y2     = 610000.0
radius = 30000.0     # half the ramp's width
level  = 14000.0
level2 = 26000.0
weight = 1.0

[[stroke]]
brush  = "water"
x      = 284160.0
y      = 376320.0
radius = 24000.0
level  = 23500.0     # water: the water surface (world z); the ground under it floods
```

| Brush | Does | Shape |
|---|---|---|
| `hill`, `raise` | ground up by `height` | round hump: full at the centre, nothing at the edge |
| `lower` | ground down by `height` | the same hump, downward |
| `crater` | a bowl `height` deep with a rim a third as high | bowl out to 3/4 of the radius, rim around 4/5 |
| `plateau` | ground to `level` | flat across the middle half, then an S-curve back to the old ground |
| `flatten` | ground toward `level`, most at the centre | round hump weighting |
| `smooth` | ground toward its local average (the mean over about a third of the radius; on a map whose ground is drawn as its own, and on a real place's, the ground is sampled every 8 m for it, at most 400 squares a side) | round hump weighting |
| `ramp` | an even slope from `level` at (`x`, `y`) to `level2` at (`x2`, `y2`); `radius` is half its width | flat across the middle half of the width, then an S-curve back to the old ground at the sides and beyond the ends |
| `relief` | ground made whole from the mod's heightmap `files/terrain/<relief>.png` (a greyscale PNG; 16-bit keeps every step): laid over the square (`shape = "square"`, `length` for a rectangle, `dx`, `dy` to turn it: its columns run that way, its top row on the left of it, +y for a square along +x), a sample of 0 is the height `level`, 65535 is `level2` (world z); the ground goes toward it by `weight`. With `files/terrain/<relief>-ground.png` beside it (an RGB picture over the same square), that picture is laid on the ground's picture there, on every level of both tile sets, over a blank map's coat and under the mod's own paint. Seen in the game (2026-10-17) | the whole square at `weight`, no fall-off: the heightmap's own rim must meet the ground round it; its picture fades over the edge (a hard edge: full to 0.85 of the way out; `edge = "none"`, the relief brush's own: no fade at all, a real place's picture over the whole map) |
| `water` | the water surface to `level`: wherever the ground is lower, it floods (a lake); the ground doesn't move | the whole circle; end it on higher ground so the shore follows the ground |
| `drain` | the water surface back to the map's base level: lakes and rivers inside dry up. On an imported place's map it takes the water drawn before it away and leaves the place's own | the whole circle |
| `cover` | cover (units there are hidden, as in a wood; proven in the game): the build paints the circle on the map's cover grid, as a `cover.toml` circle after the mod's own; the ground doesn't move. `square = true` paints a square along the map's axes instead, `radius` from its middle to each side | the cells whose centres are inside |
| `uncover` | the same, taking cover away (also `square = true`) | the cells whose centres are inside |
| `block`, `block_infantry`, `block_vehicles` | ground units can't use (all of them, infantry or vehicles): a `movement.toml` block after the mod's own; the ground doesn't move | the circle |
| `open`, `open_infantry`, `open_vehicles` | ground units can use where the map has none (the reverse of block): a `movement.toml` open after the mod's own; the ground doesn't move | the circle, in circles of 5 m or more (towns: 1.2 m) |
| `paint` | the Studio's Map Paint **Colour**: lays `colour` ("#rrggbb") on the ground's picture at `weight` (its opacity, 0..1, 1 when left out), on every level of both tile sets; the ground doesn't move. With `clear` (true when left out) the build also takes off what hides it up close (below). Seen in the game | round hump weighting (a hard edge: full nearly to the edge) |
| `stamp` | Map Paint's **Texture** with **This map** picked: lays the map's own picture from (`x` + `sx`, `y` + `sy`) at `weight`, as the map was before any paint, at every level; the map's close-up picture takes that spot's values too, so it blends up close as the spot does. `clear` as for `paint`. Seen in the game with `clear` (a light field copied into a riverbed reads as a road: copy from ground like its surroundings) | round hump weighting |
| `texture` | Map Paint's **Texture** with a texture picked: lays `texture` repeating across the ground from the map's corner, `size` map units a repeat (left out: the texture's own size), at `weight`, on every level of both tile sets; a see-through texture lays as much as it shows. The map's close-up picture stays as it is. `clear` as for `paint`. `texture` is one of: `game:<theatre>/<folder>/<name>`, one of the game's own ground textures (read from the player's game when the mod is built; the Studio lists them); `map:<map pack>:<x>:<y>`, a 320 m square of that map's ground picture centred there; `file:<name>.png`, the mod's own picture in `files/ground/` (any PNG; its middle square is used). Every texture is made seamless first. With a game texture, `decals` (true when left out) also lays the game's own decals of that texture over the ground it paints at least half strength (only decals of the decor sets the map loads; laid 2.5 times their size, each texture on its own grid; as many as the map's scenery has room for, spread out evenly when there isn't room for all). Not tried in the game yet | round hump weighting |

**Forms** (`form`, `rusemod.brushforms`): a `raise` or `lower` stroke can lay a form instead of the round hump, `hill`, `plateau`,
`peak`, `mountain`, `ridge`, `hills`, `bed` (a winding river bed) or `crater`. It is laid as a square (`shape = "square"`,
`radius` from its middle to each side, no `length`, a soft edge), turned by the square's `dx`, `dy`; `height` is how much
it lays at its highest spot. A bed and a crater are dug with `lower`; with `raise` they stand upside down, and a hill laid
with `lower` is a hollow. The forms are tables in the build itself, so every PC lays the same ground.

**How far a stroke goes** (`top`, `drag`; `hill`, `raise`, `lower`, `crater`): `top` is the most the ground goes from where it
was when the drag began, times the brush's shape at each spot, up for the ones that raise and down for `lower` (left out: no
end). Strokes one after another with the same `drag` (a whole number above 0) are one drag and count from the ground before
its first stroke, so a sweep back and forth makes a ridge of one height; a stroke without `drag` is a drag of its own. Ground
that is past `top` already stays where it is. A mod with a stroke that has `form`, `top` or `drag` has mod format 8: an app that
doesn't know them says it needs a newer one.

```toml
[[stroke]]
brush  = "raise"
x      = 410000.0
y      = 520000.0
radius = 44000.0     # from the middle of the square to each side
height = 3600.0      # how much this stroke lays at its highest spot…
form   = "mountain"
top    = 8800.0      # …and how far the whole drag goes at most (34 m)
drag   = 3           # the strokes of one drag share a number
shape  = "square"
dx     = 0.766044    # how the form is turned: the way its left to right runs
dy     = 0.642788

[[stroke]]
brush  = "paint"
x      = 806088.0
y      = 881645.0
radius = 10400.0
colour = "#e02020"   # paint: the colour, red, green, blue in hex
weight = 1.0         # paint, stamp: the opacity, 0..1

[[stroke]]
brush  = "stamp"
x      = 741088.0
y      = 959645.0
radius = 26000.0
sx     = 110000.0    # stamp: where the ground it copies lies, from each point it paints (world units)
sy     = 110000.0
weight = 1.0
clear  = false       # paint, stamp, texture: leave what hides it up close (true when left out: it goes)

[[stroke]]
brush   = "texture"
x       = 641088.0
y       = 859645.0
radius  = 52000.0
texture = "game:france/stickers01/labourage"   # or "map:M02_Tunisie:850000:420000", or "file:my sand.png"
size    = 16384.0    # texture: map units one repeat covers (left out: the texture's own size)
weight  = 0.8
```

A mod's own pictures to paint with go in `files/ground/` (`files/ground/my sand.png`): the Studio's **Your pictures**
puts them there, and so does **Online (free)** (Poly Haven's and ambientCG's textures, CC0, and US aerial photos from
the USGS National Map, public domain), which downloads only the one picture clicked.

A picture may have a sidecar beside it with the same name, `files/ground/<name>.toml` (`rusemod.groundtex.read_credit`),
saying how much ground it covers and where it comes from; Online (free) writes one for each picture it downloads:

```toml
metres  = 30.0                                   # the real ground the picture (its middle square) covers across
source  = "Poly Haven"                           # where it comes from
author  = "Rob Tuytel"                           # who made it
licence = "CC0"                                  # "CC0" or "Public domain" for Online (free) pictures
url     = "https://polyhaven.com/a/aerial_beach_01"
```

With `metres` the picture is laid at its real size: one repeat covers `metres` x 260 map units (a stroke's `size` still
changes it); without a sidecar, or without `metres` in it, a repeat is 32 m (8,192 map units). The rest is shown in the
Studio's tooltips and kept with the picture; the game never reads it. Every field is optional.

Paint strokes apply in their order, each over what's below it (a stroke on the same place again builds up), before
the mod's new roads are painted, so a road drawn over paint shows on top.

**Painting inside an area** (`within`, `rusemod.relief.area_clip`): a `paint`, `stamp`, `texture` or `tint` stroke
with `within = "<relief>:<area>"` paints only where that relief's area picture holds that number, inside its own
circle or square: a field, a wood or a marsh laid with its own ground, edge to edge with the next one. The relief is
one of the same map's `relief` strokes in the mod, along the map's axes (`dx = 1`, `dy = 0`); its area picture is
`files/terrain/<relief>-areas.png`, a 16-bit greyscale PNG over the relief's square with square pixels (laid as its
heightmap is: its top row on the high y side), each pixel the number of its area (1 to 65,535; 0 is none). A real place
made a map (`rusemod.realplace`) writes one, and one texture stroke within each of its areas:

```toml
[[stroke]]
brush   = "texture"
x       = 1314256.0
y       = 822532.0
radius  = 31720.0
shape   = "square"
edge    = "hard"
texture = "swatch:dday:ploughed"
turn    = 63.4       # a field's rows run along it
clear   = false
within  = "mont:412" # only where files/terrain/mont-areas.png holds 412
```

**Real place** (the Studio's New map: start from scratch… > Real place, `rusemod.placeimport`): a new map on a Battles
map (Blank Terrain, at the place's size) made from a real place whose data the importer has fetched and worked into
grids on this PC (the folder `RUSE_REAL_PLACES` names, else `places` in the Studio's own folder). It writes the place
the way above: its heights as one `relief` stroke over the whole map (`edge = "none"`, a sample every grid point), its
sea, rivers, streams, ditches and ponds as `water` strokes at their own levels (each closing its ground to units), each
piece of ground of one kind an area laid with a palette swatch, and the place's record beside the heightmap,
`files/terrain/<relief>.toml` (where it is, what came in, its sources' credits and licences; the build doesn't read it).
A map made from a prepared base keeps its record in `maps/<Map>/import.toml`. Out of the records the Studio makes
`CREDITS-map-data.md` at the mod's top, one line for each source of each map, again at every import, rename and delete;
it goes along with every export (`rusemod.mapcredits`).
Ground only: towns become the land round them, and no roads, buildings or bridges come in. Each side's HQ is put on dry
ground near an end of the land and sectors about 2 km across are made; the modder moves and reshapes both. Before the
map is shared, Check this map and Export say when the two sides' HQs aren't joined by ground, and where the first
bridge of the shortest way across would go (a warning: the map still builds and plays). Not tried in the game yet.

**What hides paint up close** (`clear`, `rusemod.groundpaint.paint_clearing`): near the camera the game draws the map's
ground stickers, low plants (crops, grass, bushes, flowers) and stones over the ground's picture, so paint under them
shows only from afar (seen in the game). With `clear` the build takes them off wherever the stroke
paints at least half strength (its opacity times its fall-off): every sticker, low plant and stone that reaches in,
by its own size (a sticker's descriptor extent, a plant's model; times the size it's placed at), since a sticker
20 m across centred outside a patch still covers its edge. Trees, buildings, the cover and the movement stay.
Seen in the game: a patch cleared this way shows at every height. A stroke weaker than half clears nothing.
Clearing a very large patch copies many of the map's shared blocks and can pass what its scenery holds (see Erase
areas); the build then refuses it: paint smaller, or set `clear = false` on the biggest strokes.

Block and open strokes apply in their order, so where two meet the later one wins. The Studio's **Forest** brush
isn't a brush of its own in the file: one drag writes the trees it scatters to `scenery.toml` (as Place, Area would)
and `cover` strokes over the same circles here; its Undo takes back both.

- **Lakes on an imported place's map** (`rusemod.tinedit.lakes_of`): water strokes of one level that meet are one lake, a lake
  drawn over another one or over the place's own water has its own level inside its outline, and a lake ends 7 m in from the
  map's edge. They run before the height brushes there.
- **Water.** Water brushes run after the height brushes. They change the water surface of the two drawn meshes and
  the map's three water textures, never the ground units walk on. Units are kept out of water by the map's
  movement graphs (ground under water is never walkable on a shipped map), so the build blocks every new water (a
  water stroke's, or ground a height brush lowered under the water) in both graphs, as `movement.toml` blocks would
  (`rusemod.nav.water_blocks`: circles over it, sampled every 640 map units or more, reaching about half a step past
  the shore at most). The water a real place brought with it (the Map importer's strokes, as many as `water_squares`
  in the place's record beside its heightmap says) is blocked the same way, looked at every metre
  (`rusemod.nav.place_water_blocks`); water a modder draws is taken out by local maps (`rusemod.nav.Graph.take_out`).
  Drained ground (a bed the water left) has no ground in the movement, so the build opens it to
  units (its own opens over the dried bed, the widest stretches in big circles). A water stroke with
  `block = false` (the Studio's Water over the whole map: a square over all of it, its surface Strength above the
  ground's middle height) is a thin layer units go under, like a navy map's painted sea: the movement takes its
  place for dry ground, so it closes nothing, and the old water under it (a river, the sea) is opened as a drained
  bed is. It is drawn as any water is (seen in the game on Blank Ocean, 2026-10-05; units going under it not tried
  yet). What is written follows the rules every shipped
  map keeps (`rusemod.water`). A height brush near water also keeps the water triangles and textures in step. A
  water stroke sets the water at the map's outer edge too, and the water's side hanging from the edge follows it:
  left at the old rivers' levels, the edge stood as walls of water round Blank Ocean's sea (seen in the game,
  2026-10-05, and gone in the game the same day with this fix).

- **All four files together.** A map's ground is held four times over: the close-up and far ground
  the game draws, the ground units walk on, and the camera floor. Every stroke moves the points of all four inside its
  circle by a function of position and height only, so points they share stay at the same height. The map's outer
  edge moves like the rest: the curtain hanging from it (the map's side when zoomed out) follows, the water's side
  where sea or river met the edge folds away under ground raised above the water, and the camera floor's ring past
  the edge moves with the edge beside it. A stroke that goes toward a height (plateau, flatten, level, ramp, smooth)
  also takes away the drawn meshes' own bumps off the gameplay ground as far as it flattens, so a flattened map is flat
  from far too; the camera floor keeps its height above the ground (not yet seen in the game).
- **What was drawn for the old ground follows.** The road model (the white roads seen from high up and in the map
  view) holds the ground's height at every point; it moves with the ground (on flattened Blitz Twin it stood off the
  roads painted on the ground). A riverbed the strokes raise flat (an old hollow, more than 1.5 m deep, that the new
  ground no longer has, in a stretch that reaches the old ground's water; one still a dip is left, and so is a dry
  valley raised flat, whose picture was a field's already) still showed its old banks: up close the river's rock
  stickers, from high up the banks painted into the picture. Its picture (both tile sets) and its
  close-up map are mended from both banks (`rusemod.mend`), and the ground stickers, low plants and stones that reach
  into it are taken off; trees, buildings, cover and movement stay. When taking them off would make the map's
  scenery bigger than a map holds, they stay, with a warning (the pictures are mended all the same). That look passed
  in the game, laid on a test copy; the build doing it itself is not seen yet, nor the road model
  moving.
- **Big maps: kept, and shared across the cores.** The mend looks only where the old ground had water under the
  strokes, in squares of 2 km, and shares them and the picture tiles out to worker programs (one per core but one;
  the same bytes as one program). A reshaped map is kept in the build cache (`rusemod.mapkeep`, named by its pack,
  the strokes, its water depth and the app's code), so the next build with the same strokes on it takes its ground
  from there. With a whole map flattened, the mend is several times quicker than in 0.9.6, and the next build
  with the same strokes takes about half the time of the first, the map coming from the cache.
- **The same on every PC.** Only arithmetic and square roots, which every PC rounds the same way, so two PCs build the
  same bytes. The reshaped map counts for multiplayer: its files are part of the fingerprint (§12).
- **Load order:** when several mods reshape one map, their strokes run in load order, one mod's after another's.
- **Not yet:** raising the ground above the map's highest point or below its lowest (points stop at the highest
  and lowest the map can hold, and the build says how many did), water in the movement data, and cutting the mesh finer. Moved ground works in the game: units drive on it and take orders there (Blitz, 2026-09-30).

### Scenery: `maps/<map pack>/scenery.toml`

Objects a mod adds to a map (buildings, props, trees), one table each:

```toml
[[object]]
type = "TypeWarrior/Chateau_dEau_03"   # a scenery type the map already uses (the Studio lists them)
x    = 672688.0                         # map units: x grows east, y grows south
y    = 659281.0
turn = 45.0                             # degrees, from east toward south (clockwise on the minimap)
size = 1.5                              # 0.05 to 50
# optional:
solid   = false                         # walk-through (a building is solid unless this says otherwise)
stretch = 1.2                           # a further scale along the object's own y only, 0.2 to 5: a bridge's
                                        # length (the shipped maps stretch theirs 0.9 to 1.9 to fit the river)
lift    = -225.0                        # its height against the ground the game sets it on (map units; the
                                        # shipped bridges sit 130 to 850 below)
```

- **Bridges** (a type whose editor category ends `/Ponts`) are coded as bridges: never solid, and the ground along
  their deck is opened to units. The game sets such a bridge on the ground under its two ends: both must be on dry
  bank, or it tips into the water. The build's own bridges for new roads (`roads.toml`) follow that rule.
- **Small bridges** (2026-12-23, `rusemod.smallbridges`): two types the build makes itself where a map places them,
  `TypeWarrior/R2_Pont_Pierre` (a stone arch, 10.4 m wide) and `TypeWarrior/R2_Pont_Bois` (wood, 4.4 m wide), each 14 to 30 m
  long by its `stretch` (0.9 to 2 times 15.2 and 15.3 m). Their models are the game's own, two short pieces of its Africa
  pack that no map of the game's uses, made into a bridge on the player's own PC at every build, so nothing of the game's goes
  with a mod. They stand on the ground under both ends like the game's long bridges and get a floor made for them. The Map
  importer lays one, as a placed object, wherever the place's map data has a real bridge of a road over water under 11 m;
  where it has none the road runs over the water. Not tried in the game yet.

- The build adds them to the map's scenery (`rusemod.scenery.add_objects`) the way DomesticNukes proved in the
  game. Nothing else moves.
- **For looks only:** scenery doesn't block units, give cover or change the AI's map (those are other layers).
  Objects stand on the ground wherever the ground is, also after a terrain edit.
- **Only types the map already uses**: a type from another theatre isn't loaded on that map. Moving the map's own
  objects: `[[own]]`, below.
- Several mods' objects are added in load order.
- **Seen from far:** the game draws a scenery type only out to the distances its descriptor has a mode for (close
  20,000 map units from the camera, middle 100,000, far 500,000 or more by the graphics settings), and most props and
  bushes have a close or middle mode alone. So a mod's object of such a type is drawn with a copy of its type named
  `<type>_R2Seen`, which also serves the farther distances (rusemod.visibility); the map's own objects keep the shipped
  types. Seen in the game 2026-10-03: placed rocks shown at every height while the map's own vanish. The build notes
  name every type that got a copy. Each placed object also asks to be drawn at every distance its type has a mode
  for, far included, so it hangs on a part of the map's draw tree listed there (before 2026-10-17 none was drawn past
  the middle distance, 385 m: seen in the game).
- **Cliff faces** (`[[cliffs]]`): the steep ground inside a circle covered with rock scans (a mod's own map assets,
  above), their fronts turned downhill, mixed, overlapping and sunk into the slope; laid by the build on the ground as
  built, the same every build:

  ```toml
  [[cliffs]]
  types   = ["TypeWarrior/R2_RockFace01", "TypeWarrior/R2_Mountainside", "TypeWarrior/R2_NamaqualandCliff01"]
  x       = 3106000.0          # the circle (map units)
  y       = 1954000.0
  radius  = 36400.0
  size    = [1.5, 3.5]         # times each scan's own size, at random between
  steep   = 25.0               # degrees: the least slope a scan stands on
  spacing = 0.6                # a scan every 0.6 times their width: under 1 they overlap
  lean    = 0.5                # 0: upright; 1: each leaned until its front leans as the slope does
  sink    = 0.2                # times its height, into the ground
  seed    = 1
  ```

  Not seen in the game yet.
- **Sections** (`[[section]]`): a square of a map's scenery copied ONCE and placed again many times, as the shipped
  maps place their own landscape tiles (D-Day's are about 280 m, each placed 37 to 56 times, turned). What the
  square holds on the map as it comes in (before this build erases anything; `map`: another map's shipped scenery)
  of the layers asked (`stickers`, `plants`, `stones`, `trees`, `props`; by default the first three) is kept at its
  place about the square's middle, at the detail levels its shipped copy is drawn at; each place lays that middle at
  (x, y), turned (degrees, as an object's `turn`). Every place is a reference to the one copy, so a section placed
  10,000 times costs the scenery file about 30 bytes a place, not its objects again (the file's limit: 16 MB):

  ```toml
  [[section]]
  name   = "grass"             # a-z, 0-9, _ and -
  sx     = 1924000.0           # the copied square's middle (map units)
  sy     = 1253200.0
  side   = 7800.0              # its side (map units: 30 m)
  layers = ["stickers", "plants", "stones"]
  places = [[2400000.0, 1300000.0, 90.0], [2407800.0, 1300000.0, 0.0]]   # [x, y] or [x, y, turn]
  ```

  A section may list its objects instead of copying a square (dressing made by a tool): each `[type, x, y, turn,
  size, levels]` about its middle (map units, degrees; `levels` as the game draws that type, 0 for every distance),
  with an optional height after them (a plant taller or flatter than it is wide):

  ```toml
  [[section]]
  name    = "heath-1"
  objects = [["TypeWarrior/trace_herbe_vive", 1200.0, -3400.5, 41.0, 0.73, 21],
             ["TypeWarrior/HerbeHaute_02", -500.0, 220.0, 300.0, 1.0, 5]]
  places  = [[2400000.0, 1300000.0, 90.0]]
  ```

  A section holds at most 12,000 objects, its types ones the map's scenery already lists. Up close the build fits the
  map's sticker tint under the stickers sections lay to the ground painted there, so they draw its colour. Not seen in
  the game yet.

The same file takes the map's own scenery away, one circle each:

```toml
[[erase]]
x      = 672688.0                       # the circle's middle (map units)
y      = 659281.0
radius = 5000.0                         # map units (about 256 = 1 m), at most 4,000,000 (any map, whole)
# optional:
what  = ["vegetation", "prop"]          # what it takes: vegetation, prop, decal, building (default: trees and props)
types = ["TypeWarrior/Pont_Normandie"]  # and these types, whatever they are (the only way to erase a bridge)
```

- An object goes when its place lies in the circle. Road pieces and level-design markers always stay; buildings and
  decals only when `what` names them, bridges only when `types` does.
- **A circle that takes buildings opens its ground**: the build opens the whole circle to every unit, after the mod's
  own movement edits (`rusemod.build.cleared_woods`). A town's movement closes whole blocks (houses, yards, walls),
  so the circle opens whole, not each house's own ground. Proven in the game 2026-10-04: tanks and
  infantry drive through where Blitz's town stood, and infantry there no longer act as in a town. Buildings erased by
  name only (`types`, without `"building"` in `what`) keep their ground closed, with a warning.
- **Bridges are drawn only**: the map's movement still has them, so an erased bridge's deck stays open over the
  water. The build says so as a warning.
- **A lighthouse takes its light with it**: a lighthouse's turning light belongs to the map's effects (beside its
  rain, seagulls and sounds), not to the lighthouse, so erased lighthouses left their lights turning over Blank
  Ocean's empty sea (seen in the game 2026-10-05). The build gives such a map its own copy of its effects without
  those lights, and its scenarios start the copy; the game's own effects keep them for every map that keeps its
  lighthouses (`rusemod.lighthouses`; D-Day has two, Swamps and Blitz one each). Seen in the game 2026-10-05: Blank
  Ocean's lights gone.
- **A circle that takes trees clears a wood**: the build also opens its ground to every unit and takes the forest
  cover away there, after the mod's own movement and cover edits (`rusemod.build.cleared_woods`; proven in the game
  2026-10-01: tanks drive in, infantry there are seen).
- **A circle that takes trees or buildings also takes the blocked layer** (§ cover.toml below) under it: units fire
  their direct weapons only along a line crossing no blocked cell, and the maps mark their towns' buildings blocked,
  so tanks saw the enemy where an erased town stood and didn't fire (Blank Terrain, T41, 2026-10-09). Not tried in
  the game yet.
- The Studio's **Erase** tool (Maps view) paints these circles along a drag: trees and props, buildings too when
  picked. It tints red what they take, and counts it the way the build erases (`rusemod.scenery.erase_count`).
- Erase areas are applied before the mod's own objects are added, so objects placed inside a circle stay.
- Most of a map's trees are in blocks it places many times, so the build copies each such block for the erased spot
  (`rusemod.scenery.erase_objects`; a 200 m circle in a wood adds about 300 KB). A map's scenery holds at most
  16 MB of blocks (D-Day: about 6 MB left); a build past that is refused: erase smaller areas.

And it moves, turns, resizes or takes away one of the map's own objects, one table each:

```toml
[[own]]
type  = "TypeWarrior/MairieNormande"    # the map's own building, prop or tree
x     = 1000.0                          # where the map has it (map units), as the Studio reads it from the map
y     = 2000.0
# either
gone  = true                            # taken away
# or where it goes now:
to_x  = 1500.0
to_y  = 2500.0
turn  = 45.0                            # degrees, as a placed object's
size  = 2.0
lift  = 0.0                             # optional, as a placed object's
solid = true                            # units go round it (the Studio sets it for a building)
open  = 1600.0                          # optional: how far round its old place the ground opens to every unit and
                                        # loses its blocked mark (the Studio sets a building's reach times its size)
```

- The build makes two things of a row, both already proven in the game: an erase of that one object (a circle of a
  tenth of a metre at its place, taking only its type), and, unless it's `gone`, the same type placed again where it
  went, as a `[[object]]`. So a moved object is a placed one from then on.
- A building's old ground opens as far as `open` reaches, and its blocked mark goes there (`rusemod.build.
  cleared_woods`), so units can drive where it stood; a building in a town's closed block may still be shut in by its
  neighbours' ground. **Not tried in the game yet.**
- The Studio's **Select** (Maps view, the place trays' fourth way) writes these rows: click or box what to pick, drag
  to move, Turn and Size, Delete.

### Starting points, spawns and names: `maps/<map pack>/scenario.toml`

A map's scenarios (skirmish, challenges, campaign chapters) each have a file of their own (the Studio's Scenario
list names them). A mod moves their design items, one table each:

```toml
[[move]]
file = "leveldesign_normal.scenario"   # which of the map's scenarios (the Studio's Scenario list names them)
item = 3                               # the item's number in that file (rusemod.scenario reads them in order)
kind = "StartingPoint"                 # what it must be: StartingPoint, Spawn, LabelVille, LabelMontagne, ...
x = 458772.0                           # map units: x grows east, y grows south
y = 655380.0
rotation = 0.95                        # radians, optional: only items that have a turn
camera = 1.57                          # radians, optional, a starting point only: its warm-up camera turned round it
```

- The build writes the changed scenarios into the modded copy; everything else in them stays byte for byte.
- `kind` guards against a file that isn't the one the mod was made for: a move whose item is another kind is refused
  with the reason, and nothing is built.
- Moves apply in load order; two mods moving one item: the later wins.
- A moved starting point takes its opening camera along by the same distance, and its warm-up camera path too (the
  match opens where it ends). A path another start shares is copied first, so the
  other start's stays. A moved starting point or spawn stands at the ground's height there.
- `camera` turns a starting point's warm-up camera path round it (a camera ring): every keyframe goes
  round on its circle, keeping its distance and height, and its look turns as much, so the match opens framing the
  start as before, from another side. A turn of a start that isn't moved is a move to where it stands. Not yet seen
  in the game.

A mod takes the map's own items out, one table each (the Studio's Take out, or Take out every depot / every map name):

```toml
[[remove]]
file = "leveldesign_3v3_v01.scenario"
item = 41                              # the item's number in that file, as for [[move]]
kind = "Spawn"                         # Spawn (a depot, a unit, a building), LabelVille, LabelMontagne, Name,
                                       # CircularZone or RectangleZone: never a StartingPoint, every player needs one
```

- The match leaves the item out: the build takes it off the list of items the scenario starts with. The item stays
  in the file, so every other item keeps its number and the mod's other moves still name the right ones
  Seen in the game: every supply depot and town
  name of D-Day taken out, the match played without them.
- `kind` guards as it does for a move. Two mods taking one item out: once is enough.

A mod makes the map's sectors reach over the whole map (the Studio's Sectors over the whole map):

```toml
[sectors]
whole_map = true   # every scenario of the map: each place its sectors leave out goes to the sector nearest it
```

- Every scenario of the map with sectors gets them made again: each place a sector held stays in it, and each place
  none held (the sea, the edges) goes to the sector nearest it, so the sectors meet the map's edges all round. The
  sectors keep their numbers, names and labels; neighbours share one border, point for point.
- The sectors drawn and the sectors played are made from the same outlines, so they agree, each point at the
  reshaped ground's height. The borders are traced on a grid of the map (4 m on D-Day): the map's own borders move
  by a few metres at most.
- A sector with another inside it can't be made (none of the shipped scenarios has one): that scenario keeps the
  map's own sectors, and the build warns.
- The last mod that has a `[sectors]` table decides.
- Seen in the game (2026-10-05, a drained D-Day, then Blank Ocean and Blank Terrain): the sectors meet the map's
  edges all round, and a ruse card takes on a sector that was sea.

A mod also paints a scenario's sectors itself (the Studio's Sectors brush, in the Scenario panel):

```toml
[sectors]
no_sectors = ["leveldesign_3v3_v01.scenario"]   # these scenarios start with no sectors at all

[[sectors.paint]]                  # one drag of the brush
file = "leveldesign_3v3_v01.scenario"   # the scenario it paints
sector = 0                         # the sector's number (0 is the first: the Studio calls it Sector 1); -1: no sector
radius = 40000.0                   # each dab's size, map units
shape = "square"                   # round (the default) or square
points = [[1200000.0, 900000.0], [1220000.0, 900000.0]]   # where each dab went
```

- A scenario starts from its own sectors (over the whole map when `whole_map` is on), or from none when it is in
  `no_sectors`. Each stroke then puts the ground under its dabs in its sector, in order; `-1` takes the ground out
  of every sector (the eraser). Ground left in no sector stays in none, as on the shipped maps.
- A dab is round, or a square with sides twice the radius long (`dx` and `dy` turn it, as in cover.toml). The ground
  is cut into the same grid as above (4 m on D-Day); a cell is painted when its middle is under a dab.
- A sector's shape (the Studio's Sectors tool, Shapes: each sector's outline with its corners to drag, shared corners
  moving both sectors; New sector drags a box; No sector drags a box of no sector; Delete sector) is a row of its own
  in the same list, in order with the strokes:

  ```toml
  [[sectors.paint]]
  file = "leveldesign_3v3_v01.scenario"
  sector = 8
  group = 1                          # rows saved together (Undo takes them back together)
  area = [[1830000.0, 1400000.0], [1900000.0, 1390000.0], [1880000.0, 1500000.0]]   # its corners, in order
  within = [[[1800000.0, 1350000.0], [1836032.0, 1399808.0], [1850000.0, 1520000.0]]]   # optional: where it changes
  ```

  The sector becomes exactly the ground inside `area` (a cell is inside when its middle is, by the even-odd rule);
  the ground it had outside goes to what touches it (another sector, or no sector next to no-sector ground). No
  corners (`area = []`): the sector is taken out, all its ground to the sectors round it (none of it to no sector,
  unless no sector is all that touches it). `sector = -1` with corners: the ground inside them goes to no sector,
  whatever sectors had it, and nothing else changes; no sector is only ever where a mod puts it. `within` limits the
  change to the ground inside those polygons (a corner dragged: the ground between its borders before and after, and a
  strip right beside both), so the rest of the sector stays cell for cell as it was. Where ground in no sector lies at
  a corner that is dragged or taken out, the Studio writes a row for no sector with that `within` first, so what the
  sectors leave there stays in none. Shapes shows the corners of a sector's last `area` as they are written, wherever
  the ground still follows them; what was painted since is traced.
- Each sector's outline is traced round its painted ground and it gets its own zone map share, as above. A number
  the scenario already has keeps its name and its label (moved inside the sector when the paint left it outside); a
  new number gets a new sector, made like the scenario's own.
- A sector in the scenario's file has one outline, so the painted ground is tidied before it is written, and the
  Studio's Sectors brush shows it tidied (what you see is what the build writes):
  - a sector left in two or more pieces keeps its biggest piece; each smaller piece goes to the sector it shares the
    most border with, or to no sector when it touches only no-sector ground and the map's edge;
  - a sector that goes all the way round something (another sector, or ground the eraser took out) gets a thin line
    one grid cell wide (4 m on D-Day) cut through it from the hole to its outside, in the hole's own sector, along
    the shortest straight cut (a row or a column) that keeps the sector in one piece. The sector becomes a C shape.
- The build stops when a painted scenario has no sector at all (paint at least one), and, as a last resort, when a
  hole can't be opened by any straight cut: the message names the sector.
- A new Blank Terrain or Blank Ocean map starts with its scenario in `no_sectors`. Blank maps made before (Studio 0.9.8
  to 0.9.8.2) have `whole_map = true` and keep it.
- Seen in the game (2026-10-09): 13 painted sectors on a blank map, a new number among them; a sector's shape
  changed on D-Day (a corner moved, a new sector drawn as a box, a ruse card lighting it up on its own); a sector
  taken out (numbers with a gap: loads, no crash; 2026-10-10 with all its ground given to the sectors round it:
  nothing missing on the map table); ground in no sector in the middle of the land (2026-10-10, six boxes on
  D-Day): the map table draws each as a square gap in the sectors, and a ruse card held over it lights up nothing.
  Not tried in the game yet: the tidying (pieces given to a neighbour, the thin lines), and a map with no sectors at
  all (the build won't make one).

A mod also adds units and buildings a scenario spawns when it starts, one table each (the shipped campaigns and
Operations spawn theirs this way; skirmish maps spawn only their supply depots):

```toml
[[spawn]]
file = "leveldesign_normal.scenario"
what = "Unit_M4_Sherman"      # a unit's or building's class name (or the full class path the game's spawns use)
x = 470000.0
y = 650000.0
camp = 0                      # who gets it: -1 neutral (the default), else one of the scenario's own camps (0 up)
rotation = 0.5                # radians, optional
trucks = 25                   # a supply depot (what = "DalleBatimentDepot") only: its trucks (default 25)
group = "column"              # optional: a group of the map's own mission (mission.toml, below) it joins
```

- `group` (a name of letters, digits and `_`, starting with a letter): the build names the item `MG_<group>_<n>`
  (n counting that group's spawns in the scenario, in order) and the map's own mission puts it in that group, so its
  events can order it and a goal can be to destroy it (a mission's group of named units: tried in the game, T30).
- The build adds a design item (`TGameDesignItem` + `TGameDesignAddOn_Spawn`) to the scenario's list; moves are
  applied first, so their item numbers stay the shipped ones. It stands at the ground's height there (every shipped
  spawn does), and a depot gets its trucks (`ChampInteger`; the game gives a depot without it none).
- `what` must be a class the game finds, or the map fails to load: a class name (or a `...parametres.Classes.X`
  path) must be a class of the game's Python unit list (a mod's new unit gets one when it's a copy of a listed unit),
  and any other full path must be one a shipped spawn uses. A depot is `what = "DalleBatimentDepot"` (written as the
  shipped depots' `front.batiment_depot.DalleBatimentDepot`). Anything else is refused.
- **A skirmish game spawns only neutral items** (camp -1): a spawn for a player's side in a scenario that a
  skirmish or online entry loads is refused, since the game would leave it out without a word. A spawn left without
  a camp is written as -1 (the game reads no camp as camp 0, which in a campaign chapter is the player's).
- In other scenarios (Operations, campaign chapters) the camps are the mission's own. Its script lists them,
  and a camp's number is its place in that list unless it sets its own. The
  camp it marks as the player's is the human player's: camp 0 in every campaign chapter (all eight campaign maps'). A spawn for a camp the mission
  doesn't list gets a warning: the game gives a spawn only to a camp the list has (not yet seen in the game). The
  Studio's Add unit offers the mission's camps, as Player or Computer with each one's country. A scenario with no
  script to read is checked against the camps its own spawns use instead.

A mod adds starting points, one table each: a player starts at a point of their team (the game's `AllianceNum`); the
game hands a team's points out in order of their place (`AlliancePriority`, lowest first), whatever the numbers are,
so a team of N players needs N points. A two-team 8-player game needs 4 in teams 1 and 2; free-for-all, 1 in each
of teams 1-8 (see `map.toml` below):

```toml
[[start]]
file = "leveldesign_3v3_v01.scenario"
team = 1              # 1 to 8
x = 2710720.0
y = 1774720.0
place = 4             # optional: the team's next place when left out
rotation = 1.2        # radians, optional: as its teammate when left out
camera = -0.5         # radians, optional: its warm-up camera turned round it, as a move's
```

- The build copies a starting point of the same team (the one with the highest place; else the nearest of any
  team): its camera moved by the same offset, a copy of its warm-up camera path moved as far (then turned by
  `camera`), its angles. It stands at the ground's height
  there, read from the map (every shipped starting point matches its ground).
- New and moved starting points are checked on the map's movement and roads as the build leaves them (after its
  blocks, bridges and roads): one where no ground unit can stand (water, a cliff, a block for every unit, off the
  map) is refused, since the game would build that player's HQ wherever it finds room, possibly far away. A wood is
  fine (the owner, 2026-10-02: an HQ there works, and supply trucks drive through woods; only tanks and other
  vehicles with flags 11/21/55 are kept out). One more than about 30,000 map units from a road gets a warning: 95% of
  the shipped starting points are that close, a pattern, not a rule.

### The map's own items' values: `maps/<map pack>/items.toml` (built: `rusemod.scenario`; not yet seen in the game)

A mod changes some values of the map's own design items, one table each (the Studio's Maps tab: pick an item, then
This item's values):

```toml
[[set]]
file = "leveldesign_normal.scenario"   # which of the map's scenarios, as for [[move]]
item = 41                              # the item's number in that file, as for [[move]]
kind = "Spawn"                         # Spawn, CircularZone, RectangleZone, Name, LabelVille or LabelMontagne
camp = 2                               # a spawn: who gets it, -1 neutral or one of the scenario's camps (0 up)
trucks = 40                            # a supply depot: its trucks, 0 to 2,147,483,647 (the shipped have 15 to 72)
# radius = 75000.0                     # a circle zone: its radius, in map units
# width = 120000.0                     # a rectangle zone: its width and height, in map units
# height = 80000.0
# name = "zone_beach"                  # a spawn, named point or zone: the name the mission scripts find it by
# text = "BirelGoubi"                  # a town's or hill's name: the game text it shows (below)
```

- A file of its own beside `scenario.toml`: the build applies it after that file's moves, removes, starting points
  and spawns and after `places.toml`, to the map's own items only (numbered as for `[[move]]`).
- Each value is written in the type the item already has it in. A spawn without a camp gets one, and a supply depot
  without trucks gets them, as new spawns get them; a spawn, named point or zone without a name gets one; any other
  value an item hasn't got is refused. A name is one line of up to 200 letters a scenario file keeps in one byte each.
- `kind` guards as it does for a move. A skirmish scenario's items stay neutral: a camp other than -1 there is
  refused, as it is for a new spawn.
- A depot's trucks go up to what its 32-bit whole number holds (2,147,483,647); the Studio's old top of 1000 was its
  own, not the game's. A depot holds about trucks x trucks a convoy x money a truck (the last two are economy values,
  the Studio's Economy tab). More than the shipped 72 isn't tried in the game yet.

### Every depot on every map, or on one: `depots.toml` (built: `rusemod.scenario.with_depots`; not tried in the game yet)

A file at the mod's top (beside `mod.toml`; the Studio's Economy tab writes it). Each table gives every supply depot
of every scenario of a map its trucks: `[all]` for every map, `[maps.<map pack>]` for one, with `trucks` (each
depot's) or `times` (each depot's own trucks times this; a shipped depot without trucks has none, a new depot without
`trucks` counts as 25):

```toml
[all]
times = 2.0          # every depot on every map: twice its trucks

[maps.M04_Cotentin]
trucks = 60          # every depot on D-Day: 60 trucks (a map named wins over [all])
```

- The build writes each depot's trucks as if the mod set them in `items.toml`, before the mod's own changes: a depot
  the mod gives trucks itself (`items.toml`, or a new depot's `trucks`) keeps them.
- A later mod's table for a map, or for all maps, replaces an earlier one's.
- How often trucks leave a depot (`TempsENtreDeuxConvois`) is one economy value the game uses on every map: it can't
  be set per map.
- Zones and names are used by the scenario's mission script (§9): a size changed here changes where things happen,
  and a name changed here is lost to a script that still uses the old one.
- A town's or hill's name on the map is one of the game's texts, in its `ville_multi` table: the label's text names
  the key by its first 10 letters (the shipped scenarios, 2026-10-07: every town's and 31 of the 42 hills'; the other
  hills' texts, like "Hill 111", have a space and name no key). The Studio changes its words in every language with a
  `game:<key>` row (§6) in the mod's `text/studio-words.<table>.csv`.
- An item's turn is kept with its move (`rotation` in its `[[move]]`), for an item that has one (most named points,
  spawns and starting points, some zones; labels have none).

### New names, named points and zones: `maps/<map pack>/places.toml` (built: `rusemod.scenario`; not yet seen in the game)

A mod adds town and hill names, named points and zones to a map's scenarios, one table each (the Studio's Maps tab:
the Map side's Buildings & Names, Names tab, for town and hill names; the Scenario side's Add a spot or zone for named
points and zones):

```toml
[[place]]
file = "leveldesign_normal.scenario"   # which of the map's scenarios
kind = "Name"                          # LabelVille, LabelMontagne, Name, CircularZone or RectangleZone
x = 655000.0                           # where, in map units (the build puts it at the ground's height)
y = 500000.0
name = "landing_spot"                  # a named point (needed) or a zone: what the mission scripts find it by
rotation = 0.5                         # a named point or zone: its turn, in radians (a label has none)
# radius = 50000.0                     # a circle zone (needed)
# width = 50000.0                      # a rectangle zone (both needed)
# height = 50000.0
# text = "Spring_k3x"                  # a town's or hill's name (needed): the game text it shows
```

- Each is written as most of the game's own of its kind are (checked byte for byte against shipped ones,
  2026-10-07), added at the end of the scenario's items like a spawn, so the map's own items keep their numbers.
- A new town's or hill's name shows a game text of the mod's own: the Studio adds a row with a `game_key` of its own
  (a key of up to 10 letters, `Spring_k3x`) to the mod's `text/studio-words.ville_multi.csv` (§6), its words
  the same in every language until the words panel changes one; taking the label back takes the row with it.
- Named points and zones matter only to a mission script that uses their names (§9: the Studio's script editor).

### How many players: `maps/<map pack>/map.toml`

```toml
players = 8                   # 2 to 8 (the game's lobby has 8 seats: a map set to 10 still seats 8, tried 2026-10-02)
entry = "(6) Cotentin (3v3)"  # optional: which of the map's entries, when it has several (the map list's name)
```

- A map played online and in BATTLES has an entry in the menus. The build sets its number of players, its size group
  (as the shipped maps of that many players have it), a two-team map's game type (1v1, 2v2, 3v3; past 3v3 it stays
  as the map has it: no shipped map is 4v4, so how the menus list one is untested), and the name's count
  ("(6) Cotentin (3v3)" becomes "(8) Cotentin (4v4)").
- It refuses a count the entry's scenario can't seat, naming each starting point that's missing (`[[start]]` above,
  or the Studio's Add HQ start). It counts a team's points, not their place numbers: every shipped entry seats
  its own count this way.
- A map that offers three teams with a count that isn't a multiple of 3 gets a warning: whether that layout is still
  offered, or gives uneven teams, is untested.
- Tried in the game on 2026-10-02 (Strategists set to 10): the lobby showed "Number of players 10", so
  the count reaches the menus; the lobby still had 8 seats and the match loaded with 8. A count from 2 to 8 on a map
  that had fewer isn't tried yet. The menus show the map's English name ("Strategists"), not the
  map-list name, so the "(10)" in that name wasn't seen.
- A team with fewer starting points than players: the team's first lobby slot takes the point and the
  next player starts with no HQ and no units, without a message; the build refuses it for that reason.

### Cover and blocked ground: `maps/<map pack>/cover.toml`

Where units hide is baked into each map: a grid of cells with layers, two of which matter here: "in forest" (units there are hidden, and ambush), and **"AI: blocked"**. Eugen drew them as zones, not from
the trees: a town or a wood a mod adds gives cover only where cover is painted. A mod paints circles (or squares), in
order:

```toml
[[paint]]
x = 801088.0        # map units, like a scenario's positions
y = 881645.0
radius = 20000.0    # a cell is painted when its centre is inside (Blitz: 1,024 cells a side, 1,280 units each)
layer = "cover"     # or "blocked"
erase = true        # optional: clears the layer instead (a wood's cover taken away)
square = true       # optional: a square along the map's axes, `radius` (map units) from its middle to each side;
                    # its edges follow the grid's rows and columns
```

- **`blocked` doesn't stop units moving, but it stops their direct fire across it**: a unit fires its direct
  weapons only along a line crossing no blocked cell (artillery doesn't ask; read from the game 2026-10-09, not
  tried in the game). It is also what the AI asks about ground (its sight lines, where it builds and
  defends, and the AI grid's clearance); units move by the movement graphs alone, and walk on shipped "blocked" cells
  too (from 3% of them on SuperCrossroads4 to half on Ardennes). To keep units off, add a `movement.toml` block with
  the same x, y and radius: the build warns about a blocked paint with no block holding its middle.
- `square` is written by hand for now, here or on a `cover` / `uncover` stroke in terrain.toml: the Studio's cover
  brushes paint circles (its map view draws a square stroke of terrain.toml as a square).
- `rusemod.cover` changes exactly the cells in the circles and nothing else (checked on every shipped map).
- Circles apply in load order, a later mod's over an earlier one's.
- Infantry on painted cover are hidden in the game, as in a wood (2026-09-30).

### Ground units can't use: `maps/<map pack>/movement.toml`

Where units can go is each map's movement, one for infantry and one for vehicles (`rusemod.nav`). A mod takes
ground away, one table each:

```toml
[[block]]
x = 871088.0
y = 881645.0
radius = 26000.0
units = "all"        # or "infantry" or "vehicles"
```

- The ground inside a block is closed to those units, and the ground around it is given back, so only the block
  itself is lost.
- **Placed buildings are solid:** every building in the mod's `scenery.toml` becomes a block as wide as its model
  reaches, times its size (`rusemod.nav.solid_blocks`); `solid = false` on an object leaves it walk-through. The halls,
  hangars, barracks, huts, bunkers, silos and base buildings the game files under props (`rusemod.scenery.HOUSES`) are
  solid too, closed over their own ground alone, so the street beside a long hall stays open; not tried in the game. So does
  every placed model of a mod's own whose asset.toml says `solid = true` (§ map assets).
- Proven in the game (Blitz, 2026-09-30): units can't enter a blocked pit.

A mod gives ground back the same way (the reverse of a block; the Studio's Open brushes):

```toml
[[open]]
x = 871088.0
y = 881645.0
radius = 26000.0
units = "vehicles"   # or "all" or "infantry": a wood vehicles couldn't drive into
```

- Opening adds ground for those units where the map has none, joined to the ground they already use
  (`rusemod.nav.Graph.open_ground`), in pieces of 5 m or more (in a town or on a bridge, 1.25 m). Ground no unit
  could reach (an island the open doesn't join to the rest) stays closed: an order onto such ground would crash
  the game. The map's own ground and roads stay as they were. Where opened ground leads to ground whose circles it
  only just misses, one circle more joins the two (`Graph.stitch`).
- `spare = true` on a `[[block]]`: one that may be left out. The movement file of a map counts at most 65,535 entries;
  when a map would have more, its spare blocks are all left out and the build says so. The Studio's Map importer marks
  the ditches and streams of a real place so: it closes every water it draws to every ground unit, and the strip of
  ground past the map's edge.
- `last = true` on an `[[open]]`: one that comes after everything the build closes by itself (new water, placed
  buildings), cut to keep clear of the buildings. The Map importer opens the roads beside and over a place's water so.
- A file's blocks apply before its opens; the Studio's strokes after both, in their order. Where a block and an open
  meet, the later one wins. Bridges, new roads and the cover check keep clear of blocks only.
- **Water:** an open over water is allowed, with a warning naming the spot: units stand on whatever ground is
  there, so an opened river puts them on the riverbed. Buildings in an opened town are walked through.
- An open that opens nothing (the ground was open already, it is smaller than 5 m, or it touches no ground units
  use) gets a note. The AI's grid follows the vehicles' movement (`rusemod.aigrid`).

### Worked-out answers: `maps/<map pack>/solved.bin` (built: `rusemod.solved`; not seen in the game yet)

A map changed all over asks the build some long questions. On the most extreme map we have (a drained sea), working
out where units can go takes two of the PC's cores several minutes, beside the ground being painted. The modder
waits for that once. Players shouldn't: the Studio's **Export mod…** puts what the build worked out into the mod, and
a player's build takes it from there.

- **Never written by hand.** The export writes it; delete it any time and the build works everything out again.
- **No game files in it.** It holds our own numbers only: where the new movement circles go. Nothing in it is a
  file of the game's or a piece of one, and a mod with this file still changes data only.
- **Locked with the game.** The file is locked with a key made from the game's own movement file for that map, as
  shipped. Without the game it can't be read, the key is in no code of ours, and a file somebody changed without the
  game doesn't open. It isn't hidden from someone who has the game: their copy has to read it.
- **Only for the exact same question.** Every answer is named by a fingerprint of everything it was worked out from
  (the map's movement as the build has it, the zones, the limits). Another version of the game, another version of
  the mod or another mod changing the same map asks another question, gets no answer and works it out.
- **Never trusted as it is.** A build weighs every answer it takes (on the grid, inside the opened ground, off the
  ground units already have, reachable) and works out the ones that fail. A file that doesn't open is left out with
  a note; the build goes on without it.
- **The same game files either way.** On the extreme map the build with the answers gave the same game files, byte
  for byte, as the build that worked them out (nothing kept: the modder's build and a player's first build with the
  answers both under 10 minutes, the player's the shorter). So the fingerprint and the join code (§12) don't depend
  on who had the file.
- **Today it carries the movement step only.** The other long map steps (ground painting, riverbeds) are still made
  on each PC from the mod's strokes, then kept in the build cache.

### The water's look: `maps/<map pack>/water.toml` (built: `rusemod.waterlook`; not seen in the game yet)

The Studio's Map Paint > **Water colour** writes it. The game holds two water looks a map (by its own rule the sea
takes look 1, rivers and lakes look 2) and draws each water square (27,306.67 map units, about 105 m) as look 1, look 2
or a mix of the two; a mix changes softly over one square, so its edges are never sharp. A look is a colour (only its
hue and strength count: how bright it is, is `brightness`), how bright the water's own colour is, and how far the eye
sees into the water before its colour takes over (`clearness`, map units: low is murky, high is clear).

```toml
blend = [[12, 40, 1.0], [13, 40, 0.5]]   # water squares: [column, row from the map's corner, mix 0 = look 1 ... 1]

[look1]               # the map's first look (the sea's): all three, or the table left out to keep the map's own
colour = "#80c0ff"
brightness = 0.9      # 0.01 to 1
clearness = 15000.0   # 100 to 100,000 map units

[look2]               # the second (rivers' and lakes')
colour = "#ffc45e"
brightness = 0.42
clearness = 2000.0

[reflection]          # the whole map's, any of them
glint = 1.0           # the sun's sparkle on the water, 0 to 6 (1 on most maps)
foam = 1.0            # how much foam shows, 0 to 3
foam_time = 70.0      # seconds foam lasts, 1 to 120
sea_waves = 0.18      # how rough the sea is, 0 (a mirror) to 0.6; rivers and lakes show the game's own ripples
sea_wave_size = 100000.0   # map units one pattern of the sea's waves spans, 5,000 to 5,000,000
```

Squares left out keep the map's own mix. The build writes the looks into the map's water settings (a new map first
gets a settings file of its own, so the map it copies keeps its water) and each square's mix into the map's water
lookup picture, after the mod's water brushes and paint; the dry squares beside a mixed one take its mix, so the
game's soft blend doesn't pull an edge toward the other look. When several mods give a map a water look, a later
mod's look or setting wins, and their squares add up (a later one wins on the same square). The sky the water mirrors
is the map's sky, which units and buildings mirror too, so it is not part of this file.

### New roads: `maps/<map pack>/roads.toml`

The roads supply trucks and units follow are each map's road network (`rusemod.roadnet`). A mod adds a road as its
line, in map units:

```toml
[[road]]
points = [[500000.0, 650000.0], [640000.0, 700000.0], [800000.0, 650000.0]]
join = 20000.0       # an end this near a road joins it (a junction); else it's a dead end (default 20000, ~77 m)
```

- The line gets points about 2,300 map units apart, linked in a chain; each end is linked to the road it lies within
  `join` of, measured to the road's line, at the nearer point of that stretch of road (a game map's road points are
  up to 450 m apart, so an end drawn on a road between two of them still joins it).
- Proven in the game (Blitz, 2026-09-30): **supply routes follow it** (a depot's route took a new shortcut road).
- Units plan along a road only where the movement says they can follow it. The build adds that for the new road in
  both the infantry and the vehicles' movement, the way the shipped maps have it for theirs, never through a `movement.toml` block or a solid building of that movement's
  units, nor across a town's buildings. A road that gets none in a movement (all of it in one circle, or through
  woods vehicles can't enter) is said in the build's notes: units go across country there. Not tried in the game
  yet.
- `paint = true` (the default) makes it look like the map's own roads, from afar and up close (**proven in the game
  on D-Day, 2026-10-02**):
  - **From afar:** it's painted into the ground's texture tiles the way the map's own roads are across: their colour
    in the middle and their shoulders, measured on up to 300 of the map's road pieces, and the same mark in the
    map's close-up ground map. Each map gets its own.
  - **Up close:** the map's own asphalt stickers are laid along it the way the map lays its own, each with an edge
    sticker either side. The desert maps' are laid the same way; only D-Day's have been seen in the game. A map with
    none of them gets the paint only.
  - **Its path cleared:** the map's plants and props within 1,500 map units (about 6 m) of the road's line are taken
    off, as an erase area would, but its woods' cover and movement stay as they were, and its buildings stay.
    `keep_trees = true` (default false; the Studio's "Keep the trees on new roads") keeps the trees and bushes on
    its path (props still go): a road under the trees. Where such a road runs through one of the map's woods, the
    ground's picture shows it fainter and greyer (a third as strong); a road that clears its trees is painted
    through woods as the map's own roads are (seen in the game 2026-10-03).
  - The map's own road pieces and road model are written too, as before.
  `bridges = true` (the default) puts the map's own bridge kind where it
  crosses water, one piece stretched
  bank to bank (rusemod.bridges), with a floor units stand on: the floor of a shipped bridge of its kind, carried
  onto the new banks (rusemod.floors). A bridge placed by hand in
  `scenery.toml` gets one the same way.

A mod also takes the map's own roads and bridges out (the Studio's Roads dock: Take out the map's roads, Take out
the map's bridges), a line before the `[[road]]` tables:

```toml
take_out = ["roads", "bridges", "crossings"]   # any of them ("crossings" goes with "bridges")
```

- `"roads"`: the map's road network goes, with every link the movement has to it (supply trucks and units should
  then plan their way across country, as on a map with no roads); so do the roads drawn from high up and on the map
  table, and the road stickers up close (asphalt, cobbles, dirt tracks, their edges and junctions). The mod's own
  `[[road]]` go in afterwards, in the look the map's own had, and must still make one network between them.
- `"bridges"`: the map's own bridges are erased, both the objects and the model the map draws them with, and the
  floors units stood on are sunk under the ground. The movement over their decks stays (unless `"crossings"`, below,
  closes it): units still cross there, on the ground under them. Drain the rivers (the water brushes) to cross anywhere.
- `"crossings"` (needs `"bridges"` beside it; the Studio's "Close the old bridges' crossings", which turns the bridges
  on too): where each old bridge stood over water, the deck is also **closed** to units and the **road network's links
  through it are cut**, the same closing a replaced bridge gets (`rusemod.bridges.old_crossings`). So nothing crosses
  where the bridges were, supply trucks included, and the rest of the road network stays: the way to remove a bridge
  and the road over it without taking every road out. A new road of the mod's own that crosses at the same place
  gets its own bridge there (its deck stays open). If closing the old decks would cut ground off from the rest of
  the map, the build says so (`take_out ... crossings: ... would cut ground off`) instead of writing movement an order
  could crash on: leave a way across (a road of your own over water gets a bridge). Not tried in the game yet.
- Every mod's `take_out` counts: one taking the roads out and another the bridges takes both.
- Seen in the game (2026-10-05, a drained D-Day): the map's road lines gone. Not tried yet: supply trucks and units
  planning across country without them, and the bridges checked one by one.

## 9. Scripts

- A mod in our own format brings no programs of its own, and scripts in two places only: the game's mission scripts it changes, and a
  battle's own script. The build refuses any other. New units get their place in the game's unit list from the build itself.
- **The game's mission scripts** (the scripts of its maps in `IA_Common.dat`: the campaign's chapters, challenges,
  Operations): "allow a tool to edit mission scripts" (the owner, 2026-10-07). A mod changes one by bringing its whole text, as the Studio's script editor
  (Battle Forge, **Script**) saves it, with the script as the game runs it beside it:

  ```
  scripts/<map>/<part>/<file>.py     the text (a game script's map, part and file as the Studio's list names them:
  scripts/<map>/<part>/<file>.xyz    scripts/m04_cotentin/scripting_chapter1/effetmap.py); and the game's form of it
  ```

  The Studio only saves a text the game's own Python (2.5.1) reads, and makes the `.xyz` with it. A build with that
  Python at hand makes the `.xyz` again from the text and stops when the two differ (changed by another tool); a
  build without it (the Launcher) uses the `.xyz`, and stops when only the text is there. A script the game hasn't
  got, or one changed by two mods, stops the build too. Each mod that changes scripts gets a warning that says so. The game's own text again (saved
  unchanged) takes the mod's script out. Not tried in the game yet.
- **A battle's own script** (built: `rusemod.battlescripts`; not seen in the game yet) does what the timeline can't. The game runs no
  script of a map in BATTLES; ours runs there and calls it. It stands beside its battle, its text and the game's form of it, and
  `script = "tipperary.py"` in the battle's `[[battle]]` table names it (§8):

  ```
  maps/<MapPack>/battle/tipperary.py     the text (small letters, digits and _, starting with a letter)
  maps/<MapPack>/battle/tipperary.xyz    the same as the game runs it, made by the game's own Python 2.5.1
  ```

  It has one or both of two functions, each called with the battle:

  ```python
  def begin(battle):                      # once, as the match starts
      battle.message("Hold the bridge.", side=1)


  def second(battle):                     # every second
      if battle.held(1, 1890, 2340, 150, 60) and battle.due("held"):
          battle.did("held")
          battle.money(500, side=1)
          battle.bring("reserve")
  ```

  Places are metres from the map's north west corner, as the Studio shows them; `side` is the side's number in the plan, 0 for everybody.

  | Call | What it does or answers |
  |---|---|
  | `seconds()`, `level()`, `sides()` | seconds since the start; the computer's level (`"easy"`, `"normal"`, `"hard"`); the sides somebody plays |
  | `units(side)`, `near(x, y, metres, side=0)` | a side's units, its buildings not among them; the units that near to a place |
  | `holds(side, x, y, metres)`, `held(side, x, y, metres, seconds)` | whether the side or its allies stand there and no enemy does; whether for so long without a break (ask every second) |
  | `lost(group)`, `no_headquarters(side)`, `captured(area, side=0)` | whether a group is gone; whether a side's last headquarters fell; whether a sector was taken and is still theirs |
  | `due(name, after=0, every=0)`, `did(name)`, `later(name, after)` | whether something you gave a name is still to be done; that it is done; true once, so many seconds after that |
  | `message(text, side=0, unit='', voice='', seconds=12.0)` | a message, as an event's |
  | `money(dollars, side=0)`, `win(team)` | pays; ends the match for a team |
  | `bring(group)`, `send(group)` | a group that waits for it comes, or starts its order |
  | `goal(name, text, side=0)`, `reached(name)` | a goal in the Escape menu, and that it is reached |
  | `make(side, unit, x, y, turn=0.0)` | a new unit or building of a side, by its class name; the unit, or None |
  | `move(units, *places)`, `attack(units, enemies)` | orders for units |
  | `kept` | a table of your own that goes into a saved battle: numbers, texts and lists only |

  - Every player's PC runs the script and has to come to the same: go by what stands here, never by the camera, the mouse, who sits
    at the PC, random numbers or the PC's clock. The Studio and the build name the places in a text that usually don't.
  - `exec` is refused: the game's Python can't take it, and the match would stop. An error in the script ends the script, not the match,
    and a line on the screen says where.
  - The `.xyz` is checked against the text as a mission script's is (above). A battle that names a script the mod hasn't got stops the build.
- A mod with a script of either kind has the mark **Runs scripts** in the Launcher, which asks the player before it plays one.
- An older `.rmod` mod (§13) may replace the game's own scripts; the build warns when it does.

## 10. Build semantics

A mod is a list of instructions ("set this", "multiply that", "clone this unit"), never a copy of game files.
Every build starts from the untouched game and replays the instructions of every mod in a fixed order, so the result
depends only on the game build, the mods and their order.

### 10.1 Steps

1. **Resolve:** pick the mods and versions and put them in load order (§10.6).
2. **Read:** turn each mod's `.rndf`, `.csv` and `files/` entries into operations (the patch IR).
   Every operation remembers its mod, file and line.
3. **Apply:** start from the base game for this build and apply the operations one at a time: mods in load order;
   inside a mod, files sorted by path; inside a file, top to bottom. Then the `final` operations, in the same order
   (§10.6).
4. **Check, cook, pack, fingerprint.**

**One rule explains most of what follows:** every operation sees the game exactly as the operations before it left it.

### 10.2 Operations

| Operation | Written as | Works on | Result | Error when |
|---|---|---|---|---|
| set | `P = v` | any property | the value becomes `v`, converted to the property's type (§5). An absent property is added | the object doesn't exist; `v` can't convert |
| multiply | `P *= k` | a number, or each item of a list of numbers | value × k | the property is absent (below) or not numeric |
| add | `P += n` | a number, or each item of a list of numbers | value + n | same as multiply |
| append | `P += [a, b]` | a list | the items go at the end, in the order written; one that's already in the list isn't added twice | the property isn't a list |
| remove | `P -= [a]` | a list | every item equal to `a` is removed | never; if nothing matched, a warning |
| insert | `P.insert(after=x, value=v)` (also `before=`, `at=`) | a list | `v` goes next to the first item equal to `x` | `x` isn't in the list |
| delete property | `delete P` | any property | the property is removed, so the engine uses its built-in default | never |
| create | `Name is Class ( … )` | nothing yet | a new object with exactly the properties written | the name is taken; the engine doesn't know the class |
| clone | `Name is clone Src ( … )` | an object | a copy of `Src` (§10.5), then the body is applied to the copy | `Src` doesn't exist; the name is taken |
| delete object | `delete Obj` | an object | the object is removed | anything still refers to it once all mods have run (the validator's dangling-reference check) |
| replace file | `files/replace/<game path>` | a game file | the whole file is replaced | the game file doesn't exist |
| add file | `files/add/mods/<mod id>/…` | nothing yet | a new file | the path is taken |

- `+=` with a number is arithmetic; `+=` with a list `[…]` appends. It's the only operator with two meanings.
- **Math on an absent property is an error**, because the engine's default isn't stored in the data (a default
  `Nationalite` of 0 is simply not written). The fix is to `set` it first.
- **Deleting is risky.** Game scripts look objects up by name (`Database.GetObject`),
  which the validator can only partly check. Hiding a unit (`ShowInMenu = [0, 0, 0, 0, 0]`) is usually the safer choice.
- A target that doesn't exist in this game build is an error that suggests a rebase (§11). It's never skipped silently.
- **`patch every <class>`** applies its body to every object of that class that exists at that point in the load order,
  including clones from mods loaded earlier and unnamed parts inside other objects (a weapon's ammunition). With a
  filter, `patch every TAmmunition [AmmunitionId=1120]`, only the objects whose property has that value. Objects that
  lack a property the body does math on are skipped and listed in the report, instead of stopping the build; finding
  no object at all is an error (the class or the value doesn't exist in this game build).
- **Numbers in lists keep the list's type:** an item added to, removed from or inserted into a list of numbers takes
  the type the list has (a flag added to a `uint32` list is a `uint32`), so `InitialFlagSet += [71]` is enough.

### 10.3 Numbers

- Literals are read as exact decimals: `1.10` is exactly 1.10, not the nearest binary fraction.
- When several operations change the same number, the whole chain is computed exactly and **rounded once**, when the
  value is written: integers round the school way, half away from zero (52.5 → 53, like Excel's `ROUND`), `float32`
  values to the nearest float32.
- Same inputs, same answer on every PC. Multiplayer depends on it (§10.9).

### 10.4 When two mods touch the same thing

Three levels:
- **Error:** the build stops and nothing is deployed. The message names both mods, files and lines.
- **Warning:** the build goes ahead; the build report and the launcher's mod-set screen show it. `override` in front of
  the later operation (`override ProductionPrice = […]`) says "I mean it" and turns that warning into a note.
- **Note:** only in the build report.

Mod A loads before mod B, and both touch the same property, list, object or file:

| A does → B does | Result | Level |
|---|---|---|
| set → set | B's value wins | warning (none if the values are equal) |
| set → multiply / add | B's math runs on A's value | note |
| multiply / add → set | B's value wins; A's change is lost | warning |
| multiply / add → multiply / add | both apply, in load order (the order matters when × and + mix) | note |
| delete property → set | B puts a value back | warning |
| delete property → multiply / add | nothing to calculate with | **error** |
| set or math → delete property | A's change is lost | warning |
| append → append | both sets of items are added, A's first | none |
| append → remove (the same item) | B takes A's item out again | warning |
| remove → append (the same item) | B puts the item back | warning |
| remove → insert next to that item | the anchor is gone | **error** |
| set whole list → append / remove / insert | B edits A's new list | note |
| append / remove / insert → set whole list | A's list edits are lost | warning |
| patch object → delete object | A's changes are thrown away | warning |
| delete object → patch, clone or refer to it | the object is gone | **error** (a clash the old `.rmod` format can't show) |
| create / clone → create / clone with the same name | two objects can't share a name | **error** |
| replace file → replace file | B's file wins | warning |
| replace file → patch inside that file | B's patch runs on A's replacement | note |
| change a game file whole → the same (§7) | B's file wins; the Launcher offers *Use the one from A* (moves A below B) | warning |

Also:
- In a list of references, an item that's already there isn't added twice (a note). Lists of plain values keep duplicates.
- Every final value keeps its history: for any property, the report shows the chain of operations that produced it
  (mod, file, line, and the value after each step).
- `[conflicts]` in a manifest (§3) is checked before anything is applied: if either mod lists the other, combining them
  is an error.

### 10.5 Clones: what's copied, what's shared

A unit is one named object plus unnamed sub-objects (weapon slots, turrets and so on), linked by references.
- **Owned sub-objects are copied.** An unnamed sub-object belongs to the source when the only way to reach it from any
  named object is through the source.
- **Shared sub-objects are not copied.** If other named objects also reach it (several units using one weapon object,
  say), the clone points to the same one.
- **Named objects are never copied.** References to anything with its own export path, and imports (`$/…` from other
  files), keep pointing to the original.
- **Fresh identity** (built: `src/rusemod/identity.py`): the clone gets its new export name, plus fresh values for
  what must differ between units:
  - `DescriptorId`, `TrackingId`, `AmmunitionId`: one more than the highest in the game, if the class uses them as
    ids (no two of its objects share a value). A copied ammunition (a weapon's own ammo) gets its own id, so mods
    that find ammo by id (`@TAmmunition[AmmunitionId=…]`) never find the copy by mistake.
  - `ClassNameForDebug`: the clone's own name, written like the source's (`Descriptor_Unit_R2_X` gives `Unit_R2_X`),
    with `_2`, `_3`, … added if that's taken.
  - `PositionInMenu` (slot = row × 100 + column): units with the same `Nationalite` and `Factory` share a build menu.
    The copied slot is kept if it's free in the clone's menu; otherwise the clone goes after the last unit of the
    same row.
  - Anything the clone sets itself is kept. The build report lists every fresh value, and warns when a new object
    ends up sharing one with another object (after a later patch, say).
  - The name shown in game (`NameInMenuToken`) stays the source's unless a text mod gives the new unit a name of its own (§6), as the Studio does.
- **A copy of that moment:** a clone copies its source as it is at that point in the load order. Later patches to the
  source don't reach the clone, and patches to the clone never reach the source.
- **The game's unit list:** R.U.S.E. only uses the units it lists, so the build lists every copy of a listed unit
  too, as its source is listed (named after the copy's `ClassNameForDebug`). A unit made from scratch, or a copy of an
  unlisted one, gets a warning: the game ignores it. Deleting a listed unit is an error for now (the list would point
  at nothing).
- **Mods never contain scripts or programs** (`.py`, `.exe`, `.dll`, `.bat`, the game's compiled scripts, …): the
  build refuses them, apart from the game's own mission scripts a mod changes under `scripts/` (§9). Listing new
  units (above) is the only such change a build makes itself, from one fixed pattern, and checked.
- **Giving a clone its own weapon:** clone the weapon or ammunition too, and point the clone at the copy:
  `Weapons[0].Ammunition = ~/Ammo_R2_Flamethrower`.

**Editing a shared sub-object through one unit** (`…Descriptor_Unit_X:Weapons[0].Ammunition`, when that ammunition is
used by other units too) would silently change every unit that uses it. So it's an error unless the patch says which
it means:
- `own`: give this unit its own copy first, then change the copy.
- `shared`: change it for every unit that uses it. The error message lists them, so the author can decide.

### 10.6 Load order and dependencies

1. **Versions:** each mod states the versions it accepts for its dependencies (§3). The resolver picks, for every mod,
   the newest version that all ranges accept. If none fits, the error names the mods that disagree.
   A mod set's lockfile (§12) pins exact versions, so a saved set never changes by itself.
2. **Order:** the mods and their rules form a graph:
   - a dependency loads before the mod that needs it
   - so does an optional dependency, when it's present
   - `load.after` / `load.before` add more arrows

   The builder walks the graph, and when several mods are free to go next it takes them alphabetically by id, so the
   order is always the same. A loop (A after B, B after A) is an error that names the loop.
3. **Mods that must not combine** (`[conflicts]`) stop the build before anything is applied.
4. **Final pass:** operations marked `final` (§5) run after every mod's normal operations, again in load order. So a
   balance pass marked `final` reaches the units every other mod adds, without listing those mods. (Factorio's
   final-fixes stage and ModuleManager's `:FINAL` work the same way.)
5. **Conditional blocks:** `when mod <id> ( … )` applies its contents only if that mod is in the set; `when not mod`
   is the opposite, and a version range can follow the id (`when mod better-ai >=1.2`). A mod named in a `when`
   counts as an optional dependency, so a compatibility patch always runs after the mod it patches. (Like
   ModuleManager's `:NEEDS`.)

### 10.7 Worked example

Three mods on build 190852. The prices are invented.

```ndf
// mod "econ-half" (loads first)
patch $/GFX/Everything/Descriptor_Building_BatimentAdministratif
(
    ProductionPrice *= 0.5
)

// mod "hardcore" (loads second)
patch $/GFX/Everything/Descriptor_Building_BatimentAdministratif
(
    ProductionPrice += 5
)

// mod "mg-nest" (loads third)
Descriptor_Unit_R2_MG_Nest is clone $/GFX/Everything/Descriptor_Unit_Tourelle_MG_US
(
    ProductionPrice = [20, 20, 20, 20, 20]
)
```

- With a base price of 105: econ-half then hardcore gives 105 × 0.5 + 5 = 57.5 → **58**. The other way round,
  (105 + 5) × 0.5 = **55**. Same mods, different order, different game. That's why the order is fixed and recorded.
- Both are math, so there's no warning, only a note showing the chain.
- The MG nest copies the turret's own sub-objects. Anything the turret shares with other units, and every named
  object it points to, stays shared.
- Add a fourth mod that deletes `Descriptor_Unit_Tourelle_MG_US`:
  - loaded **before** mg-nest: error. mg-nest clones an object that no longer exists.
  - loaded **after** mg-nest: the clone is fine, but anything that still refers to the turret (a build menu, for
    example) makes the validator stop the build until the fourth mod removes those references too.

### 10.8 Gameplay vs cosmetic

The builder sorts every file a mod set changes into one of two groups. Authors never declare it.

| Group | Files | In multiplayer |
|---|---|---|
| **Gameplay** | the game's data (unit data, maps, scenarios, even the few files that are probably the interface only), everything about a map's ground, scenery, cover and movement, and scripts | must be identical on every PC |
| **Cosmetic** | pictures, models, animations, sounds, videos, fonts, the interface's look and the texts | may differ between players |

- A mod set counts as gameplay if it changes even one gameplay file. Only gameplay files go into the fingerprint (§12).
- A file whose content ends up identical to the game's own doesn't count as changed.
- Cautious on purpose: when in doubt, a file is gameplay. A wrong "gameplay" only makes players match when they didn't
  strictly have to; a wrong "cosmetic" causes desyncs.
- To confirm in the 2-PC tests, models especially: in some games a model's size changes what
  can be seen or hit.

### 10.9 Determinism

- stable ordering everywhere, no timestamps
- canonical number formatting
- fixed compression settings
- normalised text (UTF-8, LF)
- fingerprints over canonical content, not raw bytes

### Decided (2026-09-28)

1. **Rounding:** the school way, half away from zero (52.5 → 53), the same as Excel's `ROUND`.
2. **Shared sub-objects:** editing one through a unit is an error unless the patch says `own` or `shared` (§10.5).
3. **Patch, then a later mod deletes the object:** a warning (§10.4).
4. **Patching many objects at once:** `patch every <class>` exists (§5, §10.2) for balance passes.
5. **A final pass** for balance mods (§10.6).
6. **Conditional blocks** for compatibility patches, `when mod <id>` (§10.6).
7. **WARNO's spellings** for values, references and comments (§5).
8. **Readable text keys** (§6).

## 11. Game updates

What the apps do today when the game gets a new build:

- Play and Test in game build again, and put each mod's changes on the game's files as they are now.
- **Objects and values** (§5) are found by name. A target that is gone stops the build, with an error that says the mod
  needs a rebase. A target that is still there, but that the update changed, isn't noticed: the mod's change goes on top
  without a word. So test a mod again after a game update.
- **A game file changed whole** (§7) is kept with the SHA-256 of the file it was made from. When the update changed that file,
  the build stops and says to make the change again.
- `game.builds` in the manifest names the build the mod was exported on: Export writes it. Play doesn't read it. The Launcher
  doesn't take a mod update made for another game build than the player's.

Planned, not built yet:

- a **base hash** kept in the mod for every object it changes, not only for whole files
- on a new game build, targets that stayed the same go through, and changed ones are shown to the author beside each other
  (old, new, the mod's) to decide
- `game.builds` gets the new build when the author confirms

## 12. Mod sets, lockfiles, fingerprints and join codes

```toml
# modset.lock
format      = 1
platform    = "0.3.0"
game_build  = "24687178"
fingerprint = "K7Q2-M9XD"   # written by the builder (below)

[[mod]]
id      = "ruse2-core"
version = "0.4.1"
sha256  = "…"
source  = "index"      # or a direct URL
```

- **Shape follows Modrinth's `.mrpack`:** each resolved file lists `path`,
  `hashes` (sha1 + sha512), `downloads` (one or more HTTPS mirrors) and `fileSize`, so packs stay tiny and files can
  live on any host. The TOML above is the human-edited form; the launcher stores the resolved JSON.
- **A published mod version never changes.** A fix is always a new version. That's what lets a mod id + version stand
  for exact files everywhere: lockfiles, join codes and the index.

### Fingerprint

A short code that is the same on two PCs exactly when the files their games load that decide play are the same. Since
the patch of 2026-12 (Launcher 1.0.2.4, Studio 1.0.2.5) it is made from the copy as it is finally written. Since
Launcher 1.0.2.5 and Studio 1.0.2.6 the copy holds the game's own files, as Steam's record on the PC names them, and what
the build writes; anything else in the game's folder stays out (when that record can't be read, the whole folder is taken,
as before, and the app says so):

```
SHA-256 over, in this order:
  "RUSEFP2\n"
  for each counted unit of the copy, sorted by its lowercase path with "/" separators
  (a unit is a file of the copy, or a member of one of its packs):
    the path, "\n", the SHA-256 of its canonical content as 64 hex characters, "\n"
```

- **Counted:** the game program always, then every file that decides how the game plays (§10.8). Files that only
  change how the game looks or sounds (textures, models, animations, sounds, videos, fonts and texts) are left out, so
  two players with different skins still match; the game's language file is left out too, so two players whose Steam
  game languages differ still match. Since Launcher 1.0.2.5 the game's manuals and its crash sender are left out as well. Two looks
  inside files that count are left out too: the loading screen's text colours, and the size the water's wave pictures ask for.
- **Canonical content:** the game's data files are hashed as their content, uncompressed, so compression can't change
  the fingerprint. Every other file is hashed as written.
- **No build number and no mod name goes in the fingerprint.** The copy's own files decide: two different mod sets, or the same mods
  in another order, that produce identical gameplay files get the same fingerprint, and that's correct, because they
  play together fine.
- **Every counted file is read at every build.**
- **Shown to people as 8 characters** of Crockford base32 (digits and letters without I, L, O, U, so nothing is
  misread), e.g. `K7Q2-M9XD`.
- The build still makes the older fingerprint (`RUSEFP1`: the Steam build id and the gameplay files the mod set
  changes) for its own use; the join code is no longer made from it.

### Join codes

No server needed. A join code carries the copy's fingerprint and, to say what differs, the game's version, its mods and
their versions. How a player reads one: the wiki's
[How to read a Multiplayer check code](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Read-a-Join-Code).

- `RUSE2:` + Crockford base32 of:
  - format (1 byte, 3 since Launcher 1.0.2.5), the Steam build id (4 bytes, 0 = not known), the fingerprint (its first
    10 bytes), mod count (1 byte)
  - per mod: its id (length + text) and version (3 bytes: major, minor, patch)
  - the Steam branch the player picked: a length byte and its name (255 = public, 0 = not known)
  - a 4-byte checksum (CRC-32) that catches typos and cut-off pastes
- **Two codes are the same game exactly when their fingerprints are equal.** The build id, the branch
  and the mods in a code decide nothing; when the fingerprints differ, they name what differs (two versions of the game,
  or "They have X 1.2.0; you don't."), or, when they are the same, the launcher says the games' files differ. Each player
  can then save a file list and open the other's: it names the files.
- **A code is only shown for the set that is picked, as it is built now.** Otherwise the launcher shows none and offers to
  build it.
- A copy built with a cheat or a test tool gets a build code for its lock made from the same fingerprint, so two copies
  with the same join code have the same build code.
- A code in an older form (`RUSE1:`, or `RUSE2:` with format 2, made by Launcher 1.0.2.4) is not compared: the launcher
  says it was made by an older version of the app, and the one who has it updates the app and sends the new code.
- **Built:** `src/rusemod/lock.py`, tested in `tests/test_lock.py` and `tests/test_w7_code.py`. Reading a code forgives
  spaces, lower case, dashes, and I / L / O typed for 1 / 0.

### Decided (2026-09-28)

1. **A published mod version never changes;** a fix is always a new version, so a version number always means the same
   files (like a store's item number).
2. **Join codes carry mod names, versions and the fingerprint** instead of the whole lockfile.
3. **(2026-12-17) The join code is made from the copy as it is finally written.** Only the fingerprint decides; the
   game build, the mods and their order no longer go in. Looks files and the game's language file are left out, and
   every counted file is read at every build.
4. **(2026-12-18) The game's version and Steam branch are in the code again,** beside the fingerprint and not in it, so
   Compare can say that two players have different versions of the game. The copy takes only the game's own files.

## 13. Older `.rmod` mods

When an older `.rmod` mod is added, the apps remake it in our form (its RUSE Depot lines); the picked file itself is
never changed, and RUSE Depot builds the remade mod like any other. `tools/rmod_to_mod.py` rebuilds an `.rmod` as a
mod of ours, for editing.

- **One JSON file**, the old format: the mod's name, version, author and the game build it was made
  on, then its changes: values of the game's data (objects found by a property such as `ClassNameForDebug`, or by
  their place in a file), texts, whole files it replaces (music, videos, scripts, scenarios, pictures) and the
  map layers it paints.
- **What carries over** (`tools/rmod_to_mod.py`):

  | In the `.rmod` | In our mod |
  |---|---|
  | match by a property | `patch @TClass[Prop=value]` (§4) |
  | `{}` | `patch every TClass` |
  | anchor | `patch shared @[Prop='v']:steps` |
  | `create`, `delete_props` | `Name is TClass ( … )`, `delete Prop` |
  | `$ref`, `stable_ref`, anchor references, `TransRef` | `~/Name`, `@TClass[Prop='v']`, `@[…]:path`, `$/…` |
  | texts | `text/<table>.csv`: `game:N_UNI_15` rows; new texts keep the original key as `game_key` |
  | objects found by their place in a file, whole files, map layers | not carried, never guessed: the statement stays in the `.rndf` as a comment with the original's values, and the mod's README lists it |

  A few mods have recipes in the tool (a flag that is added or removed instead of the whole list rewritten, a copy
  of a unit instead of one built from scratch, a path for an object the original matched by position); each is
  written into the README as an assumption to check in-game. The manifest records the origin (`[origin]`: `format`,
  `file`, `id`, `game_version`) and the build in `[game] builds`, so the launcher can say "made on another build".
- **Builds.** Matches by property survive a build change; positions don't. A rebuilt mod is built against the
  installed game whatever build the original was made on (the values are the author's, the objects are found by name).
- **Mods that don't go together** (built: `rusemod.rmod.clashes`, 2026-09-30). Before any `.rmod` set is built, and
  live while a set is edited in the launcher, the `.rmod` files are compared (read only, no pack opened: under a
  second for 75 mods). Found after DomesticNukes put all 75 community mods in one set: the build said 0 errors and the
  game crashed (seven mods each brought their own copy of one map script, and only the last one's survived).

  | Kind | When | What happens |
  |---|---|---|
  | file | two mods replace the same whole file (a script, video, sound, picture, map file, text file or game data) with different bytes | **refused** |
  | script | two mods replace the same file inside the same archive with different bytes | **refused** |
  | archive | one mod replaces a whole archive, another edits files inside it (either order) | **refused** |
  | create | two mods add a new object with the same name (`ClassNameForDebug`, `AmmunitionId` or `_ShortDatabaseName`) in the same file | **refused** |
  | value, text | a later mod changes values (or texts, or map layers) an earlier one changed | allowed; the later wins, and the launcher says so before Play, pair by pair |

  Refused means the build stops before building anything and names every clash; the launcher greys out Play and
  shows the reasons in a red box. Identical bytes in two mods aren't a clash. Our own mods keep their rules (§10.4,
  §10.6).

## 14. Not yet

- Which of the game's guns and hits a unit sets off isn't read yet, so a unit's page sends to its voice lines and
  engine only; its weapons' sounds are changed by kind in RUSE Decoy (§7). Animations come to RUSE Decoy next.
- The gameplay and cosmetic split (§10.8) is cautious on purpose; the two-PC tests will tell where it can relax.

## 15. The mod index (Supported mods)

Built: `src/rusemod/mod_index.py`, the launcher's "Supported mods" tab (2026-09-29; called "Browse
mods" until Launcher 0.3.0, which added ticking several mods, the cheats' group and the first run's "Choose your
mods"). No server of ours: a
small public git repository is the index, GitHub serves its file, and GitHub Releases hold the packages.

- **The repository:** [`sneadtristen6/Ruse-Mods`](https://github.com/sneadtristen6/Ruse-Mods) (published
  2026-10-01: the 75 mods of the launcher's library, their packages in the release `mods-2026-10-01`, and a README
  that lists them with a download link each). Its `index.toml` is what the launcher reads
  (`https://raw.githubusercontent.com/sneadtristen6/Ruse-Mods/main/index.toml`); the `index_url` setting in
  `settings.json` points the launcher at another copy.
- **The file:**

  ```toml
  format = 1

  [[mod]]
  id          = "airfield-capacity"                # the mod's id (mod.toml), lowercase letters, digits and -
  name        = "Airfield Capacity"
  version     = "1.0.0"
  author      = "…"
  description = "Airfields hold 128 planes instead of 8."
  homepage    = "https://github.com/…"             # optional: "More about this mod"
  download    = "https://github.com/…/releases/download/airfield-capacity-1.0.0/airfield-capacity-1.0.0.rdepot"
  size        = 1234                               # bytes of the package
  sha256      = "…"                                # 64 hex characters, of the package
  game_build  = "24670294"                         # the build it was made on (mod.toml [game] builds)
  fingerprint = "K7Q2-M9XD"                        # from the export (§12), for join codes later
  tags        = ["gameplay", "air"]               # "cheat": a cheat or a test tool (below)
  ```

  `id`, `version`, `download` (an `https://` link), `size` and `sha256` are required; an entry that lacks one, or
  repeats an id, is skipped and listed in the launcher's log, never the whole list. A `format` above 1 means "made
  for a newer launcher". `tags` is a list of words (a single word is taken as one tag); anything else skips the
  entry.
- **Offline test tools:** an entry tagged `"cheat"` (any case) is shown in its own group, "Offline test tools
  (optional)", after the others. It is never ticked for the player, in **All mods** or on the first run,
  and only the mods the player ticks are downloaded.
- **Adding a mod:** export it from the Studio (§2). The export says the file's size and SHA-256, and the Studio's
  "Share your mod" (opened after the export, and from the Mod menu) shows them with the `[[mod]]` entry ready to
  copy (`download` left empty: an entry left so is skipped) and the credit line to paste where the mod is shared
  ("Made with RUSE Studio <version> (<the project's page>)", from the manifest's `[made_with]`). **Publish to the mod
  list** (`StudioApi.publish_mod`) opens the list repository's **Add my mod** form
  (`.github/ISSUE_TEMPLATE/add-mod.yml` there) with its boxes filled in from the file (`mod_index.submit_url`: name,
  version, credit, what it does, the entry, the game build, made with), and saves a `.zip` copy of the file beside
  it (the same bytes; GitHub takes `.zip` attachments) with its folder open. The modder says what the mod changes and
  what its code does, attaches the `.zip` and submits. Nothing is sent from the Studio. On the list repository, a
  workflow (`check-submission.yml`, `tools/check_submission.py`) reads the attached file without running anything in
  it and comments: programs, files outside the game's data archives and paths that leave the folder are against the
  list's guidelines (`GUIDELINES.md`); changes to the game's own scripts get a maintainer's look. A maintainer then
  tries the mod, uploads it to a release and adds the entry. A pull request that adds the entry works too. A new
  version is a new entry line: change `version`, `download`, `size`, `sha256` (a published file never changes, §12).
- **Credit:** an entry may carry `made_with = "RUSE Studio 0.9.8"` (the Studio's export writes it into the entry);
  launchers that don't know the field skip it.
- **What the launcher does:** fetches the list (10 s timeout), keeps a copy in `<home>/index/` and shows that copy
  when offline, saying from when it is; marks each entry against the library ("new", "update available",
  "installed"); on Install, downloads the package, checks the size and the SHA-256 against the entry (anything else
  is deleted and refused), then adds it through the library like a file the player picked (§2). The list is
  searched by id, name, author, description and tags. Several ticked mods install in one go, one after another; one
  that fails (a download cut off, a checksum that differs) is named and the others still install. One install runs
  at a time. "See the list on GitHub" opens the repository's page.
- **The first run:** while the library is empty and the player hasn't chosen yet, the launcher opens "Choose your
  mods": the list with every mod ticked except the cheats, and Install or Skip. Either one is kept in
  `settings.json` (`launcher_mods_chosen`), so it isn't shown again. Offline it shows the copy from before; with no
  copy at all it says so and offers only Skip.
