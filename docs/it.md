---
title: "Lonelog"
subtitle: "Una Notazione Standard per i Log delle Sessioni di GdR Solo"
lang: it
format: html
format-links: false
---

Lonelog è un sistema di notazione leggero per registrare le sessioni di gioco di ruolo da tavolo in solitario. Fornisce un modo standardizzato per catturare le meccaniche di gioco, le domande all'oracolo e gli esiti narrativi, mantenendo i log delle sessioni leggibili, ricercabili e condivisibili.

## Cos'è Lonelog?

Se hai giocato a GdR in solitario, conosci la sfida: sei nel bel mezzo di una scena emozionante, i dadi rotolano, gli oracoli rispondono alle domande e hai bisogno di catturare tutto senza interrompere il flusso.

Lonelog offre una **notazione abbreviata modulare** che:

- Separa le meccaniche dalla narrazione
- Funziona con qualsiasi sistema RPG (Ironsworn, Mythic GME, Thousand Year Old Vampire, ecc.)
- Si adatta sia a rapide sessioni singole che a lunghe campagne
- Funziona sia in file digitali markdown che in quaderni cartacei

### Notazione di Base (5 simboli)

```
@ Azione del giocatore
? Domanda all'oracolo
d: Lancio di dadi/meccaniche
-> Risultato/risposta
=> Conseguenza/esito
```

### Esempio Rapido

```
S1 *Vicolo buio, mezzanotte*
@ Sgattaiolare oltre la guardia
d: Furtività 4 vs CD 5 -> Fallimento
=> La guardia mi avvista e grida l'allarme

? Arrivano i rinforzi? (Probabile)
-> Sì, e hanno dei cani
=> Devo correre—veloce
```

Questo è l'intero sistema centrale. Tutto il resto (scene, thread, clock di progresso, ecc.) è opzionale.

## Leggi la Documentazione

Ogni pagina ha i download in PDF, EPUB, ODT e Markdown nella barra laterale.

- [Lonelog](it/lonelog-it.md): la notazione di base

Gli add-on sono disponibili in [inglese](en.md). Lonelog è disponibile anche in [Français](fr.md).

## Caratteristiche

- **Indipendente dal sistema** - Funziona con qualsiasi sistema RPG in solitario
- **Modulare** - Usa solo ciò di cui hai bisogno
- **Compatibile con Markdown** - Strumenti digitali e quaderni in testo semplice
- **Ricercabile** - Tag e simboli rendono facile trovare eventi passati
- **Condivisibile** - La notazione standard permette ad altri di leggere i tuoi log
- **Multilingua** - Documentazione disponibile in inglese, italiano e francese

## Contribuire

I contributi sono benvenuti! Ecco come puoi aiutare:

### Traduzioni

Aiuta a tradurre Lonelog in altre lingue. Usa `docs/en/lonelog.md` come sorgente e mantieni la stessa struttura del frontmatter.

### Miglioramenti

Hai trovato un errore di battitura o una spiegazione poco chiara? Apri una segnalazione (issue) o invia una richiesta di modifica (pull request).

### Estensioni Modulari

Hai creato un add-on opzionale per un tipo specifico di gioco? Condividilo con la comunità!

### Esempi

I log di sessioni reali che utilizzano Lonelog sono preziosi per dimostrare la notazione. Considera di condividere esempi anonimizzati.

## Cronologia delle Versioni

- **v1.7.1** (Attuale) - Chiarimenti: categorie ripetute, virgole e numeri con etichetta nei tag, `≤` per i sistemi roll-under, forme analogiche, più tiri su una riga
- **v1.7.0** - Versione di consolidamento: `d:` dà un verdetto e `tbl:` dà un contenuto (`gen:` confluisce in `tbl:`), confronti veritieri, tag che si accumulano, `[E:]` per gli eventi, linee narrative parallele, etichette per le meta note e retcon, appendice con la sintesi della specifica
- **v1.6.0** - Guida/Assistenza `@(A > B)` e Azione congiunta `@(A+B)`
- **v1.5.0** - `d:` è la notazione preferita per i tiri di dado dell'oracolo; chiarito quando usare `d:`, `tbl:` e `gen:` per la risoluzione dell'oracolo
- **v1.4.1** - Chiarito che i rientri sono opzionali: un aiuto alla lettura, non una struttura
- **v1.4.0** - Convenzione `@(Nome)` per il gioco con più PG e con compagni, promossa dal Combat Add-on
- **v1.3.0** - Categorie di tag, tag multi-riga e contesto del tiro all'interno di `d:`
- **v1.2.0** - Introdotto l'ecosistema degli add-on
- **v1.1.0** - Chiarimento sulla licenza; definizioni di tabelle inline, set di opzioni filtrate, blocchi di risultati multi-riga
- **v1.0.0** - Rinominato da "Solo TTRPG Notation" a "Lonelog"

## Licenza

Questo lavoro è concesso in licenza sotto una [Licenza Internazionale Creative Commons Attribuzione-Condividi allo stesso modo 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Sei libero di:

- **Condividere** — riprodurre, distribuire, comunicare al pubblico, esporre in pubblico, rappresentare, eseguire e recitare questo materiale con qualsiasi mezzo e formato
- **Modificare** — remixare, trasformare il materiale e basarti su di esso per le tue opere

Alle seguenti condizioni:

- **Attribuzione** — Devi fornire il giusto riconoscimento
- **Condividi allo stesso modo** — Se remixi, trasformi il materiale o ti basi su di esso, devi distribuire i tuoi contributi con la stessa licenza dell'originale.

## Autore

**Roberto Bisceglie**

## Comunità

- Condividi i tuoi log di sessione con l'hashtag `#lonelog`
- Fai domande o suggerisci miglioramenti tramite le GitHub Issues
- Partecipa alle discussioni sulla notazione per GdR in solitario e sulle migliori pratiche

## Ringraziamenti

Grazie alla comunità dei GdR in solitario per il feedback, i suggerimenti e l'uso nel mondo reale che hanno plasmato questo sistema di notazione dalle sue origini come "Solo TTRPG Notation" a Lonelog v1.0.0.

