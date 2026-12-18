# Deckung und Bewegung

> **Für:** Modder · **Du brauchst:** RUSE Studio 0.7.2 und einen Mod · **Im Spiel bestätigt:** Infanterie auf gemalter Deckung
> ist verborgen; Einheiten planen um gesperrten Boden herum

Zwei unsichtbare Schichten entscheiden, wie sich eine Karte spielt: **Deckung** (wo Einheiten sich verbergen) und **Bewegung** (wohin Einheiten können).

## Deckung: eine Stadt oder einen Wald machen, in dem Einheiten sich verbergen

1. Klick in der Leiste auf **Deckung & Bewegung** (mit seinem Reiter **Deckung**). Die Karte wird grün, wo Einheiten heute verborgen sind (die Wälder und Städte der Karte).
2. Wähl ein Werkzeug:
   - **Deckung** malt Boden zum Verstecken (ziehen);
   - **Freilegen** nimmt ihn weg (ziehen): der Boden, über den es gegangen ist, wird weiß gestreift, auch wo keine Deckung zum
     Wegnehmen war;
   - **Stadt** legt Deckung um jedes Gebäude der Stadt, die du anklickst. Zeig zuerst auf eine Stadt: ein Ring erscheint an jedem
     Gebäude, das sie decken wird, mit der Anzahl neben dem Zeiger. **Größe** legt fest, wie weit um jedes Gebäude herum.
3. Nach jedem Strich sagt eine Zeile neben dem Zeiger, was er für Einheiten geändert hat („Deckung auf 12.000 m² entfernt“,
   oder „Hier gibt es keine Deckung zu entfernen“).
4. Setz oben auf der Karte ein Häkchen bei **Deckung**, damit das Grün sichtbar bleibt, während du andere Werkzeuge benutzt.

> [!NOTE]
> Platzierte Gebäude und Bäume verbergen Einheiten nicht von selbst. Klick nach dem Platzieren einer Stadt mit **Stadt** auf sie.

## Bewegung: Boden für Einheiten sperren

1. Setz oben auf der Karte ein Häkchen bei **Wo Einheiten hinkommen**:
   - **rot**: keine Einheit kann dorthin (Wasser, Klippen, außerhalb der Karte);
   - **gelb**: nur Infanterie (Wälder);
   - **lila**: nur Fahrzeuge.
2. Klick in der Leiste auf **Deckung & Bewegung**, dann auf den Reiter **Bewegung**, und zieh:
   - **Sperren**: keine Einheit kommt durch (eine Mauer, ein Minenfeld, eine Klippe, die du gemacht hast);
   - **Infanterie sperren**: Fahrzeuge kommen noch durch;
   - **Fahrzeuge sperren**: Infanterie kommt noch durch, wie in einem Wald;
   - **Öffnen**, **Für Infanterie öffnen**, **Für Fahrzeuge öffnen**: lassen Einheiten auf Boden, von dem die Karte sie fernhält (das
     Gegenteil von Sperren).
3. Boden, über den ein Sperren- oder Öffnen-Strich gegangen ist, ist gestreift: blau, wo Einheiten hinkommen, rot, gelb oder lila, wo
   er gesperrt ist. Neben dem Zeiger sagt jeder Strich, wie viel er gesperrt oder geöffnet hat, oder dass sich dort nichts geändert hat.

Einheiten planen ihren Weg um gesperrten Boden herum. Gebäude, die du platzierst, sperren Einheiten auch (siehe
[[Gebäude und Bäume platzieren|Gebäude-und-Bäume-platzieren]]).

## Wenn Im Spiel testen anhält

- **„Der Test hat bei … Fehler(n) in deinen Mods angehalten“:** Jeder Fehler steht in der Liste, mit einem Knopf, der ihn behebt, wo es einen gibt. Behebe ihn dort und teste noch einmal.
- **R.U.S.E. läuft noch vom letzten Test:** Schließ das Spiel und teste noch einmal. Wenn du es nicht siehst, findet es die **Fehlersuche**.
- **Das Spiel schließt sich von selbst:** Nimm deine letzte Änderung zurück und teste noch einmal, um zu sehen, ob sie es war.
- **Ein Fehlercode wie `BLD-218` oder etwas anderes:** [[Fehlercodes|Error-Codes]] und [[Wenn etwas schiefgeht|Wenn-etwas-schiefgeht]].

**Weiter:** [[Straßen zeichnen|Straßen-zeichnen]]

---

[[Feldhandbuch|Feldhandbuch]] · [[English|Cover-and-Movement]]
