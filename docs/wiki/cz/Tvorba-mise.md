# Tvorba mise

> **Pro:** moddery · **Potřebujete:** RUSE Studio 0.9.8.4 nebo novější · **Trvá:** 20 minut u první mise

Nová **operace** nebo **kapitola kampaně**, kterou uděláte ve Studiu, může hrát vlastní misi: své strany, své cíle,
co se kdy stane (události) a vlastní pohyby kamery. Všechno je na straně **Scénář** obrazovky mapy.

## 1. Vytvořte mapu

1. Záložka **Mapy**: vyberte v seznamu operaci nebo kapitolu kampaně a klikněte na **Duplikovat mapu**.
2. **Kterou kopírovat:** tu operaci nebo kapitolu. **Začít z:** mapa tak, jak je, nebo **Prázdný terén** (rovná zem,
   nic na ní: začíná s vlastní misí, protože kopírovaná mise potřebuje vlastní věci mapy).
3. Dejte jí název. Kopie hraje misi, kterou kopíruje, dokud jí nedáte vlastní.

## 2. Přepněte na Scénář

Na začátku lišty obrazovky mapy vyberte **Scénář** (vedle **Mapa**). Vlastní věci mapy (terén, budovy, silnice) se
zobrazí vybledle a nedají se omylem chytit; chcete-li je změnit, přepněte zpět na **Mapa**.

## 3. Dejte jí misi

Klikněte na **Mise**, pak na **Dát jí vlastní misi**. Začne se **Stranami** kopírované mise (mise si ponechá tolik
lidských stran, kolik jich má ta, kterou kopíruje).
- **Časový limit** (minuty, 0 pro žádný) a co se stane, když vyprší (porážka, vítězství nebo nic).
- **Jak se vyhrává:** splněním všech hlavních cílů, nebo jen vítězstvím z události.
- **Strany:** národ každé strany, obtížnost, peníze a zda ji hraje počítač.
- **Úvodní pohyb kamery:** pohyb kamery přehraný při načítání mise.

## 4. Místa, jednotky a skupiny

- **Přidat bod nebo zónu:** pojmenované body a kruhové nebo obdélníkové zóny, které používají cíle a události.
- **Přidat jednotku:** jednotky umístěné na začátku. Dejte jim název v poli **Skupina**, abyste jim mohli dávat rozkazy
  v událostech nebo udělat z jejich zničení cíl.
- **Přidat start velitelství:** kde začíná velitelství hráče (na prázdné mapě umístíte každé; Vyzkoušet ve hře čeká,
  dokud to neuděláte).

## 5. Cíle

**Cíle > Přidat cíl.** Každý cíl je **hlavní** (počítá se do vítězství) nebo **bonusový**, se svým textem (anglicky;
dalších devět jazyků je pod *Další jazyky*, prázdné ukazují angličtinu) a se způsobem, jak se splní:
- jednotka hráče dorazí do **zóny** (nákladní auta a budovy se nepočítají);
- **skupina** je zničena;
- uplyne **čas**;
- splní ho **událost**.
Cíl se ukáže na začátku, nebo když ho ukáže událost.

## 6. Události: Kdy → Co dělat

**Události > Přidat událost.** **Kdy:** na začátku, po uplynutí času (klidně opakovaně), když jednotky strany vstoupí
do zóny, když je skupina zničena, nebo když je cíl splněn. **Pak** její kroky, postupně: zpráva, přivést jednotky,
přesunout skupinu po bodech, zaútočit na jinou skupinu, držet zónu, dělostřelecký úder, bombardovací nálet,
výsadkáři, pohyb kamery, dát straně peníze, ukázat nebo splnit cíl, vítězství, porážka, čekat, nebo předat stranu
počítači.

## 7. Pohyby kamery

**Pohyby kamery > Přidat pohyb kamery**, pak klikejte na body na mapě (pole výšky nastavuje, jak vysoko) a na místo,
ke kterému je kamera stále natočená (**Dívat se na...**). **Přehrát zde** ho zkontroluje v pohledu. Použijte ho jako úvod mise, nebo v události.

## 8. Vyzkoušejte to

Pole pod panely (**Před Vyzkoušet ve hře**) uvádí všechno, na čem by se sestavení zastavilo. Pak **Vyzkoušet ve hře**:
vaše mise má vlastní položku v nabídce.

## Co už bylo viděno ve hře

Viděno: vlastní pohyb kamery mise při jejím otevření, panel cílů, cíle podle zóny, podle zničené skupiny a po uplynutí
času, přivedené jednotky, přesuny, útoky, držení zóny, dělostřelecký úder, bombardovací nálet, opakované události,
dané peníze, strana předaná počítači, vítězství v operaci i v kapitole. Zatím nevyzkoušeno: výsadkáři, pohyb kamery
spuštěný událostí, události u zóny nebo zničené skupiny, cíl splněný událostí, víc než jedna lidská strana.

**Prázdný terén je stále plný chyb:** používejte ho na vlastní uvážení a dejte nám vědět, na co narazíte.

## Když se Vyzkoušet ve hře zastaví

- **„Test se zastavil na … chybě/chybách ve vašich modech“:** každá chyba je v seznamu, s tlačítkem, které ji opraví, pokud takové je. Opravte ji tam a vyzkoušejte to znovu.
- **R.U.S.E. ještě běží z posledního testu:** zavřete hru a vyzkoušejte to znovu. Když ji nevidíte, najde ji **Řešení potíží**.
- **Hra se sama zavře:** vraťte poslední změnu a vyzkoušejte to znovu, abyste viděli, jestli to byla ona.
- **Kód chyby, například `BLD-218`, nebo něco jiného:** [[Chybové kódy|Error-Codes]] a [[Když se něco pokazí|Když-se-něco-pokazí]].

**Další:** [[Úprava scénáře|Úprava-scénáře]] · [[Export a sdílení|Export-a-sdílení]]

---

[[Polní příručka|Polní-příručka]] · [[English|Make-a-Mission]]
