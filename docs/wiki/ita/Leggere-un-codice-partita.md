# Come leggere un codice di Controllo multigiocatore

> **Per:** giocatori · **Ti serve:** due codici partita che non sono uguali · **Tempo:** 5 minuti

Non devi mai leggere un codice da solo. Incolla quello del tuo amico in **Controllo multigiocatore**, clicca **Confronta**, e la risposta dice che cosa è diverso. Questa pagina è per chi vuole vederlo con i propri occhi.

Questo è il codice di un gioco con due mod, R.U.S.E. Reforged 1.1.0 e Pinnacle Map Pack 1.0.0, fatto con il Launcher 1.0.2.5:

```
RUSE2:0C0QGW2P58HKWCHABQBYFSPV08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000ZZ6CNGK4
```

Eccolo di nuovo con uno spazio tra le parti:

```
RUSE2: 0C 0QGW2P 58HKWCHABQBYFSPV 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z Z6CNGK4
```

## Le parti, da sinistra a destra

| Parte | Qui | Che cosa indica |
|---|---|---|
| 1. L'inizio | `RUSE2:` | È un codice partita di R.U.S.E. |
| 2. La forma, 2 caratteri | `0C` | Com'è scritto il codice. `0C` è quella del Launcher 1.0.2.5. I codici del Launcher 1.0.2.4 iniziano con `08`, `09`, `0A` o `0B`, e non si possono confrontare con il tuo. |
| 3. La versione del gioco, 6 caratteri | `0QGW2P` | La versione di R.U.S.E. installata da Steam, qui 24670294. |
| 4. L'impronta, 16 caratteri | `58HKWCHABQBYFSPV` | Un controllo fatto da ogni file del tuo gioco moddato che decide come si gioca. **Solo questa parte decide se avete lo stesso gioco.** |
| 5. Le mod | `0887…2000` | Quante mod ci sono, poi il nome e la versione di ognuna, nell'ordine del tuo set. |
| 6. La versione scelta in Steam | poco prima della fine | Di solito «public», quella che hanno tutti. |
| 7. La fine, gli ultimi 7 caratteri | `Z6CNGK4` | Scopre gli errori di battitura e i codici tagliati. |

Il codice è molto compatto, quindi le parti 5 e 6 non si leggono lettera per lettera: il nome di una mod non c'è come parola, e un carattere può appartenere a due parti. Le parti da 1 a 4 sono sempre allo stesso posto: quelle puoi confrontarle a occhio.

## Due codici uno accanto all'altro

Metti un codice sotto l'altro e guarda da sinistra:

| Che cosa è diverso | Che cosa significa | Che cosa dice Confronta |
|---|---|---|
| Niente nell'impronta | Lo stesso gioco, anche se la parte delle mod è diversa perché le avete in un altro ordine. | «Stesso gioco: potete giocare insieme.» |
| I 2 caratteri della forma | Uno di voi ha un Launcher più vecchio. | «Questo codice per unirsi è stato creato da una versione precedente dell'app: il tuo amico deve aggiornare l'app, premere Gioca una volta e mandarti il nuovo codice.» |
| I 6 caratteri della versione | Avete versioni diverse di R.U.S.E. | «Tu hai la versione 24670294 (public) di R.U.S.E., il tuo amico ha la versione 24687178 (compat-5). Vi serve la stessa. In Steam: clic destro su R.U.S.E., poi Proprietà, Versioni e beta del gioco, e scegliete entrambi la stessa.» |
| La parte delle mod | Un'altra mod, o un'altra versione di una mod. Una versione diversa cambia solo uno o due caratteri nel pezzo di quella mod. | «r-u-s-e-reforged: tu hai 1.1.0, loro hanno 1.0.3.» o «Loro hanno ruse-pinnacle-map-pack-v1 1.0.0; tu no.» |
| Solo l'impronta e la fine | Le stesse mod e la stessa versione del gioco, ma almeno un file non è uguale. | «Stesse mod e stesse versioni, ma i file dei giochi sono diversi.» |

Per esempio, questo codice è diverso da quello sopra solo nell'impronta e alla fine (inventato per mostrarlo):

```
RUSE2: 0C 0QGW2P X2PT2NTMZ04AGTEJ 08874BBN5NSJTS9DE9JPCVVJCXJP808100CQ4XBKCMPQ0TBEDSGP6V355NPP2W1DE1GP6TSDERRG2000 Z YTQTEK5
```

- **Le stesse mod in un altro ordine possono essere un altro gioco:** quando due mod cambiano la stessa cosa, vince quella più in basso. Mettetele prima nello stesso ordine.
- **L'impronta non può dire quale file è.** Un solo file cambiato cambia tutta l'impronta. **Salva il mio elenco di file** e **Apri l'elenco del mio amico** nominano i file: vedi [[Giocare con gli amici|Giocare-con-gli-amici]].
- **La fine cambia ogni volta che cambia qualcosa prima di lei**, quindi una fine diversa da sola non dice niente.
- **Che cosa non c'è in un codice:** il tuo nome, il tuo account Steam, le cartelle del tuo PC o le tue impostazioni.

---

[[Manuale da campo|Manuale-da-campo]] · [[English|Read-a-Join-Code]]
