# Osłona i ruch

> **Dla:** modderów · **Potrzebujesz:** RUSE Studio 0.7.2 i moda · **Sprawdzone w grze:** piechota na namalowanej osłonie
> jest ukryta; jednostki planują trasę wokół zablokowanego terenu

O tym, jak gra się na mapie, decydują dwie niewidoczne warstwy: **osłona** (gdzie jednostki się ukrywają) i **ruch**
(gdzie jednostki mogą wejść).

## Osłona: zrób miasto lub las, w którym jednostki się ukrywają

1. Na pasku kliknij **Osłona i ruch** (jego zakładka **Osłona**). Mapa robi się zielona tam, gdzie jednostki są dziś ukryte (lasy i miasta mapy).
2. Wybierz narzędzie:
   - **Osłona** maluje teren do ukrycia (przeciągnij);
   - **Odsłoń** go zabiera (przeciągnij): teren, po którym przeszło, jest w białe paski, nawet tam, gdzie nie było
     osłony do zabrania;
   - **Miasto** kładzie osłonę wokół każdego budynku miasta, które klikniesz. Najpierw wskaż miasto: na każdym
     budynku, który obejmie, pojawia się pierścień, a obok kursora ich liczba. **Rozmiar** ustala, jak daleko wokół
     każdego budynku.
3. Po każdym pociągnięciu wiersz obok kursora mówi, co zmieniło się dla jednostek („Usunięto osłonę z 12 000 m²”
   albo „Nie ma tu osłony do usunięcia”).
4. Zaznacz **Osłona** u góry mapy, by zieleń była widoczna, gdy używasz innych narzędzi.

> [!NOTE]
> Postawione budynki i drzewa same nie ukrywają jednostek. Po postawieniu miasta kliknij je narzędziem **Miasto**.

## Ruch: zamknij teren dla jednostek

1. Zaznacz **Gdzie idą jednostki** u góry mapy:
   - **czerwony**: żadna jednostka tam nie wejdzie (woda, klify, poza mapą);
   - **żółty**: tylko piechota (lasy);
   - **fioletowy**: tylko pojazdy.
2. Na pasku kliknij **Osłona i ruch**, potem zakładkę **Ruch**, i przeciągnij:
   - **Blokuj**: żadna jednostka nie przejdzie (mur, pole minowe, klif, który zrobiono);
   - **Blokuj piechotę**: pojazdy wciąż przejeżdżają;
   - **Blokuj pojazdy**: piechota wciąż przechodzi, jak w lesie;
   - **Otwórz**, **Otwórz dla piechoty**, **Otwórz dla pojazdów**: wpuszczają jednostki na teren, z którego mapa je
     trzyma z dala (odwrotność Blokuj).
3. Teren, po którym przeszło pociągnięcie Blokuj lub Otwórz, jest w paski: niebieskie tam, gdzie jednostki mogą
   wejść, czerwone, żółte lub fioletowe tam, gdzie jest zamknięty. Obok kursora każde pociągnięcie mówi, ile zamknęło
   lub otworzyło, albo że nic się tam nie zmieniło.

Jednostki planują trasę wokół zablokowanego terenu. Budynki, które stawiasz, też blokują jednostki (zobacz
[[Rozmieszczanie budynków i drzew|Rozmieszczanie-budynków-i-drzew]]).

## Gdy Testuj w grze się zatrzyma

- **„Test zatrzymał się na … błędzie/błędach w Twoich modach”:** każdy błąd jest na liście, z przyciskiem, który go naprawia, jeśli taki jest. Napraw go tam i przetestuj jeszcze raz.
- **R.U.S.E. wciąż działa po ostatnim teście:** zamknij grę i przetestuj jeszcze raz. Jeśli jej nie widać, znajdzie ją **Rozwiązywanie problemów**.
- **Gra sama się zamyka:** cofnij ostatnią zmianę i przetestuj jeszcze raz, żeby sprawdzić, czy to ona.
- **Kod błędu, na przykład `BLD-218`, albo coś innego:** [[Kody błędów|Error-Codes]] i [[Gdy coś pójdzie nie tak|Gdy-coś-pójdzie-nie-tak]].

**Dalej:** [[Rysowanie dróg|Rysowanie-dróg]]

---

[[Podręcznik polowy|Podręcznik-polowy]] · [[English|Cover-and-Movement]]
