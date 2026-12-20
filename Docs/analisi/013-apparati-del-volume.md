# Analisi — Apparati del volume

- Data: 2026-12-20
- Stato: decisione accettata ([ADR 0007](../adr/0007-apparati-del-volume.md)) il 2026-12-20, con tutte le raccomandazioni; attuata per intero il 2026-12-20 (rimandi a Storia, glossario, indice analitico, Per approfondire)
- Ambito e richiesta: valutare se e quali apparati di consultazione aggiungere a Teoria. Lo spunto è la chiusura del volume di Storia (ADR 0002 di `appunti-storia`), completata il 20 dicembre 2026. Sono compresi i collegamenti fra Teoria e Storia. Pratica avrà un'analisi propria; Repertorio è fuori ambito.

## Problema e risultato atteso

Teoria è un manuale da consultare oltre che da leggere: il lettore torna a cercare un concetto («dov'è la sottodominante minore?»), una definizione o un autore. Oggi lo aiutano solo il sommario e il glossario. Il risultato atteso è decidere quali apparati servono davvero a un volume di teoria, senza importare in blocco quelli di Storia, che è un libro di racconto.

## Evidenze

**Il volume.** 13 capitoli e 2 pagine di servizio, circa 38.000 parole. Il capitolo più lungo è il 4 (Scale, circa 7.900 parole e 48 sezioni). Nel toctree l'ordine è 10, 12, 13, 11, per conservare gli URL pubblicati (decisione dell'utente, 13 novembre 2026, analisi 012).

**Glossario.** `glossario.rst`, scritto il 13 novembre 2026 (analisi 012), ha 54 voci, usa la direttiva `glossary` con `:sorted:` e copre «i termini usati nei due volumi, Teoria e Pratica». Ogni voce rimanda al capitolo con `:doc:`.

- Nei capitoli non c'è nessun `:term:`: dal testo non si arriva mai al glossario.
- *Inferenza:* la direttiva `glossary` registra già ogni voce nell'indice generale di Sphinx, quindi `genindex` esiste e contiene le 54 voci. Però non è nel toctree e nessuna pagina lo collega. Va verificato con una build.
- Termini messi in grassetto nei capitoli ma assenti dal glossario: minore naturale e minore armonica (capitoli 4 e 6), note di avvicinamento, note di passaggio, ostinato, parallelismo, poli-pentatonica, pulsazione, suddivisione, *groove*, polimetria, modulazione metrica. I nomi degli intervalli sono spiegati nel capitolo 3. Gli altri 300 grassetti circa sono enfasi, intestazioni ricorrenti («Ascolta.», «Prova adesso.», «Soluzioni») o sigle di accordi.

**Indice.** Nei capitoli non c'è nessun marcatore `.. index::`. In LaTeX il motore è LuaLaTeX (`conf.py`), come in Storia; xindy non è configurato esplicitamente.

**Fonti.** Le citazioni sono poche e tutte precise:

- Jerry Bergonzi, *Inside Improvisation*: vol. 1, *Melodic Structures* (capitolo 5), e vol. 2, *Pentatonics* (capitolo 4);
- Kenny Werner, *Effortless Mastery* (capitolo 1);
- quattro risorse in rete: Berklee, corso HR-212, e University of Minnesota Libraries, *Quartal Harmony* (capitolo 10); *Open Music Theory*, due capitoli sulla tonicizzazione, e University of Puget Sound, *Tonicization versus Modulation* (capitolo 11).

Gli altri 20 collegamenti esterni puntano a Pratica, a Repertorio o al canale YouTube.

**Ascolti.**

- I riquadri «Prima di leggere» dei capitoli 2–10 e 12 citano un'incisione ciascuno, senza minutaggi né collegamenti: *So What*, *Over the Rainbow*, *Maria*, *Peace Piece*, *Autumn Leaves*, *Take the A Train*, *Stella by Starlight*, *Giant Steps*, *Maiden Voyage* e *Take Five* (analisi 012).
- Il capitolo 13 analizza dieci autori: Django Reinhardt, Charlie Christian, Wes Montgomery, Jim Hall, Pat Metheny, Joe Pass, George Benson, Pat Martino, John Scofield e John McLaughlin. Ciascuno rimanda al percorso corrispondente in Pratica.

**Collegamenti con Storia.**

- Storia rimanda a Teoria 12 volte, a partire dai percorsi d'autore. Teoria non rimanda mai a Storia, salvo la voce delle note di rilascio sulla barra di navigazione.
- Tutti e dieci gli autori del capitolo 13 hanno un ascolto in Storia (l'analisi del 20 dicembre 2026 ne contava nove; Scofield è stato aggiunto durante l'attuazione):

| Autore (capitolo 13 di Teoria) | Ascolto in Storia |
|---|---|
| Django Reinhardt | *Nuages* (capitolo 3); *Anouman* (capitolo 4) |
| Charlie Christian | *Seven Come Eleven* e *Solo Flight* (capitolo 3) |
| Wes Montgomery | *West Coast Blues* (capitolo 5) |
| Jim Hall | *Without a Song* con Rollins (capitolo 5); *Alone Together* con Ron Carter (capitolo 8) |
| Pat Metheny | *Are You Going with Me?* (capitolo 6) |
| Joe Pass | *Cherokee* (capitolo 8) |
| George Benson | *The Sweet Alice Blues* con Jack McDuff (capitolo 5) |
| Pat Martino | *Impressions* (capitolo 8) |
| John McLaughlin | *Emergency!* con il Lifetime di Tony Williams (capitolo 6) |
| John Scofield | *Decoy* con Miles Davis (capitolo 6), fra gli ascolti guidati; rilevato il 20 dicembre 2026, durante l'attuazione |

## Dipendenze e impatto

- **Capitoli.** Un indice richiede marcatori `.. index::` nei sorgenti, invisibili nell'HTML. Il metodo di Storia lo prova: confronto dell'output del builder `text` prima e dopo, che deve risultare identico. I `:term:` cambiano invece il testo visibile, perché il termine diventa un collegamento.
- **PDF ed ePub.** Il `genindex` nel toctree compare nell'HTML. In LaTeX Sphinx stampa l'indice in fondo al volume. L'ordinamento con le lettere accentate va verificato su Read the Docs, perché in locale manca la catena LaTeX.
- **Pratica.** Il glossario dichiara di coprire anche Pratica, e Pratica lo richiama dalla sua introduzione. Ogni voce nuova vale quindi per entrambi i volumi. Un secondo glossario in Pratica duplicherebbe le definizioni.
- **Storia.** I collegamenti verso Storia sono URL assoluti con ancora, per esempio `…/05-modernita-plurali.html#ascolto-west-coast`. Si rompono se Storia rinomina un'etichetta `ascolto-*`; non esiste un controllo automatico (stesso limite delle copie in `_static/pratica`, analisi 012).
- **Note di rilascio.** Ogni passo pubblicato va nelle note sotto la data del push.

## Alternative e criteri di confronto

Criteri: utilità per chi consulta, nessun contenuto inventato, costo di manutenzione e invarianza del testo dei capitoli.

**A — Glossario**

1. Lasciarlo com'è.
2. Aggiungere le 10–12 voci mancanti elencate sopra, con il rimando al capitolo come le altre.
3. Come 2, più un `:term:` alla prima occorrenza di ogni termine in ciascun capitolo. È il collegamento più utile, ma cambia il testo visibile in decine di punti e va mantenuto a ogni revisione.

**B — Indice analitico dei concetti**

1. Nessun indice.
2. Rendere visibile il `genindex` già generato dalle voci del glossario, aggiungendolo al toctree. Costo quasi nullo, ma ogni voce porta al glossario, non al capitolo.
3. Come 2, più marcatori `.. index::` nel punto in cui ogni concetto è definito o trattato per esteso. Sono da 100 a 150 concetti, con rinvii `see:` per sinonimi e termini inglesi (per esempio *tritone substitution* → sostituzione di tritono). Porta direttamente alla spiegazione.

**C — Fonti**

1. Lasciarle nei capitoli.
2. Una breve pagina «Per approfondire» con le sole opere già citate: i due volumi di Bergonzi, Werner e le quattro risorse in rete, ciascuna con il capitolo che la usa.
3. Una bibliografia ampia di teoria jazz: da scartare, perché introdurrebbe opere che il volume non usa.

**D — Ascolti**

1. Lasciarli nei riquadri.
2. Una pagina che raccolga gli ascolti dei riquadri e dei percorsi d'autore, per capitolo. Il guadagno è modesto: sono una ventina di titoli, senza dati discografici né collegamenti, e il volume ha scelto di non indicare minutaggi.

**E — Collegamenti con Storia**

1. Nessun collegamento.
2. Nel capitolo 13, una riga per autore che rimanda all'ascolto di Storia della tabella sopra, o al capitolo per Scofield. Completa il percorso inverso dei rimandi che Storia fa già verso Teoria.

**Esclusi:** linea del tempo, guida d'ascolto e sintesi per temi. Sono apparati di un racconto storico e in un manuale di teoria non hanno un ruolo.

## Raccomandazione

- **A2:** completare il glossario. Rimandare A3 (`:term:` nei capitoli) a dopo l'indice, e decidere allora se serve ancora.
- **B3:** un indice analitico con marcatori nei capitoli, nel toctree subito prima delle note di rilascio. È il guadagno più grande per un manuale.
- **C2:** «Per approfondire», breve e limitata alle opere citate. In alternativa si può rinunciare, perché le citazioni sono già nel punto giusto dei capitoli.
- **D1:** nessuna pagina di ascolti.
- **E2:** i rimandi a Storia nel capitolo 13.

Decisioni da prendere: A, B, C, D, E. Accettate le scelte, si registrano in un ADR (il primo numero libero in Teoria è 0007, perché 0002, 0003 e 0005 sono usati negli altri volumi).

## Piano di verifica ed eventuale attuazione

Ordine proposto, un passo alla volta: proposta, approvazione, applicazione su un branch, pubblicazione su richiesta.

1. **E2**, rimandi a Storia: il passo più piccolo e indipendente.
2. **A2**, voci mancanti del glossario.
3. **B3**, indice analitico. Prima la lista dei concetti con il punto in cui ciascuno è trattato, da approvare; poi i marcatori. Il criterio di accettazione è l'output `text` identico prima e dopo.
4. **C2**, se scelta.

Ogni passo deve superare la build HTML con `-W`. Dopo il passo 3 servono il controllo del PDF su Read the Docs e le note di rilascio.

Rischi:

- concetti indicizzati in modo incoerente fra capitoli, mitigato da una lista unica approvata prima;
- collegamenti verso Storia che si rompono se cambia un'etichetta, mitigato da un controllo manuale degli URL alla pubblicazione;
- crescita del glossario oltre il necessario, mitigata dal criterio «termine spiegato in un capitolo e usato in più punti».
