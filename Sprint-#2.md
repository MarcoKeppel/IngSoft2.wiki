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

- implementare più a fondo le funzionalità/API
- completare l'interfaccia utente, in modo da esporre tutte le funzionalità delle API
- implementare testing
- implementare continuous integration tramite GitHub Actions

## Sprint Planning

Discussione riguardo le funzionalità da implementare. Divisione delle user stories in singoli task. Il frutto del planning è il documento sotto riportato ([Sprint Backlog](#sprint-backlog)).

### Sprint Backlog

Link al documento [Google Sheets](https://docs.google.com/spreadsheets/d/1ZAjVjeWJWjEz5rJLf0U2dwQ53uXOzJIoNrzuK5S1dCQ/edit#gid=1090900742)

## Test Cases

Link al documento [Google Sheets](https://docs.google.com/spreadsheets/d/1oDi7OsawLKL-MzYElj6Erw3j9y2Rozr0RmVYbJYK1u0/edit?usp=sharing)

## Sprint Review

Durante questo secondo sprint sono state completate le funzionalità implementate (o parzialmente implementate) nel corso del primo sprint, e sono state aggiunte nuove funzionalità.

Le funzionalità implementate sono state testate dal team. È stato inoltre attivato un processo di testing automatico sul branch `main` tramite il framework Jest. Se i test passano correttamente, il progetto viene automaticamente caricato su Heroku. Tutto questo è possibile tramite GitHub Actions (https://github.com/MarcoKeppel/IngSoft2/actions).

Il front end è rimasto piuttosto rudimentale, seppur completamente funzionante. Il tempo è stato dedicato principalmente all'implementazione delle API.

## Product Backlog Refinement

Cambiamenti al product backlog:
- aggiunte alcune nuove funzionalità (`TODO:` descrivere quali, es. logout)

## Sprint Retrospective

Durante questo sprint sono state sperimentate tecniche di sviluppo agile. Durante la riunione di sprint retrospective sono state effettuate alcune osservazioni riguardo alle metodologie di sviluppo adottate dal team:
- Aggiornarsi costantemente, comunicare nuove funzionalità sviluppati e/o cambiamenti effettuati, è di vitale importanza per lo sviluppo di codice di alta qualità.
- Stimare il tempo necessario per completare un task (sprint backlog) non è sempre banale. Spesso è meglio sovrastimare.
- È importante avere una repository sempre aggiornata, incluse le feature branches utilizzate per lo sviluppo da altri membri del team. Questo consente di poter visualizzare immediatamente la direzione nella quale sta progredendo lo sviluppo. Lo stesso discorso vale per la documentazione delle API.
- Come ci aspettavamo, prioritizzando le funzionalità di backend/API, la UI è risultata molto rudimentale.

Qualche "spunto" per iniziare al meglio il prossimo sprint (#2):
- Definire un formato comune per Issues, Pull Requests, ..., in modo da rendere più coerenti Issues/PR creati da diversi membri del team. Questo aiuta ad identificare in maniera più efficiente i cambiamenti apportati al codice.
