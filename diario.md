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