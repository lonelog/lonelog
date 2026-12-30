---
title: Lonelog
subtitle: "Una notazione standard per registrare le tue sessioni di GDR solitario"
author: Roberto Bisceglie
version: 1.7.1
license: CC BY-SA 4.0
lang: it
---

## 1. Introduzione

Se hai mai giocato a un GDR in solitaria, conosci la sfida: sei nel bel mezzo di una scena emozionante, i dadi rotolano, gli oracoli rispondono alle domande e all'improvviso ti chiedi: come faccio a catturare tutto questo senza interrompere il flusso?

Forse hai provato a tenere un diario a mano libera (ma diventa subito disordinato), la prosa pura (ma perdi le meccaniche) o gli elenchi puntati (difficili da analizzare in seguito). Questo sistema di notazione offre un approccio diverso: una **notazione abbreviata leggera** che cattura gli elementi essenziali del gioco lasciando spazio a quanta (o poca) narrazione desideri.

### 1.1 Cosa fa Lonelog

Lonelog è un linguaggio condiviso per il gioco in solitaria. Che tu stia giocando a *Ironsworn*, a *Thousand Year Old Vampire*, a un GDR non pensato per il solitario usando Mythic GME o al tuo sistema casalingo, ti aiuta a:

- **Registrare cosa è successo** senza rallentare il gioco
- **Separare le meccaniche dalla finzione**, così chi legge vede come regole e oracoli hanno dato forma alla storia
- **Tracciare gli elementi in corso** come PNG, luoghi e fili della trama, e ritrovarli dopo molte sessioni
- **Condividere le tue sessioni** con altri giocatori solitari, che le leggono a colpo d'occhio perché i simboli sono standard
- **Cambiare scala**, da un'abbreviazione di una riga a un log narrativo completo, in un file Markdown o in un taccuino di carta

(Se conoscevi questo sistema come *Notazione per GDR Solitario*, vedi *Appendice E: Storia e Migrazione*.)

### 1.2 Come Usare Questa Notazione

Lonelog è una **cassetta degli attrezzi, non un libro di regole**. Il sistema è completamente modulare: prendi ciò che funziona per te e lascia il resto.

Al suo centro ci sono solo **cinque simboli** (vedi *Sezione 3: Notazione di Base*). Sono scelti con cura per evitare conflitti con la formattazione markdown e gli operatori di confronto. Questi sono il linguaggio minimo di gioco:

- `@` per le azioni del giocatore
- `?` per le domande all'oracolo
- `d:` per i tiri delle meccaniche
- `->` per i risultati di oracolo e dadi
- `=>` per le conseguenze

È tutto. **Il resto è opzionale.**

Scene, intestazioni di campagna, intestazioni di sessione, thread, orologi, estratti narrativi: sono tutti miglioramenti che puoi aggiungere quando servono al tuo gioco. Vuoi tracciare una lunga campagna? Aggiungi le intestazioni di campagna. Devi seguire trame complesse? Usa i tag dei thread. Giochi una rapida one-shot? Limitati ai cinque simboli di base.

Il sistema funziona a cerchi concentrici:

- **Notazione di Base** (obbligatoria): Azioni, Risoluzioni, Conseguenze
- **Livelli Opzionali** (da aggiungere al bisogno): Elementi Persistenti, Tracciamento dei Progressi, Note, ecc.
- **Struttura Opzionale** (per l'organizzazione): Intestazione Campagna, Intestazione Sessione, Scene

**Inizia in piccolo.** Prova la notazione di base per una scena. Se scatta qualcosa, ottimo: continua. Se hai bisogno di altro, aggiungi ciò che ti aiuta. Le tue note devono servire il tuo gioco, non il contrario.

**Una nota sulla licenza:** Quest'opera è rilasciata sotto licenza CC BY-SA 4.0, che copre la specifica Lonelog stessa, cioè questo documento. I log di sessione, gli actual play e gli altri contenuti che crei con la notazione Lonelog sono opera tua e non sono soggetti a questa licenza. Scrivi, pubblica e licenzia le tue sessioni come preferisci.

### 1.3 Quick Start: La Tua Prima Sessione

Non hai mai usato una notazione prima d'ora? Ecco tutto ciò di cui hai bisogno:

```
S1 *La tua scena iniziale*
@ Azione che compi
d: il risultato del tuo tiro -> Successo o Fallimento
=> Cosa succede di conseguenza

? Domanda che poni all'oracolo
-> Risposta dell'oracolo
=> Cosa significa nella storia
```

**Ecco fatto!** Tutto il resto è opzionale. Prova per una scena e vedi come ti trovi.

#### Esempio Quick Start

```
S1 *Vicolo buio, mezzanotte*
@ Superare la guardia furtivamente
d: Furtività 4 vs CD 5 -> Fallimento
=> Calcio una bottiglia. La guardia si gira!

? Mi vede chiaramente?
-> No, ma...
=> Si insospettisce e si incammina verso il rumore
```

## 2. Formati Digitali vs Analogici

Questa notazione funziona **sia in file markdown digitali che in taccuini analogici**. Scegli il formato che meglio si adatta al tuo stile di gioco.

### 2.1 Formato Digitale (Markdown)

Nei file markdown digitali:

- **Metadati della campagna** → YAML front matter (in cima al file)
- **Titolo della Campagna** → Intestazione di livello 1
- **Sessioni** → Intestazioni di livello 2 (`## Sessione 1`)
- **Scene** → Intestazioni di livello 3 (`### S1`)
- **Notazione di base e tracciamento** → Blocchi di codice, per facilitare copia e analisi
- **Narrativa** → Prosa normale tra i blocchi di codice

> **Nota:** Quando usi il markdown digitale, racchiudi sempre la notazione in blocchi di codice (`` ``` ``). Questo previene conflitti con la sintassi Markdown e assicura che simboli come `=>` siano visualizzati correttamente. Alcune estensioni Markdown (Mermaid, plugin di Obsidian) potrebbero interpretare `=>` fuori dai blocchi di codice.

### 2.2 Formato Analogico (Taccuini)

Nei taccuini cartacei:

- Scrivi intestazioni e metadati direttamente come mostrato
- La notazione di base funziona in modo identico, ma senza i delimitatori dei blocchi di codice
- Usa gli stessi simboli e la stessa struttura
- Parentesi e tag aiutano a scorrere le pagine cartacee

### 2.3 Rientri

I rientri sono opzionali sia nel formato digitale che in quello analogico. Non hanno alcun significato strutturale: quel lavoro lo fanno i simboli e i marcatori della notazione. Rientrare le righe collegate di una sequenza può però rendere la struttura visibile a colpo d'occhio, ed è consigliato quando aiuta.

```
@ Cercare negli archivi
    d: Investigazione d6=5 vs CD 4 -> Successo
    => Trovo i manifesti di spedizione. [L:Archivio|perquisito]
    [N:Viktor|implicato]
    [Thread:La Spedizione|attivo]
```

Su carta, usa i rientri che ti vengono naturali. Sono un aiuto alla lettura, non una regola.

### 2.4 Esempi di Formato

#### Markdown digitale

````markdown
## Sessione 1
*Data: 03-09-2025 | Durata: 1h30*

### S1 *Biblioteca scolastica dopo l'orario di chiusura*

```
@ Intrufolarsi per controllare gli archivi
d: Furtività d6=5 vs CD 4 -> Successo
=> Entro inosservato. [L:Biblioteca|buia|silenziosa]
```
````

#### Taccuino analogico

```
=== Sessione 1 ===
Data: 03-09-2025 | Durata: 1h30

S1 *Biblioteca scolastica dopo l'orario di chiusura*
@ Intrufolarsi per controllare gli archivi
d: Furtività d6=5 vs CD 4 -> Successo
=> Entro inosservato. [L:Biblioteca|buia|silenziosa]
```

Entrambi i formati usano una notazione identica: cambia solo l'involucro.

## 3. Notazione di Base

Questo è il cuore del sistema: i simboli che userai in quasi ogni scena. Tutto il resto in questo documento è opzionale, ma questi elementi fondamentali sono ciò che fa funzionare la notazione.

Ci sono solo cinque simboli da ricordare, e rispecchiano il flusso naturale del gioco in solitaria: compi un'azione o poni una domanda, la risolvi con le meccaniche o con un oracolo, quindi registri cosa accade come risultato.

**Dove vanno i simboli.** Nella **forma standard**, ogni elemento (`@`, `?`, `d:`, `tbl:`, `->`, `=>`) inizia una propria riga, come in tutti gli esempi qui sotto. Nella **forma compatta**, gli elementi si susseguono su una sola riga, purché ogni simbolo sia preceduto da uno spazio; lo spazio *dopo* il simbolo è opzionale. La forma compatta serve per il gioco veloce ed è mostrata in §6.1.

### 3.1 Azioni

Nel gioco in solitaria, l'incertezza deriva da due fonti distinte: **non sai se il tuo personaggio può fare qualcosa** (le meccaniche), o **non sai cosa fa il mondo** (l'oracolo).

Questa distinzione è fondamentale. Quando sferri un colpo di spada, usi le meccaniche per vedere se colpisci. Quando ti chiedi se ci siano guardie nelle vicinanze, interroghi l'oracolo. Entrambe le situazioni creano incertezza, ma si risolvono diversamente.

La notazione riflette questo con due simboli diversi, uno per ogni tipo di azione.

Il simbolo `@` rappresenta te, il giocatore, che agisci nel mondo di gioco. Pensalo come "in questo momento, io...". È visivamente distinto dagli operatori di confronto, quindi rende i tuoi log più chiari ed evita confusione quando registri i tiri di dado.

**Azioni del giocatore (meccaniche):**

```
@ Scassinare la serratura
@ Attaccare la guardia
@ Convincere il mercante
```

**Domande al mondo / al Master (oracolo):**

```
? C'è qualcuno all'interno?
? La corda regge?
? Il mercante è onesto?
```

#### 3.1.1 Più Attori

Quando giochi con più di un personaggio (un gruppo di PG, un PG con un compagno, o una scena in cui vuoi registrare esplicitamente le azioni dei PNG), usa `@(Nome)` per attribuire un'azione a un attore specifico. Il semplice `@` indica sempre il PG principale (o predefinito).

| Attore | Formato | Esempio |
|--------|---------|---------|
| PG principale | `@ Azione` | `@ Scassinare la serratura` |
| PG con nome | `@(Nome) Azione` | `@(Elara) Copre la porta` |
| Compagno / PNG alleato | `@(Nome) Azione` | `@(Jonah) Distrae la guardia` |
| Guida/Assistenza | `@(A > B) Azione` | `@(Elara > Jonah) Aiuta nella scalata` |
| Azione congiunta | `@(A+B) Azione` | `@(Elara+Jonah) Forzano la porta` |

```
@ Scivolare nell'archivio
@(Jonah) Fa la guardia alla porta
d: Furtività d6=5 vs CD 4 -> Successo
=> Siamo dentro senza aver dato l'allarme.
```

Questa convenzione non richiede nuovi simboli: estende semplicemente `@` con una parentesi che identifica chi agisce.

**Guida/Assistenza**: usa `@(A > B)` quando un personaggio ne aiuta un altro e il gioco ha una meccanica formale di assistenza (la mossa *Aiutare* dei PbtA, *Aid your Ally* di Ironsworn, ecc.). `A` è chi aiuta; `B` effettua il tiro. Qui `>` significa "assiste" e non è un operatore di confronto.

```
@(Elara > Jonah) Elara tiene ferma la corda mentre Jonah si arrampica
d: Atletica d6+1 vs CD 4 -> Successo
=> Jonah raggiunge la sporgenza. Elara lo segue.
```

**Azione congiunta**: usa `@(A+B)` quando due personaggi contribuiscono insieme a un unico tiro, senza una chiara distinzione tra chi guida e chi assiste.

```
@(Elara+Jonah) Forzano la porta sbarrata
d: Forza 2d6 (prendi il più alto) vs CD 5 -> Successo
=> La sbarra va in schegge. Sono passati.
```

**Quando usarla:** Ogni volta che, per chiarire chi sta agendo, servirebbe comunque una spiegazione in prosa: gioco cooperativo in solitaria, giochi con un gruppo, o scene in cui l'azione di un compagno ha una propria risoluzione meccanica.

**Nota:** Il Combat Add-on (§4 Actor Actions) espande questa convenzione per gli scontri tattici: aggiunge le attribuzioni per nemici e gruppi e la integra con il tracciamento dei round.

### 3.2 Risoluzioni

Una volta dichiarata un'azione (`@`) o posta una domanda (`?`), devi risolvere l'incertezza. Qui è dove il sistema di gioco o l'oracolo ti danno una risposta.

Esistono due tipi di risoluzioni: **meccaniche** (quando tiri i dadi o applichi le regole) e **risposte dell'oracolo** (quando fai una domanda al mondo di gioco).

#### 3.2.1 Tiri delle Meccaniche

Il prefisso `d:` indica un tiro o una regola che **dà un verdetto**: successo o fallimento, sì o no, o un grado dell'uno o dell'altro. Ogni parte della riga è opzionale, tranne `d:` e l'esito dopo `->`; l'esito si può omettere solo quando il totale è già il risultato, come quando generi una caratteristica. L'ordine abituale è:

```
d: [Etichetta] <dadi>[+mod]=<totale> [vs <bersaglio>] -> <esito>
```

L'etichetta dice per cosa hai tirato, l'espressione di dadi dice cosa hai tirato, `=` dà il totale, `vs` indica contro cosa hai tirato e `->` dà il verdetto.

```
d: Furtività d6=5 vs CD 4 -> Successo
d: Scassinare d20+3=17 vs CD 15 -> Successo
d: Colpire 2d6+2=9 -> Colpito
d: d100=42 -> Successo parziale
d: Hackerare il terminale (spendi 1 Equipaggiamento) -> Successo
```

L'ultima riga non ha alcun dado: `d:` copre qualsiasi meccanica di risoluzione, compreso spendere risorse o pescare carte. Per tenere o scartare dadi, dadi esplosivi, pool di dadi e risultati dei singoli dadi, vedi il **Dice Notation Add-on**.

#### Abbreviazione di confronto

Quando ciò che conta è il confronto, puoi scriverlo con gli operatori al posto di `vs`:

| Operatore | Significato | Esempio |
|-----------|-------------|---------|
| `≥` o `>=` | eguaglia o supera il bersaglio | `d: 5≥4 -> Successo` |
| `<` | non raggiunge il bersaglio | `d: 2<4 -> Fallimento` |
| `≤` o `<=` | è uguale o inferiore al bersaglio, nei sistemi roll-under | `d: d20=8 ≤ 12 -> Successo` |
| `vs` | neutro: "contro"; è l'esito a dire chi ha vinto | `d: 5 vs CD 4 -> Successo` |

Scrivi il confronto in modo che sia vero: `4≥5` non è mai un modo di scrivere "4 contro 5".

L'esito si può abbreviare in `S` (Successo) o `F` (Fallimento). Anche l'abbreviazione va dopo `->`:

```
d: 5≥4 -> S
d: 2<4 -> F
```

#### 3.2.2 Risposte dell'Oracolo

Il simbolo `->` dichiara un esito: "ecco com'è andata". Su una riga `d:` porta il verdetto di un tiro. Su una riga propria porta la risposta a una domanda all'oracolo.

La risposta di un oracolo si può registrare in tre forme equivalenti. Scegli quella adatta a quanto conta il tiro:

| Forma | Esempio | Usala quando |
|-------|---------|--------------|
| Completa | `d: d100=60 vs 35 -> No` | Contano sia il tiro che il bersaglio, ad es. nei log condivisi o con oracoli basati sulla probabilità |
| Compatta | `-> No, ma... (d6=3)` | Vuoi registrare il tiro ma non il bersaglio |
| Essenziale | `-> No, ma...` | Conta solo la risposta |

```
? Vedono Phoebe? (Improbabile)
d: d100=60 vs 35 -> No
=> Distratti, ma una guardia si sofferma. [N:Guardia|vigile]

? C'è qualcuno in casa?
-> Sì (d6=5)
=> Dentro le luci sono accese.
```

**La probabilità va sulla domanda**, perché descrive ciò che hai chiesto, non il tiro: `? La corda regge? (Probabile)`.

Una parentesi subito dopo una risposta, senza etichetta, è sempre un riferimento al tiro.

#### Abbreviazioni delle risposte

Per i log compatti, questi codici rappresentano le risposte più comuni degli oracoli. Sono gli stessi della specifica inglese (`Y` sta per *Yes*, `N` per *No*), così un log compatto si legge allo stesso modo in ogni lingua:

| Codice | Significato | Codice | Significato |
|--------|-------------|--------|-------------|
| `Y` | Sì | `N` | No |
| `Ya` | Sì, e… | `Na` | No, e… |
| `Yb` | Sì, ma… | `Nb` | No, ma… |
| `Yx` | Sì eccezionale | `Nx` | No eccezionale |

```
? Visto? -> Nb (3)
```

Le risposte che non rientrano in una scala sì/no si scrivono per esteso: `-> Parzialmente`, `-> Con un costo`, `-> Colpo forte`.

#### Verdetti e contenuti: `d:` o `tbl:`?

I risultati casuali svolgono uno di due compiti, e il prefisso dice al lettore quale:

- **`d:` dà un verdetto.** Ha funzionato? È così? L'esito è successo o fallimento, sì o no, o un grado dell'uno o dell'altro.
- **`tbl:` dà un contenuto.** Che cos'è? Chi è? Cosa succede? L'esito è una cosa, un nome, un evento, un tratto.

Il numero di dadi non conta in nessuno dei due casi. Un tiro o cinque, se ciò che ottieni è un contenuto, è `tbl:`.

```
? La guardia mi nota? (Improbabile)
d: d100=60 vs 35 -> No

? Cosa sconvolge la scena?
tbl: Evento Mythic
  Focus: d100=78 -> Azione di un PNG
  Significato: d100=34 -> Tradire
```

`tbl:` è trattato per intero in §4.3.

### 3.3 Conseguenze

Registra il risultato narrativo dopo i tiri usando `=>`. Il simbolo mostra le conseguenze che scaturiscono da azioni e risoluzioni. La doppia freccia visualizza come gli eventi si susseguono nella tua storia.

```
=> La porta si apre cigolando, ma il rumore riecheggia nel corridoio.
=> La guardia mi vede e dà l'allarme.
=> Trovo un diario nascosto con un indizio cruciale.
```

#### Conseguenze multiple

Puoi concatenare più righe di conseguenze per effetti a cascata:

```
d: Scassinare 5≥4 -> Successo
=> La porta si apre
=> Ma i cardini stridono rumorosamente
=> Le guardie nella stanza accanto sentono [Clock:Allerta 1/6]
```

La maggior parte delle azioni ha una sola conseguenza chiara. Concatena più righe quando un grande successo o un grande fallimento ha effetti a catena.

### 3.4 Sequenze d'Azione Complete

Ecco come si combinano gli elementi di base:

#### Sequenza guidata dalle meccaniche

```
@ Scassinare la serratura
d: d20+Scassinare=17 vs CD 15 -> Successo
=> La porta si apre cigolando, ma il rumore riecheggia nel corridoio.
```

#### Sequenza guidata dall'oracolo

```
? C'è qualcuno all'interno?
-> Sì, ma... (d6=4)
=> C'è qualcuno, ma è distratto.
```

#### Sequenza combinata

```
@ Superare le guardie furtivamente
d: Furtività 2<4 -> Fallimento
=> Il mio piede colpisce un barile. [Clock:Allerta 2/6]

? Mi vedono?
-> No, ma... (d6=3)
=> Sono distratte, ma una guardia si sofferma nelle vicinanze. [N:Guardia|vigile]
```

## 4. Livelli Opzionali

Hai le basi: azioni, tiri e conseguenze. Per un gioco semplice bastano. Ma le campagne più lunghe hanno spesso bisogno di altro: PNG che riappaiono, fili della trama che si intrecciano tra le sessioni, progressi che si accumulano nel tempo.

Questa sezione copre gli **elementi di tracciamento** che ti aiutano a gestire la complessità. Sono tutti opzionali. Se stai giocando un mistero one-shot, potresti non aver bisogno di nulla di tutto questo. Se stai conducendo una vasta campagna con dozzine di PNG e molteplici fili della trama, probabilmente ne vorrai usare la maggior parte.

Scegli in base a ciò di cui la tua campagna ha bisogno.

### 4.1 Elementi Persistenti

Man mano che la tua campagna cresce, certi elementi rimangono: PNG che riappaiono, luoghi in cui ritorni, minacce in corso, domande della storia che attraversano più sessioni. Questi sono i tuoi **elementi persistenti**.

I tag ti permettono di tracciarli in modo coerente tra scene e sessioni. Il formato è semplice: parentesi quadre, un prefisso di tipo, un nome e dettagli opzionali. Così: `[N:Jonah|amichevole|ferito]`.

**Perché usare i tag?**

- **Ricercabilità**: Trova ogni scena in cui appare Jonah
- **Coerenza**: Fai riferimento ai PNG sempre nello stesso modo
- **Tracciamento dello stato**: Vedi come cambiano gli elementi nel tempo
- **Aiuto per la memoria**: Ricorda i dettagli dopo settimane

Non devi taggare tutto, solo ciò che conta per la tua campagna. Un mercante casuale che non vedrai mai più? Chiamalo semplicemente "il mercante" nella prosa. Un cattivo ricorrente? Taggalo di sicuro.

Ogni tag ha un nome dopo il prefisso di tipo, anche per i personaggi del giocatore: `[PG:Alex|PF 6]`, mai `[PG:PF 6]`.

**I tag si accumulano.** Un tag successivo si aggiunge a ciò che già si sa dell'elemento; non devi mai ripetere tutto. Quattro regole coprono ogni cambiamento:

1. **I valori semplici si sommano.** Usa `-valore` per rimuoverne uno e `vecchio>nuovo` per sostituirne uno.
2. **Una categoria contiene un solo stato.** Un valore scritto come `categoria:valore` (§4.1.7) sostituisce tutto ciò che quella categoria conteneva nei tag precedenti. Usala per tutto ciò che può essere una cosa sola alla volta: una condizione, una posizione, un umore.
3. **I numeri si impostano o si modificano.** `PF 6` imposta un valore; `PF-2` o `PF+3` lo modifica.
4. **Anche le quantità sono numeri.** `×12` è una quantità: una nuova quantità sostituisce la vecchia, e `×-1` o `×+2` la modifica.

- `[N:Jonah|amichevole|ferito]` — Stabilisce che Jonah è amichevole e ferito
- `[N:Jonah|catturato]` — Aggiunge *catturato*; Jonah è ancora amichevole e ferito
- `[N:Jonah|-ferito]` — Rimuove *ferito*
- `[N:Jonah|amichevole>ostile]` — Sostituisce *amichevole* con *ostile*
- `[N:Guardia|stato:allerta]` poi `[N:Guardia|stato:priva di sensi]` — La guardia ora è priva di sensi, e non più in allerta
- `[PG:Alex|PF-2|Oro-5]` — Riduce i PF di 2 e l'Oro di 5
- `[N:Banditi|×6]` poi `[N:Banditi|×4]` — Sei banditi, poi quattro; il nome resta lo stesso

All'interno di un tag, `>` e `→` significano la stessa cosa; usa quello che riesci a digitare. Tieni le quantità fuori dai nomi: `[N:Banditi|×6]`, non `[N:Banditi×6]`, così l'elemento mantiene una sola identità mentre i numeri cambiano. Per azzerare del tutto un elemento, riscrivilo come tag multi-riga (§4.1.8), che si legge come un blocco di stato completo.

Ecco i principali tipi di elementi persistenti che potresti tracciare:

#### 4.1.1 PNG (Personaggi Non Giocanti)

```
[N:Jonah|amichevole|ferito]
[N:Guardia|vigile|armata]
[N:Mercante|sospettoso]
```

Aggiorna i PNG con le regole di accumulo viste sopra. Un `+` iniziale (`[N:Jonah|+catturato]`) è ammesso quando vuoi sottolineare che qualcosa è nuovo, ma significa la stessa cosa di `[N:Jonah|catturato]`.

#### 4.1.2 Luoghi

```
[L:Faro|in rovina|tempestoso]
[L:Biblioteca|buia|silenziosa]
[L:Taverna|affollata|rumorosa]
```

#### 4.1.3 Eventi

Un tag evento segna **qualcosa di importante che è accaduto**: una svolta che vorrai ritrovare.

```
=> Il ponte cede alle mie spalle. [E:Crollo del Ponte]
=> Il duca è morto. [E:Duca Assassinato]
```

Cerca `[E:` in una campagna e ne ottieni le pietre miliari. Tutto ciò che *si accumula* verso un risultato è invece un orologio, un tracciato o un timer (§4.2).

(I log scritti prima della v1.7 possono usare `[E:Nome X/Y]` con un contatore. Leggilo come `[Clock:Nome X/Y]`.)

#### 4.1.4 Fili della Trama (Thread)

```
[Thread:Trovare la sorella di Jonah|Aperto]
[Thread:Scoprire la cospirazione|Aperto]
[Thread:Fuggire dalla città|Chiuso]
```

I thread tracciano le principali domande o gli obiettivi della storia. Stati comuni:

- `Aperto` — thread attivo
- `Chiuso` — thread risolto
- `Abbandonato` — thread lasciato cadere
- Sono ammessi stati personalizzati (es. `Urgente`, `Sottofondo`)

Un thread ha un solo stato alla volta, quindi cambialo sostituendolo: `[Thread:Fuggire dalla città|Aperto>Chiuso]`.

#### 4.1.5 Personaggio del Giocatore (PG)

```
[PG:Alex|PF 8|Stress 0|Equip:Torcia,Taccuino]
[PG:Elara|PF 15|Munizioni 3|Stato:Ferita]
```

**Aggiornamento delle statistiche del PG:**

- `[PG:Alex|PF 8]` — Imposta i PF a 8
- `[PG:Alex|PF-2]` — Riduce i PF di 2, a 6
- `[PG:Alex|PF 6]` — Imposta i PF a 6, lo stesso risultato scritto in modo esplicito
- `[PG:Alex|PF+3|Stress-1]` — Più cambiamenti insieme

#### 4.1.6 Tag di Riferimento

Per fare riferimento a un elemento già stabilito senza ripeterne i tag, metti `#` prima del tipo. La prima menzione stabilisce l'elemento:

```
[N:Jonah|amichevole|ferito]
```

Più avanti nel log, un riferimento rimanda a esso:

```
[#N:Jonah]
```

Il simbolo `#` funziona con ogni tipo di tag: `[#L:Faro]`, `[#Thread:Mistero del Faro]`, `[#Clock:Allerta]`. Indica che questo elemento è stato definito in precedenza. Usalo per:

- Mantenere sintetiche le menzioni successive
- Segnalare ai lettori di guardare indietro per il contesto
- Mantenere la ricercabilità (l'ID "Jonah" appare ancora)

**Quando usare i tag di riferimento:**

- Prima menzione: Tag completo con dettagli `[N:Nome|tag]`
- Menzioni successive nella stessa scena: Opzionale, usa il buon senso
- Menzioni successive in scene/sessioni diverse: Usa `[#N:Nome]` per segnalare il riferimento
- Cambiamenti di stato: Togli il `#` e mostra i nuovi tag `[N:Nome|nuovi_tag]`

#### 4.1.7 Categorie di Tag

Quando un tag contiene valori di tipi distinti, raggruppali con prefissi di categoria. Il nome della categoria è seguito da `:` e poi da un elenco, separato da virgole, dei valori che vi appartengono:

```
[PG:Jonah|tratto:amichevole,curioso|stato:ferito|stat:PF 8]
[N:Guardia|ruolo:sentinella|stato:armata,allerta]
```

Le categorie sono libere: usa le etichette del vocabolario del tuo gioco. Sono utili soprattutto nei giochi in cui i tag hanno tipi espliciti (come i Power Tag e i Weakness Tag di City of Mist, o gli Aspetti e le abilità di Fate). I tag semplici senza prefisso di categoria funzionano esattamente come prima. Queste due righe contengono le stesse informazioni, la seconda raggruppate:

```
[N:Jonah|amichevole|ferito]
[N:Jonah|tratto:amichevole|stato:ferito]
```

Una categoria contiene un solo stato: riscriverla sostituisce ciò che conteneva (§4.1). `[N:Jonah|stato:catturato]` significa che Jonah ora è catturato e non è più ferito. Quando una categoria contiene un elenco, riscrivi l'elenco, oppure aggiungi e togli singole voci con `+` e `-` al suo interno:

- `[PG:Jonah|tratto:amichevole,curioso]` — Jonah è amichevole e curioso
- `[PG:Jonah|tratto:+spericolato]` — Amichevole, curioso e spericolato
- `[PG:Jonah|tratto:-curioso]` — Amichevole e spericolato

Se le voci sono lunghe, ripeti la categoria **all'interno dello stesso tag** invece di usare le virgole. Le voci formano un unico elenco: `[Scenario:Incursione|regola:Combattimento notturno|regola:Rinforzi con 6+]` ha due regole. Una virgola separa sempre le voci, quindi non usarla dentro una voce.

Un numero con etichetta è lo stesso numero con o senza categoria. Dopo `[PG:Jonah|stat:PF 8, Stress 2]`, scrivi `[PG:Jonah|PF-2]` per ridurre i PF a 6; lo Stress resta a 2.

#### 4.1.8 Tag Multi-riga

Per i personaggi con molti tag, la forma a riga singola può diventare difficile da leggere. Spezza un tag su più righe usando lo stesso separatore `|`, con la parentesi di chiusura `]` su una riga propria:

```
[PG:Jonah
  | tratto: amichevole, curioso, spericolato
  | debolezza: ingenuo, facilmente distratto
  | stato: ferito
  | stat: PF 8, Stress 2
]
```

La forma multi-riga e quella a riga singola sono equivalenti: usa quella che risulta più leggibile al livello attuale di complessità. I tag multi-riga sono naturali all'inizio della sessione (schede del personaggio e blocchi di stato) o ogni volta che lo stato di un personaggio diventa abbastanza complesso da giustificarli.

**Formato analogico:** Rientra le righe di continuazione e disegna la parentesi di chiusura alla fine dell'ultima riga:

```
[PG:Jonah
  tratto: amichevole, curioso | stato: ferito
  stat: PF 8, Stress 2]
```

#### 4.1.9 Contesto del Tiro

Quando un tiro attinge a tag, tratti o modificatori situazionali specifici, soprattutto in giochi ricchi di tag come i PbtA o City of Mist, elencali **prima dei dadi**: `+[…]` per ciò che aiuta, `-[…]` per ciò che ostacola.

```
d: Investigare +[Gentile con gli altri, Ingenuo] 2d6=8 -> Misto
d: Furtività +[copertura] -[ferito] d6=3 vs CD 4 -> Fallimento
d: Persuadere +[lingua d'argento] -[sospettoso] 2d6=9 -> Colpo Forte
```

Il contesto del tiro significa "questi tag sono **attivi per questo tiro**". È temporaneo: registra ciò che ha contribuito al tiro senza modificare lo stato persistente del personaggio, a differenza dell'aggiornamento `-tag` su una riga di tag autonoma (§4.1).

Usa i prefissi di categoria all'interno delle parentesi quando il tuo gioco distingue i tipi di modificatori:

```
d: Investigare +[potere: Gentile con gli altri, Ingenuo] -[debolezza: riluttante a parlare] 2d6=8 -> Misto
```

Le parentesi quadre *dopo* l'espressione di dadi appartengono al Dice Notation Add-on, che le usa per i risultati dei singoli dadi (`2d6[4, 4]=8`).

(I log scritti tra la v1.3 e la v1.6 mettono il contesto del tiro dopo i dadi, come in `d: Investigare 2d6 [Ingenuo] = 8`. Quella forma è ancora leggibile.)

**Quando usarlo:** Solo quando i tag attivi non sono ovvi dalla riga dell'azione, o quando il tuo sistema richiede di tracciare esplicitamente quali tag hanno contribuito a un tiro. Per la maggior parte dei giochi, la riga dell'azione da sola è sufficiente.

### 4.2 Tracciamento dei Progressi

Alcune cose nella tua campagna non accadono tutte in una volta: si accumulano nel tempo. Il rituale richiede dodici passi per essere completato. Il sospetto delle guardie cresce a ogni rumore che fai. Il tuo piano di fuga avanza lentamente. La riserva d'aria diminuisce.

Il tracciamento dei progressi ti offre un modo visivo per vedere queste forze che si accumulano. Tre formati gestiscono diversi tipi di progressione:

**Orologi** (si riempiono verso il completamento):

```
[Clock:Rituale 5/12]
[Clock:Sospetto 3/6]
```

**Usali per:** Minacce in aumento, incantesimi in preparazione, pericolo che si accumula. Quando l'orologio si riempie, succede qualcosa (di solito un male per te).

**Tracciati** (progressi verso un obiettivo):

```
[Track:Fuga 3/8]
[Track:Investigazione 6/10]
```

**Usali per:** I tuoi progressi nei progetti, l'avanzamento dei viaggi, gli obiettivi a lungo termine. Quando il tracciato si riempie, riesci in qualcosa.

**Timer** (contano alla rovescia verso lo zero):

```
[Timer:Alba 3]
[Timer:RiservaAria 5]
```

**Usali per:** Scadenze che si avvicinano, risorse che si esauriscono, pressione del tempo. Quando arrivano a zero, il tempo è scaduto.

**La differenza?** Orologi e tracciati salgono entrambi, ma gli orologi sono minacce (pieni sono un male) e i tracciati sono progressi (pieni sono un bene). I timer scendono e creano urgenza.

**Farli avanzare:** i tag di progresso portano il contatore subito dopo il nome. Scrivi il nuovo valore, oppure la variazione:

- `[Clock:Sospetto 3/6]` — Lo imposta a 3 su 6
- `[Clock:Sospetto+1]` — Lo fa avanzare di uno
- `[Track:Fuga+2]` — Due passi di progresso
- `[Timer:Alba-1]` — Un passo più vicino allo zero

Non devi tracciare tutto con i numeri. Usali solo quando l'accumulo conta per la tua storia e vuoi un modo concreto per misurarlo.

### 4.3 Tabelle Casuali e Generatori

Il gioco in solitaria vive di sorprese. A volte tiri su una tabella per vedere cosa trovi, o usi un generatore per creare un PNG al volo. Quando lo fai, è utile registrare cosa hai tirato, sia per trasparenza che per poter ricostruire la logica in seguito.

`tbl:` registra qualsiasi risultato casuale che **dà un contenuto**: una cosa, un nome, un evento, un tratto (§3.2.2). Un singolo tiro su una tabella semplice e un generatore a più fasi sono entrambi `tbl:`.

```
tbl: Bottino d100=42 -> Una spada spezzata
tbl: Umore del Mercante d20=15 -> Nervoso
tbl: PNG SWN d8=3,d10=7 -> Burbero / Pilota
```

Prima viene il nome della tabella, poi il tiro, poi `->` e il risultato. Il tiro è opzionale, e lo sono anche le virgolette attorno al risultato:

```
tbl: Bottino -> Una spada spezzata
```

**Integrazione con le domande all'oracolo:**

```
? Cosa trovo nel forziere?
tbl: Bottino d100=42 -> Una spada spezzata
=> Una lama antica, spezzata in due, con strane rune sull'elsa.
```

(I log scritti prima della v1.7 possono usare `gen:` per i generatori. Leggilo come `tbl:`.)

**Perché registrare i tiri?** Per tre ragioni:

1. **Trasparenza**: Se condividi il log, gli altri vedono il tuo processo
2. **Riproducibilità**: Puoi risalire a come hai ottenuto risultati sorprendenti
3. **Apprendimento**: Nel tempo, vedi quali tabelle usi di più

Detto questo, se giochi in modo rapido e informale, puoi saltare i dettagli del tiro e registrare solo il risultato: `tbl: Bottino -> Una spada spezzata`. La parte importante è la finzione, non la matematica.

#### 4.3.1 Definizioni di Tabelle Inline

Gli esempi precedenti presuppongono che la tua tabella si trovi altrove: un manuale, un supplemento, un file separato. Tiri, registri il risultato, e chi legge il tuo log deve fidarsi di te (o possedere lo stesso libro) per verificarlo.

Ma se la tabella l'hai creata tu? E se hai filtrato le opzioni da un insieme più ampio per adattarle alla tua campagna? E se stai giocando a un gioco in cui la generazione di contenuti *è* il gioco: sistemi come Bivius Companion, oracoli casalinghi o qualsiasi configurazione in cui lo spazio delle possibilità fa parte dell'atto creativo?

In questi casi, incorporare la tabella direttamente nel log lo rende **autonomo**. I lettori vedono l'intero spazio delle opzioni *e* il risultato. Nessun riferimento esterno, nessun "vedi pagina 47".

**Formato:**

```
tbl: NomeTabella (dado)
  1: Risultato uno
  2: Risultato due
  3: Risultato tre
  4: Risultato quattro
  5: Risultato cinque
  6: Risultato sei
```

Il nome della tabella e il tipo di dado vanno sulla prima riga. Ogni voce è rientrata, con il suo numero e il suo risultato. Una riga `tbl:` **senza** `->` è una definizione; una riga `tbl:` **con** `->` è un risultato. Tira sulla tabella normalmente:

```
tbl: NomeTabella d6=3 -> Risultato tre
```

**Esempio completo:**

```
tbl: Incontro nella Foresta (d6)
  1-2: Niente — silenzio inquietante
  3: Tracce di animali, fresche
  4: Accampamento abbandonato
  5: Viaggiatore sulla strada
  6: Qualcosa ti sta seguendo

? Cosa incontro sul sentiero della foresta?
tbl: Incontro nella Foresta d6=5 -> Viaggiatore sulla strada
=> Una figura incappucciata mi fa cenno di fermarmi. [N:Viaggiatore|sconosciuto|amichevole?]
```

**Quando definirle inline e quando rimandare all'esterno:**

- **Inline** — quando hai creato tu la tabella, quando è breve (circa 10 voci o meno), quando conta poterla condividere, o quando esiste solo nella tua testa
- **Esterno** — quando tiri su una tabella pubblicata che i lettori possono consultare, o quando la tabella è troppo lunga per includerla senza ingombrare il log

Definisci le tabelle che usi spesso una volta sola, all'inizio di una sessione o di una campagna, poi richiamale per nome durante il gioco:

```
tbl: Incontro nella Foresta d6=5 -> Viaggiatore sulla strada
```

Se la tabella è stata definita in precedenza nel log, i lettori possono tornare indietro per trovarla. Se è una tabella pubblicata, il nome e il tipo di dado danno abbastanza contesto per individuare la fonte.

#### 4.3.2 Set di Opzioni Filtrate

Alcuni giochi non usano tabelle numerate, ma elenchi curati da cui scegli o estrai. Potresti filtrare un insieme più ampio fino alle opzioni rilevanti per la tua scena, poi selezionare a caso o a intuito.

**Formato:**

```
tbl: NomeTabella [Opzione A, Opzione B, Opzione C, Opzione D]
```

Le parentesi quadre segnalano "queste sono le opzioni in gioco". Niente numeri, niente dadi: solo lo spazio delle possibilità.

**Tirare su un set filtrato:**

```
tbl: Umore [Teso, Malinconico, Speranzoso, Inquietante]
tbl: Umore -> Inquietante

tbl: Meteo [Sereno, Nebbia, Pioggia, Tempesta]
tbl: Meteo d4=2 -> Nebbia
=> Una fitta nebbia arriva dalla costa. La visibilità scende a zero.
```

**Costruire un set filtrato da una fonte più ampia:**

```
(fonte: temi di Bivius Companion, filtrati per questo arco narrativo)
tbl: Tema [Tradimento, Redenzione, Sacrificio, Segreti]

tbl: Tema -> Sacrificio
=> La scena si concentrerà su ciò a cui qualcuno è disposto a rinunciare.
```

**Filtraggio dinamico a metà sessione:**

```
tbl: Piste Disponibili [La soffiata del portuale, La lettera strappata, La stanza chiusa]
tbl: Piste Disponibili -> La lettera strappata
=> Seguo la pista della lettera che ho trovato nella Sessione 2.
[Thread:Lettera Strappata|Aperto]
```

La differenza chiave rispetto alle tabelle numerate: i set filtrati catturano *ciò che era disponibile*, non solo ciò che è stato scelto. È particolarmente prezioso quando condividi i log: i lettori vedono le strade non prese accanto a quella che hai scelto.

**Tirare su un elenco:** aggiungi un dado dopo il nome, e le voci sono numerate 1, 2, 3… nell'ordine in cui sono scritte. Il dado dovrebbe corrispondere alla lunghezza dell'elenco:

```
tbl: Ruolo PNG (d6) [Guardia, Mercante, Studioso, Mendicante, Nobile, Prete]
tbl: Ruolo PNG d6=2 -> Mercante
```

#### 4.3.3 Blocchi di Risultati Multi-riga

Alcuni generatori producono risultati composti: più assi di significato che insieme creano qualcosa di più grande di ogni singolo tiro. Un PNG potrebbe avere un ruolo, un tratto di personalità e una motivazione. Un luogo potrebbe avere una caratteristica, un'atmosfera e un segreto. Registrare ogni asse rende trasparente la logica creativa.

**Formato:**

```
tbl: NomeGeneratore
  Asse1: tiro -> risultato
  Asse2: tiro -> risultato
  Asse3: tiro -> risultato
```

Ogni asse è rientrato sotto il nome del generatore. I dettagli del tiro sono opzionali: includili quando conta la trasparenza, saltali quando conta la velocità.

**Esempio di generatore di PNG:**

```
tbl: PNG (personalizzato)
  Ruolo: d6=3 -> Mercante
  Tratto: d6=5 -> Riservato
  Desiderio: d6=1 -> Fuggire
=> [N:Mercante Senza Nome|riservato|vuole fuggire dalla città]
```

**Esempio di generatore di luoghi:**

```
tbl: Rovina (tabelle d6 personalizzate)
  Caratteristica: d6=4 -> Torre crollata
  Atmosfera: d6=2 -> Silenzio opprimente
  Segreto: d6=6 -> Passaggio nascosto sotto le macerie
=> [L:Vecchia Torre di Guardia|crollata|inquietante|passaggio nascosto]
```

**Con definizioni di tabelle inline**: puoi combinare queste funzionalità. Definisci gli assi, poi tira:

```
tbl: Ruolo PNG (d6) [Guardia, Mercante, Studioso, Mendicante, Nobile, Prete]
tbl: Tratto PNG (d6) [Nervoso, Riservato, Chiassoso, Freddo, Gentile, Ossessivo]
tbl: Desiderio PNG (d6) [Fuga, Vendetta, Ricchezza, Conoscenza, Potere, Pace]

tbl: PNG
  Ruolo: d6=2 -> Mercante
  Tratto: d6=6 -> Ossessivo
  Desiderio: d6=4 -> Conoscenza
=> [N:Il Collezionista|mercante|ossessivo|cerca testi proibiti]
```

**Formato minimale**, quando ti serve solo l'output:

```
tbl: PNG -> Mercante / Riservato / Fuga
=> [N:Mercante Senza Nome|riservato|vuole fuggire]
```

Usa il formato multi-riga espanso quando vuoi mostrare i passaggi: è utile soprattutto nei log condivisi, per i generatori che hai creato tu, o quando vuoi seguire come la finzione è emersa dalle meccaniche. Usa il formato minimale a riga singola quando la velocità conta più del processo.

### 4.4 Estratti Narrativi

**Non hai alcun bisogno di scrivere narrazione.** L'abbreviazione cattura tutto a livello meccanico. Ma a volte la finzione richiede di più: un frammento di dialogo troppo perfetto per non registrarlo, una descrizione che crea l'atmosfera, un documento trovato dal tuo personaggio.

A questo servono gli estratti narrativi: ai momenti in cui l'abbreviazione non basta.

**Prosa inline** (brevi descrizioni):

```
=> La stanza puzza di muffa e marciume. Ci sono carte sparse ovunque.
```

**Usala per:** Rapidi dettagli d'atmosfera, informazioni sensoriali, momenti emotivi. Resta breve: una frase o due.

**Dialogo** (conversazioni che vale la pena registrare):

```
N (Guardia): "Chi va là?"
PG: "Resta calmo... resta calmo."
N (Guardia): "Fatti vedere!"
PG: [sussurra] "Non se ne parla."
```

**Usalo per:** Scambi memorabili, la voce del personaggio, conversazioni importanti. Non devi registrare ogni parola, solo gli scambi che contano.

**Lunghi blocchi narrativi** (documenti trovati, descrizioni importanti):

```
\---
Il diario recita:
"Giorno 47: Le maree non obbediscono più alla luna. I pesci hanno smesso
di arrivare. Il guardiano del faro dice di vedere luci sotto le onde.
Temo per la nostra sanità mentale."
---\
```

**Usali per:** Documenti interni al mondo di gioco, descrizioni lunghe, rivelazioni chiave. I marcatori `\---` e `---\` li separano dal resto del log e chiariscono che si tratta di contenuto interno alla finzione. I delimitatori asimmetrici evitano conflitti con le linee orizzontali di Markdown.

**Quanta narrazione dovresti scrivere?** Solo quella che ti serve. Se giochi per te e l'abbreviazione ti dice tutto ciò che devi ricordare, salta la prosa. Se condividi il tuo log o ami scrivere, aggiungine di più. Non c'è una quantità giusta, solo ciò che rende il log utile e piacevole per te.

### 4.5 Meta Note

A volte hai bisogno di uscire dalla finzione e lasciarti una nota: un promemoria su una regola della casa che stai provando, una riflessione su come è andata una scena, una domanda da riprendere in seguito, o un chiarimento su come interpreti una regola.

A questo servono le meta note: i tuoi commenti fuori dal personaggio, per te stesso (o per i lettori, se condividi il log).

**Formato:** un'etichetta, due punti e il testo, tra parentesi tonde: `(etichetta: testo)`. Le parentesi segnalano "questo è meta, non finzione".

```
(nota: provo una regola di furtività alternativa in cui il rumore fa salire l'orologio Allerta)
(riflessione: scena tesissima! il timer ha funzionato davvero)
(house: concedo vantaggio su terreno familiare)
(todo: riprendere questo thread nella prossima sessione)
(domanda: avrei dovuto tirare? sembrava ovvio)
```

Le parentesi senza etichetta si leggono comunque come meta nota, ma un'etichetta dice al lettore di che tipo di commento si tratta.

#### Etichette suggerite

Queste etichette sono **suggerimenti, non regole**, e l'elenco non è completo. Usale quando calzano e inventane di tue quando non calzano: va bene qualsiasi parola minuscola seguita da `:`. Il senso di un insieme condiviso è che due giocatori che scrivono della stessa cosa usino la stessa parola.

| Etichetta | Usala per | Esempio |
|-----------|-----------|---------|
| `nota:` | Qualsiasi cosa; è quella predefinita quando nessun'altra calza | `(nota: gioco con la regola di furtività alternativa)` |
| `house:` | Una regola della casa o una variante in uso | `(house: vantaggio su terreno familiare)` |
| `decisione:` | Una decisione presa sul momento su come si applica una regola | `(decisione: la corda conta come attrezzatura da scalata)` |
| `interp:` | Come leggi un risultato ambiguo di oracolo o tabella | `(interp: onesto, ma nasconde qualcosa)` |
| `retcon:` | Una correzione a qualcosa di già registrato | `(retcon: dimenticato il +1 della copertura — Successo)` |
| `todo:` | Qualcosa da riprendere più tardi | `(todo: riprendere la lettera strappata la prossima sessione)` |
| `domanda:` | Qualcosa di cui non sei sicuro, regole o finzione | `(domanda: avrei dovuto tirare?)` |
| `riflessione:` | Com'è stato il gioco; cosa ha funzionato e cosa no | `(riflessione: il timer ha creato tensione)` |
| `fonte:` | Da dove viene una tabella, una regola o uno spunto | `(fonte: Mythic GME 2e)` |
| `pausa:` | Una pausa reale nel gioco | `(pausa: 20 min)` |

`promemoria:` e `house rule:`, presenti nei log più vecchi, si leggono come `todo:` e `house:`.

#### Retcon e correzioni

Capita a tutti, ogni tanto, di leggere male una regola o dimenticare un modificatore. Non modificare il log in silenzio: lascia la riga originale com'era e aggiungi una nota `retcon:` subito dopo.

```
d: Furtività d6=3 vs CD 4 -> Fallimento
(retcon: dimenticato il +1 della copertura — in realtà 4 vs CD 4, Successo)
=> Scivolo via inosservato.
```

Se conservi la riga originale, il log mostra sia ciò che è successo sia ciò che è stato corretto. La stessa forma funziona su carta.

**Quando NON usare le meta note:** Non lasciare che sommergano il tuo log. Se ti fermi ogni poche righe per riflettere, probabilmente ci stai pensando troppo. Ciò che conta è il gioco: le meta note sono commenti occasionali a margine, come il commento del regista che attivi solo ogni tanto.

## 5. Struttura Opzionale

Finora abbiamo parlato di *cosa* scrivi (azioni, tiri, tag). Ora parliamo di *come lo organizzi*.

La struttura aiuta in due modi: rende le tue note più facili da consultare e segnala i confini (questa sessione è finita, quella scena è iniziata). Ma la struttura aggiunge lavoro: più intestazioni da scrivere, più formattazione da mantenere.

Questa sezione mostra gli elementi organizzativi: intestazioni di campagna (metadati sull'intera campagna), intestazioni di sessione (per segnare le sessioni di gioco) e struttura delle scene (l'unità base di gioco). Usa ciò che ti aiuta a orientarti senza rallentarti.

La differenza chiave? **I formati digitali e analogici gestiscono la struttura diversamente.** Il markdown digitale usa intestazioni e YAML; i taccuini analogici usano intestazioni scritte e marcatori. Li mostreremo entrambi.

### 5.1 Intestazione Campagna

Prima di tuffarti nel gioco, è utile registrare alcune informazioni di base: A cosa stai giocando? Con quale sistema? Quando hai iniziato? È la copertina del tuo log di campagna.

È particolarmente utile quando:

- Conduci più campagne (ti aiuta a ricordare quale sia quale)
- Condividi i log con altri (hanno bisogno di contesto)
- Ritorni a una campagna dopo una pausa (ti ricorda tono e temi)

Se stai solo provando la notazione con una rapida one-shot, salta del tutto questa parte. Ma per le campagne che pensi di riprendere, un'intestazione vale quei 30 secondi.

**Qui i formati digitali e analogici differiscono.** Il markdown digitale usa lo YAML front matter (metadati strutturati in cima al file). I taccuini analogici usano un blocco di intestazione scritto.

**Per i file markdown digitali**, usa lo YAML front matter proprio all'inizio, tra due righe `---`:

```yaml
---
title: Mistero a Clearview
ruleset: Loner + Mythic Oracle
genre: Mistero adolescenziale / soprannaturale
player: Roberto
pcs: Alex [PG:Alex|PF 8|Stress 0|Equip:Torcia,Taccuino]
start_date: 2025-09-03
last_update: 2025-10-28
tools: Oracoli - Mythic, tabelle Eventi Casuali
themes: Amicizia, coraggio, segreti
tone: Inquietante ma giocoso
notes: Ispirato alle serie mystery per ragazzi degli anni '80
---
```

**Per i taccuini analogici**, scrivi un blocco di intestazione della campagna:

```
=== Registro Campagna: Mistero a Clearview ===
[Titolo]        Mistero a Clearview
[Regolamento]   Loner + Mythic Oracle
[Genere]        Mistero adolescenziale / soprannaturale
[Giocatore]     Roberto
[PG]            Alex [PG:Alex|PF 8|Stress 0|Equip:Torcia,Taccuino]
[Data Inizio]   03-09-2025
[Ultimo Agg.]   28-10-2025
[Strumenti]     Oracoli: Mythic, tabelle Eventi Casuali
[Temi]          Amicizia, coraggio, segreti
[Tono]          Inquietante ma giocoso
[Note]          Ispirato alle serie mystery per ragazzi degli anni '80
```

**Campi opzionali** (da aggiungere al bisogno):

- `[Ambientazione]` — Dettagli geografici o del mondo
- `[Ispirazione]` — Media che hanno ispirato la campagna
- `[Strumenti di Sicurezza]` — X-card, linee/veli, ecc.

### 5.2 Intestazione Sessione

Un'intestazione di sessione segna il confine tra le sessioni di gioco e fornisce contesto: quando hai giocato, per quanto tempo, cosa è successo?

**Perché usare le intestazioni di sessione?**

- **Navigazione**: Salta rapidamente a sessioni specifiche
- **Contesto**: Ricorda quando hai giocato e cosa stava succedendo
- **Riflessione**: Traccia le tue abitudini di gioco (quanto spesso? quanto a lungo?)
- **Continuità**: Collega le sessioni con riassunti e obiettivi

**Quando saltarle:**

- Partite one-shot (non ci sono più sessioni)
- Gioco continuo (giochi ogni giorno senza interruzioni chiare)
- Log di pura abbreviazione (vuoi solo la finzione, non la meta-struttura)

Come per le intestazioni di campagna, i formati digitali e analogici gestiscono le sessioni diversamente. Scegli lo stile che si adatta al tuo mezzo.

#### 5.2.1 Formato digitale (intestazione markdown)

```markdown
## Sessione 1
*Data: 03-09-2025 | Durata: 1h30 | Scene: S1-S2*

**Riassunto:** Prima sessione, introduzione di Alex e del mistero.

**Obiettivi:** Impostare il mistero centrale, stabilire il faro come luogo chiave.
```

#### 5.2.2 Formato analogico (intestazione scritta)

```
=== Sessione 1 ===
[Data]        03-09-2025
[Durata]      1h30
[Scene]       S1-S2
[Riassunto]   Prima sessione, introduzione di Alex e del mistero.
[Obiettivi]   Impostare il mistero centrale, stabilire il faro.
```

Per un'intestazione breve, metti invece data e durata su una sola riga, come in §2.4: `Data: 03-09-2025 | Durata: 1h30`. Entrambe le forme sono valide.

**Campi opzionali:**

- `[Umore]` — Tono previsto o effettivo della sessione
- `[Note]` — Varianti di regole, esperimenti o condizioni speciali
- `[Thread]` — Thread attivi in questa sessione

### 5.3 Struttura della Scena

Le scene sono l'unità base di gioco all'interno di una sessione. Nella sua forma più semplice, una scena è solo un marcatore numerato con un contesto.

**Formato digitale (intestazione markdown):**

```markdown
### S1 *Biblioteca scolastica dopo l'orario di chiusura*
```

**Formato analogico:**

```
S1 *Biblioteca scolastica dopo l'orario di chiusura*
```

Il numero della scena ti aiuta a seguire la progressione e a richiamare gli eventi in seguito. Il contesto (in corsivo/tra asterischi) inquadra dove e quando si svolge la scena.

#### 5.3.1 Scene Sequenziali (Standard)

La maggior parte delle campagne usa una semplice numerazione sequenziale:

```
S1 *Taverna, sera*
S2 *Piazza del paese, mezzanotte*
S3 *Sentiero nel bosco, alba*
S4 *Rovine antiche, mezzogiorno*
```

**Quando usarle:** Sono la scelta predefinita per il gioco lineare. La Scena 2 accade dopo la Scena 1, la Scena 3 dopo la Scena 2, ecc.

**Numerazione:** Inizia da S1 a ogni sessione, oppure continua per tutta la campagna (S1-S100+).

**Esempio in gioco:**

```
S1 *Sala comune della taverna, sera*
@ Chiedere al locandiere che voci girano
d: Carisma d6=5 vs CD 4 -> Successo
=> Si avvicina e mi parla di strane luci al vecchio mulino.
[Thread:Strane Luci|Aperto]

S2 *Fuori dalla taverna, notte*
@ Dirigersi verso il mulino
? Incontro qualcosa lungo la strada?
-> Sì, ma... (d6=4)
=> Vedo una figura nell'ombra, ma non sembra ostile.
[N:Straniero|misterioso|osserva]
```

#### 5.3.2 Flashback

I flashback mostrano eventi passati che illuminano la storia attuale. Usa suffissi alfabetici che si diramano dalla scena "presente".

**Formato:** `S#a`, `S#b`, `S#c`

**Quando usarli:**

- Rivelare il passato a metà sessione
- Qualcosa risveglia un ricordo del personaggio
- Mostrare come è successo qualcosa
- Spiegare elementi misteriosi

**Esempio di struttura:**

```
S5 *Indagine al mulino*
=> Trovo il vecchio diario di mio padre.

S5a *Flashback: Officina del padre, 10 anni fa*
=> Padre: "Promettimi che non andrai mai al mulino da solo."

S6 *Di nuovo al mulino, presente*
```

**Esempio completo:**

```
S8 *Alloggi del guardiano del faro*
@ Cercare indizi sulla scrivania
d: Investigazione d6=6 vs CD 4 -> Successo
=> Trovo una fotografia sbiadita. È... mia madre? È in piedi davanti a questo faro!
[Thread:Il Legame della Madre|Aperto]

S8a *Flashback: Casa, 15 anni fa*
(nota: ricordo risvegliato dalla fotografia)
? Mia madre ha mai parlato di un faro?
-> Sì, ma... (d6=5)
=> Ne parlò una volta, brevemente, poi cambiò subito argomento.

PG (Io da piccolo): "Mamma, dov'è questo posto?"
N (Madre): [nervosa] "Solo un vecchio posto. Niente di importante."

S8b *Flashback: Studio della madre, 14 anni fa*
? Stavo curiosando tra le sue carte?
-> Sì, e... (d6=6)
=> Ho trovato un atto di proprietà. Il faro apparteneva alla nostra famiglia!
[Clock:Segreto del Faro 1/4]

S9 *Alloggi del guardiano del faro, presente*
=> Forte di questo ricordo, cerco con più attenzione i documenti di famiglia.
```

**Suggerimenti per la numerazione:**

- Parti dalla scena che innesca il flashback
- Dopo, torna alla numerazione sequenziale
- Mantieni brevi i flashback (di solito 1-3 scene)
- Segnala il ritorno nel contesto: `*Presente*` o `*Di nuovo al...*`

#### 5.3.3 Linee Narrative Parallele

Quando più linee narrative si svolgono nello stesso momento, o le alterni, metti prima di ogni scena il numero della sua linea narrativa.

**Formato:** `T#-S#`, dove `T#` è il numero della linea narrativa e `S#` è il numero della scena all'interno di quella linea.

Le linee narrative parallele non sono la stessa cosa dei fili della trama. Un tag `[Thread:…]` (§4.1.4) traccia una *domanda* della storia; un prefisso `T#` traccia una linea di *gioco*.

**Quando usarle:**

- Più personaggi o punti di vista
- Eventi simultanei in luoghi diversi
- Alternanza tra linee di trama
- Archi narrativi separati ma collegati

**Esempio di struttura:**

```
T1-S1 *Personaggio principale al faro*
T2-S1 *Nel frattempo, l'alleato in città*
T1-S2 *Di nuovo al faro*
T2-S2 *Di nuovo in città*
T1-S3 *Faro, continua*
```

**Chi indica `@`.** All'interno di una linea narrativa, un semplice `@` indica il personaggio punto di vista (POV) di quella linea. Dichiara il POV una sola volta, alla fine della riga della prima scena della linea: `T2-S1 *Archivi della città* @(Jordan)`. Senza dichiarazione, `@` mantiene il suo significato abituale, il PG principale (§3.1.1).

**Esempio completo:**

```
=== Sessione 3 ===
[Linee narrative] Storia principale (T1), Indagine in città (T2)

T1-S1 *Torre del faro, crepuscolo* @(Alex)
@ Salire in cima
d: Atletica d6=4 vs CD 4 -> Successo
=> Raggiungo la cima. Il meccanismo della luce funziona ancora!

? C'è qualcun altro qui?
-> No, ma... (d6=3)
=> Orme fresche nella polvere portano verso il basso.

T2-S1 *Archivi della città, stesso momento* @(Jordan)
@ Cercare documenti sul faro
d: Ricerca d6=6 vs CD 4 -> Successo
=> Trovo i documenti di costruzione del 1923. C'è un seminterrato nascosto!
[E:Trovate le Planimetrie del Seminterrato]

T1-S2 *Scale del seminterrato del faro*
@ Seguire le orme verso il basso
d: Furtività d6=3 vs CD 5 -> Fallimento
=> Un gradino scricchiola rumorosamente.

? Qualcuno reagisce?
-> Sì, e... (d6=6)
=> Una voce dal basso: "Chi va là?" [N:Cultista|ostile|armato]

T2-S2 *Archivi della città, pochi istanti dopo*
@ Chiamare Alex per avvertirlo del seminterrato
? La chiamata passa?
-> No, e... (d6=2)
=> Niente segnale. Il faro è in una zona senza copertura!
[Clock:Alex in Pericolo 2/6]

T1-S3 *Seminterrato del faro*
@ Cercare di cavarsela a parole
d: Inganno d6=2 vs CD 5 -> Fallimento
=> Il cultista non abbocca. Avanza con un coltello!
```

**Quando le linee narrative si uniscono:**

Continua con numeri di scena semplici, a partire dal numero di scena più alto usato fino a quel momento, e segnalalo in una nota. Dall'unione in poi, usa `@(Nome)` per ogni PG, come in qualsiasi scena con più PG.

```
T1-S6 *Alex fugge dal faro*
T2-S6 *Jordan guida verso il faro*

S7 *Ingresso del faro* (nota: le linee narrative T1 e T2 si uniscono)
[PG:Alex|ferito] [PG:Jordan|preoccupato]
@(Jordan) Aiuta Alex a salire in macchina
```

#### 5.3.4 Montaggi e Salti Temporali

Per attività che si estendono nel tempo o per una serie di brevi vignette, usa la notazione decimale.

**Formato:** `S#.#` (es. `S5.1`, `S5.2`, `S5.3`)

**Quando usarli:**

- Viaggi su lunghe distanze
- Addestramento/ricerca per settimane
- Più incontri veloci
- Raccolta di risorse
- Sequenze in time-lapse

**Esempio di struttura:**

```
S7 *Inizio del viaggio*
S7.1 *Giorno 1: Foresta*
S7.2 *Giorno 3: Montagne*
S7.3 *Giorno 5: Deserto*
S8 *Arrivo a destinazione*
```

**Esempio completo:**

```
S12 *Preparazione per il rituale*
=> Devo raccogliere tre componenti in tutta la regione.
[Track:Componenti Rituale 0/3]

S12.1 *Erboristeria, mattina*
@ Comprare erbe sacre
d: Persuasione d6=5 vs CD 4 -> Successo
=> L'erborista mi fa uno sconto.
[Track:Componenti Rituale 1/3]
[PG:Alex|Oro-5]

S12.2 *Fabbro, pomeriggio*
@ Ottenere un pugnale d'argento
? È disponibile?
-> No, ma... (d6=4)
=> Può farne uno entro domani.
[Timer:Scadenza Rituale 2]

S12.3 *Cimitero, mezzanotte*
@ Raccogliere terra del cimitero
? Vengo interrotto?
-> Sì, e... (d6=6)
=> Il custode mi sorprende E chiama la guardia!
[Clock:Sospetto 3/6]

@ Scappare e nascondersi
d: Furtività d6=6 vs CD 5 -> Successo
=> Fuggo con la terra.
[Track:Componenti Rituale 2/3]

S13 *Bottega del fabbro, mattina dopo*
=> Ritiro il pugnale d'argento.
[Track:Componenti Rituale 3/3]
```

**Esempio di montaggio di viaggio:**

```
S8 *Partenza da Port Ashan*
=> Inizia il viaggio di tre settimane verso le Lande del Nord.

S8.1 *Settimana 1: Strada costiera*
? Chi incontro sulla strada?
tbl: Incontro sulla Strada d100=23 -> Carovana di mercanti
=> Mi unisco a una carovana per sicurezza. [N:Mercanti|amichevoli]

S8.2 *Settimana 2: Passo di montagna*
? Problemi con il tempo?
-> Sì, e... (d6=6)
=> Arriva una bufera. Il passo è bloccato!
[Clock:Provviste in Esaurimento 2/4]

@ Trovare rifugio
d: Sopravvivenza d6=5 vs CD 5 -> Successo
=> Trovo una grotta. [L:Grotta Montana|rifugio|buia]

S8.3 *Settimana 3: Discesa nelle lande*
@ Orientarsi nel terreno ghiacciato
d: Sopravvivenza d6=4 vs CD 6 -> Fallimento
=> Mi perdo per due giorni.
[Clock:Provviste in Esaurimento 4/4]
[PG:Alex|senza razioni]

S9 *Arrivo nelle Lande del Nord*
=> Esausto e affamato, ma ce l'ho fatta.
```

#### 5.3.5 Scegliere il Tuo Approccio

**Usa le scene sequenziali (S1, S2, S3) quando:**

- Giochi una storia semplice e lineare
- Non hai bisogno di manipolazioni temporali complesse
- Vuoi semplicità
- È la scelta più comune

**Usa i flashback (S5a, S5b) quando:**

- Riveli il passato a metà partita
- Ci sono momenti di sviluppo del personaggio
- Spieghi dei misteri
- Fai brevi deviazioni dalla linea temporale principale

**Usa le linee narrative parallele (T1-S1, T2-S1) quando:**

- Giochi con più personaggi
- Tracci eventi simultanei
- Alterni tra luoghi diversi
- Hai trame complesse e intrecciate

**Usa i montaggi (S7.1, S7.2) quando:**

- Copri lunghi periodi di tempo
- Hai una serie di scene veloci
- Racconti sequenze di viaggio
- Raccogli risorse
- Racconti periodi di addestramento/ricerca

#### 5.3.6 Elementi di Contesto della Scena

Oltre alla numerazione, arricchisci le scene con il contesto nell'intestazione:

**Luogo:**

```
S1 *Torre del faro*
S1 [L:Faro] *Stanza della torre*
```

**Marcatori temporali:**

```
S1 *Faro, mezzanotte*
S1 *Faro, Giorno 3, crepuscolo*
S1 *Due settimane dopo: Faro*
```

**Tono emotivo:**

```
S1 *Faro (tensione)*
S1 *Faro - momento di calma*
```

**Elementi multipli:**

```
S1 *Torre del faro, mezzanotte, Giorno 3*
S5a *Flashback: Officina del padre, 10 anni fa*
T2-S3 *Intanto in città, stessa sera*
S7.2 *Giorno 2 del viaggio: Passo di montagna*
```

**Minimale (solo il numero),** con il contesto dato nella prima azione o conseguenza:

```
S1
```

Scegli il livello di dettaglio che ti aiuta a seguire la tua storia. Più dettagli aiutano a ritrovare le cose in futuro; meno dettagli mantengono le note più pulite.

## 6. Esempi Completi

La teoria è una cosa, ma è vedendo la notazione in azione che tutto diventa chiaro. Questa sezione mostra esempi di gioco completi in stili diversi, dall'abbreviazione ultra-compatta ai log narrativi più ricchi, così puoi trovare l'approccio che funziona per te.

Ogni esempio usa lo stesso sistema di notazione, solo con diversi livelli di dettaglio. Scegli lo stile che preferisci, o mescolali secondo le necessità della tua sessione.

### 6.1 Log ad Abbreviazione Minimale

Forma compatta (§3), nessuna formattazione: perfetta per il gioco veloce.

```
S1 @Furtività d:4<5 ->F => rumore [Clock:Allerta 1/6] ?Visto? ->Nb (3) => distratti
S2 @Cerca d:6≥4 ->S => trova chiave [Track:Indizi 1/4] ?Trappola? ->Ya (6) => punte, e sono avvelenate!
S3 @Schiva d:3<5 ->F => [PG:Alex|PF-2] => sanguina, serve ritirarsi
```

### 6.2 Formato Ibrido: Digitale e Analogico

Abbreviazione mescolata alla narrazione. In un file Markdown, la notazione va nei blocchi di codice e la prosa sta tra l'uno e l'altro:

````markdown
### S7 *Vicolo buio dietro la taverna, Mezzanotte*

```
@ Superare le guardie furtivamente
d: Furtività d6=2 vs CD 4 -> Fallimento
=> Il mio piede colpisce un barile. [Clock:Allerta 2/6]

? Mi vedono?
-> No, ma... (d6=3)
=> Sono distratte, ma una guardia si sofferma. [N:Guardia|vigile]

N (Guardia): "Chi va là?"
PG: "Resta calmo... resta calmo."
```

La luce della torcia della guardia spazza le pareti del vicolo. Mi schiaccio
nell'ombra, respirando appena.
````

In un taccuino, la stessa scena si scrive di seguito, senza delimitatori: le righe di notazione sono identiche, e la prosa viene semplicemente dopo.

### 6.3 Registro Campagna Completo (Digitale)

````markdown
---
title: Mistero a Clearview
ruleset: Loner + Mythic Oracle
genre: Mistero adolescenziale / soprannaturale
player: Roberto
pcs: Alex [PG:Alex|PF 8|Stress 0]
start_date: 2025-09-03
last_update: 2025-10-28
---

# Mistero a Clearview

## Sessione 1
*Data: 03-09-2025 | Durata: 1h30*

### S1 *Biblioteca scolastica dopo l'orario di chiusura*

```
@ Intrufolarsi per controllare gli archivi
d: Furtività d6=5 vs CD 4 -> Successo
=> Entro inosservato. [L:Biblioteca|buia|silenziosa]

? C'è uno strano indizio ad attendermi?
-> Sì (d6=6)
=> Trovo una pagina di diario strappata che parla del faro. [Track:Indizi sul Faro 1/6]
```

La pagina è ingiallita dal tempo. La grafia è tremolante: "La luce
ci chiama. Non dobbiamo rispondere."

```
[Thread:Mistero del Faro|Aperto]
```

### S2 *Fuori dalla biblioteca, corridoio vuoto*

```
? Sento dei passi?
-> Sì, ma... (d6=4)
=> Si avvicina un custode, ma non mi ha ancora notato. [N:Custode|stanco|sospettoso]

N (Custode): "Mi era parso di sentire qualcosa..."
PG (Alex, sussurro): "Devo andarmene da qui."
```

Mi raggelo. Le sue chiavi tintinnano mentre passa davanti alla porta.

```
@ Scivolare via mentre è distratto
d: Furtività d6=6 vs CD 4 -> Successo
=> Scappo nella notte, al sicuro.
```

## Sessione 2
*Data: 10-09-2025 | Durata: 2h*

**Riassunto:** Trovata una pagina di diario che accenna al faro. Quasi scoperto in biblioteca.

### S3 *Sentiero verso il vecchio faro, Giorno 2*

```
@ Avvicinarsi in silenzio al crepuscolo
d: Furtività d6=2 vs CD 4 -> Fallimento
=> Calpesto dei vetri rotti, che scricchiolano rumorosamente. [Clock:Sospetto 1/6]

? Qualcuno risponde dall'interno?
-> No, ma... (d6=3)
=> La luce tremola per un attimo nella finestra della torre. [L:Faro|in rovina|infestato]
```

### S4 *All'interno dell'atrio del faro*

```
@ Cercare sul pavimento segni di attività
d: Investigazione d6=6 vs CD 4 -> Successo
=> Trovo orme fresche nella polvere. [Thread:Chi sta usando il faro?|Aperto]

? Cosa c'è a terra vicino alle scale?
tbl: Detriti del Faro d100=42 -> Una lanterna rotta
=> Una lanterna crepata, ancora calda. [Track:Indizi sul Faro 2/6]

PG (Alex, pensando): "Questo posto non è così abbandonato come tutti pensano..."
```

Qualcuno è stato qui. Di recente.
````

### 6.4 Registro Campagna Completo (Analogico)

La stessa campagna in un taccuino. Cambiano solo le intestazioni; ogni riga di notazione è scritta esattamente come in 6.3.

```
=== Registro Campagna: Mistero a Clearview ===
[Titolo]        Mistero a Clearview
[Regolamento]   Loner + Mythic Oracle
[Genere]        Mistero adolescenziale / soprannaturale
[Giocatore]     Roberto
[PG]            Alex [PG:Alex|PF 8|Stress 0]
[Data Inizio]   03-09-2025
[Ultimo Agg.]   28-10-2025

=== Sessione 1 ===
[Data]        03-09-2025
[Durata]      1h30

S1 *Biblioteca scolastica dopo l'orario di chiusura*

@ Intrufolarsi per controllare gli archivi
d: Furtività d6=5 vs CD 4 -> Successo
=> Entro inosservato. [L:Biblioteca|buia|silenziosa]

? C'è uno strano indizio ad attendermi?
-> Sì (d6=6)
=> Trovo una pagina di diario strappata che parla del faro. [Track:Indizi sul Faro 1/6]

La pagina è ingiallita. Scrittura tremante: "La luce ci chiama."

[Thread:Mistero del Faro|Aperto]
```

## 7. Best Practices

Hai imparato la notazione: ora parliamo di come usarla bene. Questa sezione mostra schemi collaudati che rendono i tuoi log più chiari e utili, oltre agli errori comuni da evitare.

Sono linee guida nate dall'esperienza collettiva della comunità del gioco in solitaria. Non sono regole rigide, ma ti aiuteranno a creare log facili da leggere, consultare e condividere.

### 7.1 Buone Pratiche ✓

Questi schemi rendono i tuoi log più puliti, più ricercabili e più facili da consultare in seguito. Non devi seguirli tutti, ma rappresentano ciò che funziona bene per la maggior parte dei giocatori solitari.

**Sì: Mantieni azioni e tiri collegati**

```
@ Scassinare la serratura
d: d20=15 vs CD 14 -> Successo
=> La porta si apre silenziosamente.
```

**Sì: Usa i tag per gli elementi persistenti**

```
[N:Jonah|amichevole|ferito]
[L:Faro|in rovina]
```

**Sì: Registra le conseguenze con chiarezza**

```
=> Trovo la chiave. [Track:Indizi 2/4]
=> Ma la guardia mi ha sentito. [Clock:Allerta 1/6]
```

**Sì: Usa i tag di riferimento nelle scene successive**

Stabilisci l'elemento alla prima menzione, poi richiamalo:

```
[N:Jonah|amichevole]
...
[#N:Jonah] si avvicina con cautela
```

**Sì: Mescola abbreviazioni e narrazione al bisogno**

```
@ Superare la guardia furtivamente
d: 5≥4 -> Successo
=> Scivolo via inosservato, con il cuore a mille.
```

### 7.2 Cattive Pratiche ✗

Questi sono errori comuni che rendono i log più difficili da leggere o analizzare. Se ti accorgi di farli, non preoccuparti: correggi il tiro la prossima volta. Ci siamo passati tutti!

**No: Seppellire le meccaniche nella prosa**

```
❌ Ho provato a scassinare la serratura e ho fatto 15, che batte la CD, quindi l'ho aperta

✔️ @ Scassinare la serratura
  d: 15≥14 -> Successo
  => La porta si apre silenziosamente.
```

**No: Dimenticare di registrare le conseguenze**

```
❌ @ Attaccare la guardia
  d: 8<10 -> Fallimento

✔️ @ Attaccare la guardia
  d: 8<10 -> Fallimento
  => La mia lama rimbalza sulla sua armatura. La guardia contrattacca!
```

**No: Perdere traccia dei tag tra le scene**

La prima versione lascia il lettore a chiedersi come e quando la guardia sia cambiata:

```
❌ [N:Guardia|allerta] ... poi più tardi ... [N:Guardia|addormentata]

✔️ [N:Guardia|allerta] ... poi più tardi ...
  @ Metterla fuori combattimento
  d: 6≥5 -> S
  => [N:Guardia|allerta>priva di sensi]
```

**No: Confondere i simboli di azione e oracolo**

Muoversi di soppiatto è qualcosa che fai tu, quindi è un'azione. Se le guardie ti notano lo decide il mondo, quindi è una domanda:

```
❌ ? Superare le guardie furtivamente

✔️ @ Superare le guardie furtivamente
  ? Mi notano?
```

**No: Dimenticare il contesto della scena**

```
❌ S7
  @ Superare le guardie furtivamente
  
✔️ S7 *Vicolo buio, mezzanotte*
  @ Superare le guardie furtivamente
```

## 8. Template

Iniziare da una pagina bianca può scoraggiare. Questi template ti offrono un punto di partenza strutturato: copiali, riempi gli spazi e inizia a giocare.

Ogni template è disponibile sia per il **markdown digitale** che per il **taccuino analogico**. Scegli quello che corrisponde al tuo stile di gioco, o usali come ispirazione per creare i tuoi.

Non trattarli come moduli rigidi. Sono impalcature. Una volta presa confidenza con la notazione, probabilmente svilupperai template tuoi, più adatti alle tue esigenze.

### 8.1 Template Campagna (Digitale YAML)

Per i file markdown digitali, usa lo YAML front matter per i metadati della campagna. Va proprio in cima al file, prima di qualsiasi altro contenuto.

Copia questo template, inserisci i tuoi dettagli e sei pronto per iniziare la tua prima sessione.

````markdown
---
title: 
ruleset: 
genre: 
player: 
pcs: 
start_date: 
last_update: 
tools: 
themes: 
tone: 
notes: 
---

# [Titolo Campagna]

## Sessione 1
*Data: | Durata: *

### S1 *Scena iniziale*

```
Il tuo log di gioco qui...
```
````

### 8.2 Template Campagna (Analogico)

Per i taccuini cartacei, scrivi questo blocco di intestazione all'inizio del log della tua campagna. Mantienilo semplice: puoi sempre aggiungere altri dettagli in seguito.

```
=== Registro Campagna: [Titolo] ===
[Titolo]        
[Regolamento]   
[Genere]        
[Giocatore]     
[PG]            
[Data Inizio]   
[Ultimo Agg.]   
[Strumenti]     
[Temi]          
[Tono]          
[Note]          

=== Sessione 1 ===
[Data]        
[Durata]      

S1 *Scena iniziale*

Il tuo log di gioco qui...
```

### 8.3 Template Sessione

Usalo all'inizio di ogni sessione di gioco per segnare i confini e fornire il contesto. La versione digitale usa le intestazioni markdown; la versione analogica usa intestazioni scritte.

Compila ciò che è utile e salta ciò che non lo è. L'unico campo essenziale è la data: tutto il resto è opzionale.

**Digitale:**

````markdown
## Sessione X
*Data: | Durata: | Scene: *

**Riassunto:** 

**Obiettivi:** 

### S1 *Descrizione scena*
````

**Analogico:**

```
=== Sessione X ===
[Data]        
[Durata]      
[Riassunto]   
[Obiettivi]   

S1 *Descrizione scena*
```

### 8.4 Template Scena Rapida

Questo è il tuo template da battaglia: la struttura di base che userai scena dopo scena. È volutamente minimale: quel tanto di struttura che basta per orientarti senza rallentarti.

Usalo come punto di partenza predefinito per ogni scena, sia che tu giochi in digitale o in analogico.

````markdown
### S# *Luogo, ora*

```
@ La tua azione
d: il tuo tiro -> esito
=> Cosa succede

? La tua domanda
-> Risposta dell'oracolo
=> Cosa significa
```
````

## 9. Adattare al Tuo Sistema

Questa notazione funziona con *qualsiasi* sistema di GDR in solitaria. *Ironsworn*, *Mythic GME*, *Thousand Year Old Vampire*, il tuo sistema casalingo: non importa. I simboli di base rimangono gli stessi; cambiano solo i dettagli della risoluzione.

Questa sezione mostra come adattare la notazione dei tiri `d:` e i formati dell'oracolo `->` al tuo sistema di gioco. Copriremo sistemi comuni (PbtA, FitD, Ironsworn, OSR) e oracoli (Mythic, CRGE, MUNE), ma i principi valgono per tutto.

**L'intuizione chiave:** La notazione separa le *meccaniche* dalla *finzione*. Il tuo sistema determina come funzionano le meccaniche; la notazione si limita a registrarle in modo coerente.

### 9.1 Notazione dei Tiri Specifica del Sistema

La notazione `d:` funziona con qualsiasi sistema: devi solo adattarla alle tue meccaniche di dado. Ecco come appare nei sistemi più popolari per il gioco in solitaria.

Questi esempi mostrano lo schema: registra cosa hai tirato, confrontalo con ciò che ti serviva, annota l'esito. I dettagli cambiano da sistema a sistema, ma la struttura rimane la stessa.

#### 9.1.1 Powered by the Apocalypse (PbtA)

```
d: 2d6=10 -> Colpo Forte (10+)
d: 2d6=7 -> Colpo Debole (7-9)
d: 2d6=4 -> Mancato (6-)
```

#### 9.1.2 Forged in the Dark (FitD)

Il pool è elencato dado per dado, e decide il dado più alto:

```
d: Muoversi furtivamente 4d6=6,6,4,2 -> Critico (due 6)
d: Muoversi furtivamente 3d6=6,5,2 -> Successo (6)
d: Muoversi furtivamente 3d6=4,4,2 -> Successo Parziale (4-5)
d: Muoversi furtivamente 2d6=3,2 -> Fallimento (1-3)
```

#### 9.1.3 Ironsworn

Il dado azione più la tua caratteristica, contro due dadi sfida:

```
d: Affrontare il Pericolo d6+2=6 vs 4,8 -> Colpo Debole
d: Colpire d6+3=9 vs 2,7 -> Colpo Forte
```

#### 9.1.4 Fate/Fudge

Quattro dadi Fate più la tua abilità, contro l'opposizione:

```
d: Superare 4dF=+1 (++0-) +3=4 vs 2 -> Successo
d: Superare 4dF=-3 (-0--) +2=-1 vs 1 -> Fallimento
```

#### 9.1.5 OSR/D&D Tradizionale

```
d: Attacco d20+2=17 vs CA 16 -> Colpito
d: Tiro salvezza d20-1=7 vs 10 -> Fallimento
```

### 9.2 Adattamenti dell'Oracolo

Oracoli diversi hanno formati di output diversi. Alcuni danno risposte sì/no, altri generano risultati complessi. Ecco come registrare i risultati degli oracoli più popolari.

Vale la regola di §3.2.2: un oracolo che dà un verdetto si registra con `d:` o `->`, e un oracolo che dà un contenuto si registra con `tbl:`. Poi annota qualsiasi informazione il tuo oracolo fornisca.

#### 9.2.1 Mythic GME

Le domande al fato danno un verdetto. Le risposte di Mythic sono Sì, No, Sì Eccezionale e No Eccezionale; registra il Fattore Caos (CF) se vuoi conservarlo:

```
? La guardia mi nota? (Improbabile)
d: d100=83 vs 25 (CF 5) -> No
=> Non mi vede.

? La porta è chiusa a chiave? (50/50)
-> Sì Eccezionale (d100=4)
=> Chiusa a chiave, sbarrata, e la sbarra è incatenata.
```

Un evento casuale dà un contenuto:

```
tbl: Evento Mythic
  Focus: d100=78 -> Azione di un PNG
  Significato: d100=34 -> Tradire
```

#### 9.2.2 CRGE

```
? Di che umore è il mercante?
tbl: CRGE -> Impulso: Attore + Focus / Rabbia + Tradimento
=> Il mercante è furioso perché è stato ingannato.
```

#### 9.2.3 MUNE

Per una domanda *probabile*, tira due dadi e tieni il più alto:

```
? C'è qualcuno in casa? (Probabile)
d: 2d6=2,4 tieni il più alto -> Sì
=> Le luci sono accese, dentro c'è sicuramente qualcuno.
```

#### 9.2.4 UNE (Universal NPC Emulator)

```
tbl: Motivazione UNE -> Potere + Reputazione
=> [N:Barone|ambizioso|cerca riconoscimento]
```

### 9.3 Gestione dei Casi Limite

Ogni sistema ha le sue particolarità. Ecco come gestire situazioni comuni che non rientrano negli schemi di base della notazione.

#### 9.3.1 Tiri Multipli in un'Unica Azione

Quando devi effettuare più tiri per una sola azione:

**Vantaggio/Svantaggio:**

```
@ Attaccare con vantaggio
d: Attacco 2d20=15,8 tieni il più alto=15 vs CA 12 -> Colpito
=> Colpisco con precisione, la lama trova un varco nell'armatura.
```

**Più tiri per una sola azione:** una riga `d:` per ogni tiro, e la conseguenza dopo l'ultima.

```
@ Eseguire un rituale complesso
d: INT d6=4 vs CD 4 -> Successo
d: VOL d6=5 vs CD 4 -> Successo
=> L'incantesimo prende forma, l'energia crepita tra le mie dita.
```

**Tiri contrapposti:**

```
@ Sfidare il marinaio a braccio di ferro
d: FOR d20=12 vs marinaio d20=15 -> Fallimento
=> La sua presa si stringe. Il mio braccio sbatte sul tavolo.
```

#### 9.3.2 Risultati Poco Utili dell'Oracolo

A volte una risposta è difficile da interpretare. Registra come l'hai letta con una nota `interp:`:

```
? Il mercante è degno di fiducia?
-> Sì, ma... (d6=4)
(interp: degno di fiducia, ma nasconde qualcosa)
=> Sembra onesto, ma continua a guardare la porta nervosamente.
```

A volte una risposta non accende nulla. Fai una domanda più precisa, e lascia la prima nel log così il lettore può seguire il tuo ragionamento:

```
? Cosa c'è dietro la porta?
tbl: Contenuto della Stanza d6=3 -> Niente di rilevante
(nota: non si adatta alla scena, chiedo qualcosa di più preciso)
? C'è pericolo dietro la porta?
-> Sì, e... (d6=6)
=> Pericolo, ed è immediato!
```

L'oracolo serve la tua storia, non il contrario.

## 10. Add-on

I cinque simboli di base (`@`, `?`, `d:`, `->`, `=>`) coprono la stragrande maggioranza del gioco in solitaria. Ma alcuni giochi si spingono più a fondo in direzioni specifiche: combattimento tattico con iniziativa e tracciamento dei danni, dungeon crawling con stati delle stanze e gestione della luce, sistemi di risorse in cui ogni torcia conta. Queste esigenze sono reali, ma non universali.

A questo servono gli add-on.

### 10.1 Cosa sono gli Add-on

Un add-on è un **documento di estensione autonomo** che approfondisce la notazione Lonelog per un tipo specifico di gioco. Ogni add-on:

- Funziona con i cinque simboli di base: li estende, non li sostituisce mai
- Introduce convenzioni (tag, formati, blocchi strutturali) adatte al suo ambito
- Funziona in modo indipendente: leggi solo l'add-on di cui hai bisogno, non l'intero ecosistema
- Si integra bene con gli altri add-on, se ne usi più di uno

Gli add-on stanno in file separati, non in questo documento. È una scelta deliberata: chi esplora dungeon e non combatte mai in ordine di iniziativa non dovrebbe scorrere quattro pagine di regole di combattimento. Il nucleo di Lonelog deve restare snello. Gli add-on permettono al sistema di crescere senza appesantire il manuale che porti al tavolo.

Pensa al nucleo come a una lingua, e agli add-on come a vocabolari di settore. Un linguista e un marinaio parlano la stessa lingua, ma il marinaio ha parole per cose che al linguista non servono. Le parole non entrano in conflitto: ampliano la lingua.

### 10.2 Perché File Separati

Tre motivi:

**Scarica solo ciò di cui hai bisogno.** Su itch.io, in un vault Markdown, o stampati e infilati in un taccuino: prendi gli add-on che servono alla tua campagna attuale. Giochi a Ironsworn? Prendi l'add-on per il tracciamento delle risorse. Giochi un dungeon crawl? Aggiungi l'add-on per i dungeon. Niente che non usi.

**Aggiornamento indipendente.** Se il Combat Add-on affina la sua notazione per l'iniziativa, quell'aggiornamento non tocca la specifica di base. Nucleo e add-on possono evolversi ciascuno al proprio ritmo, restare sincronizzati dove serve e divergere dove è legittimo che siano diversi.

**Condividi e rimescola liberamente.** La comunità può scrivere, pubblicare e condividere add-on senza modificare il documento di base. Un giocatore che sviluppa una notazione brillante per l'hex crawling può pubblicarla come add-on di Lonelog. Il nucleo condiviso garantisce che sia subito leggibile per chiunque conosca Lonelog.

### 10.3 Come Usare gli Add-on

**Inizia con il nucleo.** Se Lonelog è nuovo per te, passa almeno una o due sessioni solo con i cinque simboli di base prima di aggiungere altro. Il nucleo gestisce più di quanto potresti aspettarti.

**Aggiungine uno alla volta.** Se stai aggiungendo una notazione per il dungeon crawl e un sistema di tracciamento delle risorse nella stessa campagna, introducili a una sessione di distanza. Così hai il tempo di assimilare ciascuno prima di combinarli.

**Mescola e abbina liberamente.** Gli add-on sono progettati per coesistere. Il Combat Add-on e il Dungeon Crawling Add-on, ad esempio, sono scritti per funzionare nello stesso log di sessione senza conflitti di simboli.

**Nel dubbio, lascia stare.** Se un add-on ti sembra un peso più che un aiuto, non usarlo. La notazione di base è sempre sufficiente. Gli add-on servono il tuo gioco; il tuo gioco non serve gli add-on.

### 10.4 Add-on Disponibili

I seguenti add-on fanno parte dell'ecosistema ufficiale di Lonelog:

| Add-on | Ideale per |
|--------|------------|
| Combat Add-on | Combattimenti tattici, iniziativa, tracciamento dei PF |
| Dungeon Crawling Add-on | Esplorazione di stanze, luce, trappole, note di mappatura |
| Resource Tracking Add-on | Inventario, dadi uso, ricchezza, provviste |
| Dice Notation Add-on | Una grammatica completa per le espressioni di dadi: tenere/scartare, dadi esplosivi, pool |
| Card Notation Add-on | Carte da gioco, tarocchi e mazzi come oracoli o meccaniche |
| Solo Wargaming Add-on | Unità, battaglie e campagne |

Accanto agli add-on, tre **notazioni compagne** condividono i simboli di Lonelog per compiti vicini:

| Notazione | Per |
|-----------|-----|
| Partylog | Gioco di gruppo con un Master, o più giocatori allo stesso tavolo; aggiunge `!` per il Master e gli eventi del mondo |
| Lorelog (bozza) | Fatti e storia del mondo: cosa è vero, cosa si dice o è segreto, e da dove viene |
| Maplog (bozza) | Disegnare mappe durante il gioco; lo stato delle cose resta nel log Lonelog |

Gli add-on creati dalla comunità seguono le stesse convenzioni. Vedi le **Linee Guida per gli Add-on della Comunità** per sapere come scriverne uno, e la pagina itch.io di Lonelog per la raccolta della comunità.

### 10.5 Una Nota per gli Autori di Add-on

Se stai scrivendo un add-on di Lonelog, per uso personale, da condividere con gli amici o da pubblicare, le **Linee Guida per gli Add-on della Comunità** e il **Template per Add-on** sono il tuo punto di partenza. Trattano i vincoli di design che mantengono gli add-on compatibili con il nucleo, il formato richiesto per i metadati e come strutturare gli esempi perché si leggano con naturalezza accanto ai log Lonelog di base.

Il principio guida: **estendi, non sostituire.** Un add-on di Lonelog che inventa un proprio simbolo di azione non è un add-on di Lonelog: è un fork. La forza dell'ecosistema viene dalle convenzioni condivise nel nucleo, con la creatività nelle estensioni.

## Appendici

### A. Legenda della Notazione

Questo è il foglio riassuntivo da tenere a portata di mano mentre giochi. Tutto ciò che trovi qui è spiegato in dettaglio nelle sezioni precedenti; questa è la versione condensata per una consultazione rapida.

#### A.1 Simboli di Base

::: {.keep-together}

| Simbolo | Significato | Esempio |
|---------|-------------|---------|
| `@` | Azione del giocatore: PG principale, o personaggio POV della linea narrativa | `@ Scassinare la serratura` |
| `@(Nome)` | Azione di un attore con nome (altro PG, compagno, PNG) | `@(Jonah) Copre la porta` |
| `@(A > B)` | Guida/Assistenza: A aiuta B, B effettua il tiro | `@(Elara > Jonah) Aiuta nella scalata` |
| `@(A+B)` | Azione congiunta: entrambi contribuiscono a un solo tiro | `@(Elara+Jonah) Forzano la porta` |
| `?` | Domanda all'oracolo, con probabilità opzionale | `? C'è qualcuno all'interno? (Probabile)` |
| `d:` | Tiro o regola che dà un **verdetto** | `d: Furtività d6=5 vs CD 4 -> Successo` |
| `tbl:` | Risultato casuale che dà un **contenuto** | `tbl: Bottino d100=42 -> Una spada spezzata` |
| `->` | Esito: il verdetto di un tiro o la risposta di un oracolo | `-> Sì, ma... (d6=4)` |
| `=>` | Conseguenza | `=> La porta si apre` |

:::

La forma standard mette ogni elemento su una riga propria. La forma compatta li concatena su una sola riga, con ogni simbolo preceduto da uno spazio.

#### A.2 Tiri e Risposte

**Riga `d:` standard:** `d: [Etichetta] <dadi>[+mod]=<totale> [vs <bersaglio>] -> <esito>`

| Notazione | Significato |
|-----------|-------------|
| `≥` o `>=` | Eguaglia o supera il bersaglio |
| `<` | Non raggiunge il bersaglio |
| `≤` o `<=` | Uguale o inferiore al bersaglio (sistemi roll-under) |
| `vs` | "Contro" neutro |
| `-> S` / `-> F` | Successo / Fallimento |
| `+[…]` / `-[…]` prima dei dadi | Contesto del tiro: ciò che aiuta, ciò che ostacola |

**Risposte dell'oracolo:** completa `d: d100=60 vs 35 -> No`, compatta `-> No (d6=2)`, o essenziale `-> No`.

| Codice | Significato | Codice | Significato |
|--------|-------------|--------|-------------|
| `Y` | Sì | `N` | No |
| `Ya` | Sì, e… | `Na` | No, e… |
| `Yb` | Sì, ma… | `Nb` | No, ma… |
| `Yx` | Sì eccezionale | `Nx` | No eccezionale |

#### A.3 Tag

- `[PG:Nome|valori]` — Personaggio del giocatore
- `[N:Nome|valori]` — PNG
- `[L:Nome|valori]` — Luogo
- `[Thread:Nome|stato]` — Filo della trama (`Aperto`, `Chiuso`, `Abbandonato`, …)
- `[E:Nome]` — Un evento importante che è accaduto
- `[#N:Nome]` — Riferimento a un elemento definito in precedenza (qualsiasi tipo)
- `[N:Nome|cat:v,v|cat:v]` — Valori raggruppati in categorie

**Aggiornamenti** (i tag si accumulano):

| Scrivi | Effetto |
|--------|---------|
| `valore` | Aggiunge un valore |
| `-valore` | Rimuove un valore |
| `vecchio>nuovo` (o `vecchio→nuovo`) | Sostituisce un valore |
| `categoria:valore` | Sostituisce ciò che la categoria conteneva |
| `categoria:+v` / `categoria:-v` | Aggiunge o rimuove una voce in una categoria |
| `PF 6` | Imposta un numero |
| `PF-2` / `PF+3` | Modifica un numero |
| `×12` / `×-1` | Imposta / modifica una quantità |

**Forma multi-riga:** apri con `[Tipo:Nome`, metti ogni `| valore` su una propria riga rientrata, chiudi con `]` su una riga propria.

#### A.4 Tracciamento dei Progressi

| Tag | Significato |
|-----|-------------|
| `[Clock:Nome X/Y]` | Si riempie verso una minaccia |
| `[Track:Nome X/Y]` | Si riempie verso un obiettivo |
| `[Timer:Nome X]` | Conta alla rovescia fino a zero |
| `[Clock:Nome+1]` / `[Timer:Nome-1]` | Fa avanzare un contatore |

#### A.5 Tabelle Casuali

| Notazione | Significato |
|-----------|-------------|
| `tbl: Nome (d6)` + righe `1: …` rientrate | Definisce una tabella numerata |
| `tbl: Nome [A, B, C]` | Definisce un elenco di opzioni |
| `tbl: Nome (d6) [A, B, …]` | Un elenco numerato da 1 in ordine |
| `tbl: Nome d6=3 -> Risultato` | Un risultato (una riga `tbl:` con `->`) |
| `tbl: Nome` + righe `Asse: tiro -> risultato` rientrate | Un risultato in più parti |

#### A.6 Struttura

| Notazione | Significato |
|-----------|-------------|
| `S#` | Scena |
| `S#a`, `S#b` | Flashback che si dirama dalla scena `#` |
| `S#.1`, `S#.2` | Momenti di un montaggio nella scena `#` |
| `T#-S#` | Scena nella linea narrativa parallela `T#` |
| `T#-S# *contesto* @(Nome)` | Prima scena della linea narrativa, con dichiarazione del personaggio POV |

#### A.7 Narrativa

| Notazione | Significato |
|-----------|-------------|
| `=> Prosa` | Breve descrizione inline |
| `N (Nome): "Battuta"` | Dialogo di un PNG |
| `PG (Nome): "Battuta"` | Dialogo di un PG |
| `\---` … `---\` | Blocco lungo: documenti, descrizioni estese |

#### A.8 Meta

`(etichetta: testo)` — una nota fuori dal personaggio. Etichette suggerite: `nota:`, `house:`, `decisione:`, `interp:`, `retcon:`, `todo:`, `domanda:`, `riflessione:`, `fonte:`, `pausa:`. Va bene anche qualsiasi altra etichetta.

#### A.9 Riga di Esempio Completa

```
S3 @Scassinare d:15≥14 ->S => la porta si apre silenziosamente [N:Guardia|allerta]
```

### B. FAQ

Hai domande? Non sei l'unico. Queste sono le domande più comuni di chi impara la notazione, con risposte dirette.

Se la tua domanda non è qui, ricorda: la notazione è flessibile. Se ti chiedi se puoi fare qualcosa diversamente, la risposta è probabilmente "sì, se funziona per te".

**D: Devo usare ogni elemento?**  
R: No! Inizia solo con `@`, `?`, `d:`, `->` e `=>`. Aggiungi altri elementi solo se ti aiutano.

**D: Posso usarlo con i GDR tradizionali (con un Master)?**  
R: La notazione di base funziona benissimo per gli appunti di qualsiasi GDR. Gli elementi dell'oracolo (`?`, `->`) sono specifici per il gioco in solitaria, ma la notazione di azioni e risoluzioni funziona ovunque.

**D: E se il mio sistema non usa i dadi?**  
R: Usa `d:` per qualsiasi meccanica di risoluzione: `d: Pesca dal mazzo -> Regina di Picche`, `d: Spendi un segnalino -> Successo`

**D: Dovrei usare il formato digitale o quello analogico?**  
R: Quello che preferisci! Usano la stessa notazione. Il digitale è migliore per ricerca e organizzazione; l'analogico è immediato e tattile.

**D: Quanto dovrebbero essere dettagliate le mie note?**  
R: Quanto vuoi! Il sistema funziona per l'abbreviazione pura (Esempio 6.1) come per la narrazione ricca (Esempio 6.3).

**D: Posso condividere i miei log con altri?**  
R: Sì! È uno dei motivi per avere una notazione standard. Chi conosce il sistema può leggere facilmente i tuoi log.

**D: E le regole della casa o i simboli personalizzati?**  
R: Documentali nelle meta note: `(house: uso + per il vantaggio, - per lo svantaggio)`. Il sistema è progettato per essere esteso; per le convenzioni che riuserai, valuta di scrivere un add-on (§10).

**D: I numeri delle scene devono essere sequenziali?**  
R: No. Usa `S1`, `S2`, `S3` per semplicità, ma crea diramazioni (`S3a`, `S3b`) o usa i prefissi delle linee narrative (`T1-S1`) se ti è utile.

**D: Devo aggiornare i tag ogni volta che qualcosa cambia?**  
R: Mostra esplicitamente i cambiamenti significativi: `[N:Guardia|allerta>priva di sensi]`. I cambiamenti minori possono restare impliciti nella narrazione.

**D: Se pubblico il log di una sessione, deve essere sotto licenza ShareAlike?**  
R: No. La licenza CC BY-SA 4.0 copre il documento di specifica di Lonelog, non i contenuti creati usando la notazione. I tuoi log di sessione sono opere creative indipendenti e tue: pubblicali e licenziali come preferisci. La clausola ShareAlike si applicherebbe solo se adattassi o ridistribuissi la specifica stessa, ad esempio creando un fork di Lonelog in un nuovo sistema di notazione.

**D: Ho creato una mia tabella casuale. Come la includo nel log?**  
R: Definiscila inline con `tbl: Nome (dado)` seguito dalle voci rientrate, o usa `tbl: Nome [Opzione A, Opzione B, ...]` per i set di opzioni non numerati. Vedi §4.3.1 e §4.3.2. Questo rende il log autonomo: i lettori vedono l'intera tabella e il risultato senza bisogno di riferimenti esterni.

**D: Quando uso `d:` e quando `tbl:`?**  
R: Chiediti cosa hai ottenuto. Un verdetto (successo, fallimento, sì, no) è `d:`. Un contenuto (una cosa, un nome, un evento) è `tbl:`. Il numero di dadi non conta.

**D: Ho fatto un errore in una voce precedente. Devo correggerla?**  
R: Lascia la riga originale e aggiungi una nota `(retcon: …)` subito dopo (§4.5). Così il log mostra sia ciò che è successo sia ciò che hai corretto.

**D: I miei vecchi log usano forme che questa versione non mostra più. Sono ancora validi?**  
R: Sì. Lonelog non invalida mai un vecchio log. Le forme deprecate restano leggibili; l'Appendice E le elenca con gli equivalenti attuali.

### C. Filosofia del Design dei Simboli

I simboli di Lonelog sono stati scelti per ragioni precise:

- **`@` (Azione)**: Rappresenta "in questo momento" o l'attore che compie l'azione. Cambiato da `>` nella v2.0 per evitare conflitti con le citazioni (blockquote) di Markdown.

- **`?` (Domanda)**: Simbolo universale della domanda. Invariato dalla v2.0.

- **`d:` (Dadi/Risoluzione)**: Abbreviazione chiara per i tiri di dado. Invariato dalla v2.0. Dalla v1.7, `d:` è definito da ciò che restituisce, un verdetto, e non dall'uso dei dadi.

- **`tbl:` (Tabella)**: Contenuto casuale da una tabella o da un generatore. Dalla v1.7 copre anche ciò che prima era `gen:`, perché il numero di tiri dietro un risultato non cambia ciò che il lettore deve sapere.

- **`->` (Risoluzione)**: Mantenuto dalla v2.0. Ora unificato per TUTTE le risoluzioni (dadi e oracolo). La freccia mostra visivamente "questo porta all'esito".

- **`=>` (Conseguenza)**: Mantenuto dalla v2.0. La doppia freccia mostra gli effetti a cascata. Uso chiarito: solo conseguenze (la v2.0 lo sovraccaricava usandolo anche per gli esiti dei dadi).

**Compatibilità con Markdown**: Tutti i simboli funzionano correttamente nei blocchi di codice e non entrano in conflitto con la formattazione markdown o con gli operatori matematici. Quando usi il markdown digitale, racchiudi sempre la notazione in blocchi di codice per evitare conflitti con le estensioni di Markdown.

### D. Sintesi della Specifica

Questa appendice riformula le regole di Lonelog in forma compatta e normativa, per chi scrive strumenti, parser o add-on. Il resto del documento le spiega; questa appendice è il riferimento. Le parole chiave DEVE (*MUST*), DOVREBBE (*SHOULD*) e PUÒ (*MAY*) hanno il significato che hanno negli standard tecnici: un requisito, una raccomandazione e un'opzione.

#### D.1 Righe

1. Un log è una sequenza di righe. Nei file Markdown digitali, le righe di notazione DOVREBBERO stare dentro blocchi di codice delimitati. Un delimitatore PUÒ portare l'etichetta `lonelog`, così gli strumenti riconoscono il blocco.
2. Un **elemento di base** è una riga, o parte di una riga, introdotta da uno di questi: `@`, `@(…)`, `?`, `d:`, `tbl:`, `->`, `=>`.
3. Nella **forma standard**, ogni elemento di base inizia una riga. Nella **forma compatta**, più elementi POSSONO condividere una riga; in tal caso ogni simbolo DEVE essere preceduto da uno spazio, e lo spazio dopo il simbolo PUÒ essere omesso.
4. `->` segna un esito e nient'altro: compare dopo `d:` o `tbl:`, sotto una riga `tbl:`, o all'inizio di una risposta. NON DEVE essere usato come freccia nella prosa, nei tag o nel testo delle azioni; all'interno di un tag, un cambiamento si scrive `vecchio>nuovo`.
5. I rientri non hanno significato, tranne sotto una riga `tbl:`, dove le righe rientrate sono le voci o gli assi di risultato di quella tabella.
6. Qualsiasi altra riga è prosa, dialogo, una riga di tag, un'intestazione di scena o di sessione, o una meta nota. Un elemento DOVREBBE stare su una sola riga. Quando una riga di prosa segue direttamente una riga `@`, `?` o `=>` o una riga di dialogo, gli strumenti POSSONO leggerla come il resto di quella riga.

#### D.2 Azioni e domande

1. `@` dichiara un'azione del PG principale, o del personaggio POV della linea narrativa corrente quando ne è dichiarato uno (D.6).
2. `@(Nome)` attribuisce l'azione a un attore con nome. `@(A > B)` significa che A assiste e B tira. `@(A+B)` significa un tiro congiunto.
3. `?` pone una domanda all'oracolo. Una probabilità PUÒ seguire tra parentesi alla fine della domanda.

#### D.3 Risoluzioni

1. `d:` registra un tiro o una regola che dà un **verdetto**: successo o fallimento, sì o no, o un grado dell'uno o dell'altro. Il suo esito DEVE seguire `->` sulla stessa riga, a meno che il totale non sia già il risultato (per esempio, una caratteristica generata).
2. Una riga `d:` DOVREBBE seguire l'ordine `[Etichetta] <dadi>[+mod]=<totale> [vs <bersaglio>] -> <esito>`. Ogni parte tranne `d:` e l'esito PUÒ essere omessa. Le espressioni di dadi seguono il Dice Notation Add-on quando serve più di `NdS±N`; i risultati dei singoli dadi POSSONO seguire l'espressione tra parentesi quadre, prima di `=`. Più tiri su una riga sono separati da virgole, ciascuno con la propria espressione e il proprio totale (`d20+2=15, d20+2=9`).
3. Il contesto del tiro PUÒ comparire prima dell'espressione di dadi come `+[…]` (ciò che aiuta) e `-[…]` (ciò che ostacola). Le parentesi quadre dopo l'espressione di dadi sono riservate ai risultati dei singoli dadi.
4. Gli operatori di confronto DEVONO esprimere un confronto vero: `≥`/`>=` per eguagliare o superare un bersaglio, `<` per non raggiungerlo, `≤`/`<=` per ottenere un risultato uguale o inferiore a un bersaglio. `vs` è neutro.
5. `tbl:` registra un risultato casuale che dà un **contenuto**. Una riga `tbl:` con `->` è un risultato; una riga `tbl:` senza `->` è la definizione di una tabella. Il tiro in un risultato `tbl:` PUÒ essere omesso.
6. `->` su una riga propria registra la risposta di un oracolo. Una parentesi subito dopo la risposta, senza etichetta, è un riferimento al tiro.
7. I codici di risposta `Y`, `N`, `Ya`, `Yb`, `Na`, `Nb`, `Yx`, `Nx` POSSONO sostituire la risposta scritta per esteso.

#### D.4 Conseguenze

1. `=>` registra una conseguenza. Più righe `=>` POSSONO seguire una sola risoluzione.

#### D.5 Tag

1. Un tag ha la forma `[Tipo:Nome|valore|valore…]`. `Nome` DEVE essere presente per ogni tipo.
2. Un valore PUÒ essere raggruppato come `categoria:v,v`.
3. Un tag PUÒ occupare più righe: `[Tipo:Nome` sulla prima riga, un `| valore` per ogni riga successiva e `]` su una riga propria. Nella forma analogica, le righe di continuazione sono rientrate senza `|` iniziale, ogni riga inizia un nuovo valore e `]` chiude l'ultima riga.
4. I tag **si accumulano**: un tag successivo per lo stesso elemento aggiunge i suoi valori a quelli già noti. `-valore` rimuove un valore. `vecchio>nuovo` (o `vecchio→nuovo`) ne sostituisce uno. Un valore scritto come `categoria:valore` sostituisce tutto ciò che quella categoria conteneva nei tag precedenti; una categoria ripetuta all'interno di un solo tag forma un elenco. Una virgola separa sempre le voci; `categoria:+v` e `categoria:-v` vi aggiungono o tolgono una voce. Un numero scritto come `Stat N` viene impostato; `Stat+N` e `Stat-N` lo modificano. Un numero con etichetta è lo stesso numero con o senza categoria (`stat:PF 8`, `PF 8`). Una quantità si scrive `×N`, si imposta con un nuovo `×N` e si modifica con `×+N` o `×-N`. Le quantità NON DEVONO far parte del nome.
5. `[#Tipo:Nome]` rimanda a un elemento definito in precedenza e non cambia nulla.
6. I tipi di base sono `PG`, `N`, `L`, `Thread`, `E`, `Clock`, `Track` e `Timer`. `PG` è la forma italiana del tipo `PC` della specifica inglese; gli altri tipi sono identici. `Clock` e `Track` prendono `X/Y` dopo il nome; `Timer` prende `X`; `E` non ha contatore. Un contatore di progresso si imposta riscrivendolo e si modifica con `+N` o `-N` dopo il nome (`[Clock:Allerta+1]`). Un thread ha un solo stato, che si cambia con `vecchio>nuovo`. Gli add-on POSSONO definire altri tipi.
7. I valori si identificano per ciò che sono, non per la loro posizione: un numero con etichetta (`PF 6`), una quantità (`×12`), una categoria (`stato:ripulita`) o un valore semplice. I tag degli add-on NON DOVREBBERO dipendere dall'ordine dei loro valori.
8. Il nome di un tag identifica un solo elemento. Per i tag che tracciano qualcosa di posseduto, come una borsa di monete o le scorte di un gruppo, il nome è il proprietario: `[Wealth:Kael|Oro 45]`.

#### D.6 Struttura

1. Un'intestazione di scena è un identificatore di scena, seguito facoltativamente dal contesto tra `*…*`. Identificatori: `S#` (scena), `S#a` (flashback dalla scena `#`), `S#.#` (momento di un montaggio), `T#-S#` (scena nella linea narrativa parallela `T#`).
2. Nei file digitali, il titolo della campagna è un'intestazione di livello 1, le sessioni sono intestazioni di livello 2 e le scene sono intestazioni di livello 3. I metadati della campagna DOVREBBERO essere YAML front matter.
3. L'intestazione della prima scena di una linea narrativa PUÒ terminare con `@(Nome)` per dichiararne il personaggio POV.

#### D.7 Meta note

1. Una meta nota è `(etichetta: testo)`. Anche un semplice `(testo)` è una meta nota, ma DOVREBBE avere un'etichetta.
2. Le etichette sono libere. L'insieme suggerito è in §4.5.
3. Una correzione NON DEVE sostituire la voce originale; DOVREBBE essere registrata come nota `(retcon: …)` subito dopo.

#### D.8 Compatibilità

1. Un log valido in qualsiasi versione 1.x precedente resta valido. Le forme deprecate (Appendice E.3) DEVONO essere lette con il loro significato attuale, tranne dove E.3 dice che solo un lettore umano può stabilirlo.
2. Gli add-on NON DEVONO ridefinire i simboli di base di D.1.

### E. Storia e Migrazione

#### E.1 Perché "Lonelog"?

Questo sistema è nato come **Notazione per GDR Solitario** (*Solo TTRPG Notation*), un nome descrittivo ma ingombrante. Quasi 5.000 download dopo, era chiaro che l'idea aveva fatto presa sulla comunità. Ma l'uso reale ha portato lezioni preziose su cosa funzionava, cosa creava attrito e dove la notazione poteva evolversi.

Il cambio di nome in **Lonelog** riflette tre intuizioni:

- **Un nome che resta impresso.** "Solo TTRPG Notation" veniva abbreviato in una dozzina di modi diversi. *Lonelog* è compatto ed evocativo: *Lone* (gioco in solitaria) + *log* (registro di sessione).
- **Un nome che puoi trovare.** Cerca "solo ttrpg notation" e affogherai in risultati generici. Cerca "lonelog" e troverai *questo sistema*. **Markdown** ha avuto successo sia come formato che come marchio; non si chiama "Notazione per la Formattazione del Testo".
- **Un nome fatto per durare.** Man mano che il sistema matura, un'identità chiara rende più facile per la comunità condividere risorse, strumenti e log di sessione sotto un'unica bandiera.

La filosofia di base non è cambiata: separare le meccaniche dalla finzione, restare compatti al tavolo, passare dalle one-shot alle lunghe campagne e funzionare sia in markdown che nei taccuini di carta.

#### E.2 Migrare da Notazione per GDR Solitario v2.0

| Simbolo v2.0 | Simbolo Lonelog | Perché il cambiamento |
|--------------|-----------------|-----------------------|
| `>` | `@` | Evita conflitti con le citazioni (blockquote) di Markdown |
| `->` (solo oracolo) | `->` (tutte le risoluzioni) | Unificato per i risultati di dadi e oracolo |
| `=>` (sovraccaricato) | `=>` (solo conseguenze) | Non funge più anche da esito dei dadi |

Nella v2.0, `=>` si usava sia per gli esiti dei dadi che per le conseguenze. Lonelog usa `->` per tutte le risoluzioni e riserva `=>` alle sole conseguenze.

I tuoi vecchi log sono ancora leggibili, e non hai bisogno di convertirli. Se vuoi coerenza in tutta una campagna, usa trova e sostituisci nel tuo editor di testo:

1. Sostituisci `>` a inizio riga con `@`.
2. Dove `=>` segue un tiro e ne dà il risultato (Successo, Fallimento, un colpo a segno), sostituiscilo con `->`. Lascia `=>` dove descrive ciò che accade nella storia.

#### E.3 Forme Deprecate

Queste forme compaiono nei log scritti per versioni precedenti. Restano valide e mantengono il loro significato, ma gli esempi attuali usano la forma indicata accanto.

| Deprecata | Forma attuale | Da |
|-----------|---------------|----|
| `d: 2≤4 -> Fallimento` (≤ per indicare il fallimento; l'esito la distingue da un successo roll-under) | `d: 2<4 -> Fallimento` | v1.7 |
| `d: 5≥4 S` (abbreviazione senza `->`) | `d: 5≥4 -> S` | v1.7 |
| `d: Etichetta 2d6 [tag] = 8` | `d: Etichetta +[tag] 2d6=8` | v1.7 |
| `[E:Nome X/Y]` | `[Clock:Nome X/Y]` | v1.7 |
| `gen: Nome -> risultato` | `tbl: Nome -> risultato` | v1.7 |
| `=> risultato [tbl]` | `tbl: Nome -> risultato` | v1.7 |
| `T1+T2-S#` | `S#` con `(nota: le linee narrative si uniscono)` | v1.7 |
| `(promemoria: …)`, `(house rule: …)` | `(todo: …)`, `(house: …)` | v1.7 |

La v1.7 ha anche reso più rigoroso il modo in cui i tag si scrivono e si aggiornano. Anche queste vecchie forme di tag restano leggibili:

- `[N:Banditi×6]` — una quantità dentro il nome. Ora: `[N:Banditi|×6]`, così l'elemento mantiene il nome quando la quantità cambia.
- Uno stato esclusivo riscritto come valore semplice, come `[N:Guardia|allerta]` seguito da `[N:Guardia|priva di sensi]`. Una persona capisce che il secondo valore sostituisce il primo. Uno strumento non può distinguere questo caso da due valori che si sommano, quindi PUÒ conservarli entrambi. Ora: `[N:Guardia|stato:priva di sensi]`, oppure `[N:Guardia|allerta>priva di sensi]`.
- Un thread riscritto con un nuovo stato, come `[Thread:Fuga|Chiuso]`. Ora: `[Thread:Fuga|Aperto>Chiuso]`.
- Aritmetica sul nome, come `[Inv:Torcia-1]` o `[Wealth:Oro+15]`. Ora la variazione è un valore: `[Inv:Torcia|×-1]`, `[Wealth:Kael|Oro+15]`.
- Un tag senza nome, come `[Wealth:Oro 45]` o `[Party:Oro 150]`. Ora il nome è il proprietario: `[Wealth:Kael|Oro 45]`, `[Party:Compagnia|Oro 150]`.
- Campi che dipendono dalla posizione, come `[R:3|ripulita|biblioteca]`. Leggi ogni valore per ciò che è. Ora: `[R:3|stato:ripulita|biblioteca]`.
- `->` usato come freccia nella prosa o dentro un tag. Ora `->` segna solo gli esiti; dentro un tag, un cambiamento è `vecchio>nuovo`.

## Crediti e Licenza

© 2025-2026 Roberto Bisceglie

Questa notazione è ispirata al [Valley Standard](https://alfredvalley.itch.io/the-valley-standard).

**Ringraziamenti:**

- matita per il metodo `+`/`-` per tracciare i cambiamenti nei tag
- flyincaveman per il suggerimento sull'uso del simbolo `@` per le azioni del personaggio (nella tradizione dei primi GDR ASCII)
- r/solorpgplay e r/Solo_Roleplaying per l'accoglienza positiva di questa notazione e per i commenti utili
- Enrico Fasoli per il playtesting e i commenti

**Cronologia delle Versioni:**

- v 1.7.1: Chiarimenti, senza nuova notazione. Una categoria ripetuta all'interno di un tag forma un elenco, una virgola separa sempre le voci e un numero con etichetta è lo stesso con o senza categoria (§4.1.7). `≤` elencato tra gli operatori di confronto per i sistemi roll-under (§3.2.1). L'intestazione di sessione analogica su una riga è valida (§5.2.2). L'Appendice D copre più tiri su una riga, il tag multi-riga analogico, le righe che vanno a capo e l'etichetta opzionale `lonelog` dei blocchi di codice. L'Appendice E.3 precisa che solo un lettore umano può stabilire quando un valore semplice riscritto ne sostituisce uno precedente. Nessun log diventa non valido.
- v 1.7.0: Versione di consolidamento. Tre forme equivalenti per le risposte dell'oracolo, con la probabilità sulla domanda (§3.2.2). Una riga `d:` standard e operatori di confronto veritieri: `<` sostituisce `≤` per il fallimento, abbreviazioni dell'esito dopo `->` e codici di risposta per i log compatti (§3.2). Il contesto del tiro passa prima dei dadi come `+[…]`/`-[…]` (§4.1.9). `d:` dà un verdetto, `tbl:` dà un contenuto e `gen:` confluisce in `tbl:` (§3.2.2, §4.3). `[E:]` segna gli eventi; i contatori usano `[Clock:]` (§4.1.3). I tag si accumulano, con `-tag` e `vecchio>nuovo` per i cambiamenti, `categoria:valore` per gli stati che si sostituiscono a vicenda, `×N` per le quantità e `+N`/`-N` per far avanzare i tag di progresso (§4.1, §4.2). Linee narrative parallele con dichiarazione del POV (§5.3.3). Etichette suggerite per le meta note e retcon (§4.5). Posizione degli elementi sulla riga e forma compatta (§3). Nuove Appendice D (Sintesi della Specifica) e Appendice E (Storia e Migrazione). Appendice A ricostruita; esempi dei sistemi corretti in §9; testo ristrutturato e accorciato ovunque. Nessun log v1.6 diventa non valido.
- v 1.6.0: Aggiunta la sintassi Guida/Assistenza `@(A > B)` e Azione congiunta `@(A+B)` a §3.1.1, ripresa da Partylog. Aggiornata l'Appendice A.1.
- v 1.5.0: Aggiornata §3.2.2: `d:` è ora la notazione preferita per i tiri di dado dell'oracolo, in coerenza con la risoluzione delle meccaniche. `->` da solo diventa un'abbreviazione. Chiarito quando usare `d:`, `tbl:` e `gen:` per la risoluzione dell'oracolo.
- v 1.4.1: Aggiunta §2.3 Rientri: chiarito che i rientri sono opzionali, non hanno significato strutturale e sono consigliati come aiuto alla lettura.
- v 1.4.0: Aggiunta §3.1.1 Più Attori: convenzione `@(Nome)` per il gioco con più PG e con compagni, promossa dal Combat Add-on.
- v 1.3.0: Aggiunte la sintassi per le categorie di tag (§4.1.7), la forma multi-riga dei tag (§4.1.8) e i blocchi di contesto del tiro all'interno di `d:` (§3.2.1).
- v 1.2.0: Aggiunta la Sezione 10: Add-on.
- v 1.1.0: Chiarito l'uso della licenza. Aggiunte le specifiche per definizioni inline, set di opzioni filtrate e blocchi di risultati multi-riga nella sezione 4.3.
- v 1.0.0: Evoluto da Notazione per GDR Solitario v2.0 di Roberto Bisceglie

Quest'opera è distribuita sotto la licenza **Creative Commons Attribuzione - Condividi allo stesso modo 4.0 Internazionale**.

**Sei libero di:**

- Condividere — copiare e ridistribuire il materiale
- Modificare — remixare, trasformare il materiale e basarti su di esso

**Alle seguenti condizioni:**

- Attribuzione — Devi fornire il giusto riconoscimento
- Condividi allo stesso modo — Devi distribuire gli adattamenti con la stessa licenza

*Buone avventure, giocatori solitari!*
