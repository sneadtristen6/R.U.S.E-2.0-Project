# Tworzenie misji

> **Dla:** modderów · **Potrzebujesz:** RUSE Studio 0.9.8.4 lub nowszego · **Czas:** 20 minut za pierwszym razem

Nowa **Operacja** lub nowy **rozdział kampanii**, który zrobisz w Studio, może grać własną misję: swoje strony, swoje
cele, to, co dzieje się kiedy (zdarzenia), i własne ruchy kamery. Wszystko jest po stronie **Scenariusz** ekranu mapy.

## 1. Zrób mapę

1. Zakładka **Mapy**: wybierz na liście Operację lub rozdział kampanii i kliknij **Duplikuj mapę**.
2. **Którą skopiować:** Operację lub rozdział. **Zacznij od:** mapa taka, jaka jest, albo **Pusty teren** (płaski teren,
   nic na nim: zaczyna z własną misją, bo skopiowana misja potrzebuje własnych elementów mapy).
3. Nadaj jej nazwę. Kopia gra misję, którą kopiuje, dopóki nie dasz jej własnej.

## 2. Przełącz na Scenariusz

Na początku paska ekranu mapy wybierz **Scenariusz** (obok **Mapa**). Własne elementy mapy (teren, budynki, drogi) są
wyblakłe i nie da się ich chwycić przypadkiem; przełącz z powrotem na **Mapa**, by je zmienić.

## 3. Daj jej misję

Kliknij **Misja**, potem **Nadaj jej własną misję**. Na start dostaje **Strony** skopiowanej misji (misja zachowuje tyle
ludzkich stron, ile ma ta, którą kopiuje).
- **Limit czasu** (w minutach, 0 to brak) i to, co się dzieje, gdy się skończy (porażka, zwycięstwo lub nic).
- **Jak się wygrywa:** wszystkie cele główne spełnione albo tylko przez zwycięstwo ze zdarzenia.
- **Strony:** nacja każdej strony, poziom trudności, pieniądze i to, czy gra nią komputer.
- **Otwierający ruch kamery:** ruch kamery odtwarzany podczas wczytywania misji.

## 4. Miejsca, jednostki i grupy

- **Dodaj punkt lub strefę:** nazwane punkty oraz okrągłe lub kwadratowe strefy, których używają cele i zdarzenia.
- **Dodaj jednostkę:** jednostki postawione na starcie. Nadaj im nazwę w polu **Grupa**, by wydawać im rozkazy
  w zdarzeniach albo zrobić z ich zniszczenia cel.
- **Dodaj start kwatery głównej:** gdzie startuje kwatera główna gracza (na pustej mapie stawiasz każdą; Testuj w grze
  czeka, aż to zrobisz).

## 5. Cele

**Cele > Dodaj cel.** Każdy cel jest **główny** (liczy się do zwycięstwa) albo **dodatkowy**, ma swój tekst (po
angielsku; pozostałe dziewięć języków pod *Inne języki*, puste pokazują angielski) i sposób spełnienia:
- jednostka gracza dociera do **strefy** (ciężarówki i budynki się nie liczą);
- **grupa** zostaje zniszczona;
- minął **czas**;
- spełnia go **zdarzenie**.
Cel pokazuje się na starcie albo wtedy, gdy pokaże go zdarzenie.

## 6. Zdarzenia: Kiedy → Zrób

**Zdarzenia > Dodaj zdarzenie.** **Kiedy:** na starcie, po pewnym czasie (z powtarzaniem, jeśli chcesz), gdy jednostki
strony wejdą do strefy, gdy grupa zostanie zniszczona albo gdy cel zostanie spełniony. **Potem po kolei** jego kroki:
komunikat, sprowadzenie jednostek, ruch grupy przez punkty, atak na inną grupę, utrzymanie strefy, uderzenie artylerii,
nalot bombowy, spadochroniarze, ruch kamery, pieniądze dla strony, pokazanie lub spełnienie celu, zwycięstwo, porażka,
czekanie albo przekazanie strony komputerowi.

## 7. Ruchy kamery

**Ruchy kamery > Dodaj ruch kamery**, potem klikaj punkty na mapie (pole wysokości ustawia, jak wysoko), a także miejsce,
na które kamera cały czas patrzy (**Patrz na...**). **Odtwórz tutaj**, by sprawdzić go w widoku. Użyj go jako otwarcia
misji albo w zdarzeniu.

## 8. Przetestuj

Pole pod panelami (**Przed Testuj w grze**) wymienia wszystko, na czym budowanie by się zatrzymało. Potem **Testuj w
grze**: twoja misja ma własny wpis w menu.

## Co było widziane w grze

Widziane: własny ruch kamery misji przy jej otwarciu, panel celów, cele przez strefę, przez zniszczenie grupy i po czasie,
sprowadzone jednostki, ruchy, ataki, utrzymanie strefy, uderzenie artylerii, nalot bombowy, powtarzane zdarzenia,
przekazane pieniądze, strona przekazana komputerowi, zwycięstwo w Operacji i w rozdziale. Jeszcze nie testowane:
spadochroniarze, ruch kamery uruchomiony przez zdarzenie, zdarzenia na strefie lub przy zniszczeniu grupy, cel spełniony
przez zdarzenie, więcej niż jedna ludzka strona.

**Pusty teren wciąż ma błędy:** używasz go na własną odpowiedzialność, i napisz nam, co znajdziesz.

## Gdy Testuj w grze się zatrzyma

- **„Test zatrzymał się na … błędzie/błędach w Twoich modach”:** każdy błąd jest na liście, z przyciskiem, który go naprawia, jeśli taki jest. Napraw go tam i przetestuj jeszcze raz.
- **R.U.S.E. wciąż działa po ostatnim teście:** zamknij grę i przetestuj jeszcze raz. Jeśli jej nie widać, znajdzie ją **Rozwiązywanie problemów**.
- **Gra sama się zamyka:** cofnij ostatnią zmianę i przetestuj jeszcze raz, żeby sprawdzić, czy to ona.
- **Kod błędu, na przykład `BLD-218`, albo coś innego:** [[Kody błędów|Error-Codes]] i [[Gdy coś pójdzie nie tak|Gdy-coś-pójdzie-nie-tak]].

**Dalej:** [[Edycja scenariusza|Edycja-scenariusza]] · [[Eksport i udostępnianie|Eksport-i-udostępnianie]]

---

[[Podręcznik polowy|Podręcznik-polowy]] · [[English|Make-a-Mission]]
