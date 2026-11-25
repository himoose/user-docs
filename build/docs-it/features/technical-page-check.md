---
source_hash: 96117e0395627eabc92e44f26d438f8509ad45b627c30f026ca54fb986808a34
---
!!! note "Traduzione automatica"
    Questa pagina è stata tradotta da un'IA. La versione inglese è quella di riferimento.

    [Leggila in inglese](https://himoose.com/docs/features/technical-page-check/)

# Verifica tecnica della pagina

## A cosa serve

Una verifica tecnica della pagina esamina il lato tecnico di una pagina: se i crawler dei motori di ricerca e dell'IA possono recuperarla, se può essere indicizzata e cosa non va nel suo HTML. Funziona su una pagina pubblicata e su una pagina di anteprima o di staging prima del lancio, così può trovare i problemi di una pagina ridisegnata prima che sostituisca quella pubblicata.

I controlli sulla pagina sono regole fisse senza alcun modello, quindi la stessa pagina dà lo stesso risultato. Una pagina in cui non c'è nulla che non va dà un elenco vuoto, ed è un risultato normale. La verifica è disponibile in ogni piano, compreso quello gratuito.

Non giudica la scrittura e non assegna un punteggio alla pagina. Usi un [AEO audit](aeo-audits.md) per l'audit dei contenuti con punteggio.

## Eseguire una verifica

1. Apra il menu **Strumenti** e scelga **Verifica tecnica della pagina**, oppure la chieda nella chat, per esempio «Verifica i problemi tecnici di questa pagina».
2. Inserisca l'**Indirizzo della pagina**. Una verifica copre una sola pagina. Un indirizzo di anteprima o di staging funziona quando non richiede una password.
3. Se questa pagina ne sostituisce una esistente, inserisca anche l'**Indirizzo della vecchia pagina**. Questo campo è facoltativo.
4. Faccia clic su **Verifica questa pagina**. Una verifica richiede da uno a tre minuti.

Scelga un progetto prima di iniziare. La pagina non deve per forza appartenere al sito del progetto.

## Che cosa mostra il risultato

Il risultato inizia con due risposte:

- **I crawler possono recuperare questa pagina?** Sì, in parte o no. La sezione **Crawler** elenca Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot e Perplexity-User. Ogni riga deriva dalle regole di `robots.txt` per quel crawler e da un recupero che porta il suo nome.
- **Questa pagina può essere indicizzata?** Sì o no, con il motivo esatto: il codice di stato, un tag o un header `noindex`, `robots.txt`, oppure un canonical che punta a un'altra pagina.

Seguono i rilievi, divisi in **Problemi** e **Minori**. Ogni rilievo indica cosa non va e ha tre righe: **Dove** (l'elemento, l'URL o il valore esatto), **Perché è importante** e **Passo successivo** (il passo da fare).

La verifica copre:

- i reindirizzamenti e il tempo di risposta
- il canonical e la sitemap
- ciò che esiste solo dopo l'esecuzione di JavaScript (testo, titoli di sezione, link, titolo, canonical, dati strutturati), confrontando l'HTML inviato dal server con la pagina caricata in un browser
- il titolo, la meta description, i tag di condivisione, il tag della lingua e il tag viewport
- il numero di H1, l'ordine dei titoli di sezione, i dati strutturati che non possono essere interpretati e il testo segnaposto
- le immagini: un attributo alt mancante, la dimensione del file, un file molto più grande di come viene mostrato, larghezza e altezza mancanti, un'immagine in cima alla pagina impostata per caricarsi in ritardo e le immagini che non si caricano
- i link: interrotti, con reindirizzamento, scritti per esteso con un indirizzo di anteprima, senza testo o che funzionano solo con JavaScript

Dopo i rilievi, il risultato mostra:

- **Peso della pagina**: la dimensione dell'HTML, i suoi token come HTML grezzo, i token del testo della pagina dopo la conversione e i token prima dell'inizio del contenuto principale. I conteggi dei token sono stime.
- **Cosa è stato verificato**: quante immagini e quanti link sono stati verificati, se l'HTML è stato confrontato con la pagina dopo l'esecuzione di JavaScript, se il sito ha un file `llms.txt` e i tipi di dati strutturati presenti nella pagina.
- **Non verificato**: ogni controllo che non è stato possibile eseguire, con il motivo.

Una pagina di anteprima bloccata per la ricerca viene segnalata come non indicizzabile, perché è ciò che vede un crawler. Metta da parte quel rilievo quando il blocco è voluto.

Il risultato resta nella chat. Non viene salvato nella sua [Library](../library/overview.md).

## Confronto con la pagina che sostituisce

Con l'indirizzo di una vecchia pagina, il risultato aggiunge **Confronto con la vecchia pagina**: ciò che la vecchia pagina ha e che la nuova pagina ha perso. Copre titolo, meta description, H1, titoli di sezione, lunghezza del testo, link interni, dati strutturati e canonical, e se il percorso è cambiato e serve un reindirizzamento.

Nell'app desktop, il risultato aggiunge anche **Cosa ottiene oggi la vecchia pagina**, per gli ultimi 90 giorni:

- i suoi clic, le sue impressioni e la sua posizione media su Google, e le ricerche che vale la pena proteggere, quando [Google Search Console](../integrations/google-search-console.md) è collegato per il progetto
- quante risposte IA salvate la citano, e per quali prompt, quando il progetto ha risultati di [visibilità](../visibility/overview.md) salvati

Vale la pena proteggere una ricerca con 10 o più clic, oppure con una posizione media tra le prime 10 e 100 o più impressioni. Vale la pena proteggere un prompt quando la vecchia pagina è stata citata in 3 o più delle sue risposte salvate e in almeno il 10% di esse.

Un modello confronta poi le due pagine. Sotto **A rischio nella nuova pagina** avvisa solo dove la nuova pagina non risponde più, con nessuna formulazione, a una di quelle ricerche o a uno di quei prompt. Una seconda lettura del modello verifica ogni avviso rispetto a entrambe le pagine, e i numeri in un avviso vengono dai dati, mai dal modello. Nessun avviso è un risultato normale.

Questa parte usa il [modello per le attività di scrittura](../integrations/hi-moose-mcp.md#modello-per-le-attivita-di-scrittura) e conta nell'utilizzo dei modelli del suo piano. In un piano gestito gratuito viene eseguita solo quando è caricato un [modello locale](../getting-started/settings.md#local-model).

## Dove viene eseguita

- **Nell'app desktop**, la verifica viene eseguita sul suo computer. Non c'è alcun limite al numero di esecuzioni.
- **Nell'app web**, la verifica viene eseguita nel cloud di Hi, Moose. Un'esecuzione nel cloud salta due controlli sulle immagini (un file molto più grande di come viene mostrato e un'immagine in cima alla pagina impostata per caricarsi in ritardo) e la parte su ciò che ottiene la vecchia pagina. Il risultato li elenca sotto **Non verificato**. Le esecuzioni nel cloud sono limitate per ogni account: 5 al minuto, e 20 al giorno nel piano gratuito o 200 al giorno nei piani a pagamento.

I recuperi portano il nome di ogni crawler, ma partono da Hi, Moose. Una regola del sito che consente o blocca un crawler in base al suo indirizzo di rete non è quindi visibile alla verifica. Una pagina protetta da password viene segnalata come tale, e gli altri controlli descrivono allora il modulo della password.

## Da Claude, ChatGPT e altre app MCP

La stessa verifica è disponibile per un'app collegata come strumento `technical_page_check`. Il [riferimento degli strumenti](../integrations/hi-moose-mcp/tools.md#technical_page_check) elenca i suoi input e i campi del risultato.
