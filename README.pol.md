<div align="center">

# R.U.S.E. 2.0

**[Licencja RUSE Studio i RUSE Launcher](LICENSE)**

**Zbuduj pole bitwy, a potem na nim walcz.**

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.ger.md) · [Italiano](README.ita.md) · [Español](README.spa.md) · **Polski** · [Русский](README.ru.md) · [Čeština](README.cz.md) · [日本語](README.jpn.md) · [简体中文](README.sc.md) · [فارسی](README.fa.md)

<img src="docs/images/ruse-2-0-brand.png" alt="R.U.S.E. 2.0: szczegółowa mapa strategiczna z rzeką, mostem, drogami i znacznikami jednostek" width="640">

<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe"><img src=".github/page/download-launcher.svg" height="36" alt="Pobierz RUSE Launcher"></a>
&nbsp;&nbsp;
<a href="https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe"><img src=".github/page/download-studio.svg" height="36" alt="Pobierz RUSE Studio"></a>
&nbsp;&nbsp;
<a href="https://www.patreon.com/SneadTristen6"><img src=".github/page/patreon.svg" height="36" alt="Wesprzyj na Patreonie"></a>

<sub>Windows. Wymaga R.U.S.E. na Steamie. Mody trafiają do osobnej kopii, nigdy do twojej instalacji ze Steama.</sub>

</div>

> R.U.S.E. to gra stworzona i wydana przez Eugen Systems. R.U.S.E. 2.0 to darmowy projekt fanów. Nie jest tworzony,
> zatwierdzany ani wspierany przez Eugen Systems i nie ma związku z Valve. Potrzebujesz własnej kopii R.U.S.E.

> [!TIP]
> **Instalacja i gra (5 minut):**
> 1. Otwórz [wydania Launchera](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/launcher-v1.0.2.4/RUSE-Launcher-Setup-1.0.2.4.exe), weź
>    najnowsze (oznaczone **Latest**) i w **Assets** kliknij `RUSE-Launcher-Setup-<version>.exe`.
> 2. Uruchom go. Jeśli Windows pokaże „System Windows ochronił ten komputer”: **Więcej informacji**, potem **Uruchom mimo to**.
> 3. Otwórz **RUSE Launcher**: sam znajdzie R.U.S.E. przez Steama.
> 4. Wybierz, w co grasz: **Vanilla** to nienaruszona gra, **R.U.S.E. 2.0** to gra z trybem Podboju, albo własny zestaw
>    modów (zaznacz mody w **Wszystkie mody**, potem **Dodaj do zestawu modów**).
> 5. Naciśnij **Graj**.
>
> Każdy krok i co zrobić, gdy coś pójdzie nie tak: **[Instalacja i gra](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki/Instalacja-i-gra)**.
> Aby tworzyć mody, pobierz **RUSE Studio** w ten sam sposób z
> [wydań Studia](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/download/studio-v1.0.2.5/RUSE-Studio-Setup-1.0.2.5.exe).

## Czym jest R.U.S.E. 2.0

**R.U.S.E. 2.0 to darmowa platforma modów tworzona przez fanów dla R.U.S.E. (2010)**, strategii czasu rzeczywistego Eugen Systems o drugiej wojnie światowej: cały front na stole z mapą i bitwy wygrywane podstępem tak samo jak siłą. Dodaje nowe mapy, nowe jednostki, nowy tryb wojny i granie z modami jednym przyciskiem, w dwóch darmowych aplikacjach:

- **RUSE Launcher, dla graczy.** Wybierz, w co grasz, albo zestaw modów i naciśnij **Graj**. To wszystko.
- **RUSE Studio, dla twórców modów.** Zmień dowolną jednostkę, stwórz nowe z własnymi modelami 3D, buduj mapy od czystej
  kartki albo przerabiaj mapy gry, a potem naciśnij **Testuj w grze**.

Obie aplikacje są w **wersji 1.0** (Launcher 1.0.2.4, Studio 1.0.2.5). To jeszcze nie nasze wielkie pełne wydanie: duża część 1.0 to praca za kulisami, i
to podstawa, na której budujemy od teraz.

**RUSE Depot, nasz własny menedżer modów.** Każdą kopię z modami buduje RUSE Depot, system modów w obu aplikacjach.
Pliki modów kończą się na `.rdepot`. Starsze mody `.rmod` nadal działają: Launcher tworzy je na nowo, gdy je dodajesz, a
twój własny plik nigdy nie jest zmieniany. Jeśli mod zawiera zmianę, której menedżer nie umie wykonać, **Graj** się
zatrzymuje, podaje mod i zmianę prostymi słowami i proponuje **Graj bez tego moda**.

**Dwa sposoby gry w Launcherze.** **Vanilla** to nienaruszona gra, bez niczego od nas. **R.U.S.E. 2.0** to nasza oficjalna
vanilla: gra z trybem Podboju i naszym własnym ekranem startowym. Twoje zestawy modów pokazują nasz ekran startowy tylko
wtedy, gdy włączysz go w Ustawieniach (koło zębate, u góry po prawej).

**Tryb Podboju (alfa).** Nowy tryb wojny w R.U.S.E. 2.0. Trzymaj więcej z trzech stref niż wróg, aby wyczerpać jego
punkty; każda utracona jednostka też je zmniejsza. Jednostki z 1945 roku, 300 $ na start. Na razie na jednej mapie,
BITWY > Face-to-Face, jeden na jednego, i działa w trybie wieloosobowym, gdy wszyscy gracze mają tę samą wersję. Jest w
fazie alfa: gra przeciwnika sterowanego przez komputer jest wciąż w pracy i w niektórych meczach może sprawiać kłopot
(Blitzkrieg na przykład szybko rusza na strefy).

**Uczciwa gra wbudowana.** RUSE Guard, nasz system antycheatowy: gra zbudowana z cheatami lub narzędziami testowymi gra w trybie wieloosobowym i kooperacji tylko z graczami, którzy mają tę samą wersję, a gracze porównują swoje **Sprawdzenie trybu wieloosobowego**, by wiedzieć, że mają tę samą grę.

**Twoja kopia gry.** Aplikacje działają tylko z kopią R.U.S.E., którą posiadasz, i budują na twoim PC osobną kopię z modami. W niektórych przypadkach dane gry mogą zostać zmienione, ale dzieje się to w twojej kopii gry: tej kopii z modami. Mody zmieniają jej dane, a niektóre jej skrypty; nasze aplikacje dodają skrypty RUSE Guard i kilka własnych drobnych zabezpieczeń; a R.U.S.E. 2.0 i niektóre zestawy modów potrzebują też małej poprawki pliku programu tej kopii. Twoja instalacja ze Steama zostaje taka, jaka jest, chyba że poprosisz Launcher lub Studio o przywrócenie jej z czystej kopii zapasowej.

**Za darmo, w jedenastu językach** (dziesięć języków gry i perski). Aplikacje mają własną licencję: używaj ich, twórz i
udostępniaj z nimi mody; same aplikacje pozostają nasze (zobacz [Licencja](#licencja)).

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/units-abrams-closeup.jpg" alt="R.U.S.E. w grze: czołg M1 Abrams z bliska, zaimportowany w RUSE Studio" width="260"><br>
      <sub><b>Własny czołg.</b> M1 Abrams z innego programu 3D, w grze.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-three-eras.jpg" alt="R.U.S.E. w grze: dwupłatowce, bombowce i nowoczesne odrzutowce na jednym lotnisku" width="260"><br>
      <sub><b>Od pierwszej wojny światowej do dziś.</b> Dwupłatowce, bombowce i odrzutowce na jednym lotnisku.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/guard-offline-message.jpg" alt="R.U.S.E. w grze: dawny komunikat RUSE Guard w kopii zbudowanej z cheatami" width="260"><br>
      <sub><b>RUSE Guard.</b> Dawny komunikat: dziś gra z cheatami gra tylko z graczami o tej samej wersji.</sub>
    </td>
  </tr>
</table>

## Znane problemy

- Po meczu w trybie Podboju poczekalnia może pokazywać tryb wojny „undefined”. Wybierz tryb wojny ręcznie przed startem,
  inaczej mecz nie będzie miał jednostek.
- Tryb Podboju jest w fazie alfa: gra komputera może w niektórych meczach sprawiać kłopot.

## Wesprzyj rozwój

R.U.S.E. 2.0 to mój pierwszy projekt moddingowy, robiony w wolnym czasie. Jest darmowy i taki zostanie dla wszystkich.
Jeśli chcesz wesprzeć moją pracę i śledzić to, co dzieje się za kulisami, możesz dać jednorazowe wsparcie na
[moim Patreonie](https://www.patreon.com/SneadTristen6). To dobrowolne. To nie jest darowizna na cele charytatywne (więc
nie można jej odliczyć od podatku) i nie kupuje aplikacji, gry, żadnego moda ani żadnych praw. Nic nie jest sprzedawane.

| Opcja | Kwota | Podziękowanie |
| --- | --- | --- |
| [Buy me a coffee](https://www.patreon.com/c/sneadtristen6/shop) | 5 $ jednorazowo | Mały napiwek, który pomaga projektowi trwać. |
| [Above & Beyond Supporter](https://www.patreon.com/SneadTristen6/posts/171328212) | 20 $ jednorazowo | Wybrana nazwa w sekcji Above & Beyond Supporters w podziękowaniach na GitHubie i w modach. |
| [Monumental Supporter](https://www.patreon.com/SneadTristen6/posts/monumental-100-171328695) | 100 $ jednorazowo | Wybrana nazwa na początku sekcji Monumental Supporters w podziękowaniach. |

Podziękowanie jest dobrowolne: po wpłacie wyślij wiadomość na Patreonie z wybraną nazwą publiczną i zgodą na jej
publikację albo zostań anonimowy. To jednorazowe płatności przez sklep Patreona: nie odnawiają się, a zwroty działają
według zasad Patreona.

## Co możesz zrobić z R.U.S.E. 2.0

### Jednostki

- **Zmień dowolną jednostkę:** cenę, pancerz, prędkość, uzbrojenie i każdą inną liczbę, z Cofnij, potem **Testuj w grze**.
- **Każda flaga i każda liczba wyjaśniona** prostymi słowami i jednostkami (metry, km/h, sekundy). Flagi, o których
  wiadomo, że wywracają grę, są zatrzymywane, z poprawką.
- **Nowe jednostki:** z dowolnej jednostki, w menu budowy dowolnego narodu.
- **Samoloty w każdej roli**, **pojazdy zwiadowcze** i **broń na cele naziemne, samoloty albo jedno i drugie**.
- **Własne modele 3D:** z Blendera albo innego narzędzia 3D, przemalowane jednostki, własne mundury i karty menu.
- **366 jednostek od pierwszej wojny światowej do dziś:** darmowe modele innych twórców, każdy wymieniony, w prawdziwej skali.
- **Narody, budynki i to, co produkują**, własne nazwy amunicji i typy flag.

### Mapy

- **Nowe mapy** w BITWACH obok map gry, z **pustego lądu albo otwartego morza**.
- **Kształtowanie terenu:** wzgórza, kratery, płaskowyże, rampy, jeziora i osuszone rzeki, po których jednostki jeżdżą i walczą.
- **Budynki, obiekty i drzewa:** pojedynczo, w siatce, w prostokącie lub wzdłuż ścieżki; oraz **Importuj model**.
- **Map Paint:** maluj obraz terenu kolorem, terenem mapy, teksturami gry albo własnymi obrazami.
- **Scenariusze i misje:** punkty startowe, jednostki startowe i własne misje. Studio pokazuje skrypty mapy i misji
  jako zwykły tekst, przez nasz własny czytnik.

### Zasady gry

- **Zasady bitwy:** pieniądze i dochód na start, zaopatrzenie, karty podstępów i każda wartość graczy komputerowych, wyjaśniona.
- **172 kolejne zasady gry** w 16 grupach i **każda wartość i każdy plik** danych gry, zmienione w twoim modzie.

### Dźwięk i animacja: RUSE Decoy

- **Każdy dźwięk w grze**: odtwórz, zrób głośniejszym lub cichszym albo zastąp; nowa muzyka bitewna.
- **Animacje:** zamień, spowolnij lub przyspiesz klip, i biblioteka 3205 darmowych ruchów (baza CMU i 100STYLE, wymienione).

### Dla graczy

- **Jeden przycisk:** wybierz, w co grasz, albo zestaw modów i naciśnij **Graj**; Launcher buduje osobną kopię z modami i ją uruchamia.
- **R.U.S.E. 2.0 w złocie:** R.U.S.E. 2.0 otwiera się naszym ekranem startowym, sceną bitwy. Twoje zestawy modów
  pokazują go tylko wtedy, gdy włączysz go w Ustawieniach (koło zębate, u góry po prawej); Vanilla nigdy.
- **Mody społeczności:** każdy mod z naszej listy to wiersz w **Wszystkie mody**, do zaznaczenia w zestawie modów, każdy sprawdzony, starsze mody `.rmod` tworzone na nowo
  przy dodawaniu, kolejności ładowania do importu i udostępniania, i narzędzie do rozwiązywania problemów.
- **Sam się aktualizuje**, w jedenastu językach.

## W grze

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/images/era-airfield-group.jpg" alt="R.U.S.E. w grze: lista budowy lotniska, grupa Me 109 z myśliwcami z pierwszej wojny światowej" width="260"><br>
      <sub><b>Listy budowy w grupach.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/terrain-ingame-hill.jpg" alt="R.U.S.E. w grze na Blitz: wzgórze usypane pędzlami Studia, jednostki wjeżdżają na nie" width="260"><br>
      <sub><b>Teren, który kształtujesz.</b></sub>
    </td>
    <td width="33%" valign="top">
      <img src="docs/images/blank-ocean-menu.jpg" alt="Ekran wyboru mapy R.U.S.E.: Blank Ocean, nowa mapa zaczynająca się jako otwarte morze" width="260"><br>
      <sub><b>Nowe mapy</b> z własnymi obrazami w menu.</sub>
    </td>
  </tr>
</table>

## Co dalej

- **Tryb Podboju po fazie alfa:** lepszy przeciwnik komputerowy, więcej map i więcej graczy.
- **Miasta, które rysujesz**, wypełniane przez Studio budynkami gry.
- **Prawdziwe miejsce jako mapa:** importer map. Już buduje część Utah Beach w mapę, która otwiera się w grze, ale plaża,
  woda i teren z bliska nie są jeszcze dobre. Wolimy poczekać, niż wypuścić coś zrobionego w połowie.
- **Generowane góry i nasze własne tekstury terenu w wysokiej rozdzielczości.**

## O projekcie

**O nazwie:** R.U.S.E. 2.0 to nazwa tymczasowa. Gdy projekt się zaczynał, napisaliśmy e-mail do Eugen Systems,
twórców R.U.S.E., i nie dostaliśmy odpowiedzi. Jeśli o to poproszą, projekt przyjmie nazwę, która będzie im
odpowiadać. Pomysły na nazwę i konstruktywna krytyka są mile widziane
w [dyskusji o nazwie](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions/18).

**Co jest na tej stronie.** Pobieranie obu aplikacji, ten opis w jedenastu językach,
[podręcznik (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki), przewodnik po formacie modów, warunki
korzystania i informacja o prywatności, podziękowania i informacje o częściach innych firm. Kod aplikacji nie jest publikowany.

**Tylko posiadane kopie.** Projekt R.U.S.E. 2.0 wspiera R.U.S.E. tylko wtedy, gdy grę posiadasz. Gra uruchamia się
tylko dla konta Steam, które ją posiada, a nasze narzędzia nigdy tego nie obchodzą. Nie wspieramy emulatorów Steama,
pirackich kopii ani niczego, co pozwala grać bez posiadania gry. Masz ją inaczej (pudełko sprzed Steama) albo aplikacje
się pomyliły? Okno aplikacji daje ci kod: otwórz zgłoszenie na Discordzie lub GitHubie, a wyślemy ci kod odblokowania.

**Chcesz pomóc?** Aplikacje są zamknięte, ale pomoc jest mile widziana. Napisz do sneadtristen6 na
[Discordzie](https://discord.gg/h54t5baNsC) albo e-mailem (sneadtristen6@gmail.com); zgoda na pracę przy aplikacjach jest
dawana na piśmie. Zgłoszenia błędów i pomysły są zawsze mile widziane: [CONTRIBUTING.md](CONTRIBUTING.md).

**Launcher** dla graczy (latest: 1.0.2.4) &middot; **Studio** dla twórców modów (latest: 1.0.2.5) &middot;
**[Podręcznik (wiki)](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/wiki)** &middot;
**[Discord](https://discord.gg/h54t5baNsC)** &middot; **[Kodeks postępowania](CODE_OF_CONDUCT.md)** &middot;
[docs/MOD_FORMAT.md](docs/MOD_FORMAT.md)

## Dla posiadaczy praw

Jeśli reprezentujesz Eugen Systems albo kogokolwiek, czyich praw twoim zdaniem dotyczy ten projekt, napisz na
sneadtristen6@gmail.com z tematem „Rights holder”. Czytamy każdą wiadomość i odpowiadamy w ciągu 7 dni. Jeśli poprosisz
nas o zmianę lub usunięcie czegoś twojego, zrobimy to.

## Podziękowania

R.U.S.E. 2.0 budują sneadtristen6 i Claude, z pomocą i pracą osób poniżej.

- **sneadtristen6 to umysł stojący za R.U.S.E. 2.0.** Pomysły są jego, on decyduje, czym projekt się stanie, i gra każdą
  zmianę w grze, zanim wyjdzie. **Claude**, SI firmy Anthropic, pomaga zamieniać jego pomysły w plany i pisze kod. Razem,
  od września 2026, zbudowali RUSE Depot, tryb Podboju, import modeli 3D, Map Paint, nowe mapy, edytor map, jednostki,
  RUSE Guard, sprawdzanie posiadanych kopii, Bug Watch i obie aplikacje w jedenastu językach.
- **DomesticNukes:** RUSE Guard to jego pomysł, a nazwa jest jego; spora część najtrudniejszych testów; podstawy edytora
  map; a 36 modów społeczności z naszej listy wspieranych modów jest jego.
- **Twórcy modeli jednostek z innych epok**, na licencji CC0 lub CC BY, każdy wymieniony w Studiu, w podziękowaniach modów
  i w [wydaniu jednostek z epok](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/releases/tag/era-units).
- **(Anonyme) Oozaru:** testy i wyszukiwanie błędów we wczesnych aplikacjach na jego własnej kampanii.
- Dziękujemy też wszystkim, którzy wypróbowali aplikacje, wysłali zrzuty ekranu i zgłosili błędy. Nazwy wspierających
  (najpierw Monumental Supporters, potem Above & Beyond Supporters) dodajemy tu, gdy wybiorą nazwę publiczną.

## Pytania? Zapytaj dowolną SI

Wszystko jest tu opisane prostymi słowami, więc każdy asystent SI (ChatGPT, Claude, Gemini...) może odpowiadać na tej
podstawie. Daj mu link do **[ai/START-HERE.md](ai/START-HERE.md)** albo do tej strony. Nadal nie wiesz? Otwórz
[zgłoszenie](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/issues).

## Informacje prawne

- R.U.S.E. to gra stworzona i wydana przez Eugen Systems. R.U.S.E. 2.0 to darmowy projekt fanów, nietworzony,
  niezatwierdzany ani niewspierany przez Eugen Systems, bez związku z Ubisoftem (wydawcą gry do 2015 roku) ani z Valve.
  Steam jest znakiem towarowym Valve Corporation.
- Nasze aplikacje nie zawierają plików gry i działają tylko z kopią, którą posiadasz.
- Gra online kopią z modami, zwłaszcza zbudowaną z cheatami lub narzędziami testowymi, odbywa się na twoje ryzyko.
- Warunki korzystania i prywatność: [PRIVACY.pol.md](PRIVACY.pol.md). Części innych firm i ich licencje:
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licencja

RUSE Studio i RUSE Launcher są darmowe na własnej licencji, R.U.S.E. 2.0 Apps Licence ([LICENSE](LICENSE), po
angielsku): copyright (C) 2026 sneadtristen6, wszelkie prawa zastrzeżone. Możesz pobierać i używać aplikacji oraz
tworzyć, używać i udostępniać mody, mapy i dodatki zrobione z ich pomocą; to, co tworzysz, jest twoje. Nie możesz
kopiować, ponownie wrzucać, zmieniać, rozbierać na części ani ponownie wykorzystywać aplikacji lub ich kodu, ani ich
sprzedawać, chyba że sneadtristen6 zgodzi się na to na piśmie. Dzieła innych dostarczane z aplikacjami zachowują własne
licencje. Wiążący jest angielski tekst licencji.
