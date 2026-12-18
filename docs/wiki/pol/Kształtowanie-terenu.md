# Kształtowanie terenu

> **Dla:** modderów · **Potrzebujesz:** RUSE Studio 0.7.2 i moda · **Sprawdzone w grze:** jednostki jeżdżą po zmienionym
> terenie i przyjmują tam rozkazy

## Otwórz mapę

1. Zakładka **Mapy**, wybierz mapę po lewej (przycisk **«** zwija listę, by zrobić więcej miejsca).
2. Rozejrzyj się: przeciągnij, by obrócić, przeciągnij prawym, by przesunąć, kółko, by przybliżyć (klawisze:
   [[Klawisze widoku mapy|Klawisze-widoku-mapy]]).
3. Na pasku na dole kliknij **Teren i woda**. Jego narzędzia otwierają się nad paskiem, najpierw zakładka **Teren**.

## Narzędzia

| Narzędzie | Do czego | Jak |
|---|---|---|
| **Wzgórze** | okrągłe wzgórze | jedno kliknięcie |
| **Podnieś** / **Obniż** | nadsypywanie lub ścinanie, po trochu | przeciągnij |
| **Krater** | krater z wałem | jedno kliknięcie |
| **Płaskowyż** | wzgórze z płaskim szczytem | jedno kliknięcie |
| **Wyrównaj** | ściąganie nierówności do jednej wysokości | przeciągnij |
| **Poziomuj** | malowanie płaskiego terenu na wysokości, od której zaczynasz | przeciągnij |
| **Wygładź** | łagodzenie ostrych krawędzi | przeciągnij |
| **Rampa** | równe zbocze, na przykład w górę na płaskowyż | kliknij, gdzie się zaczyna, potem gdzie się kończy |

**Rozmiar** i **Siła** to suwaki po prawej (klawisze **[ ]** i **- =**).

## Woda

Kliknij zakładkę **Woda** (w **Teren i woda**):

- **Woda** zalewa teren poniżej poziomu: wysokości, od której zaczynasz przeciągać, plus Siła. Przeciągnij ją wzdłuż
  doliny, by zrobić rzekę, albo do zagłębienia, by zrobić jezioro.
- **Osusz** sprowadza wodę z powrotem do podstawowego poziomu mapy: rzeki i jeziora w tym miejscu wysychają.

## Pomaluj teren teksturą (Studio 0.9.8.5)

**Wciąż z błędami, używasz na własną odpowiedzialność.** Na pasku na dole kliknij **Malowanie mapy**, potem
**Tekstura**. Wybierz, skąd pochodzi tekstura, kliknij jedną i przeciągnij po terenie:

- **Tekstury z gry:** tekstury terenu własnych map gry (trawa, pola, piasek, śnieg, skała, drogi...), według grup,
  z wyszukiwaniem. Są czytane z twojej gry; nic z nich nie trafia do twojego moda.
- **Z mapy:** wybierz mapę, kliknij na niej miejsce: kwadrat jej terenu o boku 320 m staje się twoją teksturą.
- **Twoje obrazy:** **Dodaj obraz…** zachowuje twój własny obraz w twoim modzie (`files/ground`).
- **Online (darmowe):** tekstury Poly Haven i ambientCG (CC0) oraz amerykańskie zdjęcia lotnicze (domena publiczna).
  Kliknięcie pobiera ten jeden obraz do twojego moda, z podziękowaniem dla autora. Jeszcze nie wypróbowane.
- **Ta mapa:** kopiuje własny teren tej mapy z wybranego miejsca.

**Rozmiar** kładzie ją większą lub mniejszą (od jednej czwartej do 16 razy). Z teksturą z gry **Detale z gry z
bliska** kładzie też na to, co malujesz, własne naklejki gry z tą teksturą. Jeszcze nie widziane w grze.

## Cofnij i zacznij od nowa

**Cofnij** (albo **Ctrl+Z**) zabiera ostatnie pociągnięcie; **Zacznij od nowa** zabiera wszystkie pociągnięcia na
tej mapie.

## Zobacz to w grze

**Testuj w grze**, potem w menu głównym gry kliknij **BITWY** i wybierz tę mapę. Komunikat na dole Studio mówi, którą.

> [!TIP]
> Strome klify wyglądają na poszarpane: teren gry to siatka trójkątów, a ostra krawędź wypada między nimi. Szerokie,
> łagodne kształty wyglądają najlepiej.

## Gdy Testuj w grze się zatrzyma

- **„Test zatrzymał się na … błędzie/błędach w Twoich modach”:** każdy błąd jest na liście, z przyciskiem, który go naprawia, jeśli taki jest. Napraw go tam i przetestuj jeszcze raz.
- **R.U.S.E. wciąż działa po ostatnim teście:** zamknij grę i przetestuj jeszcze raz. Jeśli jej nie widać, znajdzie ją **Rozwiązywanie problemów**.
- **Gra sama się zamyka:** cofnij ostatnią zmianę i przetestuj jeszcze raz, żeby sprawdzić, czy to ona.
- **Kod błędu, na przykład `BLD-218`, albo coś innego:** [[Kody błędów|Error-Codes]] i [[Gdy coś pójdzie nie tak|Gdy-coś-pójdzie-nie-tak]].

**Dalej:** [[Osłona i ruch|Osłona-i-ruch]]

---

[[Podręcznik polowy|Podręcznik-polowy]] · [[English|Shape-the-Ground]]

Jeśli woda, klif albo blokada dla wszystkich jednostek znajdzie się na własnym punkcie startowym mapy (HQ gracza), budowanie ostrzega i idzie dalej: gra zbudowałaby to HQ tam, gdzie znajdzie miejsce. Przenieś HQ tego gracza albo odblokuj tam teren.
