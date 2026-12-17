<div align="center">

# R.U.S.E. 2.0

**[Lizenz für RUSE Studio und RUSE Launcher](LICENSE)**

**Bau das Schlachtfeld, dann kämpf darauf.**

[English](README.md) · [Français](README.fr.md) · **Deutsch** · [Italiano](README.ita.md) · [Español](README.spa.md) · [Polski](README.pol.md) · [Русский](README.ru.md) · [Čeština](README.cz.md) · [日本語](README.jpn.md) · [简体中文](README.sc.md) · [فارسی](README.fa.md)

<img src="docs/images/ruse-2-0-brand.png" alt="R.U.S.E. 2.0: eine detaillierte Strategiekarte mit Fluss, Brücke, Straßen und Einheitenmarkern" width="640">

<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe"><img src=".github/page/download-launcher.svg" height="36" alt="RUSE Launcher herunterladen"></a>
&nbsp;&nbsp;
<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe"><img src=".github/page/download-studio.svg" height="36" alt="RUSE Studio herunterladen"></a>
&nbsp;&nbsp;
<a href="https://www.patreon.com/SneadTristen6"><img src=".github/page/patreon.svg" height="36" alt="Auf Patreon unterstützen"></a>

<sub>Windows. Braucht R.U.S.E. auf Steam. Mods kommen in eine eigene Kopie, nie in deine Steam-Installation.</sub>

</div>

> R.U.S.E. ist ein Spiel, das Eugen Systems entwickelt und veröffentlicht hat. R.U.S.E. 2.0 ist ein kostenloses
> Fanprojekt. Es wird nicht von Eugen Systems gemacht, gebilligt oder unterstützt und hat auch nichts mit Valve zu tun.
> Du brauchst deine eigene Kopie von R.U.S.E.

> [!TIP]
> **Installieren und spielen (5 Minuten):**
> 1. Öffne die [Launcher-Versionen](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe), nimm
>    die neueste (markiert mit **Latest**) und klicke unter **Assets** auf `RUSE-Launcher-Setup-<version>.exe`.
> 2. Starte sie. Meldet Windows „Der Computer wurde durch Windows geschützt“: **Weitere Informationen**, dann **Trotzdem ausführen**.
> 3. Öffne **RUSE Launcher**: Er findet R.U.S.E. über Steam von selbst.
> 4. Wähle, was du spielst: **Vanilla** für das unveränderte Spiel, **R.U.S.E. 2.0** für das Spiel mit dem
>    Eroberungsmodus, oder ein eigenes Mod-Set (hake die gewünschten Mods in **Alle Mods** an, dann **Zu einem Mod-Set hinzufügen**).
> 5. Drücke **Spielen**.
>
> Jeder Schritt, und was tun, wenn etwas schiefgeht: **[Installieren und spielen](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Installieren-und-spielen)**.
> Für eigene Mods holst du **RUSE Studio** genauso aus den
> [Studio-Versionen](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe).

## Was R.U.S.E. 2.0 ist

**R.U.S.E. 2.0 ist eine kostenlose Mod-Plattform von Fans für R.U.S.E. (2010)**, das Echtzeit-Strategiespiel von Eugen Systems über den Zweiten Weltkrieg: die ganze Front auf einem Kartentisch, und Schlachten, die ebenso durch Täuschung wie durch Stärke gewonnen werden. Sie bringt neue Karten, neue Einheiten, einen neuen Kriegsmodus und gemoddetes Spielen auf Knopfdruck, in zwei kostenlosen Apps:

- **RUSE Launcher, für Spieler.** Wähle, was du spielst, oder ein Mod-Set, und drücke **Spielen**. Das ist alles.
- **RUSE Studio, für Modder.** Ändere jede Einheit, mach neue mit eigenen 3D-Modellen, bau Karten aus einem leeren
  Blatt oder forme die des Spiels um, und drücke dann **Im Spiel testen**.

Beide Apps sind bei **Version 1.0** (Launcher 1.0.2.4, Studio 1.0.2.5). Das ist noch nicht unsere große, volle Version: Vieles an 1.0 ist Arbeit hinter
den Kulissen, und sie ist die Grundlage, auf der wir von hier aus bauen.

**RUSE Depot, unser eigener Mod-Manager.** Jede gemoddete Kopie baut RUSE Depot, das Mod-System in beiden Apps.
Mod-Dateien enden auf `.rdepot`. Ältere `.rmod`-Mods funktionieren weiter: Der Launcher macht sie neu, wenn du sie
hinzufügst, und deine eigene Datei wird nie verändert. Enthält eine Mod eine Änderung, die der Manager nicht machen
kann, hält **Spielen** an, nennt die Mod und die Änderung in einfachen Worten und bietet **Ohne diese Mod spielen** an.

**Zwei Spielarten im Launcher.** **Vanilla** ist das unveränderte Spiel, ohne etwas von uns. **R.U.S.E. 2.0** ist unser
offizielles Vanilla: das Spiel mit dem Eroberungsmodus und unserem eigenen Startbildschirm. Deine eigenen Mod-Sets
zeigen unseren Startbildschirm nur, wenn du ihn in den Einstellungen (Zahnrad, oben rechts) einschaltest.

**Eroberungsmodus (Alpha).** Ein neuer Kriegsmodus in R.U.S.E. 2.0. Halte mehr der drei Zonen als dein Gegner, um seine
Tickets zu leeren; jede verlorene Einheit leert sie auch. Einheiten von 1945, 300 $ zum Start. Vorerst auf einer Karte,
SCHLACHTEN > Face-to-Face, einer gegen einen, und im Mehrspieler, wenn alle Spieler denselben Build haben. Er ist in der
Alpha: Das Spiel des Computergegners ist noch in Arbeit und kann in manchen Partien ein Problem sein (Blitzkrieg geht
zum Beispiel schnell auf die Zonen los).

**Fairplay eingebaut.** RUSE Guard, unser Anti-Cheat: Ein Spiel, das mit Cheats oder Testwerkzeugen gebaut wurde, spielt im Mehrspieler und Koop nur mit Spielern, die denselben Build haben, und Spieler vergleichen ihre **Mehrspieler-Prüfung**, um zu wissen, dass sie dasselbe Spiel haben.

**Deine Kopie des Spiels.** Die Apps funktionieren nur mit einer Kopie von R.U.S.E., die dir gehört, und bauen auf deinem PC eine eigene gemoddete Kopie davon. In manchen Fällen können Spieldaten verändert werden, aber das geschieht in deiner Kopie des Spiels: dieser gemoddeten Kopie. Mods ändern ihre Daten und manche ihre Skripte; unsere Apps fügen die Skripte von RUSE Guard und ein paar kleine eigene Schutzmaßnahmen hinzu; und R.U.S.E. 2.0 sowie einige Mod-Sets brauchen außerdem einen kleinen Patch der Programmdatei dieser Kopie. Deine Steam-Installation bleibt, wie sie ist, außer du bittest den Launcher oder das Studio, sie aus ihrer sauberen Sicherung wiederherzustellen.

**Kostenlos, in elf Sprachen** (die zehn des Spiels und Persisch). Die Apps haben ihre eigene Lizenz: Nutze sie und
mach und teile Mods mit ihnen; die Apps selbst bleiben unsere (siehe [Lizenz](#lizenz)).

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/units-abrams-closeup.jpg" alt="R.U.S.E. im Spiel: ein M1-Abrams-Panzer aus der Nähe, mit RUSE Studio importiert" width="260"><br>
      <sub><b>Ein eigener Panzer.</b> Ein M1 Abrams aus einem anderen 3D-Programm, im Spiel.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-three-eras.jpg" alt="R.U.S.E. im Spiel: Doppeldecker, Bomber und moderne Jets auf einem Flugplatz" width="260"><br>
      <sub><b>Vom Ersten Weltkrieg bis heute.</b> Doppeldecker, Bomber und Jets auf einem Flugplatz.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/guard-offline-message.jpg" alt="R.U.S.E. im Spiel: eine frühere Meldung von RUSE Guard in einer mit Cheats gebauten Kopie" width="260"><br>
      <sub><b>RUSE Guard.</b> Eine frühere Meldung: Heute spielt ein Spiel mit Cheats nur mit Spielern, die denselben Build haben.</sub>
    </td>
  </tr>
</table>

## Bekannte Probleme

- Nach einer Partie im Eroberungsmodus kann eine Lobby den Kriegsmodus „undefined“ zeigen. Wähle vor dem Start von Hand
  einen Kriegsmodus, sonst hat die Partie keine Einheiten.
- Der Eroberungsmodus ist in der Alpha: Das Spiel des Computergegners kann in manchen Partien ein Problem sein.

## Die Entwicklung unterstützen

R.U.S.E. 2.0 ist mein erstes Modding-Projekt, gemacht in meiner Freizeit. Es ist kostenlos und bleibt es für alle. Wenn
du meine Arbeit unterstützen und hinter die Kulissen schauen willst, kannst du einmalig über
[mein Patreon](https://www.patreon.com/SneadTristen6) unterstützen. Das ist freiwillig. Es ist keine Spende an eine
gemeinnützige Organisation (also nicht steuerlich absetzbar) und kauft weder die Apps noch das Spiel, eine Mod oder
irgendwelche Rechte. Es wird nichts verkauft.

| Option | Betrag | Dankeschön |
| --- | --- | --- |
| [Buy me a coffee](https://www.patreon.com/c/sneadtristen6/shop) | 5 $ einmalig | Ein kleines Trinkgeld, das das Projekt am Laufen hält. |
| [Above & Beyond Supporter](https://www.patreon.com/SneadTristen6/posts/171328212) | 20 $ einmalig | Dein gewählter Name im Abschnitt Above & Beyond Supporters der Danksagungen auf GitHub und in Mods. |
| [Monumental Supporter](https://www.patreon.com/SneadTristen6/posts/monumental-100-171328695) | 100 $ einmalig | Dein gewählter Name zuerst im Abschnitt Monumental Supporters der Danksagungen. |

Die Nennung ist freiwillig: Schick nach der Zahlung eine Patreon-Nachricht mit deinem gewählten öffentlichen Namen und
der Erlaubnis, ihn zu veröffentlichen, oder bleib anonym. Es sind Einmalzahlungen über Patreons Shop: Sie verlängern sich
nicht, und Erstattungen folgen Patreons Regeln.

## Was du mit R.U.S.E. 2.0 machen kannst

### Einheiten

- **Jede Einheit ändern:** Preis, Panzerung, Tempo, Waffen und jede andere Zahl, mit Rückgängig, dann **Im Spiel testen**.
- **Jedes Flag und jede Zahl erklärt**, in einfachen Worten und Einheiten (Meter, km/h, Sekunden). Flags, die das Spiel
  bekanntermaßen abstürzen lassen, werden gestoppt, mit der Lösung.
- **Neue Einheiten:** von jeder Einheit aus, in das Baumenü jeder Nation.
- **Flugzeuge in jeder Rolle**, **Aufklärungsfahrzeuge** und **Waffen gegen Boden, Flugzeuge oder beides**.
- **Eigene 3D-Modelle:** aus Blender oder einem anderen 3D-Werkzeug, Einheiten umlackieren, eigene Uniformen und Baumenü-Karten.
- **366 Einheiten vom Ersten Weltkrieg bis heute:** freie Modelle anderer Macher, jede genannt, in echter Größe.
- **Nationen, Gebäude und was sie bauen**, eigene Munitionsnamen und Flag-Typen.

### Karten

- **Neue Karten** in SCHLACHTEN neben denen des Spiels, aus **leerem Land oder offenem Meer**.
- **Gelände formen:** Hügel, Krater, Plateaus, Rampen, Seen und ausgetrocknete Flüsse, auf denen Einheiten fahren und kämpfen.
- **Gebäude, Requisiten und Bäume:** einzeln, im Raster, in einem Kasten oder entlang eines Pfads; und **Modell importieren**.
- **Map Paint:** Male das Bodenbild mit einer Farbe, dem Boden der Karte, den Texturen des Spiels oder eigenen Bildern.
- **Szenarien und Missionen:** Startpunkte, Starteinheiten und eigene Missionen. Das Studio zeigt die Skripte einer
  Karte und einer Mission als Klartext, mit unserem eigenen Leser.

### Die Regeln des Spiels

- **Schlachtregeln:** Startgeld und Einkommen, Nachschub, Täuschungskarten und jeder Wert der Computergegner, erklärt.
- **172 weitere Spielregeln** in 16 Gruppen und **jeder Wert und jede Datei** der Spieldaten, in deiner Mod geändert.

### Ton und Animation: RUSE Decoy

- **Jeder Ton im Spiel**: abspielen, lauter oder leiser machen oder ersetzen; neue Schlachtmusik.
- **Animationen:** Clips tauschen, verlangsamen oder beschleunigen, und eine Bibliothek mit 3.205 freien Bewegungen (die CMU-Datenbank und 100STYLE, genannt).

### Für Spieler

- **Ein Klick:** Wähle, was du spielst, oder ein Mod-Set und drücke **Spielen**; der Launcher baut eine eigene gemoddete Kopie und startet sie.
- **R.U.S.E. 2.0 in Gold:** R.U.S.E. 2.0 öffnet mit unserem Startbildschirm, einer Schlachtszene. Deine eigenen Mod-Sets
  zeigen ihn nur, wenn du ihn in den Einstellungen (Zahnrad, oben rechts) einschaltest; Vanilla nie.
- **Community-Mods:** jeder Mod unserer Liste ist eine Zeile in **Alle Mods**, in ein Mod-Set anzukreuzen, jeder geprüft, ältere `.rmod`-Mods beim Hinzufügen neu
  gemacht, Ladereihenfolgen zum Importieren und Teilen, und eine Fehlersuche.
- **Aktualisiert sich selbst**, in elf Sprachen.

## Im Spiel

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-group.jpg" alt="R.U.S.E. im Spiel: die Bauliste eines Flugplatzes, die Gruppe der Me 109 mit Jägern des Ersten Weltkriegs" width="260"><br>
      <sub><b>Baulisten in Gruppen.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/terrain-ingame-hill.jpg" alt="R.U.S.E. im Spiel auf Blitz: ein mit den Pinseln des Studios erhöhter Hügel, Einheiten fahren hinauf" width="260"><br>
      <sub><b>Gelände, das du formst.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/blank-ocean-menu.jpg" alt="Kartenauswahl von R.U.S.E.: Blank Ocean, eine neue Karte, die als offenes Meer beginnt" width="260"><br>
      <sub><b>Neue Karten</b> mit eigenen Menübildern.</sub>
    </td>
  </tr>
</table>

## Als Nächstes

- **Der Eroberungsmodus über die Alpha hinaus:** ein besserer Computergegner, mehr Karten und mehr Spieler.
- **Städte, die du zeichnest**, vom Studio mit den Gebäuden des Spiels gefüllt.
- **Ein echter Ort als Karte:** der Karten-Importer. Er baut schon einen Teil von Utah Beach zu einer Karte, die im
  Spiel öffnet, aber Strand, Wasser und Boden aus der Nähe stimmen noch nicht. Wir warten lieber, als etwas Halbfertiges
  herauszubringen.
- **Erzeugte Berge und eigene hochaufgelöste Bodentexturen.**

## Über das Projekt

**Zum Namen:** R.U.S.E. 2.0 ist ein Platzhalter. Als das Projekt begann, haben wir Eugen Systems, den Machern von
R.U.S.E., per E-Mail geschrieben und keine Antwort bekommen. Wenn sie es wünschen, bekommt das Projekt einen Namen,
mit dem sie einverstanden sind. Namensideen und konstruktive Kritik sind
willkommen in [der Namensdiskussion](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions/18).

**Was auf dieser Seite ist.** Die Downloads der beiden Apps, diese Übersicht in elf Sprachen, das
[Handbuch (Wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki), der Leitfaden zum Mod-Format, die
Nutzungsbedingungen und Datenschutzerklärung, die Danksagungen und die Hinweise zu Drittanbietern. Der Code der Apps
wird nicht veröffentlicht.

**Nur eigene Kopien.** Das R.U.S.E. 2.0 Project unterstützt R.U.S.E. nur, wenn es dir gehört. Das Spiel startet nur für
ein Steam-Konto, dem es gehört, und unsere Werkzeuge umgehen das nie. Wir unterstützen keine Steam-Emulatoren, keine
Raubkopien und nichts, womit man ohne eigenes Spiel spielt. Gehört es dir auf anderem Weg (eine Box von vor Steam) oder
haben sich die Apps geirrt? Das Fenster der App gibt dir einen Code: Öffne ein Ticket auf Discord oder GitHub, und wir
schicken dir einen Freischaltcode.

**Willst du helfen?** Die Apps sind geschlossen, aber Hilfe ist willkommen. Melde dich bei sneadtristen6 auf
[Discord](https://discord.gg/h54t5baNsC) oder per E-Mail (sneadtristen6@gmail.com); die Erlaubnis, an den Apps zu
arbeiten, wird schriftlich gegeben. Fehlerberichte und Ideen sind jederzeit willkommen: [CONTRIBUTING.md](CONTRIBUTING.md).

**Launcher** für Spieler (latest: 1.0.2.4) &middot; **Studio** für Modder (latest: 1.0.2.5) &middot;
**[Handbuch (Wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)** &middot;
**[Discord](https://discord.gg/h54t5baNsC)** &middot; **[Verhaltenskodex](CODE_OF_CONDUCT.md)** &middot;
[docs/MOD_FORMAT.md](docs/MOD_FORMAT.md)

## Für Rechteinhaber

Wenn du Eugen Systems vertrittst oder jemanden, dessen Rechte dieses Projekt deiner Meinung nach berührt, schreib bitte
an sneadtristen6@gmail.com mit dem Betreff „Rights holder“. Wir lesen jede Nachricht und antworten innerhalb von 7
Tagen. Wenn du uns bittest, etwas von dir zu ändern oder zu entfernen, tun wir es.

## Danksagungen

R.U.S.E. 2.0 wird von sneadtristen6 und Claude gebaut, mit der Hilfe und Arbeit der Menschen unten.

- **sneadtristen6 ist der Kopf hinter R.U.S.E. 2.0.** Die Ideen sind seine, er entscheidet, was daraus wird, und er
  spielt jede Änderung im Spiel, bevor sie herauskommt. **Claude**, die KI von Anthropic, hilft, seine Ideen zu Plänen
  zu machen, und schreibt den Code. Seit September 2026 haben sie zusammen RUSE Depot, den Eroberungsmodus, den
  Import von 3D-Modellen, Map Paint, neue Karten, den Karteneditor, die Einheiten, RUSE Guard, die Prüfung eigener
  Kopien, Bug Watch und die beiden Apps in elf Sprachen gebaut.
- **DomesticNukes:** RUSE Guard war seine Idee, und der Name ist seiner; ein guter Teil der härtesten Tests; die
  Grundlagen des Karteneditors; und die 36 Community-Mods auf unserer Liste unterstützter Mods sind seine.
- **Die Macher der Modelle der Einheiten aus anderen Epochen**, unter CC0 oder CC BY, jeder im Studio, in den
  Danksagungen der Mods und in der [Version der Epochen-Einheiten](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units) genannt.
- **(Anonyme) Oozaru:** Tests und Fehlersuche an den frühen Apps mit seiner eigenen Kampagne.
- Danke auch allen, die die Apps ausprobiert, Screenshots geschickt und Fehler gemeldet haben. Die Namen der Unterstützer
  (zuerst Monumental Supporters, dann Above & Beyond Supporters) kommen hierher, wenn sie einen öffentlichen Namen wählen.

## Fragen? Frag eine beliebige KI

Alles hier ist in einfachen Worten aufgeschrieben, also kann jeder KI-Assistent (ChatGPT, Claude, Gemini ...) daraus
antworten. Gib ihm den Link zu **[ai/START-HERE.md](ai/START-HERE.md)** oder zu dieser Seite. Kommst du nicht weiter?
Öffne ein [Issue](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues).

## Rechtliches

- R.U.S.E. ist ein Spiel, das Eugen Systems entwickelt und veröffentlicht hat. R.U.S.E. 2.0 ist ein kostenloses
  Fanprojekt, nicht von Eugen Systems gemacht, gebilligt oder unterstützt, und ohne Verbindung zu Ubisoft (dem Publisher
  des Spiels bis 2015) oder Valve. Steam ist eine Marke der Valve Corporation.
- Unsere Apps enthalten keine Dateien des Spiels und funktionieren nur mit einer Kopie, die dir gehört.
- Online mit einer gemoddeten Kopie zu spielen, vor allem einer mit Cheats oder Testwerkzeugen gebauten, geschieht auf dein eigenes Risiko.
- Nutzungsbedingungen und Datenschutz: [PRIVACY.ger.md](PRIVACY.ger.md). Teile von Drittanbietern und ihre Lizenzen:
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Lizenz

RUSE Studio und RUSE Launcher sind kostenlos unter ihrer eigenen Lizenz, der R.U.S.E. 2.0 Apps Licence
([LICENSE](LICENSE), auf Englisch): Copyright (C) 2026 sneadtristen6, alle Rechte vorbehalten. Du darfst die Apps
herunterladen und nutzen und Mods, Karten und Erweiterungen, die du mit ihnen machst, nutzen und teilen; was du machst,
gehört dir. Du darfst die Apps oder ihren Code nicht kopieren, erneut hochladen, ändern, zerlegen oder wiederverwenden
oder sie verkaufen, außer sneadtristen6 erlaubt es schriftlich. Werke anderer, die mit den Apps kommen, behalten ihre
eigenen Lizenzen. Maßgeblich ist der englische Text der Lizenz.
