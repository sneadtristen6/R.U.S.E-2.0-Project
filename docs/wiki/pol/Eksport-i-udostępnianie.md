# Eksport i udostępnianie

> **Dla:** modderów · **Potrzebujesz:** RUSE Studio i gotowego moda · **Czas:** 5 minut

## 1. Eksport

1. Otwórz menu **Mod** i wybierz **Eksportuj mod…**.
2. Wypełnij pole **Wersja** (trzy liczby, np. `1.0.0`), swoje imię i jeden wiersz o tym, co robi mod.
3. Wybierz, gdzie zapisać. Studio buduje mod raz na twojej grze, by zapisać wersję gry, na której powstał, i jego
   **odcisk palca** (krótki kod, taki sam u każdego, kto ma te same mody), potem zapisuje jeden plik:
   `<your-mod>-<version>.rdepot`.

Ten plik to wszystko, czego potrzebuje gracz: dodaje go w RUSE Launcher ([[Instalacja i gra|Instalacja-i-gra]]).

**Duże mody map:** przy mapie zmienionej w całości budowanie może liczyć kilka minut (na przykład, gdzie jednostki mogą
przejść po terenie, który otworzyłeś). Czekasz na to raz. Eksport wkłada do pliku to, co budowanie wyliczyło, więc
pierwsze budowanie u gracza jest krótsze. Plik zawiera tylko nasze własne liczby, nigdy pliku gry, i jest zablokowany
własnym plikiem gry dla tej mapy: otwiera się tylko na PC, który ma grę. Na razie tylko ruch; jeszcze nie widziane w grze.

Po zakończeniu eksportu Studio otwiera **Udostępnij swój mod** z rozmiarem pliku, jego sumą kontrolną SHA-256 i jego
wpisem na listę, gotowymi do skopiowania. Możesz to otworzyć znowu w każdej chwili z menu **Mod** (**Udostępnij swój
mod…**).

**Co trafia do środka:** README, lista autorów, licencja i folder `docs` twojego modu są pakowane razem z nim, a cała twoja nazwa użytkownika Windows jest usuwana z README. Mod za duży dla Launchera jest odrzucany, zanim cokolwiek zostanie spakowane. Jeśli eksport zastępuje plik, mówi który. Jeśli plik starszej kopii modu w bibliotece Launchera jest otwarty w innym programie, eksport i tak się kończy, mówi, że mod nie został dodany do biblioteki, i nazywa plik do zamknięcia.

## 2. Udostępnij: dodaj go do obsługiwanych modów

Zrobiłeś mod? Dodaj go do listy i zostań współtwórcą. Zakładka **Obsługiwane mody** w RUSE Launcher pokazuje mody z listy
na [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods), a gracze instalują je jednym kliknięciem (nowi
gracze dostają je w propozycji przy pierwszym uruchomieniu launchera):

1. Wgraj plik `.rdepot` (najłatwiej jako GitHub Release: twojego własnego repozytorium albo listy).
2. Otwórz pull request do [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods), który dodaje wpis twojego
   moda do `index.toml`: wklej wpis, który pokazuje Udostępnij swój mod, i wstaw link do pliku w `download`. Rozmiar
   i SHA-256 muszą być tymi, które pokazał eksport: launcher odrzuca pobranie, które się nie zgadza, więc nikt nie może
   podmienić twojego pliku na inny.
3. Albo opublikuj go w [Discussions > Mods & maps](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions) ze
   zrzutem ekranu i opisem tego, co zmienia (przeciągnij `.rdepot` do posta), a zostanie dodany do listy za ciebie.

Kod lub narzędzie testowe (darmowe jednostki, natychmiastowe budowanie...) dostaje tag `"cheat"`: launcher pokazuje go we
własnej grupie, „Narzędzia testowe offline (opcjonalne)”, i nigdy go nie zaznacza ani nie pobiera, chyba że zrobi to
gracz. Nowa wersja to nowy plik z nowym numerem wersji: opublikowany plik nigdy się nie zmienia.

Dokładny format wpisu:
[MOD_FORMAT.md, sekcja 15](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/docs/MOD_FORMAT.md#15-the-mod-index-supported-mods).

## Edytuj zainstalowany mod

W menu moda w Studio **Edytuj zainstalowany mod…** wymienia każdy mod, który ma Launcher (z polem wyszukiwania). Twój
własny otwiera swój projekt. Cudzy staje się twoją kopią z własną nazwą (nie może wziąć nazwy oryginału): twoje zmiany
trafiają do niej, a aktualizacja oryginału nigdy ich nie wymaże.

## Pokaż folder moda albo usuń moda

W menu moda w Studio **Pokaż folder tego moda** otwiera folder moda, którego edytujesz, a **Usuń moda…** wymienia twoje mody i zmiany map: **Usuń** wysyła jeden do Kosza (możesz go stamtąd odzyskać), a jeśli to zaznaczysz, także jego kopię w Launcherze. Folder otwarty z innego miejsca jest tylko zdejmowany z listy. **Ustawienia → Gdzie są twoje pliki** pokazują, gdzie wszystko jest trzymane ([[Foldery i pliki modów|Foldery-i-pliki-modów]]). W RUSE Launcher **Usuń** też wysyła moda z biblioteki do Kosza, a **Pokaż w folderze** otwiera jego folder.

## Co może zawierać mod

W niektórych przypadkach dane gry mogą zostać zmienione, ale dotyczy to twojej kopii gry: mod zmienia dane (liczby,
teksty, mapy, modele, tekstury) kopii z modami, którą budują aplikacje, a niektóre mody zmieniają tam własne skrypty
gry, jak skrypty misji, które zapisuje Studio. Te skrypty działają wewnątrz gry i mogą robić wszystko, co ona może, więc
instaluj je tylko od autorów, którym ufasz
([SECURITY.md](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/SECURITY.md)). Programy (`.exe`, `.dll`,
skrypty uruchamiane na PC) są odrzucane przez obie aplikacje.

## Dobre praktyki

- Zachowaj folder swojego moda: `.rdepot` jest dla graczy, a folder to to, co edytuje Studio.
- Napisz w poście, jakich innych modów twój potrzebuje albo z którymi się gryzie.
- Podziękuj ludziom, na których pracy budujesz.

## Gdy Testuj w grze się zatrzyma

- **„Test zatrzymał się na … błędzie/błędach w Twoich modach”:** każdy błąd jest na liście, z przyciskiem, który go naprawia, jeśli taki jest. Napraw go tam i przetestuj jeszcze raz.
- **R.U.S.E. wciąż działa po ostatnim teście:** zamknij grę i przetestuj jeszcze raz. Jeśli jej nie widać, znajdzie ją **Rozwiązywanie problemów**.
- **Gra sama się zamyka:** cofnij ostatnią zmianę i przetestuj jeszcze raz, żeby sprawdzić, czy to ona.
- **Kod błędu, na przykład `BLD-218`, albo coś innego:** [[Kody błędów|Error-Codes]] i [[Gdy coś pójdzie nie tak|Gdy-coś-pójdzie-nie-tak]].

---

[[Podręcznik polowy|Podręcznik-polowy]] · [[English|Export-and-Share]]
