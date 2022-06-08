<details>
<summary>Table of Contents</summary>

- [Repository Organization](#repository-organization)
- [Git Workflow](#git-workflow)
- [Product Backlog](#product-backlog)
- [Definition of Done](#definition-of-done)

</details>

## Repository Organization

- ```./```: contiene l'intero progetto Node.js che compone l'applicazione
- ```app/```: contiene le varie routes dell'applicazione express ([npm](https://www.npmjs.com/package/express))
- ```app/models/```: contiene i modelli di Mongoose ([npm](https://www.npmjs.com/package/mongoose))
- ~~```app/files/```: contiene i files (immagini) caricati dagli utenti (NB: viene ignorata da Git tramite .gitignore, per non introdurre file inutili sulla repository)~~<br>
I file sono memorizzati all'interno del DB per via del filesystem di Heroku, il quale non mantiene i file caricati (vedi https://help.heroku.com/K1PPS2WM/why-are-my-file-uploads-missing-deleted-from-the-application)
- ```static/```: contiene i file statici ```.html```, ```.cs```, e ```.js```
- ~~il frontend finale è contenuto in un'altra repository (v. [sezione link della Home](https://github.com/MarcoKeppel/IngSoft2/wiki#links))~~

## Git Workflow

Di seguito una descrizione del workflow che abbiamo adottato per questo progetto.
- ```main```: l'obiettivo è quello di avere un branch che sia sempre deployable, aggiornato con elevata frequenza (per permettere continuous integration)
- Per ogni funzionalità viene creato un branch dedicato. Una volta finito lo sviluppo (compreso testing), il branch può essere oggetto di una pull request verso il ```main```. Verrà poi testato da altri componenti del team ed approvato per il merge.

## Product Backlog

| ID | Nome | User story | Priorità | Estimate | How to demo |
| :-: | --- | --- | :-: | :-: | --- |
| 1 | Registrazione/ Login         | Come utente voglio potermi registrare e accedere, in modo da poter usufruire del servizio.                                                                | 10 | 8 | Dal form di registrazione/ login sarà possibile registrarsi/accedere, dopo aver inserito le informazioni necessarie e premuto il pulsante di Sign Up/In, (verrà mostrato l’account corrente nel menù).                                           |
| 2 | Carica foto                  | Come utente voglio poter caricare una foto in modo da poter sapere cosa vi è rappresentato.                                                               | 20 | 3 | Dalla pagina di inserimento foto, una volta autenticati, è possibile selezionare una foto tramite il pulsante e aggiungere una descrizione, per caricarla correttamente. La foto sarà visibile nella sezione apposita dell’applicazione.         |
| 3 | Indica luogo                 | Come utente voglio poter indicare il luogo di una foto per interagire con la community.                                                                   | 30 | 2 | Da una foto caricata da un altro utente, premendo sul bottone per commentare una foto si apre una casella di testo in cui poter inserire il testo desiderato.                                                                                    |
| 4 | Interazione con la community | Come utente voglio poter interagire con i commenti degli altri utenti, avendo la possibilità di aggiungere reazioni, commenti oppure votando la risposta. | 40 | 5 | Da una foto caricata da un altro utente si potrà premere su uno dei pulsanti per  aggiungere una reazione o votare. Quando l’operazione è andata a buon fine il voto aumenta/diminuisce e il pulsante si colora.                                 |
| 5 | Galleria                     | Come utente voglio poter vedere foto di luoghi caricate da altri utenti per trovare nuovi posti interessanti da visitare.                                 | 35 | 2 | Cliccando sul pulsante galleria devono essere caricate multiple foto postate dagli utenti.                                                                                                                                                       |
| 6 | Incentivi                    | Come utente voglio avere un incentivo per interagire con la community localizzando foto caricate dagli utenti.                                            | 50 | 1 | Quando un utente etichetta la mia risposta come corretta, nella sezione dedicata al profilo utente i “punti vantaggio” incrementano.                                                                                                             |
| 7 | Segui                        | Come utente voglio poter seguire il profilo di un altro utente iscritto in modo da rimanere informato sulle foto che vengono caricate da quest’ultimo.    | 55 | 3 | Dalla pagina di un altro utente (diverso dal mio), cliccando sul bottone per seguire l’utente posso essere informato quando quest'ultimo pubblica nuove foto attraverso una notifica, e l’utente riceve una notifica indicando che l’ho seguito. |
| 8 | Vantaggi                     | Come utente voglio poter utilizzare i punti accumulati per ottenere dei vantaggi come sconti e agevolazioni.                                              | 60 | 2 | Cliccando sul pulsante dei punti dal profilo dell’utente, l’utente viene redirezionato su una pagina dove può generare un codice sconto da usare in negozio cliccando sul pulsante del negozio per cui vuole generare lo sconto.                 |

## Definition of Done

Una funzionalità può essere definita "done" quando:
- il codice è completamente committato e commentato/documentato (vedere documentazione su Apiary, [sezione link della Home](https://github.com/MarcoKeppel/IngSoft2/wiki#links))
- la funzionalità è stata testata, il corretto funzionamento verificato, e il codice unito al branch ```main``` tramite una pull request
- la funzionalità è stata brevemente descritta e presentata durante un daily scrum meeting