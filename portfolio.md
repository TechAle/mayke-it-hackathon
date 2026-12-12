---
name: Totality
tagline: Salute mentale, sotto forma di quest
description: App web nata al Mayke it hackathon, che trasforma piccole abitudini quotidiane in quest con ricompense, livelli e dialoghi con personaggi. Quattro persone, nessun backend, tutto nel browser.
highlight: Hackathon · programmazione
stack:
  - JavaScript
  - jQuery
  - Bootstrap
languages: [JavaScript, CSS]
types: [frontend, game]
priority: 5
status: finished
start_date: 2024-05
end_date: 2024-05
---

## Contesto

Totality è nata al Mayke it hackathon, con un tema dichiarato: la salute mentale. L'idea del gruppo era trasformare le piccole abitudini che fanno bene, camminare, dormire, scrivere, mangiare meglio, in quest di un gioco: ricevi un incarico, lo completi nella vita reale, guadagni esperienza e sali di livello.

Il risultato è una piccola esperienza narrativa: un personaggio ti accompagna, le conversazioni si sbloccano, e la progressione è visibile.

## Il mio ruolo

Ero il programmatore del gruppo, con altre tre persone (design, ricerca e storia). Ho scritto il front-end e la logica di gioco: il sistema delle quest con i loro sblocchi, le skill con livello ed esperienza, le schede karma, il motore delle conversazioni e la persistenza nello stato del browser.

## Cosa fa

- **Quest a catena**: incarichi giornalieri che si sbloccano uno dopo l'altro (livello 1, 5, 10), ognuno con la sua ricompensa in esperienza.
- **Skill**: aree come benessere fisico, sonno, conoscenza e immagine di sé, ognuna con livello ed esperienza.
- **Karma**: schede tematiche che registrano i progressi nei diversi ambiti.
- **Conversazioni**: dialoghi con personaggi, con storico e scelta della conversazione.
- **Intro cinematografica**: una sequenza iniziale che introduce il mondo e il tono dell'app.

## Architettura

Sito statico in HTML, CSS e JavaScript, con jQuery e Bootstrap. La logica è divisa per dominio: `quests/` contiene le definizioni delle quest e la loro gestione, `skillManager` e `karmaManager` tengono livelli ed esperienza, `conversations/` gestisce i dialoghi, `effectManager` le animazioni e `historyManager` la navigazione indietro.

Non c'è un backend: lo stato vive nei cookie del browser, quindi l'app funziona senza account e senza database. Il deploy è su GitHub Pages con un workflow di pubblicazione.

## Scelte tecniche

- **Contenuti come dati**: le quest sono oggetti con descrizione, tipo, prerequisito e ricompensa; aggiungere una quest significa aggiungere una voce, non scrivere logica.
- **Nessun backend**: tutto nel browser, quindi zero infrastruttura da mantenere. Il prezzo è che i dati restano su quel dispositivo.
- **Sblocchi a catena**: una quest dichiara quella che la precede, così la progressione è un dato e non una serie di `if` sparsi.
- **Deploy statico**: GitHub Pages pubblica a ogni push, quindi il progetto è sempre visitabile senza avviare nulla.

## Stato e limiti

Progetto di hackathon, concluso: è una demo completa, non un prodotto mantenuto.

I limiti sono quelli dell'evento: nessun account e nessuna sincronizzazione tra dispositivi, contenuti in inglese, e una sola campagna narrativa. Con più tempo, il passo successivo sarebbe spostare lo stato su un backend per non perderlo cambiando browser.
