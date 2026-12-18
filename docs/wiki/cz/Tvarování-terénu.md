# Tvarování terénu

> **Pro:** moddery · **Potřebujete:** RUSE Studio 0.7.2 a mod · **Ověřeno ve hře:** jednotky jezdí po upraveném
> terénu a přijímají tam rozkazy

## Otevření mapy

1. Záložka **Mapy**, vlevo vyberte mapu (tlačítko **«** seznam sbalí a uvolní víc místa).
2. Rozhlédněte se: tažením otáčíte, tažením pravým tlačítkem posouváte, kolečkem přibližujete (klávesy:
   [[Klávesy zobrazení mapy|Klávesy-zobrazení-mapy]]).
3. Na liště dole klikněte na **Terén a voda**. Její nástroje se otevřou nad lištou, nejdřív záložka **Terén**.

## Nástroje

| Nástroj | K čemu | Jak |
|---|---|---|
| **Kopec** | kulatý kopec | jedno kliknutí |
| **Zvýšit** / **Snížit** | navýšení nebo odkopání, kousek po kousku | tažení |
| **Kráter** | kráter s okrajem | jedno kliknutí |
| **Plošina** | kopec s plochým vrcholem | jedno kliknutí |
| **Zarovnat** | stažení nerovností k jedné výšce | tažení |
| **Srovnat** | malování rovného terénu ve výšce, kde začnete | tažení |
| **Vyhladit** | změkčení ostrých hran | tažení |
| **Rampa** | rovnoměrný svah, třeba nahoru na plošinu | klikněte, kde začíná, pak kde končí |

**Velikost** a **Síla** jsou posuvníky vpravo (klávesy **[ ]** a **- =**).

## Voda

Klikněte na záložku **Voda** (v **Terén a voda**):

- **Voda** zaplaví terén pod určitou hladinou: výškou, kde začnete táhnout, plus Síla. Táhněte s ní podél údolí pro
  řeku, nebo do prohlubně pro jezero.
- **Vysušit** vrátí vodu na základní hladinu mapy: řeky a jezera tam vyschnou.

## Malování terénu texturou (Studio 0.9.8.5)

**Pořád obsahuje chyby, používejte na vlastní uvážení.** Na liště dole klikněte na **Malování mapy**, pak na
**Textura**. Vyberte, odkud textura pochází, klikněte na jednu a táhněte po terénu:

- **Textury ze hry:** textury terénu vlastních map hry (tráva, pole, písek, sníh, skála, silnice...), podle
  skupin, s hledáním. Čtou se z vaší hry; nic z nich nejde do vašeho modu.
- **Z mapy:** vyberte mapu, klikněte na místo na ní: čtverec 320 m jejího terénu se stane vaší texturou.
- **Vaše obrázky:** **Přidat obrázek…** uloží váš vlastní obrázek do vašeho modu (`files/ground`).
- **Online (zdarma):** textury Poly Haven a ambientCG (CC0) a americké letecké snímky (volné dílo). Kliknutí stáhne
  ten jeden obrázek do vašeho modu, i s uvedením autora. Zatím nevyzkoušeno.
- **Tato mapa:** zkopíruje vlastní terén této mapy z místa, které vyberete.

**Velikost** ji položí větší nebo menší (od čtvrtiny do 16násobku). S texturou ze hry položí **Detail ze hry zblízka**
přes to, co malujete, i vlastní dekály hry s touto texturou. Ve hře zatím neviděno.

## Zpět a začít znovu

**Zpět** (nebo **Ctrl+Z**) vrátí poslední tah; **Začít znovu** vrátí všechny tahy na této mapě.

## Podívejte se ve hře

**Vyzkoušet ve hře**, pak v hlavní nabídce hry klikněte na **BITVY** a vyberte tu mapu. Zpráva dole ve Studiu
řekne kterou.

> [!TIP]
> Strmé útesy vypadají zubatě: terén hry je síť trojúhelníků a ostrá hrana padne mezi ně. Široké, měkké tvary
> vypadají nejlépe.

## Když se Vyzkoušet ve hře zastaví

- **„Test se zastavil na … chybě/chybách ve vašich modech“:** každá chyba je v seznamu, s tlačítkem, které ji opraví, pokud takové je. Opravte ji tam a vyzkoušejte to znovu.
- **R.U.S.E. ještě běží z posledního testu:** zavřete hru a vyzkoušejte to znovu. Když ji nevidíte, najde ji **Řešení potíží**.
- **Hra se sama zavře:** vraťte poslední změnu a vyzkoušejte to znovu, abyste viděli, jestli to byla ona.
- **Kód chyby, například `BLD-218`, nebo něco jiného:** [[Chybové kódy|Error-Codes]] a [[Když se něco pokazí|Když-se-něco-pokazí]].

**Další:** [[Krytí a pohyb|Krytí-a-pohyb]]

---

[[Polní příručka|Polní-příručka]] · [[English|Shape-the-Ground]]

Pokud voda, útes nebo blokace pro všechny jednotky skončí na vlastním výchozím bodě mapy (velitelství hráče), sestavení varuje a pokračuje: hra by to velitelství postavila tam, kde najde místo. Přesuňte velitelství toho hráče, nebo tam terén uvolněte.
