# Budovy a nabídky stavby

> **Pro:** moddery · **Potřebujete:** RUSE Studio 0.9.8.8 nebo novější a mod · **Zabere:** pár minut

Budovy každého národa, co jejich nabídky stavby nabízejí a v jakém pořadí, a vlastní budovy. Viděno ve hře.

## Tabule budov

Otevřete záložku **Národy**: pod každým národem ukazuje **Budovy a jednotky** jeho budovy jako řady, každou jako řadu
jednotek, které nabízí její nabídka stavby, v pořadí hry. Vedle názvu každého národa **Ponechat jednotky: …** vrátí všechny jeho jednotky do nabídek stavby, jako ve hře, a **Začít prázdný** je všechny odebere, abyste jeho budovy naplnili sami. **Výzkum**, nad národy: **Bez výzkumu** umožní stavět každou jednotku každého národa od začátku; **Ponechat výzkum ze hry** vrátí jednotkám hry jejich výzkum. Obojí se nejdřív zeptá.

- **+** přidá jednotku do budovy: vlastní jednotku národa, kopii jednotky jiného národa, nebo
  [[jednotku éry|Jednotky-z-jiných-období]]. Kopie jde do vašeho modu, pojmenovaná tak, jak ji pojmenovává hra.
- Budova nemůže jít do nabídky stavby jiného národa (od Studia 1.0.2.5): její vzhled, obrázek karty a dělo se
  načtou jen v zápasech, kde některý hráč má národ, ze kterého pochází. Studio to řekne a kopii neudělá; zkopírujte
  raději jednu z budov toho národa. **Hrát** se také zastaví na modu, který takovou budovu má (starší mod `.rmod`
  dostane místo toho varování).
- **Přetáhněte** jednotku po její řadě, abyste změnili její místo v nabídce, nebo na jinou budovu, aby se stavěla tam.
- **×** vyjme jednotku z nabídky stavby. Je skrytá, ne smazaná: jednotka je dál v souborech hry.
- **Výzkum…**, pak **Dát pod tuto** na jednotce, po které má přijít: zkoumá se z ní (v kterékoli z budov národa).
  **Stavitelná od začátku** nepotřebuje žádný výzkum. **Cena výzkumu** a **Doba výzkumu (s)** jsou vedle.

Každá řada říká, kolik má jednotek. Budova, které nezbylo nic ke stavění, ukáže ve hře po vybrání seznam budov
velitelství. Víc než 10 jednotek v jedné budově, letadlo v pozemní budově nebo vozidlo na Letišti: zatím nevyzkoušeno
ve hře.

Stránka jednotky v záložce **Jednotky** říká, kde se staví („Staví se v budově TANKOVÁ ZÁKLADNA: místo 2 z 6“), a **Ukázat
v budovách** otevře její řadu.

## Skupiny

Ve hře ukazuje seznam stavby budovy každou skupinu v jednom řádku: jednotku a její vylepšení (Panzer IV a Panther).
Tabule ukazuje skupiny každé budovy, každou s jejím počtem (**4 z 6**), a kolik skupin budova má (**7 z 10 skupin**).

- Nová jednotka jde do skupiny svého druhu ve své budově, nebo do vlastní skupiny, když budova žádnou toho druhu nemá.
  **+** u skupiny nebo přetažení na ni ji tam dá; **Nová skupina** začne novou.
- Skupina pojme nejvýš 6 (své jednotky a karty výzkumu) a budova nejvýš 10 skupin, aby se její seznam vešel na
  obrazovku. Další je odmítnuta: vyjměte jednotku, nebo ji dejte do budovy s vlastními jednotkami (**Přidat budovu…**).
- Jednotka bez typu karty ve hře (náklaďák, odpalovač V2): vyberte její skupinu.

Ve hře zatím nevyzkoušeno.

Pokud má `menu_groups.toml` chybu, Studio to řekne jednoduchými slovy a nabídne **Odložit**: sestavení pak proběhne bez vašich skupin, dokud se soubor neopraví. Nic se nemaže.

## Přidání budovy

**Přidat budovu…** pod tabulí národa: vyberte budovu hry, kterou kopíruje (**Kopie budovy**), dejte jí **Název**, pak
buď:

- **Dělá stejné jednotky jako budova, kterou kopíruje**, nebo
- **Dělá vlastní jednotky**: vlastní řada a vlastní záložka na liště stavby hry, naplněná přes **+**. Až tři na
  národ.

Druhá a třetí budova s vlastními jednotkami potřebují malou záplatu hry pro více budov. Studio ji jednou stáhne
a použije jen na vaši upravenou kopii hry, nikdy na hru ve vaší složce Steamu.

## Vlastní vzhled budovy

Na stránce nové budovy dá **Importovat model** vlastní 3D model (.glb, .gltf nebo .3ds) na místo jednoho dílu vzhledu,
který kopíruje: hlavní budovy továrny nebo velitelství, nebo dílu, který vyberete. Váš model dostane velikost toho dílu
a stojí tam, kde stál on; zbytek vzhledu zůstane. Vlastní budovy hry zůstanou, jak jsou: nejdřív z jedné udělejte
novou budovu.

**Kde ho váš mod má:** `files\buildings\<název budovy>\`. Rámeček ukazuje celou cestu ve vašem počítači (nebo kde bude, než bude model uvnitř) a **Ukázat ve složce** tu složku otevře.

**Její obrázek v nabídce stavby:** otáčejte a přibližujte model, dokud uvnitř čárkovaného rámečku nevypadá správně, pak
ten pohled použijte. O modelech obecně viz [[Import modelu|Import-modelu]].

## Co už bylo vyzkoušeno ve hře

Viděno: změny tabule (jednotky přidané, přesunuté, vyjmuté, zkoumané z jiné), zkopírovaná budova, budova s vlastními
jednotkami a její záložka na liště stavby, druhá a třetí se záplatou hry, a vlastní model a obrázek budovy.

## Když se Vyzkoušet ve hře zastaví

- **„Test se zastavil na … chybě/chybách ve vašich modech“:** každá chyba je v seznamu, s tlačítkem, které ji opraví, pokud takové je. Opravte ji tam a vyzkoušejte to znovu.
- **R.U.S.E. ještě běží z posledního testu:** zavřete hru a vyzkoušejte to znovu. Když ji nevidíte, najde ji **Řešení potíží**.
- **Hra se sama zavře:** vraťte poslední změnu a vyzkoušejte to znovu, abyste viděli, jestli to byla ona.
- **Kód chyby, například `BLD-218`, nebo něco jiného:** [[Chybové kódy|Error-Codes]] a [[Když se něco pokazí|Když-se-něco-pokazí]].

---

[[Polní příručka|Polní-příručka]] · [[English|Buildings-and-Build-Menus]]
