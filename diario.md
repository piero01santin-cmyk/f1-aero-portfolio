# Diario

## Settimana 0 (28 nov 2026)
- Installati WSL2, Ubuntu 24.04, VS Code, GitHub
- Cosa non torna:
- Cosa chiederei a un ingegnere senior:
## Giorno 1, prima esercitazione
-la tilde indica la cartella home
-il punto indica la cartella in cui sono
-i due punti indicano la cartella che la contiene
## Giorno 2, seconda esercitazione
- 28/11 G2: mkdir -p (crea directory), touch(crea file vuoto), cp -r (copia la cartella e tutto il suo contenuto), mv (sposta una cartella), rm -r (rimuove una cartella e tutto il suo contenuto). 
Difficoltà: rm senza -r sulle cartelle, 00-test al posto di 00_test.
## Giorno 3, terza esercitazione
-28/11 G3: nano {nome cartella/nome file} aprire un file con nano, Ctrl+O salvare, Ctrl+X uscire, cat, les (q per uscire), head -n (numero delle righe che si vogliono visualizzare), tail -n (numero delle ultime righe che si vogliono visualizzare).
## Giorno 4, quarta esercitazione
-28/11 G4: grep -r (parola scritta dentro un file) cerca quella parola dentro un file, find -name (nome file), cerca tutti percorsi in cui è presente quel file. dopo aver sbagliato a scrivere controlDict, ho usato il comando mv controlDir controlDict, al termine di questa operazione esiste solo controlDir con il contenuto di controlDict
## Giorno 5, quinta esercitazione
-28/11 G5: echo "qualcosa" > (nome file.estensione) scrive questo contenuto nella prima riga disponibile, >> scrive nell'ultima riga disponibile, se scrivo > in un file che contiene qualcosa viene sovrascritto tutto, | legge l'output di un comando e lo passa a quello successivo (cat system/controlDict | grep endTime ) cat visualizza il contenuto di controlDict, grep ricerca endTime all'interno dello stesso, & esegue un comando in sottofondo, tail -n 5 scrive le ultime 5 righe, tail -f mostra l'ultima riga aggiornandosi, Ctrl+C per uscire dal tail.
## Giorno 6, sesta esercitazione
- 28/11 G6: Tab, freccia su, history, Ctrl+R, --help, man (/ cerca, q esce), code
## Giorno 7, checkpoint
grep = COSA cerco, DOVE → grep -r endTime checkpoint
find = DOVE cerco, COME riconosco il file → find checkpoint -name (devi scrivere proprio name) controlDict
grep guarda dentro i file, find guarda i nomi (o la dimensione, come in Bandit).
quindi quando chiede di cercare un qualcosa dentro un file si usa grep (-r serve a vedere dentro tutto), find cerca il nome del file, ls -R fa vedere tutto il percorso, quindi scrivo ls -R (nome directory in cima) e mi fa vedere tutte le cartelle al di sotto.
RICORDARE il comando per openFoam si scrive con lo spazio senza gli =, es endTime 1200;.
## Giorno 8, rifare checkpoint
- 30/11 checkpoint 2: 4/5 in 5 min. Da fissare: find DOVE -name NOME.
## 30/11/2026 - Settimana 1, giorno 1
- Creata la struttura del repo da terminale: cases, templates, scripts, docs
- Creato il caso modello templates/base (0, constant, system/controlDict)
- Scritto scripts/newcase.sh: copia il modello in cases/NOME
- Aggiunti due controlli: nome mancante, caso già esistente
- Errori fatti: blocco if sopra NOME=$1 (bash legge dall'alto in basso),
  -d "$NOME" invece di -d "cases/$NOME", find senza -name
- Imparato: variabili e $1, virgolette "$NOME", if/fi, -z, -d, exit 1, chmod +x, .gitkeep
## 06/12/2026 - Checkpoint Settimana 1
- Tempo: circa 15 minuti, senza appunti, in $HOME/check1
- Fatto bene: mkdir -p unico con 4 percorsi, controlDict (endTime 600, writeInterval 60),
  newcase.sh finale corretto (set -e, controllo -z, controllo -d "cases/$NOME", cp -r)
- Errori corretti da solo leggendo l'errore: chmod senza +x, chmode, cp senza -r
- Errori da ripassare:
  - -d "$NOME" invece di -d "cases/$NOME" al primo tentativo (ha creato 01_flap/base)
  - find . controlDict senza -name
  - contare le righe: è "| wc -l", non size
- Teoria: assoluto = inizia con / (dalla radice, non dalla home);
  -rwxr-xr-x = io leggo/scrivo/eseguo, gruppo e altri solo leggono ed eseguono
- Settimana 1 chiusa. Da ripassare a inizio S2: -d "cases/$NOME", find . -name, | wc -l, permessi rwx