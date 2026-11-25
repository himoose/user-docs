---
source_hash: e9a262a2cc5adda9e2afc8318999cb7652d21a84341ac88af6243d74304484a8
---
!!! note "Maschinell übersetzt"
    Diese Seite wurde von einer KI übersetzt. Maßgeblich ist die englische Fassung.

    [Auf Englisch lesen](https://himoose.com/docs/integrations/hi-moose-mcp/troubleshooting/)


# Fehlerbehebung

Was tun, wenn Hi, Moose MCP nicht so antwortet, wie Sie erwarten. Die meisten Probleme hängen mit dem Host-Gerät zusammen: dem Computer, auf dem Hi, Moose geöffnet bleibt und die Arbeit ausführt.

## „Das Host-Gerät für dieses Projekt hat sich nicht gemeldet“

Der als Host-Gerät gewählte Computer ist aus, im Ruhezustand, offline, oder Hi, Moose ist dort geschlossen oder abgemeldet.

1. Öffnen Sie Hi, Moose auf diesem Computer und melden Sie sich an.
2. Warten Sie eine Minute und fragen Sie erneut. Der Host meldet sich alle paar Minuten, solange Hi, Moose geöffnet ist.
3. Ist der Computer dauerhaft weg, wählen Sie unter **Einstellungen → Hi, Moose MCP** einen anderen. Nur der Kontoinhaber kann das Host-Gerät ändern.

Aufträge warten bis zu 15 Minuten auf das Host-Gerät. Danach laufen sie ab und die App erhält eine entsprechende Meldung; fragen Sie erneut, sobald der Host zurück ist.

## „Dieses Projekt hat kein Host-Gerät“

Für das Projekt hat noch niemand ein Host-Gerät gewählt. Öffnen Sie Hi, Moose auf dem Computer, der die Arbeit ausführen soll, gehen Sie zu **Einstellungen → Hi, Moose MCP** und wählen Sie ihn. Jedes Projekt hat sein eigenes Host-Gerät, ein neues Projekt braucht also ebenfalls eines.

## Die App sagt, die Arbeit laufe noch

Briefings, Entwürfe, Audits und Audio dauern Minuten, und manche Apps hören auf zu warten, bevor die Arbeit fertig ist. Bitten Sie die App, erneut nachzusehen; sie holt das Ergebnis mit der Auftrags-ID ab, die sie erhalten hat. Die Arbeit wird auch in Ihrer [Library](../../library/overview.md) in Hi, Moose gespeichert, es geht also nichts verloren, wenn der Chat weitergeht.

Audio dauert am längsten: etwa 5 Minuten für eine kurze Episode, 9 für standard und 15 für ausführlich. Das Host-Gerät führt mehrere Aufträge gleichzeitig aus: Listen, Abdeckungsprüfungen und Sichtbarkeitsfragen antworten, während ein Entwurf oder eine Audio-Episode noch entsteht, und Schreibaufträge laufen zu wenigen gleichzeitig. Ein auf dem Gerät gestarteter Sichtbarkeitslauf ist der einzige Auftrag, der allein läuft.

## „Diese Version von Hi, Moose kann ... noch nicht ausführen“

Auf dem Host-Gerät läuft eine ältere Version von Hi, Moose, als das Werkzeug braucht. Aktualisieren Sie Hi, Moose auf dem Host-Gerät und fragen Sie erneut. Eine Entwurfsdurchsicht (`review_draft`) braucht Version 0.9.240 oder neuer. Eine technische Seitenprüfung (`technical_page_check`) braucht Version 0.9.246 oder neuer, und ihr Vergleich mit dem, was die alte Seite erzielt, braucht Version 0.9.251 oder neuer.

## Unerwartete Ergebnisse einer technischen Seitenprüfung

- **Eine Vorschauseite wird als nicht indexierbar gemeldet.** Vorschau- und Staging-Websites sind meist absichtlich für die Suche gesperrt. Die Prüfung meldet, was ein Crawler sieht. Lassen Sie den Befund beiseite, wenn die Sperre gewollt ist, und prüfen Sie die Seite nach dem Livegang erneut.
- **Der Vergleich mit dem, was die alte Seite erzielt, fehlt.** Dieser Teil braucht die Adresse der alten Seite, ein Host-Gerät, das online ist, und entweder eine für das Projekt verbundene Search Console oder gespeicherte Sichtbarkeitsergebnisse. Eine Prüfung, die in der Cloud gelaufen ist, überspringt ihn. Die Liste „Not checked“ im Ergebnis nennt den Grund.
- **Die App sagt, die Grenze für technische Seitenprüfungen in der Cloud sei erreicht.** Läufe in der Cloud sind auf 5 pro Minute je Konto begrenzt und auf 20 pro Tag im kostenlosen Tarif oder 200 pro Tag in bezahlten Tarifen. Läufe auf einem Host-Gerät werden nicht gezählt, öffnen Sie also Hi, Moose auf dem Host-Gerät und fragen Sie erneut.
- **Ein Crawler wird als gesperrt angezeigt, aber Ihre Firewall lässt ihn zu.** Die Prüfung sendet ihre Anfragen von Hi, Moose aus unter dem Namen des Crawlers. Eine Firewall, die die Netzwerkadresse des Crawlers prüft, kann diese Anfragen ablehnen und den echten Crawler trotzdem durchlassen.

## Die App hat das falsche Projekt gewählt

Werkzeuge nehmen das Projekt nach Name. Nennen Sie ihn in der Anfrage, zum Beispiel „für das Projekt Acme“, oder bitten Sie die App, zuerst die Projekte aufzulisten und dann zu wählen. Haben zwei Projekte ähnliche Namen, verwenden Sie genau den, der in Hi, Moose angezeigt wird.

## Der Auftrag ist gelaufen, steht aber nicht unter Letzte Agenten-Aufträge

Die Tabelle **Letzte Agenten-Aufträge** listet Aufträge für das Projekt, das in Hi, Moose geöffnet ist, für das dort angemeldete Konto. Zwei Dinge zum Prüfen:

- **Mit welchem Konto die App verbunden ist.** Eine verbundene App arbeitet an den Projekten des Kontos, das sich bei ihr angemeldet hat. Zwei Konten oder Teams können jeweils ein Projekt mit demselben Namen haben, und die App erreicht nur das, das ihr eigenes Konto sehen kann. Bitten Sie die App, die Projekte aufzulisten: Die Liste zeigt jedes Projekt mit seiner ID und ob es ein Host-Gerät hat.
- **Wo der Auftrag gelaufen ist.** In verwalteten Tarifen laufen manche Werkzeuge in der Cloud von Hi, Moose, wenn das Projekt kein Host-Gerät hat oder der Host nicht online ist. Der Auftrag erscheint weiterhin in der Tabelle Letzte Agenten-Aufträge dieses Projekts, ist aber nicht auf einem Host-Gerät gelaufen.

## Der Connector verbindet sich nicht

- **Die Anmeldeseite öffnet sich nie.** Prüfen Sie, ob die Serveradresse `https://mcp.himoose.com/mcp` lautet, ohne angehängte Zeichen, und ob die App OAuth verwendet, nicht einen API-Schlüssel.
- **Der Anmeldecode ist abgelaufen.** Der Code gilt zwei Minuten. Starten Sie die Verbindung aus der App erneut.
- **Claude Team oder Enterprise.** Ein Owner muss den Connector für die Organisation hinzufügen, bevor Mitglieder sich verbinden können.
- **ChatGPT.** Eigene MCP-Server brauchen einen Bezahlplan, und in Business- und Enterprise-Workspaces muss ein Owner eigene Connectors eventuell zuerst erlauben oder den Entwicklermodus einschalten. Menünamen ändern sich; siehe [In ChatGPT verbinden](../hi-moose-mcp.md#connect-in-chatgpt).

## Die App war verbunden und ist es jetzt nicht mehr

Der Zugriff läuft nach 30 Tagen ohne Nutzung von selbst ab, und der Kontoinhaber kann einer App unter **Einstellungen → Hi, Moose MCP** den Zugriff entziehen. Verbinden Sie sich aus der App erneut.

## Ergebnisse wirken veraltet

- **Site-Abdeckung und interne Links** lesen den letzten Crawl Ihrer Website und nennen sein Datum. Seiten, die seitdem veröffentlicht wurden, sind nicht enthalten. Starten Sie einen Crawl in Hi, Moose und fragen Sie erneut.
- **Sichtbarkeit und Chancen** lesen nur gespeicherte Ergebnisse und führen nie neue Prüfungen aus. Sie umfassen die verfolgten Prompts auf den verfolgten Engines über den in der Antwort genannten Zeitraum. Um ein neues Thema zu sehen, legen Sie auf dem Bildschirm Sichtbarkeit einen Prompt dafür an und lassen Sie einen Lauf stattfinden.

## Etwas ist gelaufen, das Sie nicht erwartet haben

Die Tabelle **Letzte Agenten-Aufträge** unter **Einstellungen → Hi, Moose MCP** listet die neuesten Aufträge: was angefragt wurde, von welcher App, wann, und ob sie fertig wurden. Aufträge laufen unter dem Konto, das auf dem Host-Gerät angemeldet ist, eine verbundene App kann also nur die Library dieses Kontos lesen und beschreiben.

## Immer noch nicht weiter

Schreiben Sie dem Support mit dem Projektnamen, der verwendeten App, dem ungefähren Zeitpunkt und dem, was die App gesagt hat. Die Tabelle der Agenten-Aufträge hilft ebenfalls.
