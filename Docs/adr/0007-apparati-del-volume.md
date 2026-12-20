# ADR 0007 — Apparati del volume

- Stato: Accettato il 2026-12-20; attuato per intero il 2026-12-20
- Data: 2026-12-20
- Decisore: utente responsabile dei progetti, nella conversazione di lavoro
- Ambito: questo progetto; i collegamenti puntano al volume di Storia (`appunti-storia`), che non cambia
- Analisi collegata: [Apparati del volume](../analisi/013-apparati-del-volume.md)

## Contesto ed evidenze

Teoria è un manuale da consultare. Oggi l'unico apparato è il glossario (`src/docs/glossario.rst`, 54 voci, direttiva `glossary`), che vale anche per Pratica, ma i capitoli non vi rimandano mai. Una dozzina di termini spiegati nei capitoli non ha una voce. Nei capitoli non c'è alcun marcatore d'indice, e il `genindex` non è nel toctree.

Le fonti citate sono poche: Bergonzi, *Inside Improvisation*, voll. 1 e 2; Werner, *Effortless Mastery*; quattro risorse in rete. Storia rimanda a Teoria 12 volte, Teoria a Storia mai. Tutti e dieci gli autori del capitolo 13 hanno un ascolto in Storia (l'analisi ne contava nove).

Le evidenze complete, con la tabella autore → ascolto, sono nell'analisi 013.

## Opzioni considerate

Le alternative complete, con costi e rischi, sono nell'analisi 013. In sintesi:

- **A, glossario:** lasciarlo com'è; aggiungere le voci mancanti; aggiungere anche `:term:` nei capitoli.
- **B, indice:** nessun indice; `genindex` con le sole voci del glossario; indice analitico con marcatori nei capitoli.
- **C, fonti:** lasciarle nei capitoli; pagina breve con le sole opere citate; bibliografia ampia.
- **D, ascolti:** lasciarli nei riquadri; una pagina che li raccolga.
- **E, collegamenti con Storia:** nessuno; un rimando per autore nel capitolo 13.

Linea del tempo, guida d'ascolto e sintesi per temi sono escluse: sono apparati di un racconto storico.

Mantenere lo stato attuale lascerebbe il lettore senza un modo di ritrovare un concetto se non sfogliando i capitoli.

## Decisione

**A2 — Glossario.** Si aggiungono le voci per i termini spiegati in un capitolo e usati in più punti che oggi mancano. Fra i candidati: minore naturale, minore armonica, note di avvicinamento, note di passaggio, ostinato, parallelismo, poli-pentatonica, pulsazione, suddivisione, *groove*, polimetria, modulazione metrica. L'elenco definitivo si approva con la proposta.

Le nuove voci hanno la stessa forma delle esistenti: definizione breve, esempio in Do dove serve, rimando `:doc:` al capitolo. I `:term:` nei capitoli (A3) non si introducono ora; se ne riparla dopo l'indice. *Attuato il 2026-12-20:* 17 voci (da 54 a 71): minore naturale, armonica e melodica, scala a toni interi, scala diminuita, circolo delle quinte, sus, nota di avvicinamento, nota di passaggio, ostinato, parallelismo, pulsazione, suddivisione, metro, *groove*, polimetria, modulazione metrica. Esclusi i termini di base (intervallo, semitono, grado, triade, tonica, tonalità), che il glossario non ha mai incluso, i singoli modi (coperti da «Modo») e II–V–I (in «Cadenza»).

*Esteso il 2026-12-20 (ADR 0009 di Pratica, A3):* quattordici voci che Teoria non spiega (Arpeggio, Cluster, Drop 2, Drop 3, Drop 2 e 4, Enclosure, Escape, Lick, Nota al canto, Scala bebop, Senza fondamentale, Shell voicing, Turnaround, Voicing) terminano con «In Pratica:» e un link alla sezione di Pratica. Il 2026-12-20 anche Struttura superiore e Voicing per quarte (capitolo 10) e Triadi strette e late (capitolo 5) ricevono il rimando `:doc:` al capitolo e «In Pratica:».

**B3 — Indice analitico.** Si aggiungono marcatori `.. index::` nel punto in cui ciascun concetto è definito o trattato per esteso. Sono da 100 a 150 concetti, con rinvii `see:` per sinonimi e termini inglesi. Il `genindex` entra nel toctree subito prima di `note-di-rilascio`.

Prima dei marcatori si approva la lista dei concetti, con il punto del capitolo per ciascuno. Il testo dei capitoli non cambia: l'output del builder `text` deve risultare identico prima e dopo. *Attuato il 2026-12-20:* 116 direttive con 147 voci (133 concetti in 13 capitoli e 14 rinvii), `genindex` fra `glossario` e `note-di-rilascio`. Regole: dopo un titolo il marcatore va a margine prima del primo paragrafo, e dopo un eventuale blocco rientrato (che la direttiva assorbirebbe); per una frase, prima del suo paragrafo o dell'intero elenco; sottovoci con `voce; sottovoce`; i rinvii verso una sottovoce usano la forma con la virgola mostrata dall'indice. Le voci del glossario che i capitoli non spiegano (Drop 2, Enclosure, Scala bebop e altre) restano con il solo rimando al glossario. Segnalato e non corretto: la voce «Emiolia» rimanda al capitolo 12, che non usa la parola. *Risolto il 2026-12-20:* il capitolo 12 tratta il fenomeno come «ciclo continuo di tre» in «Spostamento ritmico e gruppi di tre»; la voce lo dice e rimanda anche a Pratica, che usa la parola, e il marcatore di quella sezione riceve `single: Emiolia`.

**C2 — Per approfondire.** Una pagina breve, `per-approfondire.rst`, che elenca soltanto le opere e le risorse già citate nei capitoli, ciascuna con il capitolo che la usa. Nessuna opera nuova. Nel toctree sta dopo `glossario`. *Attuato il 2026-12-20:* tre libri (Bergonzi voll. 1 e 2, Werner) e cinque risorse in rete, autore, titolo e volume senza editore né anno, perché i capitoli non li danno; le sezioni «Riferimenti per approfondire» dei capitoli 10 e 11 restano.

**D1 — Ascolti.** Nessuna pagina: gli ascolti restano nei riquadri e nel capitolo 13.

**E2 — Collegamenti con Storia.** Nel capitolo 13, per ciascun autore, un rimando all'ascolto corrispondente del volume di Storia. *Attuato il 2026-12-20:* 13 collegamenti per i dieci autori. Anche Scofield ha un ascolto, *Decoy* di Miles Davis nel capitolo 6 di Storia, che l'analisi 013 non aveva rilevato. I rimandi sono URL assoluti con l'ancora dell'ascolto, nella stessa forma dei rimandi a Pratica già presenti.

**Ordine di attuazione.** E2; A2; B3; C2. Ogni passo è proposto, applicato su un branch e approvato separatamente. Commit, push e unione a `main` avvengono solo su richiesta dell'utente.

**Ordine dei capitoli.** Resta invariato (10, 12, 13, 11) per conservare gli URL pubblicati.

## Conseguenze

- **Editoriali.** Il testo visibile cambia solo per i rimandi a Storia nel capitolo 13 e per le nuove voci del glossario. I marcatori `index` sono invisibili nell'HTML.
- **Pratica.** Le nuove voci del glossario valgono anche per Pratica, che lo richiama dall'introduzione. Pratica non avrà un glossario proprio; i suoi apparati si decidono con un'analisi a parte.
- **Storia.** Non cambia. I rimandi dipendono dalle etichette `ascolto-*` di Storia: se una viene rinominata, il collegamento si rompe. Non c'è un controllo automatico.
- **PDF ed ePub.** L'indice compare in fondo al PDF. L'ordinamento delle voci accentate e dei rinvii `see:` va controllato su Read the Docs.
- **Note di rilascio.** Ogni passo pubblicato ha la sua voce, sotto la data del push.
- **Reversibilità.** Ogni passo è indipendente e si può togliere senza toccare gli altri.

## Verifica

1. Build HTML con `-W` riuscita dopo ogni passo.
2. E2: ogni URL verso Storia punta a un'ancora esistente nella build di Storia.
3. A2: ogni nuova voce rimanda a un capitolo che spiega davvero il termine.
4. B3: output `text` identico prima e dopo; ogni concetto della lista approvata ha un marcatore; controllo del PDF su Read the Docs.
5. C2: ogni voce della pagina è citata in un capitolo.

Questione aperta: se introdurre i `:term:` nei capitoli (A3), da rivalutare dopo l'indice.

## Collegamenti

- Analisi collegata: [Apparati del volume](../analisi/013-apparati-del-volume.md).
- Precedente nel volume di Storia: ADR 0002 di `appunti-storia`, «Chiusura e apparati».
- Il glossario esistente viene dall'[analisi 012](../analisi/012-chiusura-revisione-editoriale.md).
