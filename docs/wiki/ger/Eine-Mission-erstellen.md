# Eine Mission erstellen

> **Für:** Modder · **Du brauchst:** RUSE Studio 0.9.8.4 oder neuer · **Dauer:** 20 Minuten für die erste

Eine neue **Operation** oder ein neues **Kampagnenkapitel**, das du im Studio erstellst, kann eine eigene Mission
spielen: ihre Seiten, ihre Ziele, was wann passiert (Ereignisse) und ihre eigenen Kamerafahrten. Alles liegt auf der
Seite **Szenario** des Kartenbildschirms.

## 1. Die Karte erstellen

1. Reiter **Karten**: wähle eine Operation oder ein Kampagnenkapitel in der Liste und klicke auf **Karte duplizieren**.
2. **Welche kopiert wird:** die Operation oder das Kapitel. **Ausgehend von:** die Karte, wie sie ist, oder **Leeres
   Gelände** (flaches Land, nichts darauf: es beginnt mit einer eigenen Mission, weil die kopierte Mission die eigenen
   Dinge der Karte braucht).
3. Gib ihr einen Namen. Die Kopie spielt die Mission, die sie kopiert, bis du ihr eine eigene gibst.

## 2. Zu Szenario wechseln

Wähle am Anfang der Leiste des Kartenbildschirms **Szenario** (neben **Karte**). Die eigenen Dinge der Karte (Gelände,
Gebäude, Straßen) erscheinen blass und lassen sich nicht aus Versehen greifen; schalte zurück auf **Karte**, um sie zu
ändern.

## 3. Ihr eine Mission geben

Klicke auf **Mission**, dann auf **Eigene Mission geben**. Sie beginnt mit den **Seiten** der kopierten Mission (eine
Mission behält so viele menschliche Seiten wie die, die sie kopiert).
- **Zeitlimit** (Minuten, 0 für keins) und was passiert, wenn es abläuft (Niederlage, Sieg oder nichts).
- **Wie sie gewonnen wird:** jedes Hauptziel erfüllt, oder nur durch den Sieg eines Ereignisses.
- **Seiten:** die Nation, die Schwierigkeit und das Geld jeder Seite, und ob der Computer sie spielt.
- **Eröffnungs-Kamerafahrt:** eine Kamerafahrt, die abgespielt wird, während die Mission lädt.

## 4. Orte, Einheiten und Gruppen

- **Punkt oder Zone hinzufügen:** benannte Punkte und runde oder eckige Zonen, die die Ziele und Ereignisse nutzen.
- **Einheit setzen:** Einheiten, die zu Beginn platziert sind. Gib ihnen im Feld **Gruppe** einen Namen, um ihnen in
  Ereignissen Befehle zu geben oder ihre Vernichtung zum Ziel zu machen.
- **Start des Hauptquartiers hinzufügen:** wo das HQ eines Spielers beginnt (auf einer leeren Karte platzierst du jedes;
  Im Spiel testen wartet, bis du das getan hast).

## 5. Ziele

**Ziele > Ziel hinzufügen.** Jedes Ziel ist ein **Haupt**ziel (zählt für den Sieg) oder ein **Bonus**, mit seinem Text
(Englisch; die anderen neun Sprachen hinter *Andere Sprachen*, leere zeigen das Englische) und wie es erfüllt wird:
- eine Einheit des Spielers erreicht eine **Zone** (Lastwagen und Gebäude zählen nicht);
- eine **Gruppe** wird vernichtet;
- eine **Zeit** ist vergangen;
- ein **Ereignis** erfüllt es.
Ein Ziel erscheint zu Beginn, oder wenn ein Ereignis es zeigt.

## 6. Ereignisse: Wann → Tun

**Ereignisse > Ereignis hinzufügen.** **Wann:** zu Beginn, nach einer Zeit (auf Wunsch wiederholt), wenn die Einheiten
einer Seite eine Zone betreten, wenn eine Gruppe vernichtet ist, oder wenn ein Ziel erfüllt ist. **Dann** seine
Schritte, der Reihe nach: eine Meldung, Einheiten hereinbringen, eine Gruppe entlang von Punkten bewegen, eine andere
Gruppe angreifen, eine Zone halten, ein Artillerieschlag, ein Bombenangriff, Fallschirmjäger, eine Kamerafahrt, einer
Seite Geld geben, ein Ziel zeigen oder erfüllen, Sieg, Niederlage, warten, oder eine Seite dem Computer übergeben.

## 7. Kamerafahrten

**Kamerafahrten > Kamerafahrt hinzufügen**, dann klicke Punkte auf der Karte an (das Höhenfeld legt fest, wie hoch), und
einen Ort, auf den sie gerichtet bleibt (**Blick auf...**). **Hier abspielen**, um sie in der Ansicht zu prüfen. Nutze sie als Eröffnung der Mission oder in einem Ereignis.

## 8. Testen

Das Feld unter den Ablagen (**Vor Im Spiel testen**) listet alles, woran der Build stoppen würde. Dann **Im Spiel
testen**: deine Mission hat ihren eigenen Menüeintrag.

## Was im Spiel gesehen wurde

Gesehen: die eigene Kamerafahrt der Mission beim Öffnen, das Zielfenster, Ziele per Zone, per vernichteter Gruppe und
nach einer Zeit, hereingebrachte Einheiten, Bewegungen, Angriffe, das Halten einer Zone, ein Artillerieschlag, ein
Bombenangriff, sich wiederholende Ereignisse, gegebenes Geld, eine dem Computer übergebene Seite, Sieg in einer Operation
und in einem Kapitel. Noch nicht ausprobiert: Fallschirmjäger, eine von einem Ereignis ausgelöste Kamerafahrt, Ereignisse
bei einer Zone oder einer vernichteten Gruppe, ein durch ein Ereignis erfülltes Ziel, mehr als eine menschliche Seite.

**Leeres Gelände ist noch fehlerhaft:** Nutzung auf eigene Verantwortung, und sag uns, was dir auffällt.

## Wenn Im Spiel testen anhält

- **„Der Test hat bei … Fehler(n) in deinen Mods angehalten“:** Jeder Fehler steht in der Liste, mit einem Knopf, der ihn behebt, wo es einen gibt. Behebe ihn dort und teste noch einmal.
- **R.U.S.E. läuft noch vom letzten Test:** Schließ das Spiel und teste noch einmal. Wenn du es nicht siehst, findet es die **Fehlersuche**.
- **Das Spiel schließt sich von selbst:** Nimm deine letzte Änderung zurück und teste noch einmal, um zu sehen, ob sie es war.
- **Ein Fehlercode wie `BLD-218` oder etwas anderes:** [[Fehlercodes|Error-Codes]] und [[Wenn etwas schiefgeht|Wenn-etwas-schiefgeht]].

**Weiter:** [[Ein Szenario bearbeiten|Ein-Szenario-bearbeiten]] · [[Exportieren und teilen|Exportieren-und-teilen]]

---

[[Feldhandbuch|Feldhandbuch]] · [[English|Make-a-Mission]]
