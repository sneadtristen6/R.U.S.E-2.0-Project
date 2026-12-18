# Export a sdílení

> **Pro:** moddery · **Potřebujete:** RUSE Studio a hotový mod · **Trvá:** 5 minut

## 1. Export

1. Otevřete nabídku **módu** a vyberte **Exportovat mód…**.
2. Vyplňte **verzi** (tři čísla, například `1.0.0`), své jméno a řádek o tom, co mod dělá.
3. Vyberte, kam uložit. Studio jednou sestaví mod na vaší hře, aby zaznamenalo build hry, na kterém vznikl, a jeho
   **otisk** (krátký kód, který je stejný pro každého se stejnými mody), pak uloží jeden soubor:
   `<your-mod>-<version>.rdepot`.

Ten soubor je vše, co hráč potřebuje: přidá ho v RUSE Launcheru ([[Instalace a hraní|Instalace-a-hraní]]).

**Mody s velkými mapami:** u mapy změněné po celé ploše může sestavení počítat celé minuty (například kam mohou
jednotky jet na terénu, který jste otevřeli). Na to čekáte jen jednou. Export vloží do souboru to, co sestavení
spočítalo, takže první sestavení u hráče je kratší. Obsahuje jen naše vlastní čísla, nikdy soubor hry, a je zamčené
vlastním souborem hry pro tu mapu: otevře se jen na PC, které hru má. Zatím jen pohyb; ve hře zatím neviděno.

Když je export hotový, Studio otevře **Sdílejte svůj mód** s velikostí souboru, jeho kontrolním součtem SHA-256 a jeho
záznamem pro seznam, připraveným ke zkopírování. Kdykoli ho můžete znovu otevřít z nabídky **módu** (**Sdílet svůj
mód…**).

**Co se přibalí:** README, poděkování, licence a složka `docs` vašeho módu se zabalí s ním a celé vaše uživatelské jméno ve Windows se z README odstraní. Mód příliš velký pro Launcher se odmítne dřív, než se cokoli zabalí. Když export nahradí soubor, řekne který. Když je soubor starší kopie módu v knihovně Launcheru otevřený v jiném programu, export přesto doběhne, řekne, že mód nebyl přidán do knihovny, a pojmenuje soubor, který máte zavřít.

## 2. Sdílení: přidejte ho mezi podporované mody

Udělali jste mod? Přidejte ho do seznamu a staňte se přispěvatelem. Záložka **Podporované módy** v RUSE Launcheru
ukazuje mody ze seznamu na [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods) a hráči je instalují
jedním kliknutím (noví hráči je dostanou nabídnuté při prvním spuštění launcheru):

1. Nahrajte `.rdepot` (nejsnazší je GitHub Release: ve vašem vlastním repozitáři nebo v repozitáři seznamu).
2. Otevřete pull request do [sneadtristen6/Ruse-Mods](https://github.com/sneadtristen6/Ruse-Mods), který přidá záznam
   vašeho modu do `index.toml`: vložte záznam, který ukazuje Sdílejte svůj mód, a do `download` dejte odkaz na soubor.
   Velikost a SHA-256 musí být ty, které ukázal export: launcher odmítne stažení, které nesouhlasí, takže nikdo nemůže
   váš soubor vyměnit za jiný.
3. Nebo ho zveřejněte v [Discussions > Mods & maps](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/discussions)
   se snímkem obrazovky a tím, co mění (přetáhněte `.rdepot` do příspěvku), a do seznamu ho přidáme za vás.

Cheat nebo testovací nástroj (jednotky zdarma, okamžitá stavba...) dostane štítek `"cheat"`: launcher ho ukáže ve
vlastní skupině „Offline testovací nástroje (volitelné)“ a nikdy ho nezaškrtne ani nestáhne, pokud to neudělá hráč.
Nová verze je nový soubor s novým číslem verze: zveřejněný soubor se nikdy nemění.

Přesný formát záznamu:
[MOD_FORMAT.md, oddíl 15](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/docs/MOD_FORMAT.md#15-the-mod-index-supported-mods).

## Úprava nainstalovaného modu

V nabídce módu ve Studiu **Upravit nainstalovaný mód…** uvádí každý mod, který Launcher má (s polem hledání). Váš
vlastní otevře svůj projekt. Mod někoho jiného se stane vaší vlastní kopií s vlastním názvem (nemůže převzít název
originálu): vaše změny jdou do ní a aktualizace originálu je nikdy nesmaže.

## Ukázat složku modu, nebo mod smazat

V nabídce módu ve Studiu **Ukázat složku tohoto módu** otevře složku módu, který upravujete, a **Smazat mód…** uvádí vaše módy a změny map: **Smazat** pošle jeden do Koše (odkud ho můžete vrátit) a když to zaškrtnete, i jeho kopii v Launcheru. Složka otevřená odjinud se jen odebere ze seznamu. **Nastavení → Kde jsou vaše soubory** ukazuje, kde je všechno uložené ([[Složky a soubory modů|Složky-a-soubory-modů]]). V RUSE Launcheru **Odebrat** pošle mód z knihovny také do Koše a **Ukázat ve složce** otevře jeho složku.

## Co mod může obsahovat

V některých případech se mohou data hry změnit, ale týká se to vaší kopie hry: mod mění data (čísla, texty, mapy,
modely, textury) upravené kopie, kterou aplikace sestaví, a některé mody tam mění vlastní skripty hry, například skripty
misí, které ukládá Studio. Tyto skripty běží uvnitř hry a mohou dělat cokoli, co umí ona, proto je instalujte jen od
autorů, kterým věříte ([SECURITY.md](https://github.com/sneadtristen6/R.U.S.E-2.0-Project/blob/main/SECURITY.md)).
Programy (`.exe`, `.dll`, skripty, které běží na PC) obě aplikace odmítnou.

## Dobrá praxe

- Ponechte si složku svého modu: `.rdepot` je pro hráče, složka je to, co upravuje Studio.
- Napište do příspěvku, jaké jiné mody váš mod potřebuje nebo s jakými se tluče.
- Uveďte lidi, na jejichž práci stavíte.

## Když se Vyzkoušet ve hře zastaví

- **„Test se zastavil na … chybě/chybách ve vašich modech“:** každá chyba je v seznamu, s tlačítkem, které ji opraví, pokud takové je. Opravte ji tam a vyzkoušejte to znovu.
- **R.U.S.E. ještě běží z posledního testu:** zavřete hru a vyzkoušejte to znovu. Když ji nevidíte, najde ji **Řešení potíží**.
- **Hra se sama zavře:** vraťte poslední změnu a vyzkoušejte to znovu, abyste viděli, jestli to byla ona.
- **Kód chyby, například `BLD-218`, nebo něco jiného:** [[Chybové kódy|Error-Codes]] a [[Když se něco pokazí|Když-se-něco-pokazí]].

---

[[Polní příručka|Polní-příručka]] · [[English|Export-and-Share]]
