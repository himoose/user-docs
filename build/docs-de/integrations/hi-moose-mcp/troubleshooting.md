---
source_hash: 2d1bf6877ec0fc5cb052d23d897a752a11e54f2f83a7f8d1fb0cd5fd4ec2c3ac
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

Auf dem Host-Gerät läuft eine ältere Version von Hi, Moose, als das Werkzeug braucht. Aktualisieren Sie Hi, Moose auf dem Host-Gerät und fragen Sie erneut. Eine Entwurfsdurchsicht (`review_draft`) braucht Version 0.9.240 oder neuer.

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
