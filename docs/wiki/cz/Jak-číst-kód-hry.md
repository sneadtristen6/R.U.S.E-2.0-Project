# Jak číst kód z okna Kontrola pro hru více hráčů

> **Pro:** hráče · **Potřebuješ:** dva kódy hry, které nejsou stejné · **Čas:** 5 minut

Kód nikdy nemusíš číst ručně. Vlož kód přítele v okně **Kontrola pro hru více hráčů**, klikni na **Porovnat** a odpověď řekne, co se liší. Tahle stránka je pro ty, kdo to chtějí vidět na vlastní oči.

Tohle je kód hry se dvěma mody, R.U.S.E. Reforged 1.1.0 a Pinnacle Map Pack 1.0.0, vytvořený v Launcheru 1.0.2.5:

```
RUSE2:0C0QGW2P58HKWCHABQBYFSPV08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000ZZ6CNGK4
```

Tady je znovu, s mezerou mezi částmi:

```
RUSE2: 0C 0QGW2P 58HKWCHABQBYFSPV 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z Z6CNGK4
```

## Části, zleva doprava

| Část | Tady | Co znamená |
|---|---|---|
| 1. Začátek | `RUSE2:` | Je to kód hry R.U.S.E. |
| 2. Forma, 2 znaky | `0C` | Jak je kód zapsaný. `0C` je forma Launcheru 1.0.2.5. Kódy Launcheru 1.0.2.4 začínají `08`, `09`, `0A` nebo `0B` a s tvým se porovnat nedají. |
| 3. Verze hry, 6 znaků | `0QGW2P` | Verze R.U.S.E., kterou nainstaloval Steam, tady 24670294. |
| 4. Otisk, 16 znaků | `58HKWCHABQBYFSPV` | Kontrola vytvořená z každého souboru tvé upravené hry, který rozhoduje o hratelnosti. **Jen tahle část rozhoduje, jestli máte stejnou hru.** |
| 5. Mody | `0887…2000` | Kolik je modů, pak název a verze každého, v pořadí tvé sady. |
| 6. Verze vybraná ve Steamu | těsně před koncem | Obvykle „public“, ta, kterou dostávají všichni. |
| 7. Konec, posledních 7 znaků | `Z6CNGK4` | Odhalí překlepy a useknuté kódy. |

Kód je natěsnaný, takže části 5 a 6 se nedají číst písmeno po písmenu: název modu tam není jako slovo a jeden znak může patřit ke dvěma částem. Části 1 až 4 jsou vždycky na stejném místě, ty se dají porovnat pohledem.

## Dva kódy vedle sebe

Polož jeden kód pod druhý a dívej se zleva:

| Co se liší | Co to znamená | Co řekne Porovnat |
|---|---|---|
| Nic v otisku | Stejná hra, i když se část s mody liší, protože je máte v jiném pořadí. | „Stejná hra: můžete hrát spolu.“ |
| 2 znaky formy | Jeden z vás má starší Launcher. | „Tento kód pro připojení vytvořila starší verze aplikace: kamarád musí aplikaci aktualizovat, jednou stisknout Hrát a poslat vám nový kód.“ |
| 6 znaků verze | Máte různé verze R.U.S.E. | „Máte R.U.S.E. ve verzi 24670294 (public), váš přítel ve verzi 24687178 (compat-5). Potřebujete oba stejnou. Ve Steamu: klikněte pravým tlačítkem na R.U.S.E., pak Vlastnosti, Verze, a oba zvolte totéž.“ |
| Část s mody | Jiný mod nebo jiná verze modu. Jiná verze změní jen jeden nebo dva znaky v kousku toho modu. | „r-u-s-e-reforged: vy máte 1.1.0, oni mají 1.0.3.“ nebo „Oni mají ruse-pinnacle-map-pack-v1 1.0.0; vy ne.“ |
| Jen otisk a konec | Stejné mody a stejná verze hry, ale aspoň jeden soubor není stejný. | „Stejné módy i verze, ale soubory her se liší.“ |

Třeba tenhle kód se od toho nahoře liší jen otiskem a koncem (vymyšlený, aby to ukázal):

```
RUSE2: 0C 0QGW2P X2PT2NTMZ04AGTEJ 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z YTQTEK5
```

- **Stejné mody v jiném pořadí můžou být jiná hra:** když dva mody mění totéž, vyhrává ten níž. Nejdřív je dejte do stejného pořadí.
- **Otisk neřekne, který soubor to je.** Jeden změněný soubor změní celý otisk. **Uložit můj seznam souborů** a **Otevřít seznam přítele** soubory pojmenují: viz [[Hraní s přáteli|Hraní-s-přáteli]].
- **Konec se změní vždycky, když se změní něco před ním**, takže jiný konec sám o sobě nic neříká.
- **Co v kódu není:** tvoje jméno, tvůj účet Steam, složky tvého počítače ani tvoje nastavení.

---

[[Polní příručka|Polní-příručka]] · [[English|Read-a-Join-Code]]
