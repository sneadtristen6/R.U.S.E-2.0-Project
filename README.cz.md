<div align="center">

# R.U.S.E. 2.0

**[Licence aplikací RUSE Studio a RUSE Launcher](LICENSE)**

**Postavte bojiště a pak na něm bojujte.**

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.ger.md) · [Italiano](README.ita.md) · [Español](README.spa.md) · [Polski](README.pol.md) · [Русский](README.ru.md) · **Čeština** · [日本語](README.jpn.md) · [简体中文](README.sc.md) · [فارسی](README.fa.md)

<img src="docs/images/ruse-2-0-brand.png" alt="R.U.S.E. 2.0: podrobná strategická mapa s řekou, mostem, cestami a značkami jednotek" width="640">

<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe"><img src=".github/page/download-launcher.svg" height="36" alt="Stáhnout RUSE Launcher"></a>
&nbsp;&nbsp;
<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe"><img src=".github/page/download-studio.svg" height="36" alt="Stáhnout RUSE Studio"></a>
&nbsp;&nbsp;
<a href="https://www.patreon.com/SneadTristen6"><img src=".github/page/patreon.svg" height="36" alt="Podpořit na Patreonu"></a>

<sub>Windows. Potřebuje R.U.S.E. ve Steamu. Mody jdou do samostatné kopie, nikdy do vaší instalace ze Steamu.</sub>

</div>

> R.U.S.E. je hra, kterou vyvinulo a vydalo studio Eugen Systems. R.U.S.E. 2.0 je bezplatný fanouškovský projekt. Není
> vytvořen, schválen ani podporován Eugen Systems a nemá nic společného s Valve. Potřebujete vlastní kopii R.U.S.E.

> [!TIP]
> **Instalace a hraní (5 minut):**
> 1. Otevřete [vydání Launcheru](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe), vezměte
>    nejnovější (označené **Latest**) a v **Assets** klikněte na `RUSE-Launcher-Setup-<version>.exe`.
> 2. Spusťte ho. Pokud Windows napíše „Systém Windows ochránil váš počítač“: **Další informace**, pak **Přesto spustit**.
> 3. Otevřete **RUSE Launcher**: sám najde R.U.S.E. přes Steam.
> 4. Vyberte, co hrát: **Vanilla** je nedotčená hra, **R.U.S.E. 2.0** je hra s režimem Dobývání, nebo vlastní sada modů
>    (zaškrtněte módy ve **Všechny módy**, pak **Přidat do sady módů**).
> 5. Stiskněte **Hrát**.
>
> Každý krok a co dělat, když se něco pokazí: **[Instalace a hraní](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Instalace-a-hraní)**.
> Chcete-li tvořit mody, získejte **RUSE Studio** stejně z
> [vydání Studia](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe).

## Co je R.U.S.E. 2.0

**R.U.S.E. 2.0 je bezplatná fanouškovská platforma pro mody do R.U.S.E. (2010)**, realtimové strategie Eugen Systems o druhé světové válce: celá fronta na mapovém stole a bitvy vyhrávané lstí stejně jako silou. Přidává nové mapy, nové jednotky, nový válečný režim a hraní s mody jedním tlačítkem, ve dvou bezplatných aplikacích:

- **RUSE Launcher, pro hráče.** Vyberte, co hrát, nebo sadu modů a stiskněte **Hrát**. To je vše.
- **RUSE Studio, pro moddery.** Změňte jakoukoli jednotku, vytvořte nové s vlastními 3D modely, stavějte mapy od
  čistého listu nebo předělávejte mapy hry, a pak stiskněte **Vyzkoušet ve hře**.

Obě aplikace jsou ve **verzi 1.0** (Launcher 1.0.2.4, Studio 1.0.2.5). To ještě není naše velké plné vydání: velká část 1.0 je práce v zákulisí, a je to
základ, na kterém odsud stavíme.

**RUSE Depot, náš vlastní správce modů.** Každou kopii s mody staví RUSE Depot, systém modů v obou aplikacích. Soubory
modů končí na `.rdepot`. Starší mody `.rmod` stále fungují: Launcher je při přidání vytvoří znovu a váš vlastní soubor
se nikdy nemění. Pokud mod obsahuje změnu, kterou správce neumí provést, **Hrát** se zastaví, jednoduchými slovy
pojmenuje mod a změnu a nabídne **Hrát bez tohoto modu**.

**Dvě hry v Launcheru.** **Vanilla** je nedotčená hra, bez ničeho našeho. **R.U.S.E. 2.0** je naše oficiální vanilla:
hra s režimem Dobývání a naší vlastní úvodní obrazovkou. Vaše sady modů ukazují naši úvodní obrazovku jen tehdy, když ji
zapnete v Nastavení (ozubené kolo vpravo nahoře).

**Režim Dobývání (alfa).** Nový válečný režim v R.U.S.E. 2.0. Držte více ze tří zón než nepřítel a vyčerpejte jeho
body; každá ztracená jednotka je také snižuje. Jednotky z roku 1945, 300 $ na začátek. Zatím na jedné mapě, BITVY >
Face-to-Face, jeden proti jednomu, a funguje v multiplayeru, když mají všichni hráči stejné sestavení. Je ve fázi alfa:
hra počítačového soupeře je stále rozpracovaná a v některých zápasech může dělat potíže (Blitzkrieg například rychle
míří na zóny).

**Férová hra v základu.** RUSE Guard, náš anticheat: hra sestavená s cheaty nebo testovacími nástroji hraje v multiplayeru a kooperaci jen s hráči, kteří mají stejné sestavení, a hráči si porovnávají svou **Kontrolu pro hru více hráčů**, aby věděli, že mají stejnou hru.

**Vaše kopie hry.** Aplikace fungují jen s kopií R.U.S.E., kterou vlastníte, a postaví z ní na vašem PC samostatnou kopii s mody. V některých případech mohou být herní data změněna, ale to se děje ve vaší kopii hry: v té kopii s mody. Mody mění její data a některé i její skripty; naše aplikace přidávají skripty RUSE Guard a pár drobných vlastních ochran; a R.U.S.E. 2.0 a některé sady modů potřebují i malou úpravu programového souboru té kopie. Vaše instalace ze Steamu zůstává, jak je, pokud Launcher nebo Studio nepožádáte o obnovení z její čisté zálohy.

**Zdarma, v jedenácti jazycích** (deset jazyků hry a perština). Aplikace mají vlastní licenci: používejte je a tvořte a
sdílejte s nimi mody; samotné aplikace zůstávají naše (viz [Licence](#licence)).

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/units-abrams-closeup.jpg" alt="R.U.S.E. ve hře: tank M1 Abrams zblízka, importovaný v RUSE Studiu" width="260"><br>
      <sub><b>Vlastní tank.</b> M1 Abrams z jiného 3D programu, ve hře.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-three-eras.jpg" alt="R.U.S.E. ve hře: dvouplošníky, bombardéry a moderní tryskáče na jednom letišti" width="260"><br>
      <sub><b>Od první světové války po dnešek.</b> Dvouplošníky, bombardéry a tryskáče na jednom letišti.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/guard-offline-message.jpg" alt="R.U.S.E. ve hře: starší zpráva RUSE Guard v kopii sestavené s cheaty" width="260"><br>
      <sub><b>RUSE Guard.</b> Starší zpráva: dnes hra s cheaty hraje jen s hráči se stejným sestavením.</sub>
    </td>
  </tr>
</table>

## Známé problémy

- Po zápase v Dobývání může lobby ukazovat válečný režim „undefined“. Před startem vyberte válečný režim ručně, jinak
  zápas nebude mít jednotky.
- Režim Dobývání je ve fázi alfa: hra počítače může v některých zápasech dělat potíže.

## Podpořte vývoj

R.U.S.E. 2.0 je můj první moddingový projekt, dělaný ve volném čase. Je zdarma a pro všechny zdarma zůstane. Chcete-li
podpořit mou práci a sledovat dění v zákulisí, můžete jednorázově přispět na
[mém Patreonu](https://www.patreon.com/SneadTristen6). Je to dobrovolné. Není to charitativní dar (nedá se tedy odečíst
z daní) a nekupuje aplikace, hru, žádný mod ani žádná práva. Nic se neprodává.

| Možnost | Částka | Poděkování |
| --- | --- | --- |
| [Buy me a coffee](https://www.patreon.com/c/sneadtristen6/shop) | 5 $ jednorázově | Malé spropitné, které pomáhá projektu pokračovat. |
| [Above & Beyond Supporter](https://www.patreon.com/SneadTristen6/posts/171328212) | 20 $ jednorázově | Vámi zvolené jméno v sekci Above & Beyond Supporters poděkování na GitHubu a v modech. |
| [Monumental Supporter](https://www.patreon.com/SneadTristen6/posts/monumental-100-171328695) | 100 $ jednorázově | Vámi zvolené jméno na prvním místě v sekci Monumental Supporters poděkování. |

Uvedení jména je dobrovolné: po platbě pošlete zprávu na Patreonu se zvoleným veřejným jménem a svolením ho zveřejnit,
nebo zůstaňte v anonymitě. Jde o jednorázové platby přes obchod Patreonu: neobnovují se a vrácení peněz se řídí
pravidly Patreonu.

## Co můžete s R.U.S.E. 2.0 dělat

### Jednotky

- **Změnit jakoukoli jednotku:** cenu, pancíř, rychlost, zbraně a každé další číslo, se Zpět, a pak **Vyzkoušet ve hře**.
- **Každý příznak a každé číslo vysvětleno** jednoduchými slovy a jednotkami (metry, km/h, sekundy). Příznaky, o kterých
  se ví, že shazují hru, se zastaví, s opravou.
- **Nové jednotky:** z jakékoli jednotky, v nabídce stavby jakéhokoli národa.
- **Letadla v každé roli**, **průzkumná vozidla** a **zbraně proti zemi, letadlům nebo obojímu**.
- **Vlastní 3D modely:** z Blenderu nebo jiného 3D nástroje, přebarvené jednotky, vlastní uniformy a karty nabídky.
- **366 jednotek od první světové války po dnešek:** bezplatné modely jiných autorů, každý uveden, ve skutečné velikosti.
- **Národy, budovy a co vyrábějí**, vlastní názvy munice a typy příznaků.

### Mapy

- **Nové mapy** v BITVÁCH vedle map hry, z **prázdné země nebo otevřeného moře**.
- **Tvarování terénu:** kopce, krátery, plošiny, rampy, jezera a vysušené řeky, po kterých jednotky jezdí a bojují.
- **Budovy, objekty a stromy:** po jednom, v mřížce, v obdélníku nebo podél cesty; a **Importovat model**.
- **Map Paint:** malujte obraz terénu barvou, terénem mapy, texturami hry nebo vlastními obrázky.
- **Scénáře a mise:** startovní body, startovní jednotky a vlastní mise. Studio ukazuje skripty mapy a mise jako prostý
  text, naším vlastním čtečem.

### Pravidla hry

- **Pravidla bitvy:** počáteční peníze a příjem, zásobování, karty lstí a každá hodnota počítačových hráčů, vysvětlená.
- **172 dalších herních pravidel** v 16 skupinách a **každá hodnota a každý soubor** herních dat, změněné ve vašem modu.

### Zvuk a animace: RUSE Decoy

- **Každý zvuk ve hře**: přehrát, zesílit, zeslabit nebo nahradit; nová bitevní hudba.
- **Animace:** vyměnit, zpomalit nebo zrychlit klip, a knihovna 3 205 bezplatných pohybů (databáze CMU a 100STYLE, uvedené).

### Pro hráče

- **Jedno tlačítko:** vyberte, co hrát, nebo sadu modů a stiskněte **Hrát**; Launcher postaví samostatnou kopii s mody a spustí ji.
- **R.U.S.E. 2.0 ve zlatě:** R.U.S.E. 2.0 se otevírá naší úvodní obrazovkou, bitevní scénou. Vaše sady modů ji ukazují
  jen tehdy, když ji zapnete v Nastavení (ozubené kolo vpravo nahoře); Vanilla nikdy.
- **Komunitní mody:** každý mód z našeho seznamu je řádek ve **Všechny módy**, k zaškrtnutí do sady módů, každý zkontrolovaný, starší mody `.rmod` při přidání
  vytvořené znovu, pořadí načítání k importu a sdílení, a nástroj na řešení potíží.
- **Aktualizuje se sám**, v jedenácti jazycích.

## Ve hře

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-group.jpg" alt="R.U.S.E. ve hře: seznam stavby letiště, skupina Me 109 se stíhačkami z první světové války" width="260"><br>
      <sub><b>Seznamy stavby ve skupinách.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/terrain-ingame-hill.jpg" alt="R.U.S.E. ve hře na Blitz: kopec zvednutý štětci Studia, jednotky na něj vyjíždějí" width="260"><br>
      <sub><b>Terén, který tvarujete.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/blank-ocean-menu.jpg" alt="Výběr mapy v R.U.S.E.: Blank Ocean, nová mapa, která začíná jako otevřené moře" width="260"><br>
      <sub><b>Nové mapy</b> s vlastními obrázky v nabídkách.</sub>
    </td>
  </tr>
</table>

## Co přijde

- **Dobývání po fázi alfa:** lepší počítačový soupeř, více map a více hráčů.
- **Města, která nakreslíte**, a Studio je zaplní budovami hry.
- **Skutečné místo jako mapa:** importér map. Už staví část Utah Beach do mapy, která se otevře ve hře, ale pláž, voda a
  terén zblízka ještě nejsou správně. Raději počkáme, než bychom vydali něco napůl hotového.
- **Generované hory a naše vlastní terénní textury ve vysokém rozlišení.**

## O projektu

**O názvu:** R.U.S.E. 2.0 je dočasný název. Když projekt začínal, napsali jsme e-mail studiu Eugen Systems,
tvůrcům R.U.S.E., a odpověď jsme nedostali. Pokud o to požádají, projekt přijme název, se kterým budou souhlasit. Nápady na název a konstruktivní kritika jsou vítány v
[diskusi o názvu](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions/18).

**Co je na této stránce.** Stažení obou aplikací, tento přehled v jedenácti jazycích,
[příručka (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki), průvodce formátem modů, podmínky použití
a oznámení o ochraně soukromí, poděkování a informace o částech třetích stran. Kód aplikací se nezveřejňuje.

**Jen vlastněné kopie.** Projekt R.U.S.E. 2.0 podporuje R.U.S.E. jen tehdy, když hru vlastníte. Hra se spustí jen pro
účet Steam, který ji vlastní, a naše nástroje to nikdy neobcházejí. Nepodporujeme emulátory Steamu, pirátské kopie ani
nic, co umožňuje hrát bez vlastnictví hry. Vlastníte ji jinak (krabice z doby před Steamem) nebo se aplikace spletly?
Okno aplikace vám dá kód: otevřete tiket na Discordu nebo GitHubu a pošleme vám odemykací kód.

**Chcete pomoct?** Aplikace jsou uzavřené, ale pomoc je vítána. Napište sneadtristen6 na
[Discordu](https://discord.gg/h54t5baNsC) nebo e-mailem (sneadtristen6@gmail.com); svolení pracovat na aplikacích se
dává písemně. Hlášení chyb a nápady jsou vítány kdykoli: [CONTRIBUTING.md](CONTRIBUTING.md).

**Launcher** pro hráče (latest: 1.0.2.4) &middot; **Studio** pro moddery (latest: 1.0.2.5) &middot;
**[Příručka (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)** &middot;
**[Discord](https://discord.gg/h54t5baNsC)** &middot; **[Pravidla chování](CODE_OF_CONDUCT.md)** &middot;
[docs/MOD_FORMAT.md](docs/MOD_FORMAT.md)

## Pro držitele práv

Pokud zastupujete Eugen Systems nebo kohokoli jiného, jehož práv se podle vás tento projekt dotýká, napište na
sneadtristen6@gmail.com s předmětem „Rights holder“. Čteme každou zprávu a odpovídáme do 7 dnů. Pokud nás požádáte o
změnu nebo odstranění něčeho vašeho, uděláme to.

## Poděkování

R.U.S.E. 2.0 staví sneadtristen6 a Claude, s pomocí a prací lidí níže.

- **sneadtristen6 je mozek za R.U.S.E. 2.0.** Nápady jsou jeho, rozhoduje, čím se projekt stane, a každou změnu hraje ve
  hře, než vyjde. **Claude**, AI od Anthropicu, mu pomáhá měnit nápady v plány a píše kód. Společně od září 2026 postavili
  RUSE Depot, režim Dobývání, import 3D modelů, Map Paint, nové mapy, editor map, jednotky, RUSE Guard, kontrolu
  vlastněných kopií, Bug Watch a obě aplikace v jedenácti jazycích.
- **DomesticNukes:** RUSE Guard byl jeho nápad a jméno je jeho; velká část nejtvrdšího testování; základy editoru map; a
  36 komunitních modů na našem seznamu podporovaných modů je jeho.
- **Autoři modelů jednotek z jiných období** pod CC0 nebo CC BY, každý uveden ve Studiu, v poděkováních modů a ve
  [vydání dobových jednotek](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units).
- **(Anonyme) Oozaru:** testování a hledání chyb v raných aplikacích na své vlastní kampani.
- Díky také všem, kdo aplikace vyzkoušeli, poslali snímky obrazovky a nahlásili chyby. Jména podporovatelů (nejdřív
  Monumental Supporters, pak Above & Beyond Supporters) přidáváme sem, když si zvolí veřejné jméno.

## Otázky? Zeptejte se jakékoli AI

Vše je tu napsané jednoduchými slovy, takže jakýkoli AI asistent (ChatGPT, Claude, Gemini...) z toho může odpovídat.
Dejte mu odkaz na **[ai/START-HERE.md](ai/START-HERE.md)** nebo na tuto stránku. Pořád nevíte? Otevřete
[hlášení](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues).

## Právní informace

- R.U.S.E. je hra, kterou vyvinulo a vydalo Eugen Systems. R.U.S.E. 2.0 je bezplatný fanouškovský projekt, který Eugen
  Systems nevytvořilo, neschválilo ani nepodporuje, bez spojení s Ubisoftem (vydavatelem hry do roku 2015) nebo Valve.
  Steam je ochranná známka Valve Corporation.
- Naše aplikace neobsahují žádné soubory hry a fungují jen s kopií, kterou vlastníte.
- Hraní online s kopií s mody, hlavně sestavenou s cheaty nebo testovacími nástroji, je na vaše riziko.
- Podmínky použití a soukromí: [PRIVACY.cz.md](PRIVACY.cz.md). Části třetích stran a jejich licence:
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licence

RUSE Studio a RUSE Launcher jsou zdarma pod vlastní licencí, R.U.S.E. 2.0 Apps Licence ([LICENSE](LICENSE), anglicky):
copyright (C) 2026 sneadtristen6, všechna práva vyhrazena. Aplikace smíte stáhnout a používat a vytvářet, používat a
sdílet mody, mapy a doplňky vytvořené s nimi; co vytvoříte, je vaše. Aplikace ani jejich kód nesmíte kopírovat, znovu
nahrávat, měnit, rozebírat ani znovu používat, ani je prodávat, pokud k tomu sneadtristen6 nedá písemný souhlas. Díla
jiných, která přicházejí s aplikacemi, si ponechávají vlastní licence. Rozhodující je anglický text licence.
