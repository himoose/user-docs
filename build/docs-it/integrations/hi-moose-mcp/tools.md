---
source_hash: 723aeeb938523997c4657fa066cdd2d3750ab24500628df41a5032c35ce2340d
---
!!! note "Traduzione automatica"
    Questa pagina è stata tradotta da un'IA. La versione inglese è quella di riferimento.

    [Leggila in inglese](https://himoose.com/docs/integrations/hi-moose-mcp/tools/)


# Riferimento degli strumenti

Ogni strumento che Hi, Moose MCP offre a un'app collegata, con cosa riceve e cosa restituisce. Non chiami gli strumenti tu: l'app sceglie lo strumento in base a ciò che chiedi. Questa pagina ti dice cosa chiedere e cosa aspettarti.

Ogni strumento tranne `list_projects` e `get_result` riceve un **progetto**, con il nome mostrato in Hi, Moose. Di' il nome del progetto nella richiesta quando ne hai più di uno, per esempio «per il progetto Acme».

## Quanto tempo richiedono

| Strumento | Tempo tipico |
|---|---|
| Elencare progetti, brief, bozze | Pochi secondi |
| Verificare la copertura del sito | Meno di un minuto |
| Trovare le pagine del sito | Circa un minuto; qualche minuto su un sito grande |
| Verifica di visibilità, lettura di una risposta | Pochi secondi |
| Elenco delle opportunità | Da pochi secondi a un minuto |
| Analisi dei divari con un concorrente | Da uno a due minuti |
| Elenco del monitoraggio, riepilogo di visibilità, elenco dei risultati | Pochi secondi |
| Verifica del collegamento a Search Console, query di Search Console | Pochi secondi |
| Brief di contenuto, bozza, FAQ, punti chiave, immagine in evidenza | Da uno a tre minuti |
| Rilettura della bozza | Da uno a due minuti |
| Verifica tecnica della pagina | Da uno a tre minuti |
| Audit AEO | Da due a quattro minuti |
| Aggiornamento contenuto | Da tre a sei minuti |
| Link interni | Circa un minuto |
| Episodio audio | 5 minuti per short, 9 per standard, 15 per deep |

Quando uno strumento impiega più tempo di quanto l'app è disposta ad aspettare, risponde «ancora in corso» con un id del lavoro. L'app usa poi `get_result` per ritirare il lavoro pronto; chiedile di controllare di nuovo se non lo fa.

## Progetti e Library

### list_projects

Elenca i progetti Hi, Moose su cui puoi lavorare. Ogni altro strumento ha bisogno di un progetto, quindi l'app di solito chiama prima questo.

Chiedi: «Elenca i miei progetti Hi, Moose.»

### list_briefs

Elenca i brief di contenuto salvati nella Library per un progetto, dal più recente, fino a 50. Usalo quando fai riferimento a un brief creato in precedenza.

Chiedi: «Mostra i brief salvati per Acme.»

### list_drafts

Elenca le bozze salvate nella Library per un progetto, dalla più recente, fino a 50.

Chiedi: «Quali bozze ho in Acme?»

### get_result

Ritira il lavoro avviato da un altro strumento, tramite l'id del lavoro. Aspetta fino a un minuto che finisca. L'app lo chiama da sola; ti serve solo quando l'app dice che il lavoro è ancora in corso e vuoi che controlli di nuovo.

## Copertura del sito

### check_site_coverage

Verifica nell'ultima scansione del tuo sito se ci sono pagine che coprono già uno o più argomenti.

| Input | Obbligatorio | Significato |
|---|---|---|
| topics | sì | Da una a quindici frasi brevi, per esempio «generazione SBOM per Python» |
| parentTopic | no | L'argomento più ampio a cui appartengono i topic, usato per valutare la copertura parziale |

Per ogni argomento risponde **covered**, **partial**, **uncovered** o **unknown**, con gli URL delle pagine più vicine come prova e la data della scansione verificata. Unknown significa che la verifica non ha potuto girare per quell'argomento, non che il sito ne è privo.

Chiedi: «Il nostro sito copre già SCA vs SAST?»

### find_site_pages

Elenca tutte le pagine dell'ultima scansione del tuo sito legate a un argomento, per un inventario dei contenuti o una verifica di ciò che esiste già. Hi, Moose assegna un punteggio a ogni pagina indicizzata rispetto all'argomento, poi un modello controlla ogni candidata e scarta le pagine che hanno in comune con l'argomento solo una parola.

| Input | Obbligatorio | Significato |
|---|---|---|
| topic | sì | Una frase breve, per esempio «generazione SBOM», fino a 200 caratteri |
| limit | no | Un elenco più corto, quando vuoi solo le pagine più vicine. Senza, ricevi tutte le pagine correlate, fino a 500. |
| urlContains | no | Solo le pagine il cui URL contiene questo testo, per esempio «/learn/» |
| includePassages | no | Restituisce anche il passaggio di ogni pagina che corrisponde meglio all'argomento. Allunga molto il risultato. Predefinito false. |

Restituisce le pagine correlate, dalla più vicina alla meno vicina, ognuna con URL, titolo, punteggio di somiglianza, tipo di pagina e date, più quante pagine sono state controllate, se l'elenco è stato tagliato e la data della scansione. Usa invece `check_site_coverage` quando la domanda è se un argomento è coperto.

Chiedi: «Elenca tutte le pagine che abbiamo sulla generazione SBOM.»

## Contenuti

### create_content_brief

Crea un brief di contenuto basato sulla ricerca: obiettivo, pubblico, motivazione, gruppi di parole chiave, struttura consigliata e vincoli, fondato sui risultati di ricerca attuali, sulla scansione del tuo sito, sulle linee guida del brand e su Brand Truth.

| Input | Obbligatorio | Significato |
|---|---|---|
| topic | sì | L'argomento, la domanda o il titolo provvisorio, fino a 400 caratteri |
| targetUrl | no | La pagina del tuo sito a cui è destinato il brief |
| templateType | no | Il tipo di contenuto: «Blog post», «Landing page», «Comparison page», «Guide» |
| guidance | no | Requisiti decisi altrove: taglio, punti da includere, tono. Fino a 4.000 caratteri. |
| opportunityId | no | L'id di una riga di `visibility_list_opportunities`. Hi, Moose sul dispositivo host cerca la riga, aggiunge al brief le sue prove del divario e legge le pagine che i motori di risposta hanno citato per essa. |
| referenceUrls | no | Fino a 6 URL di pagine che i motori di risposta hanno citato per questo argomento, di solito le fonti di quella riga di opportunità. Hi, Moose legge ogni pagina per intero e la passa al brief come fonte di riferimento. Funziona sul dispositivo host e nel cloud. |

Restituisce il brief come testo più un id del brief che lo strumento per le bozze usa. Salvato nella Library. Quando il brief parte da un'opportunità, il suo elenco «Dati utilizzati» indica quante di quelle pagine citate sono state lette, con il conteggio delle parole.

Chiedi: «Scrivi un brief di contenuto per una guida alla generazione SBOM per team Python.»

### create_draft

Scrive una prima bozza pubblicabile da un brief, nella voce del tuo brand, fondata sul brief, su Brand Truth e sulle linee guida del brand, con link interni scelti dalla scansione del tuo sito e una passata di rifinitura.

| Input | Obbligatorio | Significato |
|---|---|---|
| briefId | uno dei due | Un brief creato in Hi, Moose |
| brief | uno dei due | Un brief scritto altrove, come testo, fino a 60.000 caratteri |
| briefTitle | no | Il titolo provvisorio, quando passi un brief come testo |
| templateType | no | Il tipo di contenuto, quando passi un brief come testo |
| guidance | no | Requisiti aggiuntivi, fino a 4.000 caratteri |

Restituisce la bozza come testo più un id della bozza. Salvata nella Library.

Chiedi: «Scrivi l'articolo da quel brief.» oppure «Ecco un brief che ho scritto, scrivi la bozza per Acme: ...»

### refresh_content

Aggiorna un contenuto che hai già. Hi, Moose legge il contenuto attuale, ricava la query di ricerca a cui punta (o usa quella che indichi), esegue la stessa ricerca dal vivo di un brief di contenuto per quella query e confronta i due: cosa funziona ancora, cosa sembra datato, quali fatti vanno aggiornati, cosa coprono le pagine posizionate e citate che il tuo contenuto non copre, e quali domande fanno gli utenti a cui non risponde.

| Input | Obbligatorio | Significato |
|---|---|---|
| url | uno dei tre | La pagina pubblicata. La scelta migliore, perché il confronto usa esattamente ciò che è online. |
| draftId | uno dei tre | Una bozza salvata |
| content | uno dei tre | Il contenuto attuale come testo, fino a 60.000 caratteri |
| title | no | Il titolo, quando passi il contenuto come testo |
| targetQuery | no | La domanda o la query di ricerca che il contenuto aggiornato deve vincere, fino a 200 caratteri. Senza di essa Hi, Moose individua la query principale dal contenuto e la indica nel risultato. |
| templateType | no | Il tipo di contenuto, per esempio "Articolo del blog" o "Pagina di destinazione" |
| guidance | no | Requisiti per l'aggiornamento: sezioni da mantenere, punti da aggiungere, tono. Fino a 4.000 caratteri. |

Restituisce due cose, entrambe salvate nella Library: un brief di aggiornamento (il confronto, un elenco di modifiche e un brief di contenuto completo per la versione aggiornata) e una bozza revisionata che mantiene struttura, voce e link attuali e applica le modifiche. Scarica il brief dalla Library come PDF, Word o Markdown quando devi motivare l'aggiornamento internamente.

Chiedi: "Aggiorna https://acme.example/guides/sbom." oppure "Questo articolo ha due anni, aggiornalo per 'strumenti per generare SBOM': ..."

### create_featured_image

Crea un'immagine in evidenza per un articolo, 1200 per 630, nel tuo stile di immagini salvato quando ne è impostato uno.

| Input | Obbligatorio | Significato |
|---|---|---|
| draftId | uno dei due | Una bozza creata in Hi, Moose |
| title e summary | uno dei due | Il titolo dell'articolo e un breve riassunto, fino a 6.000 caratteri, quando non c'è una bozza |
| styleIntent | no | Un desiderio per questa singola immagine: atmosfera, scena, colori. Lo stile salvato si applica comunque. |

Restituisce l'immagine, un link al PNG e un testo alternativo scritto a partire dall'immagine finita: descrive prima l'immagine e nomina una volta l'argomento dell'articolo, circa 125 caratteri, nella lingua dell'articolo. Il file viene salvato anche sul dispositivo host.

Chiedi: «Crea un'immagine in evidenza per quella bozza, luce serale, senza persone.»

### create_faqs

Scrive le domande frequenti con le risposte per un contenuto, nella voce del tuo brand, più il markup schema FAQPage pronto da incollare nella pagina. Negli account a pagamento le domande vengono prima ricavate dal comportamento di ricerca reale.

| Input | Obbligatorio | Significato |
|---|---|---|
| draftId | uno dei due | Una bozza salvata |
| url | uno dei due | Una pagina pubblicata del tuo sito |
| guidance | no | Pubblico, domande che devono comparire, tono. Fino a 4.000 caratteri. |

Chiedi: «Scrivi le FAQ per https://acme.example/guides/sbom.»

### create_key_points

Scrive i punti chiave di un contenuto: affermazioni brevi e citabili nella voce del tuo brand, che i motori di risposta possono riprendere.

| Input | Obbligatorio | Significato |
|---|---|---|
| draftId | uno dei due | Una bozza salvata |
| url | uno dei due | Una pagina pubblicata del tuo sito |
| guidance | no | Pubblico, punti che devono comparire, tono. Fino a 4.000 caratteri. |

Chiedi: «Dammi i punti chiave per la bozza della guida SBOM.»

## Audit e link

### review_draft

Rilegge una bozza prima che tu la pubblichi e restituisce fino a cinque rilievi, dal più importante. È una lettura editoriale rapida per AEO, SEO e testo che suona scritto dall'IA. La bozza può arrivare da qualsiasi fonte: Google Docs, Word, il tuo CMS o la chat. Funziona per una persona che chiede in una chat e per un agente che corregge la bozza da solo.

| Input | Obbligatorio | Significato |
|---|---|---|
| content | sì | L'intera bozza come testo o Markdown, con il titolo, i titoli di sezione e i link così come sono scritti. Fino a 300 KB, circa 300.000 caratteri o 45.000 parole. |
| targetQuery | no | La domanda o la ricerca che la pagina dovrebbe vincere, fino a 200 caratteri. Senza, Hi, Moose ne deduce una dalla bozza e la indica come dedotta. |
| contentType | no | Il tipo di pagina, quando lo conosci: `blog-post`, `glossary-post`, `comparison-page`, `product-page`, `landing-page`, `solutions-page`, `documentation`, `case-study` o `other`. Senza, Hi, Moose rileva il tipo dalla bozza. |
| metaDescription | no | La meta description scritta per la pagina, fino a 1.000 caratteri. Viene confrontata con la bozza. |
| title | no | Il titolo, quando non è il primo titolo di sezione della bozza |
| outline | no | Solo per una bozza inviata in più parti: l'elenco completo dei suoi titoli di sezione |

Hi, Moose prima stabilisce che tipo di pagina è la bozza e cosa vuole il suo lettore, poi la rilegge come quel tipo di pagina. Una pagina prodotto, una pagina di destinazione o una pagina di soluzioni viene riletta come una pagina di vendita: non le viene mai chiesto di aggiungere FAQ, un riquadro di riepilogo o più contesto. Il risultato indica il tipo di contenuto, se è stato fornito o rilevato, e quanto è sicuro il rilevamento. Quando il rilevamento è incerto, passa `contentType` e chiedi di nuovo.

Passa `contentType` ogni volta che il tuo flusso di lavoro lo conosce già. Questi sono i valori:

| contentType | Usalo per |
|---|---|
| `blog-post` | Un articolo, una guida o un testo esplicativo. Un articolo che confronta due approcci o tecnologie resta un articolo del blog. |
| `glossary-post` | Una pagina il cui compito è definire un termine |
| `comparison-page` | Una pagina di vendita che mette il tuo prodotto a confronto con concorrenti nominati |
| `product-page` | Una pagina su un prodotto o su una funzionalità di un prodotto |
| `landing-page` | Una pagina di campagna, iscrizione, download o evento costruita attorno a un solo invito all'azione |
| `solutions-page` | Una pagina su un caso d'uso o su un settore |
| `documentation` | Documentazione di prodotto, un tutorial o una guida alla configurazione |
| `case-study` | La storia di un cliente |
| `other` | Qualsiasi altra cosa, per esempio un comunicato stampa |

Controlla cinque cose:

- se la bozza dà al lettore della query obiettivo ciò per cui è venuto
- se le risposte sono facili da trovare e restano corrette anche quando vengono citate da sole
- se le affermazioni importanti sono supportate
- il titolo, i titoli di sezione, il testo dei link e la meta description quando ne viene passata una
- i passaggi che non dicono nulla di specifico o ripetono un punto già detto

Usa Brand Truth, la voce del brand e le linee guida del brand del progetto quando sono salvati.

Vengono restituiti solo i rilievi su cui un redattore attento insisterebbe. Una bozza che non ha bisogno di nulla non restituisce rilievi, ed è un risultato normale. Prima di restituire un rilievo, Hi, Moose verifica che il passaggio citato sia nella bozza parola per parola, che il testo proposto non aggiunga numeri o link che la bozza non contiene e, in una seconda lettura dell'intera bozza, che il problema sia reale e che la correzione non cambi ciò che la bozza dice. Un rilievo che non supera una di queste verifiche viene scartato.

Ogni rilievo ha gli stessi campi, così un agente può applicarlo senza chiedere a nessuno:

| Campo | Significato |
|---|---|
| id | `F1`, `F2` e così via, dal più importante |
| severity | `must_fix` o `should_fix` |
| area | A quale dei cinque controlli appartiene: `intent`, `answer`, `evidence`, `basics` o `writing` |
| section | Il titolo di sezione sotto cui si trova il passaggio, oppure `Title`, `Opening` o `Meta description` |
| currentText | Il passaggio esatto, così com'è nella bozza. Vuoto quando il rilievo riguarda qualcosa che manca. |
| occurrences | Quante volte quel passaggio compare nella bozza. Sopra 1, usa `section` per trovare quello giusto. |
| issue | Cosa non va e cosa costa al lettore |
| action | `replace`, `delete`, `insert` o `add_information` |
| newText | Il testo da inserire, per `replace` e `insert` |
| informationNeeded | Per `add_information`: cosa manca esattamente e dove va, per esempio la fonte di una cifra |

Hi, Moose non inventa mai una fonte, una cifra o un esempio per chiudere un rilievo. Inoltre non peggiora mai una bozza: un'affermazione senza fonte viene segnalata, mai rimossa o attenuata. Quando l'informazione mancante non si trova, il passaggio resta esattamente come l'ha scritto l'autore.

È una rilettura, non una riscrittura: ricevi rilievi, mai una bozza revisionata. Non c'è punteggio, né ricerca dal vivo, né ricerca sui concorrenti. Per quelli usa `run_aeo_audit`. La rilettura non viene salvata nella Library.

#### Per i flussi di lavoro con agenti

Il risultato torna due volte: come testo leggibile e come JSON strutturato con uno schema di output pubblicato, così un agente o uno script possono fare affidamento sui nomi dei campi. Lo schema fa parte dell'elenco degli strumenti su `https://mcp.himoose.com/tools.json`.

Oltre a `findings`, il risultato strutturato contiene:

| Campo | Significato |
|---|---|
| schemaVersion | La versione della forma del risultato. All'interno di una stessa versione i campi vengono solo aggiunti, mai rimossi o rinominati. |
| contentType | Il tipo di pagina con cui la bozza è stata riletta |
| contentTypeSource | `given` quando l'hai passato tu, `detected` quando l'ha stabilito Hi, Moose |
| contentTypeConfidence | `high`, `medium` o `low`, per un tipo rilevato. Con `low`, passa `contentType` e chiedi di nuovo. |
| searchIntent | Cosa vuole il lettore: `informational`, `how-to`, `comparison`, `commercial`, `transactional` o `navigational` |
| targetQuery, targetQueryInferred | La query rispetto a cui la bozza è stata riletta, e se Hi, Moose l'ha dedotta |
| summary | Due frasi: cosa la bozza fa bene e cosa ha più bisogno di essere corretto |
| findingCount, mustFixCount | Quanti rilievi sono stati restituiti e quanti di essi sono `must_fix` |
| received | Cosa è arrivato: parole, titoli di sezione, primo e ultimo titolo di sezione |
| brandContextUsed | Quali tra Brand Truth, voce del brand e linee guida del brand la rilettura ha usato |
| checks | Quanti rilievi candidati c'erano e quanti sono stati scartati prima del risultato |

Un rilievo si presenta così:

```json
{
  "id": "F1",
  "severity": "must_fix",
  "area": "evidence",
  "section": "How fast is the fix?",
  "currentText": "Acme Scan finds the issue and, according to studies, teams fix it 80% faster.",
  "occurrences": 1,
  "issue": "The 80% figure has no source, baseline or method, so a reader cannot check it.",
  "action": "add_information",
  "newText": null,
  "informationNeeded": "The source of the 80% figure, what it was compared with and how it was measured. Add it right after this sentence."
}
```

Per applicare i rilievi a una bozza:

1. Confronta i conteggi di `received` con la bozza che hai inviato. Se non coincidono, una parte della bozza non è arrivata: inviala di nuovo prima di cambiare qualcosa.
2. Prendi i rilievi in ordine. Trova `currentText` nella bozza. È il testo della bozza così come lo vede un lettore, quindi non contiene la barra rovesciata che Google Docs mette prima di caratteri come `_` o `#`.
3. Fai ciò che dice `action`:
    - `replace`: metti `newText` al posto di `currentText`.
    - `delete`: rimuovi `currentText`.
    - `insert`: aggiungi `newText` subito dopo `currentText`, oppure nella sezione indicata in `section` quando `currentText` è vuoto.
    - `add_information`: cerca nelle fonti che hai ciò che indica `informationNeeded` e aggiungilo dove dice. Quando non si trova, lascia il passaggio esattamente com'è e segnala il rilievo come aperto, così una persona può decidere. Non rimuovere e non attenuare mai l'affermazione.
4. Non cambiare nulla che i rilievi non indicano, e non inventare mai una fonte, una cifra o un esempio.

Un elenco `findings` vuoto significa che la bozza non ha bisogno di nulla su questi controlli. Lasciala com'è.

Una rilettura della bozza viene eseguita sul dispositivo host. Nei piani gestiti viene eseguita nel cloud di Hi, Moose quando nessun dispositivo host è online. Una rilettura nel cloud usa Brand Truth e la voce del brand salvati per il progetto, e non le linee guida del brand, che restano sul dispositivo host. Il risultato indica quali dei tre ha usato.

Il risultato inizia con una riga «Received»: il conteggio delle parole e il primo e l'ultimo titolo di sezione di ciò che è arrivato. Confrontala con la tua bozza per confermare che l'app l'ha inviata tutta. Una bozza oltre il limite di dimensione viene rifiutata, mai tagliata. L'app la invia allora in più parti.

I segni lasciati da Google Docs o Word, come una barra rovesciata prima di alcuni caratteri o una prima riga vuota in una tabella, vengono ignorati.

Chiedi: «Rileggi questa bozza prima che la pubblichi: ...» oppure «Rileggi il mio Google Doc "Guida SBOM" per la query "strumenti per generare SBOM".» oppure «Rileggi questa bozza di pagina prodotto e applica le correzioni: ...»

### technical_page_check

Controlla il lato tecnico di una pagina: se i crawler dei motori di ricerca e dell'IA possono recuperarla, se può essere indicizzata e cosa non va nel suo HTML. Funziona su una pagina pubblicata e su una pagina di anteprima o di staging prima del lancio. La pagina non deve per forza appartenere al sito del progetto.

| Input | Obbligatorio | Significato |
|---|---|---|
| url | sì | L'indirizzo completo dell'unica pagina da controllare, che inizia con `https://`. Fino a 2.000 caratteri. |
| oldUrl | no | La pagina esistente che questa pagina sostituisce, per esempio la pagina pubblicata che una pagina di anteprima ridisegnata sostituirà. Il risultato confronta allora anche le due pagine. |

I controlli sulla pagina sono regole fisse senza alcun modello, quindi la stessa pagina dà lo stesso risultato. Una pagina in cui non c'è nulla che non va non restituisce rilievi, ed è un risultato normale.

Il risultato inizia con due risposte:

- **I crawler possono recuperare la pagina?** Una riga ciascuno per Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot e Perplexity-User. Ogni riga deriva dalle regole di `robots.txt` per quel crawler e da un recupero che porta il suo nome.
- **La pagina può essere indicizzata?** Sì o no, con il motivo esatto: il codice di stato, un tag o un header `noindex`, `robots.txt`, oppure un canonical che punta a un'altra pagina.

Una pagina di anteprima bloccata per la ricerca viene segnalata come non indicizzabile, perché è ciò che vede un crawler. Metti da parte quel rilievo quando il blocco è voluto.

Poi controlla:

- i reindirizzamenti e il tempo di risposta
- il canonical e la sitemap
- ciò che esiste solo dopo l'esecuzione di JavaScript (testo, titoli di sezione, link, titolo, canonical, dati strutturati), confrontando l'HTML inviato dal server con la pagina caricata in un browser
- il titolo, la meta description, i tag di condivisione, il tag della lingua e il tag viewport
- il numero di H1, l'ordine dei titoli di sezione, i dati strutturati che non possono essere interpretati e il testo segnaposto
- le immagini: un attributo alt mancante, la dimensione del file, un file molto più grande di come viene mostrato, larghezza e altezza mancanti, un'immagine in cima alla pagina impostata per caricarsi in ritardo e le immagini che non si caricano
- i link: interrotti, con reindirizzamento, scritti per esteso con un indirizzo di anteprima, senza testo o che funzionano solo con JavaScript
- il peso della pagina per i sistemi di IA che la recuperano: i token nell'HTML grezzo, i token dopo la conversione in testo e i token prima dell'inizio del contenuto principale

Ogni rilievo ha gli stessi campi:

| Campo | Significato |
|---|---|
| id | La regola che lo ha segnalato, per esempio `h1_multiple` |
| severity | `problem` o `minor` |
| area | `crawlable`, `indexable`, `javascript`, `head_tags`, `structure`, `images`, `links`, `page_weight` o `old_page` |
| issue | Cosa non va |
| where | L'elemento, l'URL o il valore esatto |
| why | Cosa costa il problema |
| next | Il passo da fare |
| examples | Altri punti in cui compare lo stesso problema |

Il risultato elenca anche cosa è stato controllato, cosa non è stato possibile controllare e perché, e i dati della pagina: titolo, meta description, canonical, H1, conteggio delle parole, tempo di risposta, reindirizzamenti, se il sito ha un file `llms.txt` e i tipi di dati strutturati trovati. Torna come testo leggibile e come JSON strutturato con uno schema di output pubblicato, che fa parte dell'elenco degli strumenti su `https://mcp.himoose.com/tools.json`.

#### Confronto con la pagina che sostituisce

Con `oldUrl`, il risultato elenca anche ciò che la vecchia pagina ha e che la nuova pagina ha perso: titolo, meta description, H1, titoli di sezione, lunghezza del testo, link interni, dati strutturati e canonical, e se il percorso è cambiato e serve un reindirizzamento.

Quando la verifica viene eseguita su un dispositivo host, dice anche cosa ottiene oggi la vecchia pagina, negli ultimi 90 giorni:

- i suoi clic, le sue impressioni e la sua posizione media su Google, e le ricerche che vale la pena proteggere, quando Search Console è collegato per il progetto
- quante risposte IA salvate la citano, e per quali prompt, quando il progetto ha risultati di visibilità salvati

Vale la pena proteggere una ricerca con 10 o più clic, oppure con una posizione media tra le prime 10 e 100 o più impressioni. Vale la pena proteggere un prompt quando la vecchia pagina è stata citata in 3 o più delle sue risposte salvate e in almeno il 10% di esse.

Un modello confronta poi le due pagine e avvisa solo dove la nuova pagina non risponde più, con nessuna formulazione, a una di quelle ricerche o a uno di quei prompt. Una seconda lettura del modello verifica ogni avviso rispetto a entrambe le pagine. I numeri in un avviso vengono dai dati, mai dal modello. Questi avvisi hanno l'area `old_page` e un id che termina con `_at_risk`. Nessun avviso è un risultato normale.

Questa parte usa il [modello per le attività di scrittura](../hi-moose-mcp.md#modello-per-le-attivita-di-scrittura) e conta nell'utilizzo dei modelli del tuo piano. In un piano gestito gratuito viene eseguita solo quando sul dispositivo host è caricato un modello locale. Una verifica eseguita nel cloud salta questa parte e lo dice nel risultato.

#### Dove viene eseguita e i suoi limiti

Una verifica tecnica della pagina viene eseguita sul dispositivo host. Quando il progetto non ha un dispositivo host o l'host non è online, viene eseguita nel cloud di Hi, Moose. Questo vale per ogni piano: gratuito, a pagamento e BYOK. Un'esecuzione nel cloud salta due controlli sulle immagini che richiedono l'app desktop (un file molto più grande di come viene mostrato e un'immagine in cima alla pagina impostata per caricarsi in ritardo) e il confronto con ciò che ottiene la vecchia pagina. Il risultato indica ogni controllo che è stato saltato.

Le esecuzioni nel cloud sono limitate per ogni account: 5 al minuto, e 20 al giorno nel piano gratuito o 200 al giorno nei piani a pagamento. Le esecuzioni su un dispositivo host non vengono contate. Una singola esecuzione invia al massimo 1.000 richieste per immagini e link, e al massimo 300 a uno stesso sito.

I recuperi portano il nome di ogni crawler, ma partono da Hi, Moose: dal dispositivo host, oppure dal cloud quando nessun dispositivo host è online. Una regola del sito che consente o blocca un crawler in base al suo indirizzo di rete non è quindi visibile alla verifica. Un indirizzo che contiene un nome utente o una password viene rifiutato. Una pagina protetta da password viene segnalata come tale, e gli altri controlli descrivono allora il modulo della password.

Lo strumento controlla una pagina per chiamata. Non giudica la scrittura, non assegna un punteggio alla pagina e non esegue ricerche dal vivo. Usa `review_draft` per il testo e `run_aeo_audit` per l'audit dei contenuti con punteggio. Il risultato non viene salvato nella Library.

Chiedi: «Esegui una verifica tecnica della pagina su https://preview.acme.example/pricing.» oppure «Verifica https://preview.acme.example/pricing rispetto alla pagina che sostituisce, https://acme.example/pricing.»

### run_aeo_audit

Esegue un audit di answer engine optimization su un contenuto: un punteggio su 100, punteggi per categoria (struttura, estraibilità, potenziale di citazione, segnali di fiducia, freschezza, prontezza alla risposta e altro), i problemi trovati e modifiche concrete con il testo proposto.

| Input | Obbligatorio | Significato |
|---|---|---|
| url | uno dei tre | Una pagina pubblicata. La scelta migliore, perché i controlli tecnici come l'accesso dei crawler IA e le date della pagina girano solo su una pagina pubblicata. |
| draftId | uno dei tre | Una bozza salvata |
| content | uno dei tre | Il contenuto come testo, per una pagina non ancora pubblicata. Fino a 50.000 caratteri. |
| targetQuery | no | La domanda o il prompt di ricerca che il contenuto dovrebbe vincere, fino a 200 caratteri. Senza, Hi, Moose ne deduce uno. |

Negli account a pagamento sono incluse le prove dalla ricerca attuale.

Chiedi: «Fai l'audit di https://acme.example/guides/sbom per la query "SBOM generation tools".»

### find_internal_links

Pianifica i link interni per un contenuto usando la scansione del tuo sito. Restituisce due elenchi: le pagine a cui questo contenuto dovrebbe rimandare, ognuna con il testo di ancoraggio da usare, e le pagine esistenti che dovrebbero aggiungere un link verso questo contenuto, ognuna con il testo di ancoraggio da usare su quella pagina. Le pagine già collegate in una delle due direzioni vengono escluse.

| Input | Obbligatorio | Significato |
|---|---|---|
| url | uno dei tre | Una pagina del tuo sito, pubblicata |
| draftId | uno dei tre | Una bozza salvata |
| content | uno dei tre | Il contenuto come testo, fino a 50.000 caratteri |
| title | no | Il titolo, quando passi il contenuto come testo |

I risultati coprono le pagine scansionate finora e indicano la data della scansione. Le pagine pubblicate dopo l'ultima scansione non sono incluse.

Chiedi: «Pianifica i link interni per la bozza della guida SBOM.»

## Visibilità nella ricerca IA

### visibility_check_topic

Risponde a «compariamo nella ricerca IA per X» dai risultati di visibilità che Hi, Moose ha salvato. Passa la domanda con parole tue; Hi, Moose la abbina ai prompt monitorati, in qualsiasi lingua.

| Input | Obbligatorio | Significato |
|---|---|---|
| question | sì | L'argomento o la domanda, fino a 400 caratteri |
| lookbackDays | no | Quanti giorni di risultati salvati leggere. Predefinito 90. |
| engine | no | Solo questo motore, per nome, per esempio «ChatGPT» |

Restituisce, per motore, se il brand è stato menzionato o citato nell'ultima esecuzione e in una precedente, i tassi di menzione e di citazione nel periodo, un breve estratto dell'ultima risposta in cui il brand è comparso, i prompt abbinati e gli altri brand visti. Ogni estratto porta un id della risposta per lo strumento successivo. I risultati coprono solo i prompt monitorati sui motori monitorati, mai l'intera ricerca IA. Legge i risultati salvati e non avvia mai nuove verifiche.

Chiedi: «Compariamo nella ricerca IA per la generazione SBOM?»

### visibility_get_answer

Recupera una risposta salvata tramite il suo id: il prompt, il motore, la data, se il brand è stato menzionato o citato, le fonti elencate dal motore, le note del valutatore e il testo completo della risposta. Il testo è ciò che il motore ha scritto in quel momento.

Chiedi: «Mostrami la risposta completa di ChatGPT da quel risultato.»

### visibility_list_opportunities

Restituisce la coda di lavoro in ordine di priorità che Hi, Moose costruisce dai risultati di visibilità salvati, le stesse righe della scheda Opportunità. Ogni riga indica la lacuna esatta, il passo successivo in una frase, la priorità con le sue ragioni, quanto la lacuna si è ripetuta tra le esecuzioni, lo sforzo, lo stato impostato dal team e un id dell'opportunità.

| Input | Obbligatorio | Significato |
|---|---|---|
| lookbackDays | no | Giorni di risultati salvati da leggere. Predefinito 7, come la scheda Opportunità. Al massimo 90. |
| limit | no | Righe da restituire, le migliori per prime. Predefinito 10, al massimo 25. |
| action | no | Solo un tipo di riga: `create-coverage`, `improve-page`, `earn-inclusion`, `correct-description` o `investigate-change` |
| priority | no | `high`, `medium` o `low` |
| includeClosed | no | Restituisce anche le righe segnate come fatte, scartate o rimandate. Predefinito false. |
| opportunityId | no | Un id da un risultato precedente. Restituisce le prove complete di quella sola riga invece dell'elenco. |

I cinque tipi di riga: **create-coverage** (nessuna tua pagina risponde a un prompt che i concorrenti vincono), **improve-page** (una tua pagina è citata o è la più vicina ma il brand è escluso o dietro agli altri), **earn-inclusion** (una pagina di terzi citata dai motori nomina i concorrenti ma non te), **correct-description** (le risposte ripetono un'affermazione sul brand da verificare) e **investigate-change** (il brand era nominato o citato prima e ora non più).

Chiedi: «Su cosa dovremmo lavorare per la ricerca IA questa settimana?» e poi «Mostrami le prove per la prima.»

### get_gap_analysis

Confronta la visibilità del tuo brand nella ricerca IA con quella di un concorrente monitorato in un periodo, dalle risposte che Hi, Moose ha salvato. È lo stesso report del pulsante Analisi dei divari sulla riga di un concorrente in Visibilità, Concorrenza. Legge i risultati salvati e non avvia mai nuove verifiche.

| Input | Obbligatorio | Significato |
|---|---|---|
| competitor | sì | Il nome o il dominio del concorrente. Deve essere uno dei concorrenti monitorati del progetto. |
| period | no | Una data di inizio e una di fine, `from` e `to`, come YYYY-MM-DD. Predefinito: gli ultimi 7 giorni, il periodo con cui si apre la schermata Visibilità. |
| project | no | Facoltativo quando il tuo account ha un solo progetto. |

Restituisce lo share of voice dei due brand, quanto spesso ciascuno è nominato nelle risposte, la quota di menzioni e la quota di citazioni, lo share of voice per motore, gli argomenti in cui il concorrente è nominato di più, le fonti citate nelle risposte che nominano il concorrente e non te, e un elenco di azioni in ordine di priorità. Ogni azione ha una priorità, l'azione, il motivo con le sue prove, un tipo (creare una pagina, migliorare una pagina, ottenere menzioni o proteggere), l'argomento, i motori e le fonti. Sono le stesse colonne dell'esportazione Excel e CSV nell'app. Quando Hi, Moose ha uno strumento per quel lavoro, l'azione indica anche quello: un brief di contenuto per una nuova pagina, un aggiornamento del contenuto per una pagina da rivedere, oppure FAQ o punti chiave da aggiungere a una pagina. Il risultato termina con un link che apre il report in Hi, Moose.

Se il concorrente non è monitorato, non viene creato alcun report. Lo strumento restituisce i concorrenti monitorati, così l'app può chiederti quale intendevi. Il report fa parte dei piani a pagamento, compresi i piani a pagamento in cui porti la tua chiave OpenRouter. In un piano gratuito non viene creato alcun report e lo strumento lo dice, con un link ai piani.

Chiedi: «Come siamo messi rispetto a Globex nella ricerca IA?»

## Dati di visibilità per report e dashboard

Tre strumenti restituiscono i dati di visibilità salvati come JSON strutturato con uno schema di output pubblicato, così uno Skill, uno script o una dashboard possono fare affidamento sui nomi dei campi. Accettano gli stessi filtri della schermata Visibilità di Hi, Moose. Ogni numero copre i prompt monitorati sui motori monitorati nei giorni in cui ci sono state esecuzioni, mai l'intera ricerca IA.

### visibility_list_tracked

Elenca ciò che il progetto monitora e i valori esatti che gli altri due strumenti accettano come filtri: ogni prompt monitorato con id, argomenti, motori e se è di marca o no; gli argomenti e i motori con il numero di prompt; i concorrenti monitorati; il nome del brand, gli alias e i domini di proprietà; la pianificazione delle esecuzioni; e il periodo delle risposte salvate (primo e ultimo giorno, risposte salvate, motori e argomenti visti). L'app chiama questo strumento per primo quando nomini un argomento, un motore, un prompt, una pagina o un concorrente.

Chiedi: «Cosa monitoriamo nella ricerca IA per Acme?»

### visibility_get_summary

Restituisce i numeri dietro la dashboard Visibilità per un intervallo di date.

| Input | Obbligatorio | Significato |
|---|---|---|
| from, to | no | L'intervallo come AAAA-MM-GG. Predefinito: gli ultimi 30 giorni. Al massimo 400 giorni. |
| lookbackDays | no | Lunghezza dell'intervallo quando from non è indicato. Predefinito 30. |
| topics, engines, prompts | no | Solo questi argomenti, motori o prompt, con i valori esatti di `visibility_list_tracked`. Un nome di motore semplice come «ChatGPT» include anche la sua variante local-fetch. |
| promptType | no | `branded` (il prompt nomina il brand, un alias o un dominio di proprietà) o `non-branded` |
| pages | no | Solo i prompt le cui risposte hanno citato una di queste pagine, poi tutti i motori di quei prompt. Accetta URL di pagina o domini senza percorso come `example.com`, del tuo sito o di qualsiasi altro |
| sentiment | no | `positive`, `mixed`, `neutral` o `negative`. Si applica alle risposte in cui il brand è stato menzionato. |
| narrative | no | `aligned`, `partial` o `drifted`, il verdetto narrativo rispetto al Brand Truth Profile |
| featureParity | no | `accurate`, `needs-review`, `inaccurate` o `not-applicable` |
| mentioned, cited | no | true o false, per tenere solo le risposte che menzionano o citano il brand, o solo quelle che non lo fanno |
| competitor | no | Solo le risposte che menzionano questo concorrente, per nome |
| citationsList | no | Per il blocco `citations`: `both` (predefinito), `domains` o `pages`. Chiedi un solo elenco per far stare più righe in un risultato |
| citationsLimit | no | Per il blocco `citations`: quante righe di ciascun elenco restituire per chiamata, le più citate per prime. Predefinito 50, fino a 150 |
| citationsOffset | no | Per il blocco `citations`: salta questo numero di domini e pagine, per scorrere gli elenchi completi. Usa il `nextOffset` della chiamata precedente |
| minCitations | no | Per il blocco `citations`: solo domini e pagine citati almeno questo numero di volte nel periodo |
| citedDomains | no | Per il blocco `citations`: conteggi esatti solo per questi domini e le loro pagine, anche se citati di rado |
| mergeEngineVariants | no | Per il blocco `citations`: conta la variante con recupero locale di un motore sotto il nome semplice del motore nei conteggi per motore. Predefinito true |
| sections | no | Quali blocchi restituire: `totals` (sempre), `engines`, `topics`, `prompts`, `trend` (per giorno), `competitors` (share of voice, per motore e argomento, pagine da cui i concorrenti vengono citati, prompt vinti dai concorrenti), `citations` (pagine e domini citati dai motori, con le pagine proprie segnalate), `mentions` (ogni brand nominato, con posizione e sentiment). Predefinito totals, engines e topics. |
| compare | no | true restituisce anche i totali dell'intervallo della stessa lunghezza immediatamente precedente |
| compareFrom, compareTo | no | Un intervallo di confronto personalizzato |

Ogni blocco riporta il numero di risposte, quante non erano disponibili, i conteggi di menzioni e citazioni, i tassi di menzione e citazione, la posizione media del brand e i conteggi di sentiment, narrativa e parità delle funzionalità. I tassi sono frazioni delle risposte; le risposte non disponibili ne restano escluse.

Chiedi: «Dammi il riepilogo di visibilità di settembre confrontato con agosto, per motore e argomento.» oppure «Share of voice rispetto ai concorrenti per l'argomento SBOM, ultimi 90 giorni.»

### visibility_list_results

Elenca le risposte salvate, una riga per prompt, motore ed esecuzione, dalla più recente, con gli stessi filtri del riepilogo.

| Input | Obbligatorio | Significato |
|---|---|---|
| from, to, lookbackDays, topics, engines, prompts, promptType, pages, sentiment, narrative, featureParity, mentioned, cited, competitor | no | Gli stessi filtri di `visibility_get_summary` |
| fields | no | `compact` (predefinito) o `full`. Full aggiunge le motivazioni del valutatore, le fonti elencate dal motore, ogni brand nominato con posizione e sentiment, e un breve estratto della risposta. |
| sort | no | `newest` (predefinito) o `oldest` |
| pageSize | no | Righe per pagina. Predefinito 50, al massimo 200. |
| cursor | no | Il `nextCursor` della pagina precedente, con gli stessi filtri |

Ogni riga riporta l'id della risposta, la data, l'id dell'esecuzione, il motore, l'argomento, il prompt, di marca o no, se il brand è stato menzionato e citato, la sua posizione, la pagina citata, i verdetti di sentiment, narrativa e parità delle funzionalità, e i concorrenti menzionati e citati. L'id della risposta funziona con `visibility_get_answer` per il testo completo.

Chiedi: «Elenca ogni risposta delle ultime due settimane in cui è stato nominato un concorrente e noi no, in una tabella.» oppure «Esporta i risultati di Perplexity di ottobre in un foglio di calcolo.»

Lo schema di output di ogni strumento fa parte dell'elenco degli strumenti che il server pubblica su `https://mcp.himoose.com/tools.json`, quindi puoi consegnarlo all'assistente che scrive il tuo Skill o script.

## Google Search Console

Due strumenti leggono i dati sul rendimento nella Ricerca Google della proprietà Search Console collegata al progetto in Hi, Moose. Search Console deve essere collegato sul dispositivo host del progetto, in Hi, Moose sotto **Connessioni**. Vedi [Google Search Console](../google-search-console.md) per sapere come collegarlo. Il dispositivo host chiede i dati a Google a ogni richiesta, quindi i numeri sono aggiornati. Il risultato passa per il record di lavoro come il risultato di ogni altro strumento, come descritto nella [pagina sulla sicurezza](security.md). In Search Console non viene modificato nulla. Chiunque nel team possa usare Hi, Moose MCP per il progetto può leggere questi dati.

Sono numeri della Ricerca Google, non della ricerca IA, quindi tienili separati dai numeri di visibilità. Entrambi gli strumenti restituiscono JSON strutturato con uno schema di output pubblicato.

### search_console_get_status

Dice se Search Console è collegato per il progetto sul suo dispositivo host. Riceve il progetto e nient'altro.

Quando Search Console è collegato, restituisce la proprietà, la data di oggi, il primo giorno con dati (circa 16 mesi indietro), l'ultimo giorno i cui numeri sono definitivi, e le dimensioni, i tipi di ricerca, gli operatori di filtro e i campi di ordinamento consentiti. Quando non è collegato, dice cosa fare in Hi, Moose per collegarlo. Non chiede nulla a Google.

Chiedi: «Search Console è collegato per Acme?»

### search_console_query

Esegue una query sul rendimento nella ricerca. Riceve gli stessi campi dell'API Search Analytics di Google, più tre aggiunte eseguite sul dispositivo host: confronto, ordinamento e unione degli URL che differiscono solo per una parte `#`.

| Input | Obbligatorio | Significato |
|---|---|---|
| startDate, endDate | sì | L'intervallo come YYYY-MM-DD |
| dimensions | no | Come raggruppare le righe: `query`, `page`, `date`, `country`, `device`, `searchAppearance`. Omettilo per avere solo i totali. `date` dà un andamento giornaliero. |
| searchType | no | `web` (predefinito), `image`, `video`, `news`, `discover` o `googleNews` |
| dimensionFilterGroups | no | Filtri nella forma di Google: ogni filtro ha una dimensione, un operatore (`equals`, `notEquals`, `contains`, `notContains`, `includingRegex`, `excludingRegex`) e un'espressione fino a 4.096 caratteri. Tutti i filtri devono essere soddisfatti. Le espressioni regolari usano la sintassi RE2. |
| aggregationType | no | `auto` (predefinito), `byPage` o `byProperty` |
| dataState | no | `final` (predefinito) o `all`, che include i giorni recenti i cui numeri cambiano ancora |
| rowLimit | no | Righe da restituire. Predefinito 100, fino a 25.000. Un risultato contiene circa 850 KB; quando le righe non ci stanno vengono tagliate e `nextStartRow` dice da dove continuare. |
| startRow | no | Righe da saltare, per la paginazione |
| compare | no | true confronta con l'intervallo della stessa lunghezza immediatamente precedente |
| compareStartDate, compareEndDate | no | Un intervallo di confronto personalizzato |
| sortBy | no | `clicks` (predefinito), `impressions`, `ctr`, `position` e, con un confronto, `clicksChange`, `impressionsChange`, `ctrChange`, `positionChange` |
| sortDirection | no | `desc` (dal più grande, predefinito) o `asc`. Predefinito `asc` per position. |
| mergePageFragments | no | true somma righe come /page#section a /page. Richiede la dimensione page. |

Restituisce le righe, ognuna con le sue chiavi (un valore per dimensione), clic, impressioni, CTR come frazione (0.042 è il 4,2%) e posizione media (più bassa è meglio). Con un confronto ogni riga riporta anche i numeri precedenti, la variazione e se è comparsa in entrambi i periodi o in uno solo, così una query scomparsa resta in elenco. Il risultato riporta anche i totali di Google per l'intero intervallo e i filtri, i totali del confronto e la loro variazione, quante righe sono state lette, un `nextStartRow` per la paginazione e note su ogni limite che si applica al risultato.

Buono a sapersi:

- Google lascia fuori dalle righe le query rare per proteggere le persone che cercano, quindi la somma delle righe è inferiore ai totali. Usa i totali per i numeri complessivi.
- I numeri di un giorno diventano definitivi circa tre giorni dopo.
- Search Console conserva circa 16 mesi di dati.
- Ordinamento, confronto e unione leggono le prime 25.000 righe che Google restituisce per ogni periodo, che Google ordina dalla più cliccata. Il risultato dice quando Google aveva più righe e il numero massimo di clic che una riga non letta può avere.
- Un confronto non può essere combinato con la dimensione `date`.
- Quando le righe sono raggruppate o filtrate per pagina, Google conta separatamente ogni pagina mostrata in una ricerca, quindi i totali sono più alti di quelli dell'intera proprietà.
- I valori di paese sono codici di tre lettere come `usa`. I valori di dispositivo sono `DESKTOP`, `MOBILE` e `TABLET`.

Chiedi: «Quali sono state le nostre 20 query principali su Google il mese scorso per Acme?» oppure «Quali query hanno perso più clic negli ultimi 28 giorni rispetto ai 28 giorni precedenti?»

Lo schema di output di entrambi gli strumenti fa parte dell'elenco degli strumenti che il server pubblica su `https://mcp.himoose.com/tools.json`.

## Audio

### create_audio

Crea un episodio «ascolta questo articolo»: una conversazione parlata a due voci sul contenuto, resa come MP3 e ospitata da Hi, Moose, più lo snippet HTML per il lettore incorporabile.

| Input | Obbligatorio | Significato |
|---|---|---|
| url | uno dei tre | Una pagina pubblicata |
| draftId | uno dei tre | Una bozza salvata |
| content e title | uno dei tre | L'articolo come testo, da 1.200 a 200.000 caratteri, con il suo titolo |
| length | no | `short` (circa 4 minuti), `standard` o `deep`. Predefinito short. |
| hostVoice, guestVoice | no | Due voci diverse. Predefinite Sulafat e Fenrir. |
| language | no | Lingua della narrazione. Predefinita: la lingua del contenuto. |
| focus | no | Su cosa deve concentrarsi la conversazione, fino a 500 caratteri |
| theme, layout, color, showTitle, customTitle, showTranscript, hideAttribution | no | L'aspetto del lettore, vedi sotto |

La [pagina delle impostazioni audio](https://himoose.com/hi-moose-mcp/audio/) ti permette di ascoltare ogni voce, scegliere durata, lingua e aspetto del lettore, e copiare una riga di impostazioni da incollare nella chat. Mentre l'episodio viene generato il dispositivo host non lavora su nient'altro. Se il risultato dice che l'episodio è ancora in generazione, lo strumento successivo lo ritira qualche minuto dopo.

Chiedi: «Trasforma https://acme.example/guides/sbom in audio, short, con Zephyr e Charon.»

### get_audio_embed

Restituisce lo snippet del lettore per un episodio esistente, con un nuovo aspetto quando vengono passati i campi del lettore. L'audio non viene rigenerato. È anche il modo per ritirare un episodio che era ancora in generazione.

| Input | Obbligatorio | Significato |
|---|---|---|
| audioId | sì | L'id dell'episodio |
| theme | no | `dark`, `light` o `auto`. Predefinito dark. |
| layout | no | `full` o `compact`. Predefinito full. |
| color | no | Colore di accento in esadecimale, per esempio `#5688b0` |
| showTitle, customTitle | no | Mostra una riga del titolo, oppure imposta il tuo |
| showTranscript | no | Mostra il pulsante della trascrizione. Predefinito true. |
| hideAttribution | no | Nasconde la riga «Audio by Hi, Moose». Solo piani a pagamento. |

Chiedi: «Dammi il lettore compatto chiaro per quell'episodio.»

## Cosa non possono fare gli strumenti

Non possono modificare impostazioni o membri del team, cambiare cosa monitora Hi, Moose, avviare esecuzioni di visibilità, modificare qualcosa in Google Search Console o eliminare nulla. Per dashboard e automazioni, usa la [Hi, Moose API](../developer-api.md).
