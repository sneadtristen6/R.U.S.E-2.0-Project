# Lire un code de Vérification multijoueur

> **Pour :** les joueurs · **Il vous faut :** deux codes de partie qui ne sont pas les mêmes · **Durée :** 5 minutes

Vous n'avez jamais besoin de lire un code vous-même. Collez celui de votre ami dans **Vérification multijoueur**, cliquez sur **Comparer**, et la réponse dit ce qui diffère. Cette page est pour ceux qui veulent le voir de leurs yeux.

Voici le code d'un jeu avec deux mods, R.U.S.E. Reforged 1.1.0 et Pinnacle Map Pack 1.0.0, fait avec le Launcher 1.0.2.5 :

```
RUSE2:0C0QGW2P58HKWCHABQBYFSPV08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000ZZ6CNGK4
```

Le voici de nouveau, avec un espace entre ses parties :

```
RUSE2: 0C 0QGW2P 58HKWCHABQBYFSPV 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z Z6CNGK4
```

## Les parties, de gauche à droite

| Partie | Ici | Ce qu'elle veut dire |
|---|---|---|
| 1. Le début | `RUSE2:` | C'est un code de partie de R.U.S.E. |
| 2. La forme, 2 caractères | `0C` | La façon dont le code est écrit. `0C` est celle du Launcher 1.0.2.5. Les codes du Launcher 1.0.2.4 commencent par `08`, `09`, `0A` ou `0B`, et ne peuvent pas être comparés avec le vôtre. |
| 3. La version du jeu, 6 caractères | `0QGW2P` | La version de R.U.S.E. installée par Steam, ici 24670294. |
| 4. L'empreinte, 16 caractères | `58HKWCHABQBYFSPV` | Un contrôle fait à partir de chaque fichier de votre jeu moddé qui décide de la façon dont il se joue. **Cette partie seule décide si vous avez le même jeu.** |
| 5. Les mods | `0887…2000` | Combien il y a de mods, puis le nom et la version de chacun, dans l'ordre de votre ensemble. |
| 6. La version choisie dans Steam | juste avant la fin | D'habitude « public », celle que tout le monde reçoit. |
| 7. La fin, les 7 derniers caractères | `Z6CNGK4` | Repère les fautes de frappe et les codes coupés. |

Le code est très serré, les parties 5 et 6 ne peuvent donc pas être lues lettre par lettre : le nom d'un mod n'y est pas écrit comme un mot, et un caractère peut appartenir à deux parties. Les parties 1 à 4 sont toujours à la même place : celles-là, vous pouvez les comparer à l'œil.

## Deux codes côte à côte

Mettez un code sous l'autre et regardez depuis la gauche :

| Ce qui diffère | Ce que cela veut dire | Ce que dit Comparer |
|---|---|---|
| Rien dans l'empreinte | Le même jeu, même si la partie des mods diffère parce que vos mods sont dans un autre ordre. | « Même jeu : vous pouvez jouer ensemble. » |
| Les 2 caractères de la forme | L'un de vous a un Launcher plus ancien. | « Ce code pour rejoindre a été fait par une ancienne version de l'application : votre ami doit mettre l'application à jour, appuyer une fois sur Jouer et vous envoyer le nouveau code. » |
| Les 6 caractères de la version | Vous avez des versions différentes de R.U.S.E. | « Vous avez la version 24670294 (public) de R.U.S.E., votre ami a la version 24687178 (compat-5). Il vous faut la même. Dans Steam : clic droit sur R.U.S.E., puis Propriétés, Versions et bêtas du jeu, et choisissez tous les deux la même. » |
| La partie des mods | Un autre mod, ou une autre version d'un mod. Une autre version ne change qu'un ou deux caractères dans la part de ce mod. | « r-u-s-e-reforged : vous avez 1.1.0, ils ont 1.0.3. » ou « Ils ont ruse-pinnacle-map-pack-v1 1.0.0 ; vous ne l'avez pas. » |
| Seulement l'empreinte et la fin | Les mêmes mods et la même version du jeu, mais au moins un fichier n'est pas le même. | « Mêmes mods et mêmes versions, mais les fichiers des jeux diffèrent. » |

Par exemple, ce code ne diffère de celui du haut que par l'empreinte et la fin (inventé pour le montrer) :

```
RUSE2: 0C 0QGW2P X2PT2NTMZ04AGTEJ 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z YTQTEK5
```

- **Les mêmes mods dans un autre ordre peuvent faire un autre jeu :** quand deux mods changent la même chose, celui du bas gagne. Mettez-les d'abord dans le même ordre.
- **L'empreinte ne peut pas dire de quel fichier il s'agit.** Un seul fichier changé change toute l'empreinte. **Enregistrer ma liste de fichiers** et **Ouvrir la liste de mon ami** nomment les fichiers : voir [[Jouer entre amis|Jouer-entre-amis]].
- **La fin change dès que quelque chose change avant elle**, une fin différente ne dit donc rien à elle seule.
- **Ce qui n'est pas dans un code :** votre nom, votre compte Steam, les dossiers de votre PC ou vos réglages.

---

[[Manuel de terrain|Manuel-de-terrain]] · [[English|Read-a-Join-Code]]
