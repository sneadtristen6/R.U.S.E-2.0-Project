# Copertura e movimento

> **Per:** modder · **Ti serve:** RUSE Studio 0.7.2 e una mod · **Provato in gioco:** la fanteria sulla copertura dipinta
> è nascosta; le unità pianificano il percorso intorno al terreno bloccato

Due strati invisibili decidono come si gioca una mappa: la **copertura** (dove le unità si nascondono) e il **movimento**
(dove le unità possono andare).

## Copertura: crea una città o un bosco in cui le unità si nascondono

1. Nella barra, clicca **Copertura e movimento** (la sua scheda **Copertura**). La mappa diventa verde dove oggi le unità sono nascoste (i boschi e le città della mappa).
2. Scegli uno strumento:
   - **Copertura** dipinge terreno in cui nascondersi (trascina);
   - **Scopri** la toglie (trascina): il terreno su cui è passato viene rigato di bianco, anche dove non c'era copertura
     da togliere;
   - **Città** mette copertura intorno a ogni edificio della città su cui clicchi. Prima punta su una città: un anello
     compare su ogni edificio che coprirà, con il conteggio accanto al puntatore. **Dimensione** imposta quanto intorno a
     ogni edificio.
3. Dopo ogni tratto, una riga accanto al puntatore dice cosa ha cambiato per le unità («Copertura tolta su 12.000 m²»,
   o «Qui non c'è copertura da togliere»).
4. Spunta **Copertura** in cima alla mappa per continuare a vedere il verde mentre usi altri strumenti.

> [!NOTE]
> Gli edifici e gli alberi piazzati non nascondono le unità da soli. Dopo aver piazzato una città, cliccala con **Città**.

## Movimento: chiudi il terreno alle unità

1. Spunta **Dove vanno le unità** in cima alla mappa:
   - **rosso**: nessuna unità può andarci (acqua, scogliere, fuori dalla mappa);
   - **giallo**: solo fanteria (boschi);
   - **viola**: solo veicoli.
2. Nella barra, clicca **Copertura e movimento**, poi la scheda **Movimento**, e trascina:
   - **Blocca**: nessuna unità passa (un muro, un campo minato, una scogliera che hai fatto tu);
   - **Blocca la fanteria**: i veicoli passano ancora;
   - **Blocca i veicoli**: la fanteria passa ancora, come in un bosco;
   - **Apri**, **Apri alla fanteria**, **Apri ai veicoli**: fanno entrare le unità su terreno da cui la mappa le tiene
     fuori (il contrario di Blocca).
3. Il terreno su cui è passato un tratto di Blocca o di Apri viene rigato: blu dove le unità possono andare, rosso, giallo o
   viola dove è chiuso. Accanto al puntatore, ogni tratto dice quanto ha chiuso o aperto, o che lì non è cambiato nulla.

Le unità pianificano il percorso intorno al terreno bloccato. Anche gli edifici che piazzi bloccano le unità (vedi
[[Posizionare edifici e alberi|Posizionare-edifici-e-alberi]]).

## Se Prova in gioco si ferma

- **«Il test si è fermato su … errore/i nei tuoi mod»:** ogni errore è nell'elenco, con un pulsante che lo corregge dove c'è. Correggilo lì e prova di nuovo.
- **R.U.S.E. è ancora aperto dall'ultima prova:** chiudi il gioco e prova di nuovo. Se non lo vedi, **Risoluzione problemi** lo trova.
- **Il gioco si chiude da solo:** annulla la tua ultima modifica e prova di nuovo, per vedere se era quella.
- **Un codice di errore come `BLD-218`, o altro:** [[Codici di errore|Error-Codes]] e [[Quando qualcosa va storto|Quando-qualcosa-va-storto]].

**Avanti:** [[Tracciare strade|Tracciare-strade]]

---

[[Manuale da campo|Manuale-da-campo]] · [[English|Cover-and-Movement]]
