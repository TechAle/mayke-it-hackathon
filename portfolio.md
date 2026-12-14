---
name: Totality
tagline: Abitudini quotidiane trasformate in quest
description: App web statica nata in un hackathon di un mese con quattro persone che non si conoscevano prima. 47 quest a catena, 10 skill, 9 schede e 4 dialoghi, senza backend, con il gruppo coordinato da me.
highlight: Hackathon · 47 quest · coordinamento
stack:
  linguaggi: [JavaScript]
  devops: [GitHub Actions]
types: [frontend, game]
priority: 2
status: finished
start_date: 2024-05
end_date: 2024-06
---

Quattro sconosciuti, un mese di tempo e nessun tutor, e la demo è arrivata in fondo.

## Contesto

Totality è nata al Mayke it hackathon, con un tema dichiarato: la salute mentale. L'idea del gruppo era trasformare le piccole abitudini che fanno bene, camminare, dormire, scrivere, mangiare meglio, in quest di un gioco: ricevi un incarico, lo completi nella vita reale, guadagni esperienza e sali di livello.

Il risultato è una piccola esperienza narrativa: un personaggio ti accompagna, le conversazioni si sbloccano, e la progressione è visibile.

## Il mio ruolo

Ero il programmatore e coordinavo il gruppo: quattro persone che non si conoscevano prima dell'hackathon, un mese di lavoro per arrivare alla demo. Nessuno ci diceva cosa fare: organizzazione, tempi e decisioni erano nostri. Le scelte tecniche le ho prese io, senza supervisione: nessuno del gruppo aveva mai fatto un progetto così, e non c'era un tutor a decidere per noi. Ho scritto il front-end e la logica di gioco: il sistema delle quest con i loro sblocchi, le skill con livello ed esperienza, le schede karma, il motore delle conversazioni e la persistenza nello stato del browser. Tenere insieme un gruppo nato da zero, con competenze diverse e una scadenza fissa, è stata la parte meno visibile e più difficile.

## Cosa fa

- **47 quest a catena**: incarichi giornalieri che si sbloccano uno dopo l'altro (livello 1, 5, 10), ognuno con la sua ricompensa in esperienza.
- **10 skill**: aree come benessere fisico, sonno, conoscenza e immagine di sé, ognuna con livello ed esperienza.
- **9 schede karma**: registrano i progressi nei diversi ambiti della vita quotidiana.
- **4 conversazioni**: dialoghi con personaggi, con storico delle scelte.
- **Intro cinematografica**: una sequenza iniziale che introduce il mondo e il tono dell'app.

## Architettura

Sito statico in HTML, CSS e JavaScript, circa 3.200 righe, con jQuery e Bootstrap. La logica è divisa per dominio: `quests/` contiene le definizioni delle quest e la loro gestione, `skillManager` e `karmaManager` tengono livelli ed esperienza, `conversations/` gestisce i dialoghi, `effectManager` le animazioni e `historyManager` la navigazione indietro.

Non c'è un backend: lo stato vive nei cookie del browser, quindi l'app funziona senza account e senza database. Il deploy è su GitHub Pages con un workflow di pubblicazione.

## Scelte tecniche

- **Contenuti come dati**: le quest sono oggetti con descrizione, tipo, prerequisito e ricompensa; aggiungere una quest significa aggiungere una voce, non scrivere logica.
- **Nessun backend**: tutto nel browser, quindi zero infrastruttura da mantenere. Il prezzo è che i dati restano su quel dispositivo.
- **Sblocchi a catena**: una quest dichiara quella che la precede, così la progressione è un dato e non una serie di `if` sparsi.
- **Deploy statico**: GitHub Pages pubblica a ogni push, quindi il progetto è sempre visitabile senza avviare nulla.

## Stato e limiti

Progetto di hackathon, concluso ma **completo**: si apre dal browser, si gioca dall'inizio alla fine e non ha bisogno di un server. Non è un prodotto mantenuto.

I limiti sono quelli dell'evento: nessun account e nessuna sincronizzazione tra dispositivi, contenuti in inglese, e una sola campagna narrativa. Con più tempo, il passo successivo sarebbe spostare lo stato su un backend per non perderlo cambiando browser.
