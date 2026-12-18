# Gelände formen

> **Für:** Modder · **Du brauchst:** RUSE Studio 0.7.2 und einen Mod · **Im Spiel bestätigt:** Einheiten fahren auf
> bearbeitetem Boden und nehmen dort Befehle an

## Die Karte öffnen

1. Reiter **Karten**, wähl links die Karte (der Knopf **«** klappt die Liste weg, für mehr Platz).
2. Schau dich um: ziehen zum Drehen, mit der rechten Taste ziehen zum Verschieben, das Mausrad zum Zoomen (Tasten:
   [[Tasten der Kartenansicht|Tasten-der-Kartenansicht]]).
3. Klick in der Leiste unten auf **Gelände & Wasser**. Seine Werkzeuge öffnen sich über der Leiste, zuerst der Reiter **Gelände**.

## Die Werkzeuge

| Werkzeug | Wofür | So geht's |
|---|---|---|
| **Hügel** | ein runder Hügel | ein Klick |
| **Anheben** / **Absenken** | aufschütten oder abtragen, Stück für Stück | ziehen |
| **Krater** | ein Krater mit Rand | ein Klick |
| **Plateau** | ein Hügel mit flacher Kuppe | ein Klick |
| **Einebnen** | Unebenheiten zu einer Höhe hinziehen | ziehen |
| **Nivellieren** | Boden flach malen, auf der Höhe, wo du anfängst | ziehen |
| **Glätten** | scharfe Kanten weicher machen | ziehen |
| **Rampe** | ein gleichmäßiger Hang, etwa hinauf auf ein Plateau | klick, wo sie beginnt, dann, wo sie endet |

**Größe** und **Stärke** sind die Schieberegler rechts (Tasten **[ ]** und **- =**).

## Wasser

Klick auf den Reiter **Wasser** (in **Gelände & Wasser**):

- **Wasser** flutet den Boden unter einer Höhe: die Höhe, wo du zu ziehen beginnst, plus Stärke. Zieh es entlang eines Tals für
  einen Fluss, oder in eine Senke für einen See.
- **Trockenlegen** setzt das Wasser auf die Grundhöhe der Karte zurück: Flüsse und Seen dort trocknen aus.

## Den Boden mit einer Textur bemalen (Studio 0.9.8.5)

**Noch fehlerhaft, Benutzung auf eigene Verantwortung.** Klick in der Leiste unten auf **Kartenmalerei**, dann auf **Textur**.
Wähl, woher die Textur kommt, klick auf eine und zieh auf dem Boden:

- **Texturen des Spiels:** die Bodentexturen der eigenen Karten des Spiels (Gras, Felder, Sand, Schnee, Fels, Straßen...), nach
  Gruppen, mit einer Suche. Sie werden aus deinem Spiel gelesen; nichts davon kommt in deinen Mod.
- **Aus einer Karte:** wähl eine Karte, klick auf eine Stelle darauf: ein Quadrat von 320 m ihres Bodens wird deine Textur.
- **Ihre Bilder:** **Bild hinzufügen…** behält ein eigenes Bild in deinem Mod (`files/ground`).
- **Online (kostenlos):** Texturen von Poly Haven und ambientCG (CC0) und US-Luftbilder (gemeinfrei). Ein Klick lädt genau dieses
  eine Bild in deinen Mod herunter, mit seiner Quellenangabe. Noch nicht ausprobiert.
- **Diese Karte:** kopiert den eigenen Boden dieser Karte von einer Stelle, die du wählst.

**Größe** legt sie größer oder kleiner (ein Viertel bis 16-mal). Mit einer Textur des Spiels legt **Spieldetail aus der Nähe**
auch die eigenen Decals des Spiels dafür über das, was du malst. Im Spiel noch nicht gesehen.

## Rückgängig und von vorn

**Rückgängig** (oder **Ctrl+Z**) nimmt den letzten Strich zurück; **Von vorn** nimmt jeden Strich auf dieser Karte zurück.

## Im Spiel ansehen

**Im Spiel testen**, dann im Hauptmenü des Spiels auf **KÄMPFE** klicken und diese Karte wählen. Die Meldung unten im Studio
sagt, welche.

> [!TIP]
> Steile Klippen sehen zackig aus: der Boden des Spiels ist ein Netz aus Dreiecken, und eine scharfe Kante fällt zwischen sie.
> Breite, weiche Formen sehen am besten aus.

## Wenn Im Spiel testen anhält

- **„Der Test hat bei … Fehler(n) in deinen Mods angehalten“:** Jeder Fehler steht in der Liste, mit einem Knopf, der ihn behebt, wo es einen gibt. Behebe ihn dort und teste noch einmal.
- **R.U.S.E. läuft noch vom letzten Test:** Schließ das Spiel und teste noch einmal. Wenn du es nicht siehst, findet es die **Fehlersuche**.
- **Das Spiel schließt sich von selbst:** Nimm deine letzte Änderung zurück und teste noch einmal, um zu sehen, ob sie es war.
- **Ein Fehlercode wie `BLD-218` oder etwas anderes:** [[Fehlercodes|Error-Codes]] und [[Wenn etwas schiefgeht|Wenn-etwas-schiefgeht]].

**Weiter:** [[Deckung und Bewegung|Deckung-und-Bewegung]]

---

[[Feldhandbuch|Feldhandbuch]] · [[English|Shape-the-Ground]]

Liegt Wasser, eine Klippe oder eine Sperre für alle Einheiten über dem ursprünglichen Startpunkt der Karte (dem HQ eines Spielers), warnt der Build und läuft weiter: Das Spiel würde dieses HQ dort bauen, wo es Platz findet. Verschiebe das HQ dieses Spielers oder öffne den Boden dort.
