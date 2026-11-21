# Regali di Natale 2026: da dove ripartire

Ultimo aggiornamento: 21/11/2026

## Cos'è
È la nuova pagina che si apre con il **tasto regalo** del menu iPad (menu.beautri.it/ipad.html). Al posto della vecchia pagina Gift Card ci saranno, in stile natalizio:
1. in alto l'**Essenza Neuroolfattiva**;
2. sotto le **Gift Card** da 100, 150 e 200 €.

Per ora è solo un **mock-up**: non è online e il menu vero `ipad.html` non è stato toccato. È tutto salvato su git solo in locale, **senza push**.

## Dove si vede
- File: `mockup-ipad-natale.html`, nella cartella principale del progetto.
- In anteprima: si avvia il server `menu-locale` (porta 8090) e si apre `http://localhost:8090/mockup-ipad-natale.html`.
- La versione scelta è la **1 "Vetrina a scorrere"**. Le versioni 2 e 3 sono rimaste nel file ma **non vanno più toccate**: si modifica solo la 1.

## Com'è adesso la versione 1
**Parte alta (nera, con neve che scende, stelle oro e abeti):**
- A sinistra c'è il barattolo **scontornato** (`foto-prodotti/essenza-neuroolfattiva.png`) sul nero, con una luce dorata dietro.
- Il cartellino **49 €** è nero con bordo oro e la punta a destra, in alto a sinistra sopra il barattolo.
- Tre note scritte a mano, con frecce che indicano il barattolo: **Vaniglia Nera** (il cuore · calore), **Fava Tonka** (protezione), **Fiori Nobili** (leggerezza).
- A destra in alto c'è il **sigillo rosso e beige**: "35 pezzi", con intorno "EDIZIONE LIMITATA ★ SOLO 35 PEZZI ★".
- Sopratitolo: "Il regalo che non trovi altrove". Titolo: "Essenza / Neuroolfattiva".
- Descrizione: "Regali un abbraccio olfattivo firmato Beautrì: attraverso il respiro aiuta a staccare la spina e porta a casa il benessere dello studio." Sotto, a mano: "prima la mente, poi i capelli".
- Invito a scorrere: "preferisci far scegliere a lui o lei? ↓".

**Parte bassa (bianca):**
- Titolo: "Questo Natale, regala un momento Beautrì." Il titolo con "Non sai cosa regalare?" **non piace**: non rimetterlo.
- Sottotitolo: "Tu scegli l'importo. Chi la riceve sceglie la coccola giusta per sé: un prodotto da usare a casa o un servizio in studio."
- Gift Card natalizie: 100 € verde abete, 150 € oro, 200 € nera con bordo oro. La 150 ha il cerchio giallo e la freccina rossa scritta a mano "la più acquistata".
- Etichette: "Tutti i prodotti, per casa" · "Tutti i servizi, in studio" · "Valida 60 giorni dall'acquisto".

## Regole decise
- Il nome si scrive **Essenza Neuroolfattiva**. Mai profumo, profumazione, diffusore o dosatore di profumo. Mai frasi da cura: solo benessere, relax e sensazioni.
- Sull'iPad i testi sono solo un supporto, perché la spiegazione la dà l'operatore. Frasi brevi.
- **Solo 35 pezzi** disponibili. Non inventare frasi come "poi non ci sarà più" se il titolare non le conferma.
- Stile: nero e giallo del menu + stelle oro, abeti verdi, neve bianca. Per l'edizione limitata: beige `#F3E6CF` e rosso.
- Si dice "studio", mai "salone". La pagina Gift Card attuale in `ipad.html` dice "in salone": va corretto quando si porta il lavoro nel menu vero.

## File utili
- `foto-prodotti/essenza-neuroolfattiva-originale.jpg`: la foto originale del barattolo su sfondo bianco.
- `foto-prodotti/essenza-neuroolfattiva.png`: lo stesso barattolo scontornato, con il fondo in vetro trasparente.
- `natale/essenza-natale-salotto.jpg`: la foto nel salotto con camino e albero, fatta con ChatGPT. Il logo è giusto.
- `natale/essenza-natale.jpg` + `natale/scena-essenza.html`: la scena del salottino costruita da Claude (non usata).
- Le note di Gemini: modifica sempre il logo, quindi per le foto ha funzionato meglio ChatGPT.

## Prossimi passi (in ordine)
1. Rifiniture finali della versione 1 dell'iPad, se il titolare ne chiede.
2. Portare la versione 1 dentro il menu vero `ipad.html`, al posto della pagina Gift Card, e pubblicarlo **solo dopo un sì esplicito**.
3. Versione **mobile** del menu (`index.html`) con lo stesso stile.
4. **Locandine A4** con lo stesso stile.
5. **Video per il monitor** dello studio con tutti i regali.
6. **Campagna WhatsApp**.
