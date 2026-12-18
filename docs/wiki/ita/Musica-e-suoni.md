# Musica e suoni

> **Per:** modder · **Ti serve:** RUSE Studio 0.9.8.8 o successivo, una mod; per un suono tuo un file audio (WAV,
> MP3, OGG o FLAC), per movimenti tuoi un file di motion capture (.bvh) · **Tempo:** pochi minuti per ciascuno

Qui si fa tutto dentro lo Studio, nella scheda **RUSE Decoy**, l'editor di suoni e animazioni (ha preso il posto della
scheda Musica in Studio 0.9.8.8). Nessun altro programma da installare.

## Ogni suono del gioco

**RUSE Decoy** elenca a sinistra ogni suono che il gioco ha, per tipo: armi da vicino e da lontano, impatti e
distruzioni, motori e passi, ambiente, sottofondi delle mappe, l'interfaccia, carte d'inganno, voci delle unità, QG e
intelligence, comunicazioni radio, dialoghi delle missioni (con ciò che dice ogni battuta), musica e jingle. La casella di
ricerca trova un suono dal suo nome o dalle parole che vi si dicono.

Per ogni suono:

- **Ascolta** lo fa sentire.
- **Volume:** trascinalo. 100% è quello del gioco, fino a 200%.
- **Sostituisci…** apre l'editor qui sotto, per mettere al suo posto un suono tuo.

Le modifiche vengono salvate nella tua mod ed entrano nel gioco quando la provi o la esporti.

## Sostituire un suono o un brano

1. Trascina un file audio sull'editor, o scegline uno. Il tuo può durare quanto vuoi: lo Studio lo porta nel formato del
   gioco.
2. Taglialo con le due maniglie, **Dissolvenza in entrata** e **Dissolvenza in uscita**, regola il **Volume**, e
   ascoltalo.
3. **Usa questo** lo salva nella tua mod. Più tardi, **Modifica…** lo riapre e **Rimuovi** rimette il suono del gioco.

## Aggiungere un brano

Sotto **Musica e jingle**, i brani sono elencati in base a dove suonano: il menu principale, i titoli di coda, le tre
liste da cui suonano le battaglie, la fine di una partita, gli obiettivi delle missioni, e i capitoli della campagna e le
Operazioni che li nominano. Le tre liste di battaglia: una calma mentre i giocatori si preparano, una di combattimento
appena arrivano i primi colpi, e la musica degli stratagemmi quando si gioca una carta d'inganno.

Sotto ogni lista di battaglia, **Aggiungi un brano…**: dagli un nome, trascina un file audio, taglialo, poi **Usa
questo**. Si unisce ai brani che il gioco suona da quella lista, segnato come Nuovo.

## Animazioni

Sotto **Animazioni**: come si muovono le unità, dalla corsa, il tiro e la ricarica fino alla morte e ai serventi di un
cannone al lavoro. Ognuna dice come la chiama il gioco e quante unità la usano. **Guarda e cambia…** la mostra in 3D su
un'unità che la usa (trascina per ruotarla, la rotellina fa lo zoom; la vista 3D ha bisogno di internet una volta):

- **Velocità:** 100% è quella del gioco, 200% due volte più veloce, 50% la metà.
- **Usa al suo posto:** un'altra animazione dello stesso corpo al suo posto (i fucilieri potrebbero correre come quando
  fuggono, per esempio).
- **Un osso**, con **Dimensione** e **Ruota attorno a** / **Rotazione**: una parte del corpo resa più grande, o ruotata,
  per tutta l'animazione (ciò che vi è attaccato cresce con essa).
- **Torna a quella del gioco** toglie ogni sua modifica.

Quale animazione usa un'unità per ogni cosa che fa, una modifica per una sola unità, una copia per le unità che scegli, e
le animazioni di una nuova unità in Blender: [[Animazioni delle unità|Animazioni-delle-unità]].

## Motion capture

Metti il movimento di una persona vera su un'animazione, sotto **Motion capture**: scegli un movimento dalla libreria
di movimenti (3.205 movimenti gratuiti dal database di motion capture della CMU e da 100STYLE, ognuno scaricato quando lo
scegli), o **Scegli un file di motion capture…** tuo (.bvh, da Mixamo, Blender o qualsiasi programma di motion capture).

1. Scegli la parte da usare: **Da** (in secondi) e **Durata**. Per una camminata o una corsa, un passo intero con ogni
   piede; per una morte, parti appena prima della caduta.
2. **Tieni sul posto** tiene camminate e corse dove il gioco sposta l'unità; **In loop** raccorda dolcemente l'ultima
   posa con la prima, per un'animazione che il gioco ripete di continuo.
3. **Crediti (chi ha fatto il movimento):** già compilato per i movimenti della libreria; per qualsiasi altro file,
   scrivi chi l'ha fatto e la sua licenza. Va ovunque vada la tua mod.
4. **Guarda**, poi **Usa**. Le modifiche di velocità e delle ossa si applicano ancora sopra; **Torna a quella del gioco**
   lo toglie.

## Suoni e animazioni di un'unità

La pagina di un'unità ha una riga **Suoni e animazioni** in **Aspetto e movimenti**: le sue battute e i suoni del
motore, e le sue animazioni. **Cambia in RUSE Decoy** apre RUSE Decoy su quelli di quell'unità (la pagina di un edificio
ha un suo riquadro **Suoni e animazioni**). Un'unità dice le battute della sua
nazione e del suo tipo, quindi una battuta cambiata lì si sente da ogni unità che la condivide. Le sue armi e i suoi
colpi sono tra i tipi armi e impatti.

## Il suono di sottofondo di una mappa

Nella scheda **Mappe**, **Suono di sottofondo…** mostra quello della mappa: da cosa parte, e i suoi tre strati, ognuno da
ascoltare e sostituire nello stesso editor. Una mappa può anche partire dal sottofondo che suona un'altra mappa.

## Cosa si è visto in gioco

Visto in gioco: i suoni e le animazioni di RUSE Decoy (Studio 0.9.8.8), il brano del menu principale, i brani delle liste
di battaglia 1 e 2, nuovi brani aggiunti a quelle liste, e le battute di un'unità. Non ancora provato: il suono di
sottofondo di una mappa, e la lista della musica degli stratagemmi (nota da come funziona il gioco). I messaggi d'errore
di RUSE Decoy per ora sono solo in inglese.

## Se Prova in gioco si ferma

- **«Il test si è fermato su … errore/i nei tuoi mod»:** ogni errore è nell'elenco, con un pulsante che lo corregge dove c'è. Correggilo lì e prova di nuovo.
- **R.U.S.E. è ancora aperto dall'ultima prova:** chiudi il gioco e prova di nuovo. Se non lo vedi, **Risoluzione problemi** lo trova.
- **Il gioco si chiude da solo:** annulla la tua ultima modifica e prova di nuovo, per vedere se era quella.
- **Un codice di errore come `BLD-218`, o altro:** [[Codici di errore|Error-Codes]] e [[Quando qualcosa va storto|Quando-qualcosa-va-storto]].

---

[[Manuale da campo|Manuale-da-campo]] · [[English|Music-and-Sounds]]
