# Jak czytać kod z okna Sprawdzenie trybu wieloosobowego

> **Dla:** graczy · **Potrzebujesz:** dwóch kodów gry, które nie są takie same · **Czas:** 5 minut

Nigdy nie musisz czytać kodu samodzielnie. Wklej kod znajomego w oknie **Sprawdzenie trybu wieloosobowego**, kliknij **Porównaj**, a odpowiedź powie, co się różni. Ta strona jest dla tych, którzy chcą to zobaczyć na własne oczy.

To kod gry z dwoma modami, R.U.S.E. Reforged 1.1.0 i Pinnacle Map Pack 1.0.0, zrobiony w Launcherze 1.0.2.5:

```
RUSE2:0C0QGW2P58HKWCHABQBYFSPV08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000ZZ6CNGK4
```

Tu jeszcze raz, z odstępem między częściami:

```
RUSE2: 0C 0QGW2P 58HKWCHABQBYFSPV 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z Z6CNGK4
```

## Części, od lewej do prawej

| Część | Tutaj | Co oznacza |
|---|---|---|
| 1. Początek | `RUSE2:` | To jest kod gry R.U.S.E. |
| 2. Forma, 2 znaki | `0C` | Jak kod jest zapisany. `0C` to forma Launchera 1.0.2.5. Kody Launchera 1.0.2.4 zaczynają się od `08`, `09`, `0A` albo `0B` i nie da się ich porównać z twoim. |
| 3. Wersja gry, 6 znaków | `0QGW2P` | Wersja R.U.S.E. zainstalowana przez Steam, tutaj 24670294. |
| 4. Odcisk, 16 znaków | `58HKWCHABQBYFSPV` | Kontrola zrobiona z każdego pliku twojej zmodowanej gry, który decyduje o rozgrywce. **Tylko ta część decyduje, czy macie tę samą grę.** |
| 5. Mody | `0887…2000` | Ile jest modów, a potem nazwa i wersja każdego, w kolejności twojego zestawu. |
| 6. Wersja wybrana w Steamie | tuż przed końcem | Zwykle „public”, ta, którą dostają wszyscy. |
| 7. Koniec, ostatnie 7 znaków | `Z6CNGK4` | Wychwytuje literówki i ucięte kody. |

Kod jest ciasno upakowany, więc części 5 i 6 nie da się czytać litera po literze: nazwy moda nie ma tam jako słowa, a jeden znak może należeć do dwóch części. Części od 1 do 4 są zawsze w tym samym miejscu, więc te można porównać wzrokiem.

## Dwa kody obok siebie

Połóż jeden kod pod drugim i patrz od lewej:

| Co się różni | Co to znaczy | Co mówi Porównaj |
|---|---|---|
| Nic w odcisku | Ta sama gra, nawet jeśli część z modami się różni, bo macie mody w innej kolejności. | „Ta sama gra: możecie grać razem.” |
| 2 znaki formy | Jedno z was ma starszy Launcher. | „Ten kod dołączenia został utworzony przez starszą wersję aplikacji: znajomy musi zaktualizować aplikację, raz nacisnąć Graj i wysłać ci nowy kod.” |
| 6 znaków wersji | Macie różne wersje R.U.S.E. | „Masz wersję 24670294 (public) R.U.S.E., a znajomy ma wersję 24687178 (compat-5). Potrzebujecie tej samej. W Steam: kliknij prawym przyciskiem R.U.S.E., potem Właściwości, Wersje i bety gry, i wybierzcie obaj to samo.” |
| Część z modami | Inny mod albo inna wersja moda. Inna wersja zmienia tylko jeden lub dwa znaki w kawałku tego moda. | „r-u-s-e-reforged: ty masz 1.1.0, oni mają 1.0.3.” albo „Oni mają ruse-pinnacle-map-pack-v1 1.0.0; ty nie.” |
| Tylko odcisk i koniec | Te same mody i ta sama wersja gry, ale co najmniej jeden plik nie jest taki sam. | „Te same mody i wersje, ale pliki gier się różnią.” |

Na przykład ten kod różni się od tego wyżej tylko odciskiem i końcem (wymyślony, żeby to pokazać):

```
RUSE2: 0C 0QGW2P X2PT2NTMZ04AGTEJ 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z YTQTEK5
```

- **Te same mody w innej kolejności mogą być inną grą:** gdy dwa mody zmieniają to samo, wygrywa ten niżej. Najpierw ustawcie je w tej samej kolejności.
- **Odcisk nie powie, który to plik.** Jeden zmieniony plik zmienia cały odcisk. **Zapisz moją listę plików** i **Otwórz listę znajomego** podają pliki: zobacz [[Gra ze znajomymi|Gra-ze-znajomymi]].
- **Koniec zmienia się zawsze, gdy zmieni się coś przed nim**, więc sam inny koniec nic nie mówi.
- **Czego w kodzie nie ma:** twojego imienia, twojego konta Steam, folderów twojego komputera ani twoich ustawień.

---

[[Podręcznik polowy|Podręcznik-polowy]] · [[English|Read-a-Join-Code]]
