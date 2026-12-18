# Einen Trupp ändern

> **Für:** Modder · **Du brauchst:** RUSE Studio, einen Mod und Blender (kostenlos), um Soldaten in Blender zu ändern ·
> **Dauer:** ein paar Minuten

Lass die amerikanischen GIs wie Marines aussehen, gib einem einzelnen Soldaten ein eigenes Aussehen, oder gib einem
Trupp mehr oder weniger Soldaten. Die Seite eines Trupps beginnt mit seinen Soldaten: oben die Trupp-Karte, darunter eine
Zeile für jeden Soldaten.

## 1. Dein eigener Trupp

Wähle im Tab **Einheiten** einen Trupp (etwa den US-Schützentrupp). Seine Karte sagt, woraus er besteht: „5 Soldaten:
4 Schützen mit Gewehren, 1 Bazooka-Mann mit einer Bazooka“. Die Trupps aus dem Spiel werden nicht geändert: Klicke auf der
Karte auf **Neue Einheit aus dieser…**, gib deinem Trupp einen Namen und klicke auf **Erstellen**. Seine Seite öffnet sich
bei seiner Karte.

## 2. Der ganze Trupp in Blender

1. Klicke auf der Karte auf **In Blender öffnen**. Blender öffnet sich mit allen Soldaten des Trupps
   nebeneinander. Noch kein Blender? **Blender holen (kostenlos)** installiert es; **Blender auswählen…** zeigt dem Studio,
   wo es ist.
   Nur einen Teil? Klicke neben dem Knopf auf **Was nach Blender geht** und nimm das Kreuz bei dem weg, was so bleiben soll; **Meine Änderungen zurückholen** lässt es dann, wie es war. Am Anfang ist alles angekreuzt.
2. Ändere, wen du willst: seine Form, seine Farben, seine Ausrüstung. Jeder Soldat hat seine eigene Kopie seiner Bilder:
   Bemalst du einen, ändert sich nur er.
3. Dein eigener Helm, Rucksack oder deine eigene Bazooka an einem Soldaten: hole sie mit **File > Import** herein, setze
   sie an ihn, klicke sie an, **Umschalt+Klick** auf seine Knochen, dann **Strg+P > With Automatic Weights**.
4. Klicke oben in Blender auf **An das R.U.S.E. Studio senden**.
5. Zurück im Studio heißt die große Schaltfläche jetzt **Meine Änderungen zurückholen**: Klicke darauf. Jeder Soldat
   bekommt nur, was an ihm gemacht wurde, und die Karte sagt, wer sich geändert hat und wer nicht.
6. Klicke auf **Im Spiel testen**, um sie zu sehen.

In Blender ist jeder Soldat eine eigene Figur: Bemalst du einen Schützen, ändert sich nur er.

## 3. Ein einzelner Soldat

Unter **Jeder Soldat** hat jeder Soldat eine Zeile: sein Bild, seine Nummer und was er ist („Soldat 3: Schütze“) und
womit er feuert.

- **Ein Modell importieren…** gibt ihm ein Modell aus einer Datei, in Blender auf den Knochen des Spielsoldaten gebaut,
  oder ein Modell mit eigenen Knochen (ein Pferd mit Reiter). Die anderen behalten ihres.
- **Zurück zum Aussehen aus dem Spiel** gibt nur ihm wieder das Aussehen aus dem Spiel; die anderen Soldaten behalten
  ihres.
- **Entfernen** nimmt ihn aus dem Trupp, sobald du es bestätigst: Die Soldaten nach ihm rücken um eins vor, und ein
  eigenes Aussehen von ihm bleibt bei deinen Blender-Dateien.

## 4. Mehr oder weniger Soldaten

Auf der Karte, unter der großen Schaltfläche:

- **+1 Soldat** fügt sofort einen Schützen hinzu, ohne Blender. Er steht vor dem Bazooka-Schützen und sieht aus wie die
  meisten deiner Schützen.
- **−1 Soldat** nimmt sofort den letzten Schützen heraus. Der Bazooka-Schütze bleibt der Letzte.
- **Einen Soldaten hinzufügen** lässt dich wählen, wer dazukommt: **Eine Kopie eines Soldaten dieses Trupps**,
  **Ein Soldat aus einer anderen Einheit** oder **Eine Modelldatei…**. Blender öffnet sich nur mit ihm: Ändere ihn oder
  nicht, klicke auf **An das R.U.S.E. Studio senden**, dann im Studio auf **Meine Änderungen zurückholen**, und er kommt
  vor dem Bazooka-Schützen dazu.

Ein Trupp hat vorerst 2 bis 8 Soldaten und behält einen Soldaten für jede Bazooka, jeden Flammenwerfer und jede
Sprengladung, die seine letzten Männer tragen. Nur Trupps, die du machst, haben diese Schaltflächen: Die Trupps aus dem
Spiel behalten ihre Soldaten.

## Gut zu wissen

- **Weitere Optionen**, unter den Soldaten, sagt, wo dein Mod das Modell jedes Soldaten und deine Blender-Dateien
  aufbewahrt; **Im Ordner zeigen** öffnet den Ordner.
- Blender geschlossen, bevor du deine Änderungen zurückgeholt hast? **Meine Änderungen zurückholen** nimmt trotzdem, was
  du zuletzt gesendet hast. Jeder Haken und jede Meldung des großen Knopfs: [[In Blender öffnen|In-Blender-öffnen]].
- Die Uniform des Trupps ist in **Aussehen und Bewegung**, neben den Werten: **Eigene Uniform** gibt dem Trupp eine eigene
  Uniform, die **In Blender öffnen** auf der Karte für alle Soldaten auf einmal bemalt, wenn unter **Was nach Blender geht** nur **Seine Bemalung** angekreuzt ist. Ein Trupp trägt entweder deine Modelle
  oder eine Uniform.
- Im Spiel noch nicht ausprobiert: ein Trupp mit 8 oder mit 2 Soldaten.

Mehr über Modelle, Knochen und Animationen: [[Ein Modell importieren|Ein-Modell-importieren]],
[[Modelle und Knochen|Modelle-und-Knochen]] und [[Animationen der Einheiten|Animationen-der-Einheiten]].

## Wenn Im Spiel testen anhält

- **„Der Test hat bei … Fehler(n) in deinen Mods angehalten“:** Jeder Fehler steht in der Liste, mit einem Knopf, der ihn behebt, wo es einen gibt. Behebe ihn dort und teste noch einmal.
- **R.U.S.E. läuft noch vom letzten Test:** Schließ das Spiel und teste noch einmal. Wenn du es nicht siehst, findet es die **Fehlersuche**.
- **Das Spiel schließt sich von selbst:** Nimm deine letzte Änderung zurück und teste noch einmal, um zu sehen, ob sie es war.
- **Ein Fehlercode wie `BLD-218` oder etwas anderes:** [[Fehlercodes|Error-Codes]] und [[Wenn etwas schiefgeht|Wenn-etwas-schiefgeht]].

**Weiter:** [[Exportieren und teilen|Exportieren-und-teilen]]

---

[[Feldhandbuch|Feldhandbuch]] · [[English|Change-a-Squad]]
