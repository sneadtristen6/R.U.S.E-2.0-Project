# Edifici e menu di costruzione

> **Per:** modder · **Ti serve:** RUSE Studio 0.9.8.8 o successivo e una mod · **Tempo:** qualche minuto

Gli edifici di ogni nazione, cosa offrono i loro menu di costruzione e in quale ordine, ed edifici tuoi. Visto in gioco.

## La tavola degli edifici

Apri la scheda **Nazioni**: sotto ogni nazione, **Edifici e unità** mostra i suoi edifici come file, ognuna una fila delle
unità che offre il suo menu di costruzione, nell'ordine del gioco. Accanto al nome di ogni nazione, **Tieni le unità di …** rimette tutte le sue unità nei suoi menu di costruzione, come nel gioco, e **Iniziala vuota** le toglie tutte, così riempi tu i suoi edifici. **Ricerca**, sopra le nazioni: **Nessuna ricerca** rende ogni unità di ogni nazione costruibile fin dall'inizio; **Tieni le ricerche del gioco** restituisce la ricerca alle unità del gioco. Entrambi chiedono prima.

- **+** aggiunge un'unità a un edificio: una della nazione stessa, la copia di una di un'altra nazione, o
  un'[[unità d'epoca|Unità-di-altre-epoche]]. Una copia va nella tua mod, con il nome che le dà il gioco.
- Un edificio non può andare nel menu di costruzione di un'altra nazione (dallo Studio 1.0.2.5): il suo aspetto,
  l'immagine della sua carta e il suo cannone si caricano solo nelle partite in cui un giocatore ha la nazione da cui
  viene. Lo Studio lo dice e non fa la copia; copia invece uno degli edifici di quella nazione. Anche **Gioca** si
  ferma su una mod che ne ha uno (una vecchia mod `.rmod` riceve invece un avviso).
- **Trascina** un'unità lungo la sua fila per cambiarne il posto nel menu, o su un altro edificio per costruirla lì.
- **×** toglie un'unità dal menu di costruzione. È nascosta, non eliminata: l'unità è ancora nei file del gioco.
- **Ricerca…** poi **Metti sotto questa** sull'unità che viene prima: viene ricercata da quella (in uno qualsiasi degli
  edifici della nazione). **Costruibile dall'inizio** non ha bisogno di ricerca. **Costo di ricerca** e **Tempo di ricerca
  (s)** sono accanto.

Ogni fila dice quante unità ha. Un edificio rimasto senza niente da costruire mostra in gioco l'elenco degli edifici del
QG quando lo si sceglie. Più di 10 unità in un edificio, un aereo in un edificio di terra, o un veicolo all'Aeroporto:
non ancora provati in gioco.

La pagina di un'unità nella scheda **Unità** dice dove viene costruita («Costruita in BASE BLINDATI: posto 2
di 6»), e **Mostra negli edifici** apre la sua fila.

## Gruppi

In gioco, la lista di costruzione di un edificio mostra ogni gruppo su una riga: un'unità e i suoi potenziamenti (il
Panzer IV e il Panther). La tavola mostra i gruppi di ogni edificio, ognuno con il suo conto (**4 su 6**), e quanti
gruppi ha l'edificio (**7 gruppi su 10**).

- Una nuova unità va nel gruppo del suo tipo nel suo edificio, oppure in un gruppo tutto suo quando l'edificio non ne ha
  di quel tipo. **+** su un gruppo, o rilasciarla sopra, ce la mette; **Nuovo gruppo** ne inizia uno.
- Un gruppo ha al massimo 6 (le sue unità e carte di ricerca), un edificio al massimo 10 gruppi, così la sua lista sta
  sullo schermo. Uno in più viene rifiutato: togli un'unità, oppure mettila in un edificio tutto suo (**Aggiungi un edificio…**).
- Un'unità senza tipo di carta nel gioco (un camion, il lanciatore di V2): scegli il suo gruppo.

Non ancora provato in gioco.

Se `menu_groups.toml` contiene un errore, lo Studio lo dice in parole semplici e offre **Metti da parte**: la build va avanti senza i tuoi gruppi finché il file non è sistemato. Non si elimina nulla.

## Aggiungere un edificio

**Aggiungi un edificio…** sotto la tavola di una nazione: scegli l'edificio del gioco che copia (**Copia di**), dagli un
**Nome**, poi o:

- **Fa le stesse unità dell'edificio che copia**, oppure
- **Fa unità proprie**: una fila e una scheda tutte sue nella barra di costruzione del gioco, riempite con **+**. Fino a
  tre per nazione.

Il secondo e il terzo edificio con unità proprie richiedono una piccola patch del gioco per avere più edifici. Lo Studio
la scarica una volta e la mette solo nella tua copia moddata del gioco, mai nel gioco nella tua cartella di Steam.

## L'aspetto proprio di un edificio

Nella pagina di un nuovo edificio, **Importa modello** mette un tuo modello 3D (.glb, .gltf o .3ds) al posto di un pezzo
dell'aspetto che copia: l'edificio principale di una fabbrica o di un QG, o il pezzo che scegli. Il tuo modello viene
dimensionato su quel pezzo e sta dove stava lui; il resto dell'aspetto rimane. Gli edifici del gioco restano come sono:
prima crea un nuovo edificio da uno di essi.

**Dove lo tiene la tua mod:** `files\buildings\<nome dell'edificio>\`. Il riquadro mostra il percorso completo sul tuo PC (o dove sarà, prima che il modello sia dentro), e **Mostra nella cartella** apre quella cartella.

**La sua immagine nel menu di costruzione:** ruota e ingrandisci il modello finché non sta bene dentro la cornice
tratteggiata, poi usa quella vista. Vedi [[Importare un modello|Importare-un-modello]] per i modelli in generale.

## Cosa si è visto in gioco

Visto: le modifiche alla tavola (unità aggiunte, spostate, tolte, ricercate da un'altra), un edificio copiato, un edificio
con unità proprie e la sua scheda nella barra di costruzione, un secondo e un terzo con la patch del gioco, e il modello e
l'immagine propri di un edificio.

## Se Prova in gioco si ferma

- **«Il test si è fermato su … errore/i nei tuoi mod»:** ogni errore è nell'elenco, con un pulsante che lo corregge dove c'è. Correggilo lì e prova di nuovo.
- **R.U.S.E. è ancora aperto dall'ultima prova:** chiudi il gioco e prova di nuovo. Se non lo vedi, **Risoluzione problemi** lo trova.
- **Il gioco si chiude da solo:** annulla la tua ultima modifica e prova di nuovo, per vedere se era quella.
- **Un codice di errore come `BLD-218`, o altro:** [[Codici di errore|Error-Codes]] e [[Quando qualcosa va storto|Quando-qualcosa-va-storto]].

---

[[Manuale da campo|Manuale-da-campo]] · [[English|Buildings-and-Build-Menus]]
