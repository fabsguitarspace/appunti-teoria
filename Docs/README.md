# KB ARCHITECT — Appunti di Teoria

Aggiornamento: 13 novembre 2026. Questa KB descrive i sorgenti presenti; non certifica lo stato dei siti pubblicati.

Versione: **1.0** (`VERSIONE` in `src/docs/conf.py`) dall'11 novembre 2026, per decisione dell'utente: il volume è considerato sostanzialmente completo. Nessun tag git di versione. Dal 14 novembre 2026, su richiesta dell'utente, la versione completa è **MAJOR.MINOR.PATCH**: MAJOR.MINOR si scrive a mano nella riga `VERSIONE = "X.Y"` di `src/docs/conf.py`; la patch conta i commit successivi all'ultimo cambio di quella riga, quindi avanza a ogni push su main e riparte da 0 quando si cambia MAJOR.MINOR. La data di aggiornamento è quella dell'ultimo commit. Entrambe compaiono in fondo alla homepage e nel frontespizio del PDF ed ePub; il calcolo è in `src/docs/versione_git.py`, copia identica nei quattro volumi, e `.readthedocs.yaml` completa la storia git prima della build.

## Modalità di lavoro

Leggere questa pagina e [architettura](architettura.md) prima di proporre interventi. In modalità ARCHITECT produrre analisi, mappe di dipendenze, alternative e ADR dentro `Docs`. La scrittura assistita e la possibile ristrutturazione dei contenuti sono state richieste esplicitamente dall’utente. Nella fase ARCHITECT elaborare prima struttura e obiettivi; passare alla redazione nel perimetro concordato. Una proposta non equivale a una decisione approvata.

Per ogni richiesta: chiarire problema e risultato atteso; rileggere i sorgenti coinvolti; distinguere fatti, inferenze e punti aperti; valutare impatto su entrambi i progetti; documentare opzioni e criteri di verifica. Usare il [modello di analisi](analisi/TEMPLATE.md) e il [modello ADR](adr/TEMPLATE.md).

## Identità e perimetro

Percorso concettuale: notazione, intervalli, scale, accordi, armonia funzionale, cromatica e diminuita, modulazione e armonia non funzionale. Il capitolo scale interpreta il cromatismo attraverso contesto, direzione e risoluzione.

Il progetto fratello è `../appunti-pratica`. Teoria spiega strutture e relazioni; Pratica le applica alla tastiera. Questa distinzione è una lettura del materiale, non una decisione storica documentata. Prima di spostare contenuti verificare prerequisiti, duplicazioni utili e collegamenti tra i due percorsi.

## Mappa dei capitoli

- `src/docs/1-introduzione.rst`: Introduzione
- `src/docs/2-prima-delle-note.rst`: Prima ancora delle note
- `src/docs/3-intervalli.rst`: Intervalli
- `src/docs/4-scale.rst`: Scale
- `src/docs/5-accordi.rst`: Accordi
- `src/docs/6-armonia-funzionale.rst`: Armonia funzionale
- `src/docs/7-armonia-cromatica.rst`: Armonia cromatica
- `src/docs/8-armonia-diminuita.rst`: Armonia diminuita
- `src/docs/9-modulazione.rst`: Modulazione
- `src/docs/10-armonia-non-funzionale.rst`: Armonia non funzionale
- `src/docs/12-ritmo-sviluppo.rst`: Ritmo e sviluppo del materiale
- `src/docs/13-percorsi-autore.rst`: Ascoltare e analizzare i percorsi d’autore
- `src/docs/11-letture-armoniche.rst`: Leggere un percorso armonico (capitolo conclusivo; nel toctree segue il 13)

## Gestione delle decisioni

Le scelte storiche osservate nei sorgenti non sono considerate approvate retroattivamente. Per nuove decisioni usare `adr/NNNN-titolo.md`, numero progressivo libero, stato iniziale Proposto. Stati: Proposto, Accettato, Respinto, Superato. Registrare autore della decisione e data quando disponibili; non inventarli. Un ADR superato resta consultabile e rimanda al successore.

## Manutenzione

I sorgenti prevalgono sulla KB. Dopo cambiamenti rilevanti aggiornare evidenze e data; verificare sempre percorsi e riferimenti prima di riutilizzare una conclusione. `Docs` è distinta da `src/docs` e non entra nella build Sphinx corrente.

**Note di rilascio** (dal 19 novembre 2026, su richiesta dell'utente): `src/docs/note-di-rilascio.rst`, ultima voce dell'indice e collegata dal piè di pagina della homepage. A ogni modifica dei contenuti pubblicata (ogni push su main fa avanzare la PATCH) aggiungere una voce, scritta per il lettore, nella sezione «Prossimo aggiornamento»; alla pubblicazione la sezione diventa una sottosezione datata («19 novembre 2026») sotto la versione MAJOR.MINOR corrente. Quando cambia `VERSIONE` in `src/docs/conf.py` aprire una nuova sezione «X.Y (dal …)» in cima. `tests/test_note_di_rilascio.py` (copia identica nei quattro volumi) controlla pagina, indice, sezione della versione attuale e ordine delle date.

## Analisi disponibili

- [Pipeline musicale: dipendenze, aggiornamento e alternative](analisi/001-pipeline-musicale.md) — analisi congiunta dei due repository; raccomandazioni da decidere.

- [Rigenerazione controllata: prima misura](analisi/002-rigenerazione-controllata.md) — risultati delle fasi eseguibili e limiti.

## ADR disponibili

- [ADR 0001 — LilyPond diretto e generazione Python](adr/0001-lilypond-diretto-e-generazione-python.md) — Accettato, 2026-11-08.

- [ADR 0004 — Libreria musicale comune ai tre progetti](adr/0004-libreria-musicale-comune.md) — Accettato, 2026-11-11. Copia comune con appunti-repertorio e il progetto fratello; migrazione non avviata. I numeri 0002–0003 sono usati solo in appunti-repertorio.
- [ADR 0006 — Piano elettrico al posto della chitarra negli esempi audio](adr/0006-piano-elettrico-negli-esempi-audio.md) — Accettato, 2026-11-24. Copia comune ai tre volumi (in Teoria il numero 0005 non è usato): soundfont predefinito `AppuntiEPiano.sf2` (piano elettrico originale in FM, variante morbida) generato dalla libreria appunti-musica; tutti gli MP3 ricompilati.
- [ADR 0007 — Apparati del volume](adr/0007-apparati-del-volume.md) — Accettato, 2026-12-20. Dal 20 dicembre 2026 diciassette voci del glossario rimandano a Pratica (ADR 0009 di Pratica, A3, più Struttura superiore, Triadi strette e late e Voicing per quarte); la voce Emiolia indica la sezione del capitolo 12 che tratta il fenomeno. Voci mancanti nel glossario, indice analitico dei concetti con marcatori nei capitoli, pagina «Per approfondire» con le sole opere citate, rimandi agli ascolti di Storia nel capitolo 13; nessuna pagina di ascolti. Ordine: rimandi a Storia, glossario, indice, Per approfondire. Rimandi a Storia attuati il 20 dicembre 2026 (capitolo 13, 13 collegamenti agli ascolti di Storia per i dieci autori); lo stesso giorno il glossario passa da 54 a 71 voci e l'indice analitico entra nel toctree (116 marcatori nei capitoli). Lo stesso giorno entra «Per approfondire»: l'ADR è attuato per intero.

- [Ristrutturazione editoriale e scrittura assistita](analisi/003-ristrutturazione-editoriale.md) — proposta aperta; i capitoli mancanti sono ipotesi.

- [Ripristino della build Sphinx](analisi/004-ripristino-build-sphinx.md) — modifiche e verifiche eseguite.

- [Correzioni pipeline musicale e ritaglio PDF](analisi/005-correzioni-pipeline-musicale.md) — implementazione, uso e verifiche.

- [Audit dei file musicali non referenziati](analisi/006-file-non-referenziati.md) — elenchi MP3, PDF e LilyPond con evidenze.

- [Completamento del percorso di teoria](analisi/007-completamento-teoria.md) — finale, modulazione e letture armoniche, 10 novembre 2026.

- [Modern jazz, fusion e sviluppo ritmico](analisi/008-modern-jazz-fusion.md) — ampliamento armonico e nuovo percorso ritmico con spartiti/audio, 10 novembre 2026.

Il nuovo capitolo `src/docs/12-ritmo-sviluppo.rst` precede le letture conclusive nell’indice.

- [Ascoltare e analizzare i percorsi d’autore](analisi/009-percorsi-autore.md) — dieci analisi collegate al percorso operativo di Pratica; nuovo capitolo `src/docs/13-percorsi-autore.rst`, 10 novembre 2026.

- [Read the Docs: formati degli spartiti](analisi/010-readthedocs-formati-spartiti.md) — PDF esistenti per LaTeX, SVG per HTML/ePub, 10 novembre 2026.

- [Riscrittura dei passaggi con voce da manuale tradotto](analisi/011-riscrittura-passaggi-tradotti.md) — capitoli 6–8 riscritti da zero (cadenze, tonalità minore, armonia cromatica, diminuiti di passaggio), con l'introduzione di Pratica, 13 novembre 2026.

- [Chiusura dei punti della revisione editoriale](analisi/012-chiusura-revisione-editoriale.md) — lettura a posteriori, autoverifiche 3–9, capitoli 9 e 11 ampliati, spartiti nel 13, glossario, ascolti d'apertura e cellula guida, 13 novembre 2026.

- [Correzioni concettuali e strutture melodiche](../../appunti-pratica/Docs/analisi/022-strutture-melodiche-revisione-integrata.md) — fase A applicata il 14 novembre 2026: intervalli, pentatoniche, funzione dominante, aree tonali e simmetria del diminuito; proposta e verifica nel documento congiunto. Il 14 novembre 2026 aggiunto in fondo a «Sviluppare una cellula» (`12-ritmo-sviluppo.rst`) il rimando alla nuova pagina di Pratica sulle strutture melodiche. Sempre il 14 novembre 2026 applicato il completamento della fase A sul minore (M1–M7): la tonica minore non è più descritta come instabile; la mobilità riguarda sesto e settimo grado (`4-scale.rst`, `6-armonia-funzionale.rst`).

- [Pagina «Da dove comincio» di Pratica](../../appunti-pratica/Docs/analisi/023-pagina-da-dove-comincio.md) — INT-10, 14 novembre 2026: aggiunto in `1-introduzione.rst`, «Come leggerli», il rimando ai tre percorsi del volume di Pratica.

- [Fase B: strutture e pentatoniche](../../appunti-pratica/Docs/analisi/022-strutture-melodiche-revisione-integrata.md) — 14 novembre 2026, classificazione ricavata da J. Bergonzi, *Inside Improvisation* voll. 1–2: definizione generale e cinque pentatoniche alterate in `4-scale.rst`, tre segmenti dell'accordo di tredicesima e note da trattare in `5-accordi.rst`, scelta della pentatonica sull'accordo e note comuni in `10-armonia-non-funzionale.rst`. Aggiunto poi in `4-scale.rst` il rimando alla nuova pagina Pentatoniche di Pratica.

- [Ritmo melodico](../../appunti-pratica/Docs/analisi/025-ritmo-melodico.md) — 22 novembre 2026, nuova pagina di Pratica e strumento Ritmi ispirati a J. Bergonzi, *Inside Improvisation* vol. 4: in `12-ritmo-sviluppo.rst` due rimandi (spostamento ritmico, «Dall'analisi alla pratica»); nel glossario le voci emiolia, poliritmia e spostamento ritmico. Sul ramo `ritmo-melodico`, da approvare.

- [Apparati del volume](analisi/013-apparati-del-volume.md) — glossario, indice analitico, fonti, ascolti e collegamenti con Storia; accettata il 20 dicembre 2026, collegata all'ADR 0007.
