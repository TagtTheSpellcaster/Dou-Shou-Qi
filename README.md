# Dou Shou Qi -- Jungle Chess

![Versione](https://img.shields.io/badge/versione-1.4.3-2ea44f)
![Licenza](https://img.shields.io/badge/licenza-AGPL--3.0-blue)
![HTML5](https://img.shields.io/badge/HTML5-single--file-orange)
![CSS](https://img.shields.io/badge/CSS-Tailwind%20CSS-38BDF8)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E)
![Offline](https://img.shields.io/badge/modalit%C3%A0-offline-success)

Implementazione web di **Dou Shou Qi**, noto anche come *Jungle Chess* o
*Gioco della Giungla*: un gioco strategico per due giocatori ambientato
su una scacchiera con animali di diverso rango, fiumi, trappole e tane.

Il progetto è realizzato in un singolo file HTML. Non richiede
installazione, server, account o servizi esterni: è sufficiente aprire
`index.html` con un browser moderno.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Dou-Shou-Qi/)

## Caratteristiche

-   **Due modalità di gioco**
    -   Due giocatori sullo stesso dispositivo.
    -   Contro l'intelligenza artificiale.
-   **IA con ricerca Minimax e potatura Alpha-Beta**.
-   **Tre livelli di difficoltà**:
    -   Facile: profondità massima 2 semimosse, limite di 2.500 nodi.
    -   Normale: profondità massima 4 semimosse, limite di 18.000 nodi.
    -   Difficile: profondità massima 6 semimosse, limite di 30.000
        nodi.
-   **Ricerca iterativa**: conserva il risultato dell'ultima profondità
    completata se viene raggiunto il limite di nodi.
-   **Valutazione posizionale**: considera valore dei pezzi, avanzamento
    verso la tana avversaria, posizione centrale, esposizione nelle
    trappole, attività dei topi, minacce e mobilità.
-   **Suggerimento**: in modalità IA il giocatore può chiedere al motore
    di analizzare la posizione e indicare una mossa consigliata. Il
    suggerimento non esegue la mossa.
-   Registro delle mosse e riepilogo delle pedine catturate.
-   Legenda dei ranghi e indicazione visiva di tane, trappole, fiumi e
    mosse disponibili.
-   Interfaccia adattiva per desktop e schermi più piccoli.
-   CSS e font incorporati nel documento: nessuna dipendenza runtime da
    CDN.
-   Utilizzabile offline dopo aver salvato il file HTML sul dispositivo.

## Avvio

1.  Scaricare o clonare il repository.
2.  Aprire `index.html` con un browser moderno.
3.  Scegliere **Due Giocatori** oppure **Vs IA**.
4.  In modalità IA, selezionare il livello di difficoltà. Durante il
    proprio turno si può usare **Suggerimento** per ottenere una
    proposta di mossa.

Non è necessario eseguire `npm install`, avviare un server o compilare
il progetto.

## Regole del gioco

### Obiettivo

Ogni giocatore controlla otto animali. Lo scopo è raggiungere la **tana
avversaria**, situata al centro del lato opposto della scacchiera. Vince
il primo giocatore che entra nella tana avversaria.

La partita termina anche quando il giocatore di turno non dispone di
alcuna mossa legale: in questo caso vince l'avversario.

### Scacchiera e disposizione

La scacchiera è composta da **7 colonne e 9 righe**. I due eserciti
iniziano sui lati opposti.

Al centro si trovano: - due zone d'acqua, che formano i fiumi; - le
tane, una per ciascun giocatore; - tre trappole vicino a ciascuna tana.

Le caselle d'acqua, le tane e le trappole sono evidenziate
nell'interfaccia.

### Rango degli animali

Il rango determina quali animali possono catturarne altri. Dal più forte
al più debole:

    Rango Animale
  ------- ----------
        8 Elefante
        7 Leone
        6 Tigre
        5 Leopardo
        4 Lupo
        3 Cane
        2 Gatto
        1 Topo

Ogni animale può catturare un animale avversario di rango pari o
inferiore.

### Eccezione: topo ed elefante

Il **Topo** può catturare l'**Elefante**, nonostante abbia il rango più
basso. L'Elefante non può catturare il Topo.

Il Topo può catturare l'Elefante anche quando attacca dall'acqua.

### Trappole

Le trappole appartengono al giocatore che controlla la tana più vicina.

Quando un animale entra in una trappola avversaria, perde la propria
capacità difensiva: il suo valore difensivo diventa zero e può quindi
essere catturato da qualsiasi animale avversario.

Le trappole non indeboliscono gli animali che vi entrano quando si
tratta delle proprie trappole.

### Acqua e fiumi

Soltanto il **Topo** può entrare nelle caselle d'acqua.

I topi possono muoversi nell'acqua e attaccare: - altri topi che si
trovano nell'acqua; - animali che si trovano sulla terraferma, secondo
le regole di cattura.

Gli altri animali non possono entrare nelle caselle d'acqua.

### Salti di leone e tigre

Il **Leone** e la **Tigre** possono saltare un fiume in linea retta,
orizzontalmente o verticalmente.

Il salto viene impedito se nel tratto d'acqua attraversato si trova un
**Topo avversario**. Se il percorso è libero, l'animale atterra sulla
prima casella di terra oltre il fiume. La casella di arrivo deve essere
una destinazione legale.

### Movimento

Gli animali si muovono di una casella alla volta in orizzontale o
verticale, salvo i salti consentiti a leoni e tigri.

Non è consentito entrare nella propria tana. Una casella occupata da un
animale avversario può essere raggiunta soltanto se la cattura è
consentita.

## Intelligenza artificiale

L'IA è implementata in JavaScript e viene eseguita localmente nel
browser. Non utilizza modelli linguistici, API o servizi remoti.

Il motore impiega: - **Minimax**, per valutare le sequenze alternate di
mosse dei due giocatori; - **Alpha-Beta pruning**, per ridurre i rami di
ricerca che non possono migliorare il risultato; - **iterative
deepening**, per aumentare progressivamente la profondità di analisi; -
**ordinamento delle mosse**, per esaminare prima le mosse tatticamente
promettenti; - **tabella delle trasposizioni**, per riutilizzare
valutazioni di posizioni già incontrate durante la ricerca; - **limite
di nodi**, per contenere il costo computazionale.

La valutazione della posizione considera il materiale residuo, la
distanza dalla tana avversaria, il controllo della zona centrale, le
trappole, le possibilità di cattura e la mobilità.

La profondità indicata è il numero massimo di **semimosse** analizzate:
una semimossa corrisponde al turno di un singolo giocatore. Il limite di
nodi può interrompere la ricerca prima della profondità massima; in tal
caso viene mantenuto il miglior risultato completato.

## Tecnologie

-   HTML5
-   CSS
-   Tailwind CSS, incorporato nel file HTML
-   JavaScript senza framework
-   Font Inter, incorporato nel file HTML
-   SVG per le icone degli animali

Non sono necessarie dipendenze JavaScript esterne a runtime.

## Struttura del progetto

``` text
.
├── index.html
├── README.md
└── LICENSE
```

Il gioco, la grafica, gli stili e la logica sono contenuti in
`index.html`. `LICENSE` contiene il testo integrale della licenza GNU
AGPL versione 3.

## Changelog

### 1.4.3

-   Corretto un problema di impaginazione della legenda: i nomi degli
    animali restano visibili per intero.
-   Ridistribuito lo spazio disponibile nella legenda, eliminando la
    necessità della barra di scorrimento.
-   Aggiornata la versione mostrata nell'interfaccia.

### 1.4.2

-   Compattata la legenda per adattarla all'altezza disponibile nella
    finestra desktop.
-   Ridimensionati gli elementi della legenda e rimosso lo scorrimento
    interno.

### 1.4.1

-   Aggiunto il footer «OFFICINA DEGLI ENIGMI -- Dou Shou Qi».
-   Inserita la versione nella pill «Jungle Chess».

### 1.4.0

-   Introdotta un'intelligenza artificiale basata su Minimax e potatura
    Alpha-Beta.
-   Aggiunti livelli di difficoltà, valutazione posizionale, ordinamento
    delle mosse, ricerca iterativa e tabella delle trasposizioni.
-   Aggiunto il pulsante **Suggerimento**, che analizza la posizione per
    il giocatore umano senza eseguire la mossa.
-   Corretti i controlli relativi alle catture nelle trappole e alle
    interazioni tra Topo, Elefante e acqua.
-   Ottimizzato il layout desktop per adattare la scacchiera e i
    pannelli all'altezza della finestra.
-   Incorporati CSS e font nel file HTML, rimuovendo le dipendenze da
    CDN e rendendo il gioco utilizzabile offline.

### 0.9 -- Versione iniziale

-   Prima versione giocabile del Dou Shou Qi in HTML e JavaScript.
-   Modalità per due giocatori sullo stesso dispositivo.
-   Scacchiera 7 × 9 con animali, fiumi, trappole e tane.
-   Movimento, catture, ranghi degli animali e condizioni di vittoria.
-   Legenda dei ranghi, registro delle mosse e visualizzazione delle
    pedine catturate.

## Licenza

Questo progetto è distribuito secondo i termini della **GNU Affero
General Public License v3.0 (AGPL-3.0)**.

È possibile utilizzare, studiare, modificare e ridistribuire il software
nel rispetto delle condizioni della licenza. In particolare, la AGPL-3.0
prevede obblighi specifici anche per le versioni modificate rese
disponibili agli utenti attraverso una rete.

Il testo integrale è disponibile nel file [`LICENSE`](LICENSE) e sul
sito della Free Software Foundation:

https://www.gnu.org/licenses/agpl-3.0.html

------------------------------------------------------------------------

**OFFICINA DEGLI ENIGMI**\
Dou Shou Qi -- Versione 1.4.3
