# Einen Code der Mehrspieler-Prüfung lesen

> **Für:** Spieler · **Du brauchst:** zwei Beitrittscodes, die nicht gleich sind · **Dauer:** 5 Minuten

Du musst einen Code nie selbst lesen. Füg den deines Freundes in der **Mehrspieler-Prüfung** ein, klicke auf **Vergleichen**, und die Antwort sagt, was abweicht. Diese Seite ist für alle, die es mit eigenen Augen sehen wollen.

Das ist der Code eines Spiels mit zwei Mods, R.U.S.E. Reforged 1.1.0 und Pinnacle Map Pack 1.0.0, gemacht mit Launcher 1.0.2.5:

```
RUSE2:0C0QGW2P58HKWCHABQBYFSPV08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000ZZ6CNGK4
```

Hier noch einmal mit einer Lücke zwischen den Teilen:

```
RUSE2: 0C 0QGW2P 58HKWCHABQBYFSPV 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z Z6CNGK4
```

## Die Teile, von links nach rechts

| Teil | Hier | Wofür er steht |
|---|---|---|
| 1. Der Anfang | `RUSE2:` | Das ist ein Beitrittscode für R.U.S.E. |
| 2. Die Form, 2 Zeichen | `0C` | Wie der Code geschrieben ist. `0C` ist die von Launcher 1.0.2.5. Codes von Launcher 1.0.2.4 beginnen mit `08`, `09`, `0A` oder `0B` und lassen sich nicht mit deinem vergleichen. |
| 3. Die Version des Spiels, 6 Zeichen | `0QGW2P` | Die Version von R.U.S.E., die Steam installiert hat, hier 24670294. |
| 4. Der Stempel, 16 Zeichen | `58HKWCHABQBYFSPV` | Eine Prüfung aus jeder Datei deines gemoddeten Spiels, die bestimmt, wie es spielt. **Allein dieser Teil entscheidet, ob ihr dasselbe Spiel habt.** |
| 5. Die Mods | `0887…2000` | Wie viele Mods es sind, dann Name und Version von jedem, in der Reihenfolge deines Sets. |
| 6. Die in Steam gewählte Version | kurz vor dem Ende | Meist „public“, die jeder bekommt. |
| 7. Das Ende, die letzten 7 Zeichen | `Z6CNGK4` | Erkennt Tippfehler und abgeschnittene Codes. |

Der Code ist eng gepackt, deshalb lassen sich die Teile 5 und 6 nicht Zeichen für Zeichen lesen: Der Name eines Mods steht nicht als Wort darin, und ein Zeichen kann zu zwei Teilen gehören. Die Teile 1 bis 4 stehen immer an derselben Stelle, die kannst du mit dem Auge vergleichen.

## Zwei Codes nebeneinander

Leg einen Code unter den anderen und schau von links:

| Was abweicht | Was es bedeutet | Was Vergleichen sagt |
|---|---|---|
| Nichts im Stempel | Dasselbe Spiel, auch wenn der Teil der Mods abweicht, weil eure Mods in anderer Reihenfolge stehen. | „Gleiches Spiel: Sie können zusammen spielen.“ |
| Die 2 Zeichen der Form | Einer von euch hat einen älteren Launcher. | „Dieser Beitrittscode stammt von einer älteren Version der App. Ihr Freund muss die App aktualisieren, einmal auf Spielen drücken und Ihnen den neuen Code schicken.“ |
| Die 6 Zeichen der Version | Ihr habt verschiedene Versionen von R.U.S.E. | „Sie haben Version 24670294 (public) von R.U.S.E., Ihr Mitspieler hat Version 24687178 (compat-5). Sie brauchen beide dieselbe. In Steam: mit der rechten Maustaste auf R.U.S.E. klicken, dann Eigenschaften, Spielversionen und Betas, und beide dasselbe wählen.“ |
| Der Teil der Mods | Ein anderer Mod oder eine andere Version davon. Eine andere Version ändert nur ein oder zwei Zeichen im Stück dieses Mods. | „r-u-s-e-reforged: Sie haben 1.1.0, die anderen 1.0.3.“ oder „Die anderen haben ruse-pinnacle-map-pack-v1 1.0.0; Sie nicht.“ |
| Nur der Stempel und das Ende | Dieselben Mods und dieselbe Version des Spiels, aber mindestens eine Datei ist nicht gleich. | „Gleiche Mods und Versionen, aber die Dateien der Spiele unterscheiden sich.“ |

Dieser Code zum Beispiel weicht von dem oben nur im Stempel und am Ende ab (ausgedacht, um es zu zeigen):

```
RUSE2: 0C 0QGW2P X2PT2NTMZ04AGTEJ 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z YTQTEK5
```

- **Dieselben Mods in anderer Reihenfolge können ein anderes Spiel sein:** Wo zwei Mods dasselbe ändern, gewinnt der untere. Bringt sie zuerst in dieselbe Reihenfolge.
- **Der Stempel kann nicht sagen, welche Datei es ist.** Eine geänderte Datei ändert den ganzen Stempel. **Meine Dateiliste speichern** und **Dateiliste meines Freundes öffnen** nennen die Dateien: siehe [[Mit Freunden spielen|Mit-Freunden-spielen]].
- **Das Ende ändert sich, sobald sich davor etwas ändert**, ein anderes Ende allein sagt also nichts.
- **Was nicht in einem Code steht:** dein Name, dein Steam-Konto, die Ordner deines PCs oder deine Einstellungen.

---

[[Feldhandbuch|Feldhandbuch]] · [[English|Read-a-Join-Code]]
