# Regali di Natale 2026: da dove ripartire

Ultimo aggiornamento: 29/11/2026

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

## Locandine A4 per le postazioni (dal 25/11/2026)
- File: `natale/locandine-a4.html` → `http://localhost:8090/natale/locandine-a4.html`. Sotto ogni locandina c'è il tasto «Scarica PNG per la stampa» (A4 a 300 dpi, 2480 × 3508).
- Vanno nei portadepliant in plexiglass delle postazioni, alternate: una per l'Essenza, una per le Gift Card. Chi le legge è un cliente già in percorso, seduto durante la seduta.
- **Locandina 1 · Essenza: APPROVATA.** Versione «Frecce (scelta)», che si apre da sola. Le altre varianti dei bottoni (Palline, Riga dorata, Ghirlanda, Riga sotto) sono solo prove scartate.
  - In alto: logo + «Beautrì» (niente «studio tricologico»). Fascia diagonale rossa glitterata nell'angolo in alto a destra: «★ Edizione limitata ★ / solo 35 pezzi».
  - Sopratitolo «Il tuo regalo di Natale», titolo «Essenza / Neuroolfattiva».
  - Barattolo al centro, cartellino nero 49 € a sinistra. Note scritte a mano con frecce corte, staccate dal vetro e dalle scritte: Vaniglia Nera (il cuore · calore), Fava Tonka (protezione), Fiori Nobili (leggerezza).
  - Testo (cambiato il 26/11): «Regalala a una persona **a te cara**… / È come darle un **abbraccio**! / Non uno qualsiasi: uno di quelli che **durano** / e **lasciano il segno**, a casa di chi ami.» Sotto, a mano: «regala calore, regala casa» (tolta e poi rimessa). 
  - In fondo solo l'etichetta gialla grande «chiedi a noi 💛» (niente indirizzo, niente «Beautrì» sotto).
  - **25/11 dopo la prima stampa:** ora è **nero fino a metà pagina, poi onde di neve e sotto bianco** (come la locandina 2). Il barattolo sta a cavallo: sopra nel nero, la parte bassa del vetro nel bianco. Fiori Nobili sul bianco è in oro scuro; il riquadro del testo è crema con testo scuro. Due abeti scuri come nella locandina 2, ai bordi. Nel file c'è il bottone «Tutta nera (stampata)» per rivedere la versione vecchia.
  - Scartati dal titolare: nastro dorato, palline per le note, ghirlanda, cartellini, colonna, scala, riga sotto il barattolo. La pallina d'oro col prezzo era piaciuta, ma alla fine è tornato il cartellino nero.
- **Locandina 2 · Gift Card: pronta per la prova di stampa.**
  - Sopra (nero): «Gift Card di Natale», titolo «Questo Natale, / regala un momento / Beautrì.», poi «Tu scegli l'importo. / **Chi la riceve sceglie il regalo personalizzato per sé.**» (26/11: prima era «la coccola giusta»)
  - Le tre card (100 verde, 150 oro, 200 nera) più grandi; la 150 entra un po' nel nero, le laterali stanno un po' sotto la centrale. Sulle card NON c'è più «valida … giorni».
  - Bollino rosso piccolo «★ La più acquistata ★» sul bordo alto della 150, spostato a destra. Niente freccina a mano.
  - Sotto (bianco pieno, senza griglia, così non si vede la riga di stacco con la neve): a mano «Potrà usarla:» + una riga con 3 voci: «su tutti i prodotti per casa · su tutti i servizi in studio · entro **60 giorni** dall'acquisto». La validità è **60 giorni**.
- **26/11: risalvate tutte e due sulla Scrivania con i testi nuovi (versione per la stampa, 300 dpi).** Prima: **25/11: salvate sulla Scrivania** (l'Essenza è stata risalvata alle 18:15 nella versione con metà bianco) per la prova di stampa: `Beautri-Natale-Essenza-Neuroolfattiva-A4.png` e `Beautri-Natale-Gift-Card-A4.png` (2480 × 3507, A4 a 300 dpi).

## Prossimi passi (in ordine)
1. Rifiniture finali della versione 1 dell'iPad, se il titolare ne chiede.
2. ~~Portare la versione 1 dentro il menu vero `ipad.html`~~ **FATTO e pubblicato il 28/11/2026**: il tasto regalo (con la stellina) apre «Regali di Natale», la vecchia pagina Gift Card (quella con «in salone») è stata tolta. Le prossime modifiche all'iPad si fanno direttamente in `ipad.html` (pagina `P.gift`, stili sotto `.xm`).
3. ~~Versione **mobile** del menu (`index.html`)~~ **FATTO e pubblicato il 29/11/2026.** Nella pagina **Novità** (Menu Donna e Uomo) c'è, per prima, la scheda nera «Regali di Natale» (sezione «le nostre idee regalo»), con due riquadri **senza prezzi**: Essenza Neuroolfattiva e Gift Card di Natale. Il tasto «Scopri i regali» apre la pagina **Regali di Natale**, impaginata come il resto del menu mobile: titolo su bianco, lettera di Daniela, scheda nera dell'Essenza (come quelle di Reset e Gioco Goloso: sigillo 35 pezzi, barattolo, le 3 note nei riquadri, 49 €) e sotto le tre Gift Card. Ci sono il tasto tondo per tornare indietro in alto e «Torna alle novità» in fondo. Il codice è in `index.html`: componenti `NataleCard` e `NataleMobile`, stili `.btxm`. Il mock-up approvato è `mockup-natale-mobile.html`.
   - **Link diretto da mandare ai clienti: https://menu.beautri.it/#regali-natale** (29/11/2026). Sul telefono apre subito la pagina Regali di Natale (il tasto indietro porta alle Novità del Menu Donna). Su iPad e computer apre la pagina Regali di Natale del menu iPad (`ipad.html#regali-natale`).
   - Bocciato dal titolare: la versione con la parte dell'Essenza tutta nera e quella metà bianca e metà nera («non rispecchia il resto del menu»).
4. **Locandine A4**: fatte tutte e due, in prova di stampa. Sistemare quello che il titolare nota dopo averle stampate.
5. **Video per il monitor**: fatto il 26/11/2026 e poi rivisto dopo il parere di un agente esperto di vendite e monitor. Progetto `video-beautri`, composizione `RegaliNatale` (`src/compositions/RegaliNatale.tsx`, foto in `public/natale/`). File pronto: `Beautri-Natale-Video-Monitor.mp4` sulla Scrivania (55 s, 1920×1080, gira in loop senza salti).
   - Apertura (voluta dal titolare): «Beautrì entra nelle vostre case a Natale.»
   - Scene: Essenza («Da regalare a chi ami», 49 €, fascia «solo 35 pezzi») · tre note · salotto «È come regalare un abbraccio» + 49 € + «solo 35 pezzi» · Gift Card con titolo e le tre card · «Potrà usarla» su fondo nero · chiusura con tutti e due.
   - La fascia fissa in basso con l'offerta (proposta dall'agente) è stata provata e **tolta**: al titolare non piace, non rimetterla. «chiedi a noi 💛» sta nel salotto, in «Potrà usarla» e nella chiusura.
   - Non usare «Te la prepariamo oggi» se il titolare non lo conferma.
6. **Campagna WhatsApp**: testi scritti il 28/11/2026 in `natale/campagna-whatsapp.md`. Sono 4 messaggi di martedì (1, 8, 15 e 22 dicembre): prenota l'Essenza → ne restano [X] → Essenza finita, ci sono le Gift Card → regalo dell'ultimo minuto. Sono da far approvare al titolare.
   - **Grafiche WhatsApp** (28/11/2026, branch git `natale/grafiche-whatsapp`): file `natale/grafiche-whatsapp.html` → `http://localhost:8090/natale/grafiche-whatsapp.html`. Sono **quadrate, 1080×1080**, così su WhatsApp si vedono intere già nella chat. I testi sono grandi perché si leggano anche nell'anteprima piccola.
     - **Impaginazione centrata, APPROVATA.** Il titolare ha bocciato la prova a due colonne copiata dalla pagina iPad: non rifarla. Le due grafiche hanno la **stessa testata**: logo + «Beautrì», sopratitolo «★ Il tuo regalo di Natale ★», titolo grande «Essenza / Neuroolfattiva» (104 px, bianco e giallo). In basso, uguale in tutte e due: «Te la teniamo da parte» + nastro giallo «rispondi a questo messaggio 💛».
     - 1 (1/12), sistemata il 28/11 su richiesta del titolare. Al posto del sigillo tondo c'è la **fascia diagonale rossa glitterata nell'angolo in alto a destra** «★ Edizione limitata ★ / solo 35 pezzi», come nella locandina A4. Il barattolo è più grande, al centro, e le bacchette passano sotto «Neuroolfattiva». Il cartellino 49 € è più piccolo, a sinistra. In basso c'è la domanda: «Vuoi regalarla?» (oro scuro) + «Ti piace come idea regalo?» (nero) + il nastro giallo «rispondi a questo messaggio 💛».
     - 2 (8/12): le stesse modifiche della 1 (fascia rossa nell'angolo, barattolo più grande con le bacchette sotto il titolo, cartellino 49 € piccolo, in basso «Vuoi regalarla? / Ti piace come idea regalo?» + nastro). Il barattolo sta a sinistra. A destra «Ne restano **solo**», il numero gigante giallo, «su 35 pezzi» e la barra con 35 tacche (gialle quelle rimaste). Il numero si cambia nella casella sotto l'anteprima, poi si preme «Scarica per WhatsApp» (oppure si apre la pagina con `?n=7`).
     - Salvate sulla Scrivania: `Beautri-WhatsApp-1-Essenza.png` e `Beautri-WhatsApp-2-Ne-restano-10.png` (con 10 di prova).
     - Non scrivere «poi sono finite» o frasi simili: il titolare non l'ha confermato.
     - Le grafiche 3 (Essenza finita → Gift Card) e 4 (regalo dell'ultimo minuto) si fanno più avanti, in base a come vanno le vendite.
