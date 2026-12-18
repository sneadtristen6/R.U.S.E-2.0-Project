# Gra ze znajomymi

> **Dla:** graczy · **Potrzebujesz:** RUSE Launcher i tych samych modów co twoi znajomi · **Zajmuje:** 5 minut

Każdy gracz potrzebuje **tych samych modów w tej samej kolejności**, inaczej gra was nie połączy.

1. Gospodarz wybiera zestaw modów i klika **Udostępnij**: kolejność ładowania zestawu zostaje skopiowana jako tekst.
2. Gospodarz wysyła ten tekst (Discord, czat...), razem z plikami modów, których komuś brakuje.
3. Każdy znajomy dodaje brakujące pliki modów, potem klika **Importuj kolejność ładowania…** i wkleja tekst: powstaje
   nowy zestaw modów z tymi samymi modami w tej samej kolejności.
4. Wszyscy naciskają **Graj**, a gospodarz przygotowuje grę jak zwykle.

## Sprawdź, czy macie tę samą grę: kody gry

**Kod gry** to krótki kod zrobiony z twojej zmodowanej kopii takiej, jaka została zbudowana: ten sam kod znaczy tę
samą grę, bo kopie mają ten sam program gry i te same pliki, które decydują o rozgrywce. Porównajcie kody przed meczem,
a będziecie wiedzieć, że się nie rozjedzie.

1. Wybierz swój zestaw modów na górze Launchera i kliknij **Sprawdzenie trybu wieloosobowego**, obok **Graj**.
2. „Ten zestaw nie ma jeszcze kodu”? Kliknij **Utwórz kod tego zestawu**. Launcher buduje zmodowaną grę zestawu bez uruchamiania jej i pokazuje kod w **Twój kod**. Za pierwszym razem może to chwilę potrwać: obracający się pierścień, czas, który upłynął, i bieżący krok pokazują, że praca trwa. Możesz zamknąć okno: budowanie trwa dalej, a kod będzie widoczny, gdy otworzysz je ponownie. Kliknij **Kopiuj** i wyślij go tym, z którymi grasz.
3. W **Kod znajomego** wklej kod znajomego w **Wklej kod znajomego** i kliknij **Porównaj**. **Odpowiedź** mówi „Ta
   sama gra: możecie grać razem.” albo „To nie ta sama gra.” z tym, co się różni.

Dobrze wiedzieć:

- Kod zmienia się, gdy zmienia się to, co decyduje o rozgrywce. Po zmianie modów utwórz go od nowa i wyślij nowy: Launcher nie pokazuje kodu dla zestawu, który nie jest zbudowany w obecnym stanie.
- Te same mody w innej kolejności dają ten sam kod, gdy tworzą te same pliki. Pliki, które zmieniają tylko wygląd albo dźwięk gry, język gry, jej instrukcje i program wysyłający raporty o awariach go nie zmieniają.
- **Wszyscy potrzebują tego samego Launchera.** Kody z Launchera 1.0.2.5 różnią się od starszych, a starszego kodu nie da się porównać: kto go ma, aktualizuje Launcher, klika **Utwórz kod tego zestawu** i wysyła nowy kod.
- Zestaw z modem z kodami albo narzędziem testowym gra w trybie wieloosobowym i kooperacji tylko z graczami, którzy
  mają ten sam kod, i opuszcza każdy inny mecz po kilku sekundach.
- **Wciąż nowe:** Przetestowaliśmy nowy system modów: możesz grać w nasze mody razem ze znajomymi. Zestaw z modem z kodami albo narzędziem testowym wypróbował dotąd tylko jeden gracz, hostując sam przeciw komputerowi, oraz 20 symulowanych meczów do czterech graczy. Mogą więc być błędy: używasz tego na własną odpowiedzialność. Daj nam znać na Discordzie lub GitHubie, jak poszło: który komunikat RUSE Guard widać było na ekranie i czy mecz trwał dalej.
- **Sprawdź każdy plik kopii** sprawdza, czy twoja zmodowana kopia jest dokładnie taka, jaka została zbudowana.
- Kod zawsze należy do samego zestawu. Po Graj z innym zestawem albo po **Testuj w grze** w Studio kliknij **Utwórz kod tego zestawu** jeszcze raz.
- Co oznaczają znaki kodu: [[Jak czytać kod z okna Sprawdzenie trybu wieloosobowego|Jak-czytać-kod-gry]].
- **Sprawdzanie RUSE Guard pod kątem znanych programów do oszukiwania** działa w prawdziwych meczach wieloosobowych i kooperacji. Jego lista jest w aplikacji: nic się dla niego nie pobiera.
- Przed **Graj** sprawdzanie modów nazywa dwa mody map, które robią mapę o tej samej nazwie.

## Gdy wasze kody się nie zgadzają albo kodu nie ma

| Co widzisz | Dlaczego | Co zrobić |
|---|---|---|
| „Ten zestaw nie ma jeszcze kodu. Jego kod powstaje razem z jego zmodowaną grą.” | Zestaw nigdy nie był budowany albo od tego czasu zmienił się mod, gra lub Launcher. | Kliknij **Utwórz kod tego zestawu**. |
| „Jeszcze brak kodu dołączenia: ostatnia próba utworzenia zmodowanej kopii zatrzymała się na błędzie, więc kopii nie ma” | Mod w zestawie ma błąd. | Naciśnij **Graj**: lista podaje ten mod. Odznacz go albo zaktualizuj, potem utwórz kod. |
| „Ten kod dołączenia został utworzony przez starszą wersję aplikacji: znajomy musi zaktualizować aplikację, raz nacisnąć Graj i wysłać ci nowy kod.” | Launcher znajomego jest starszy niż twój. | Znajomy aktualizuje, tworzy kod od nowa i go wysyła. |
| „Ten kod pochodzi z nowszego Launchera. Zaktualizuj Launcher i spróbuj ponownie.” | To twój Launcher jest starszy. | Zaktualizuj swój, potem utwórz swój kod od nowa. |
| „Ten kod jest uszkodzony albo ucięty. Poproś znajomego, żeby wysłał go jeszcze raz.” | Brakuje części kodu. | Znajomy klika **Kopiuj** i wysyła cały kod w jednej wiadomości. |
| „Masz wersję 24670294 (public) R.U.S.E., a znajomy ma wersję 24687178 (compat-5). Potrzebujecie tej samej. W Steam: kliknij prawym przyciskiem R.U.S.E., potem Właściwości, Wersje i bety gry, i wybierzcie obaj to samo.” | Steam oferuje starsze wersje R.U.S.E. i jedno z was wybrało taką. | Wybierzcie w Steamie tę samą, pozwólcie mu zaktualizować grę, potem utwórzcie oba kody od nowa. |
| „Oni mają r-u-s-e-reforged 1.1.0; ty nie.” | Jedno z was ma mod albo jego wersję, której drugie nie ma. | Użyjcie tych samych modów w tych samych wersjach, potem utwórzcie oba kody od nowa. |
| „Te same mody i wersje, ale pliki gier się różnią.” | Mody są te same, ale jakiś plik w obu grach nie. | Najpierw ustawcie mody w tej samej kolejności w obu zestawach i utwórzcie oba kody od nowa. Jeśli to nie to, oboje kliknijcie **Zapisz moją listę plików** i wyślijcie sobie ten plik. Potem kliknijcie **Otwórz listę znajomego**: odpowiedź podaje pliki i mówi, co zrobić. |
| „Niektóre pliki R.U.S.E. nie są prawidłowe” | Plik gry nie jest taki, jaki dostarczył Steam. | Kliknij **Niech Steam je przywróci**. Gdy Steam skończy, utwórz kod od nowa. |

Dalej się różnią? Wyślijcie nam obie listy plików na Discordzie lub GitHubie. Lista zawiera nazwy plików gry, każdą z liczbą kontrolną, twoje mody i twój kod, i nic o tobie ani o twoim komputerze.

---

[[Podręcznik polowy|Podręcznik-polowy]] · [[English|Play-With-Friends]]
