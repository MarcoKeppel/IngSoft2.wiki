<details>
<summary>Table of Contents</summary>

- [Goal](#goal)
- [Sprint Planning](#sprint-planning)
- [Test Cases](#test-cases)
- [Sprint Review](#sprint-review)
- [Product Backlog Refinement](#product-backlog-refinement)
- [Sprint Retrospective](#sprint-retrospective)

</details>

## Goal

- impostazione ambiente di lavoro
- decisione architettura API e DB
- creare un sistema di DB e API (prima versione) funzionanti (seppur con funzionalità ridotte/incomplete)
- prima bozza semi-funzionante di UI, utile per testing)


## Sprint Planning

Discussione riguardo le funzionalità da implementare. Divisione delle user stories in singoli task. Il frutto del planning è il documento sotto riportato ([Sprint Backlog](#sprint-backlog)).

### Sprint Backlog

Link al documento [Google Sheets](https://docs.google.com/spreadsheets/d/1ZAjVjeWJWjEz5rJLf0U2dwQ53uXOzJIoNrzuK5S1dCQ/edit?usp=sharing)

## Test Cases

Link al documento [Google Sheets](https://docs.google.com/spreadsheets/d/1oDi7OsawLKL-MzYElj6Erw3j9y2Rozr0RmVYbJYK1u0/edit?usp=sharing)

## Sprint Review

Durante questo primo sprint sono state implementate le funzionalità di base dell'applicazione:
- login/registrazione
- caricamento immagine
- recupero galleria immagini

Le funzionalità implementate sono state testate da tutti i membri del team, e sono risultate funzionanti.

La principale sofferenza di questo sprint, come era stato previsto, è la parte che riguarda l’UI, dato che le funzionalità vengono presentate con un'esperienza utente ancora molto rudimentale e con necessità di miglioramenti (il front end è minimale).

## Product Backlog Refinement

Cambiamenti al product backlog:
- invertite le priorità degli elementi con ID 4 (Interazione con la community) e ID 5 (Galleria)

## Sprint Retrospective

Durante questo sprint sono state sperimentate tecniche di sviluppo agile. Durante la riunione di sprint retrospective sono state effettuate alcune osservazioni riguardo alle metodologie di sviluppo adottate dal team:
- Aggiornarsi costantemente, comunicare nuove funzionalità sviluppati e/o cambiamenti effettuati, è di vitale importanza per lo sviluppo di codice di alta qualità.
- Stimare il tempo necessario per completare un task (sprint backlog) non è sempre banale. Spesso è meglio sovrastimare.
- È importante avere una repository sempre aggiornata, incluse le feature branches utilizzate per lo sviluppo da altri membri del team. Questo consente di poter visualizzare immediatamente la direzione nella quale sta progredendo lo sviluppo. Lo stesso discorso vale per la documentazione delle API.
- Come ci aspettavamo, prioritizzando le funzionalità di backend/API, la UI è risultata molto rudimentale.

Qualche "spunto" per iniziare al meglio il prossimo sprint (#2):
- Definire nel dettaglio l'architettura/interfaccia di una funzionalità prima di iniziare a scrivere l'implementazione.
- Continuare a mantenere aggiornata la documentazione delle API.
