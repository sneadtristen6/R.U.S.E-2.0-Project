# Zmiana oddziału

> **Dla:** modderów · **Potrzebujesz:** RUSE Studio, moda i Blendera (za darmo), żeby zmieniać żołnierzy w Blenderze ·
> **Czas:** kilka minut

Spraw, by amerykańscy GI wyglądali jak marines, daj jednemu żołnierzowi własny wygląd albo daj oddziałowi więcej lub
mniej żołnierzy. Strona oddziału zaczyna się od jego żołnierzy: na górze karta oddziału, pod nią wiersz dla każdego
żołnierza.

## 1. Własny oddział

W karcie **Jednostki** wybierz oddział (na przykład amerykański oddział strzelców). Jego karta mówi, z czego się składa:
„5 żołnierzy: 4 strzelców z karabinami, 1 żołnierz z bazooką z bazooką”. Oddziałów z gry się nie zmienia: kliknij na
karcie **Nowa jednostka z tej…**, nadaj oddziałowi nazwę i kliknij **Utwórz**. Jego strona otworzy się na jego karcie.

## 2. Cały oddział w Blenderze

1. Kliknij na karcie **Otwórz w Blenderze**. Blender otworzy się ze wszystkimi żołnierzami oddziału obok siebie.
   Nie masz jeszcze Blendera? **Pobierz Blendera (za darmo)** go instaluje; **Wybierz Blendera…** pokazuje Studiu, gdzie
   jest.
   Tylko część? Kliknij **Co trafia do Blendera** obok przycisku i odznacz to, co ma zostać bez zmian; **Przenieś moje zmiany** zostawi to wtedy takie, jakie było. Na początku wszystko jest zaznaczone.
2. Zmień, którego chcesz: kształt, kolory, wyposażenie. Każdy żołnierz ma własną kopię swoich obrazków: malując jednego,
   zmieniasz tylko jego.
3. Własny hełm, plecak albo bazooka na jednym żołnierzu: wczytaj je przez **File > Import**, załóż na niego, kliknij je,
   **Shift+klik** na jego kości, potem **Ctrl+P > With Automatic Weights**.
4. Kliknij **Wyślij do R.U.S.E. Studio** u góry Blendera.
5. W Studiu duży przycisk mówi teraz **Przenieś moje zmiany**: kliknij go. Każdy żołnierz dostaje tylko to, co zrobiono z
   nim, a karta mówi, kto się zmienił, a kto nie.
6. Kliknij **Testuj w grze**, żeby ich zobaczyć.

W Blenderze każdy żołnierz jest osobną figurą: pomaluj jednego strzelca, a zmieni się tylko on.

## 3. Jeden żołnierz

Pod **Każdy żołnierz** każdy żołnierz ma wiersz: jego obrazek, numer i to, kim jest („Żołnierz 3: Strzelec”), oraz to, z
czego strzela.

- **Importuj model…** daje mu model z pliku zrobionego w Blenderze na kościach żołnierza z gry albo model z własnymi
  kośćmi (koń z jeźdźcem). Pozostali zachowują swój.
- **Wróć do wyglądu z gry** przywraca wygląd z gry tylko jemu; pozostali żołnierze zachowują swój.
- **Usuń** zabiera go z oddziału, gdy to potwierdzisz: żołnierze za nim przesuwają się o jedno miejsce, a jego własny
  wygląd zostaje przy twoich plikach Blendera.

## 4. Więcej lub mniej żołnierzy

Na karcie, pod dużym przyciskiem:

- **+1 żołnierz** od razu dodaje strzelca, bez Blendera. Staje przed żołnierzem z bazooką i wygląda jak większość twoich
  strzelców.
- **−1 żołnierz** od razu zabiera ostatniego strzelca. Żołnierz z bazooką zostaje ostatni.
- **Dodaj żołnierza** pozwala wybrać, kto dołącza: **Kopia żołnierza z tego oddziału**, **Żołnierz z innej jednostki**
  albo **Plik modelu…**. Blender otworzy się tylko z nim: zmień go albo nie, kliknij **Wyślij do R.U.S.E. Studio**, potem
  w Studiu **Przenieś moje zmiany**, a on dołączy przed żołnierzem z bazooką.

Oddział ma na razie od 2 do 8 żołnierzy i zachowuje jednego żołnierza na każdą bazookę, miotacz ognia albo ładunek, które
niosą jego ostatni ludzie. Te przyciski mają tylko oddziały, które tworzysz: oddziały z gry zachowują swoich żołnierzy.

## Dobrze wiedzieć

- **Więcej opcji**, pod żołnierzami, mówi, gdzie twój mod trzyma model każdego żołnierza i twoje pliki Blendera;
  **Pokaż w folderze** otwiera folder.
- Zamknąłeś Blendera, zanim przeniosłeś zmiany? **Przenieś moje zmiany** i tak bierze to, co wysłałeś ostatnio. Każde
  zaznaczenie i każdy komunikat dużego przycisku: [[Otwórz w Blenderze|Otwórz-w-Blenderze]].
- Mundur oddziału jest w **Wygląd i ruch**, obok wartości: **Własny mundur** daje oddziałowi własny mundur, który
  **Otwórz w Blenderze** na karcie maluje wszystkim żołnierzom naraz, gdy w **Co trafia do Blendera** zaznaczone jest tylko **Jego malowanie**. Oddział nosi albo twoje modele, albo mundur.
- Jeszcze niewypróbowane w grze: oddział z 8 albo z 2 żołnierzami.

Więcej o modelach, kościach i animacjach: [[Importowanie modelu|Importowanie-modelu]], [[Modele i kości|Modele-i-kości]]
i [[Animacje jednostek|Animacje-jednostek]].

## Gdy Testuj w grze się zatrzyma

- **„Test zatrzymał się na … błędzie/błędach w Twoich modach”:** każdy błąd jest na liście, z przyciskiem, który go naprawia, jeśli taki jest. Napraw go tam i przetestuj jeszcze raz.
- **R.U.S.E. wciąż działa po ostatnim teście:** zamknij grę i przetestuj jeszcze raz. Jeśli jej nie widać, znajdzie ją **Rozwiązywanie problemów**.
- **Gra sama się zamyka:** cofnij ostatnią zmianę i przetestuj jeszcze raz, żeby sprawdzić, czy to ona.
- **Kod błędu, na przykład `BLD-218`, albo coś innego:** [[Kody błędów|Error-Codes]] i [[Gdy coś pójdzie nie tak|Gdy-coś-pójdzie-nie-tak]].

**Dalej:** [[Eksport i udostępnianie|Eksport-i-udostępnianie]]

---

[[Podręcznik polowy|Podręcznik-polowy]] · [[English|Change-a-Squad]]
