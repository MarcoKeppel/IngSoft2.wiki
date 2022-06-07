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
- pagina del profilo utente

## Sprint Retrospective

Durante questo sprint sono state sperimentate tecniche di sviluppo agile. Durante la riunione di sprint retrospective sono state effettuate alcune osservazioni riguardo alle metodologie di sviluppo adottate dal team:
- È importante mantenere aggiornata l'assegnazione dei vari task, in modo da non creare confusione e sovrapposizione di lavoro (due persone che inconsapevolmente sviluppano la stessa funzionalità in contemporanea)
- È importante definire un branch workflow in modo dettagliato. Una definizione troppo larga risulta in problemi/confusione quando si deve andare a tracciare (ad esempio) un cambiamento.
- Ancora una volta, così come per lo sprint #1, prioritizzando le funzionalità di backend/API la UI è risultata molto rudimentale.

Qualche "spunto" per iniziare al meglio il prossimo sprint (#3):
- Definire un formato comune per Issues, Pull Requests, ..., in modo da rendere più coerenti Issues/PR creati da diversi membri del team. Questo aiuta ad identificare in maniera più efficiente i cambiamenti apportati al codice.

## Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato

### Tecnologie utilizzate

Per la realizzazione di questo progetto abbiamo utilizzato le seguenti tecnologie:
- Node.js
- Express
- Mongoose
- MongoDB (MongoDB Atlas)

Per la parte di testing:
- Jest
- Supertest
- Node-fetch

Per la parte di Continuous Integration e Continuous Deployment@
- Heroku
- GitHub Actions

Per il frontend è stato utilizzato del semplice HTML con JavaScript.

### Funzionamento CI/CD

Quando avviene un cambiamento al branch `main`, vengono eseguite le suites di test. Se tutti i test passano, viene eseguito il deploy automatico su Heroku.

Il funzionamento di tale azione automatizzata è descritto all'interno del file `.github/workflows/node.js.yml` presente nel repository.

### Diagramma infrastrutturale

![diagram](https://user-images.githubusercontent.com/33182847/172503183-e81a795c-8e5c-44aa-88aa-a4d8ee9a4e10.jpg)


## Conclusioni

Il progetto ci ha permesso di studiare a fondo il funzionamento di nodejs con il framework express e mettere in pratica le nozioni imparate sullo sviluppo agile e in team. Le feature di maggiore priorità sono state implementate e il testing si è rivelato cruciale per verificarne il funzionamento corretto.
