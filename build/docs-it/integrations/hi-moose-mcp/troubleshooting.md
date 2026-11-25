---
source_hash: e9a262a2cc5adda9e2afc8318999cb7652d21a84341ac88af6243d74304484a8
---
!!! note "Traduzione automatica"
    Questa pagina è stata tradotta da un'IA. La versione inglese è quella di riferimento.

    [Leggila in inglese](https://himoose.com/docs/integrations/hi-moose-mcp/troubleshooting/)


# Risoluzione dei problemi

Cosa fare quando Hi, Moose MCP non risponde come ti aspetti. La maggior parte dei problemi dipende dal dispositivo host: il computer dove Hi, Moose resta aperto e fa il lavoro.

## «Il dispositivo host di questo progetto non si è collegato»

Il computer scelto come dispositivo host è spento, in sospensione, offline, oppure Hi, Moose è chiuso o disconnesso lì.

1. Apri Hi, Moose su quel computer ed effettua l'accesso.
2. Aspetta un minuto e chiedi di nuovo. Il dispositivo host si collega ogni pochi minuti finché Hi, Moose è aperto.
3. Se il computer non c'è più, scegline un altro in **Impostazioni → Hi, Moose MCP**. Solo il proprietario dell'account può cambiare il dispositivo host.

I lavori aspettano il dispositivo host fino a 15 minuti. Dopo scadono e l'app riceve un messaggio che lo segnala; chiedi di nuovo quando il dispositivo host è tornato.

## «Questo progetto non ha un dispositivo host»

Nessuno ha ancora scelto un dispositivo host per il progetto. Apri Hi, Moose sul computer che deve fare il lavoro, vai in **Impostazioni → Hi, Moose MCP** e sceglilo. Ogni progetto ha il proprio dispositivo host, quindi anche un nuovo progetto ne ha bisogno di uno.

## L'app dice che il lavoro è ancora in corso

Brief, bozze, audit e audio richiedono minuti, e alcune app smettono di aspettare prima che il lavoro sia finito. Chiedi all'app di controllare di nuovo; ritira il risultato con l'id del lavoro che ha ricevuto. Il lavoro viene salvato anche nella tua [Library](../../library/overview.md) in Hi, Moose, quindi non si perde nulla se la chat va avanti.

L'audio è il più lungo: circa 5 minuti per un episodio short, 9 per standard e 15 per deep. Il dispositivo host esegue più lavori insieme: elenchi, controlli di copertura e domande di visibilità rispondono mentre una bozza o un episodio audio è ancora in corso, e i lavori di scrittura girano pochi alla volta. Un'esecuzione di visibilità avviata sul dispositivo è l'unico lavoro che gira da solo.

## «Questa versione di Hi, Moose non può ancora eseguire ...»

Il dispositivo host esegue una versione di Hi, Moose più vecchia di quella che serve allo strumento. Aggiorna Hi, Moose sul dispositivo host e chiedi di nuovo. Una rilettura della bozza (`review_draft`) richiede la versione 0.9.240 o successiva. Una verifica tecnica della pagina (`technical_page_check`) richiede la versione 0.9.246 o successiva, e il suo confronto con ciò che ottiene la vecchia pagina richiede la versione 0.9.251 o successiva.

## Risultati inattesi di una verifica tecnica della pagina

- **Una pagina di anteprima viene segnalata come non indicizzabile.** I siti di anteprima e di staging sono di solito bloccati per la ricerca di proposito. La verifica riporta ciò che vede un crawler. Metti da parte il rilievo se il blocco è voluto, e verifica di nuovo la pagina dopo il lancio.
- **Manca il confronto con ciò che ottiene la vecchia pagina.** Quella parte richiede l'indirizzo della vecchia pagina, un dispositivo host online e Search Console collegato per il progetto oppure risultati di visibilità salvati. Una verifica eseguita nel cloud la salta. L'elenco «Not checked» nel risultato ne indica il motivo.
- **L'app dice che il limite delle verifiche tecniche della pagina nel cloud è stato raggiunto.** Le esecuzioni nel cloud sono limitate a 5 al minuto per ogni account, e a 20 al giorno nel piano gratuito o 200 al giorno nei piani a pagamento. Le esecuzioni su un dispositivo host non vengono contate, quindi apri Hi, Moose sul dispositivo host e chiedi di nuovo.
- **Un crawler risulta bloccato, ma il tuo firewall lo consente.** La verifica invia le sue richieste da Hi, Moose con il nome del crawler. Un firewall che controlla l'indirizzo di rete del crawler può rifiutare queste richieste e lasciare comunque entrare il vero crawler.

## L'app ha scelto il progetto sbagliato

Gli strumenti ricevono il progetto per nome. Dillo nella richiesta, per esempio «per il progetto Acme», oppure chiedi all'app di elencare prima i progetti e poi scegliere. Se due progetti hanno nomi simili, usa esattamente quello mostrato in Hi, Moose.

## Il lavoro è stato eseguito, ma non è in Lavori recenti degli agenti

La tabella **Lavori recenti degli agenti** elenca i lavori del progetto aperto in Hi, Moose, per l'account connesso lì. Due cose da controllare:

- **Con quale account è collegata l'app.** Un'app collegata lavora sui progetti dell'account che ha effettuato l'accesso in essa. Due account o team possono avere ciascuno un progetto con lo stesso nome, e l'app raggiunge solo quello che il suo account può vedere. Chiedi all'app di elencare i progetti: l'elenco mostra ogni progetto con il suo id e se ha un dispositivo host.
- **Dove è stato eseguito il lavoro.** Nei piani gestiti, quando il progetto non ha un dispositivo host o l'host non è online, alcuni strumenti vengono eseguiti nel cloud di Hi, Moose. Il lavoro compare comunque nella tabella Lavori recenti degli agenti di quel progetto, ma non è stato eseguito su un dispositivo host.

## Il connettore non si collega

- **La pagina di accesso non si apre.** Controlla che l'indirizzo del server sia `https://mcp.himoose.com/mcp`, senza caratteri in più, e che l'app usi OAuth, non una chiave API.
- **Il codice di accesso è scaduto.** Il codice vale due minuti. Riavvia il collegamento dall'app.
- **Claude Team o Enterprise.** Un owner deve aggiungere il connettore per l'organizzazione prima che i membri possano collegarsi.
- **ChatGPT.** I server MCP personalizzati richiedono un piano a pagamento, e negli spazi Business ed Enterprise un owner potrebbe dover prima consentire i connettori personalizzati o attivare la Modalità sviluppatore. I nomi dei menu cambiano; vedi [Collegare in ChatGPT](../hi-moose-mcp.md#connect-in-chatgpt).

## L'app era collegata e ora non lo è più

L'accesso scade da solo dopo 30 giorni senza utilizzo, e il proprietario dell'account può revocare un'app in **Impostazioni → Hi, Moose MCP**. Collegati di nuovo dall'app.

## I risultati sembrano vecchi

- **Copertura del sito e link interni** leggono l'ultima scansione del tuo sito e ne indicano la data. Le pagine pubblicate dopo non sono incluse. Avvia una scansione in Hi, Moose e chiedi di nuovo.
- **Visibilità e opportunità** leggono solo i risultati salvati e non avviano mai nuove verifiche. Coprono i prompt monitorati sui motori monitorati nel periodo indicato nella risposta. Per vedere un nuovo argomento, aggiungi un prompt per esso nella schermata Visibilità e lascia che avvenga un'esecuzione.

## È stato eseguito qualcosa che non ti aspettavi

La tabella **Lavori recenti degli agenti** in **Impostazioni → Hi, Moose MCP** elenca i lavori più recenti: cosa è stato chiesto, da quale app, quando e se sono terminati. I lavori vengono eseguiti con l'account connesso sul dispositivo host, quindi un'app collegata può leggere e scrivere solo la Library di quell'account.

## Ancora bloccato

Scrivi al supporto con il nome del progetto, l'app che stavi usando, più o meno quando è successo e cosa ha detto l'app. Anche la tabella dei lavori degli agenti aiuta.
