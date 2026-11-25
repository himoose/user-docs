---
source_hash: 96117e0395627eabc92e44f26d438f8509ad45b627c30f026ca54fb986808a34
---
!!! note "Maschinell übersetzt"
    Diese Seite wurde von einer KI übersetzt. Maßgeblich ist die englische Fassung.

    [Auf Englisch lesen](https://himoose.com/docs/features/technical-page-check/)

# Technische Seitenprüfung

## Wofür das gut ist

Eine technische Seitenprüfung untersucht eine einzelne Seite technisch: ob Such- und KI-Crawler sie abrufen können, ob sie indexiert werden kann und was in ihrem HTML nicht stimmt. Sie funktioniert für eine Live-Seite und für eine Vorschau- oder Staging-Seite vor dem Livegang, sodass Sie die Probleme einer neu gestalteten Seite finden, bevor sie die Live-Seite ersetzt.

Die Seitenprüfungen sind feste Regeln, an denen kein Modell beteiligt ist, dieselbe Seite ergibt also dasselbe Ergebnis. Eine Seite, an der nichts falsch ist, ergibt eine leere Liste, und das ist ein normales Ergebnis. Die Prüfung ist in jedem Tarif verfügbar, auch im kostenlosen.

Sie beurteilt nicht den Text und bewertet die Seite nicht. Nutzen Sie ein [AEO Audit](aeo-audits.md) für das Inhalts-Audit mit Bewertung.

## Eine Prüfung starten

1. Öffnen Sie das **Tools**-Menü und wählen Sie **Technische Seitenprüfung**, oder fragen Sie im Chat danach, zum Beispiel „Prüfe diese Seite auf technische Probleme“.
2. Geben Sie die **Adresse der Seite** ein. Eine Prüfung umfasst eine Seite. Eine Vorschau- oder Staging-Adresse funktioniert, wenn sie kein Passwort verlangt.
3. Wenn diese Seite eine bestehende ersetzt, geben Sie auch die **Adresse der alten Seite** ein. Dieses Feld ist optional.
4. Klicken Sie auf **Diese Seite prüfen**. Eine Prüfung dauert ein bis drei Minuten.

Wählen Sie ein Projekt, bevor Sie beginnen. Die Seite muss nicht zur Website des Projekts gehören.

## Was das Ergebnis zeigt

Das Ergebnis beginnt mit zwei Antworten:

- **Können Crawler diese Seite abrufen?** Ja, teilweise oder nein. Der Abschnitt **Crawler** listet Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot und Perplexity-User auf. Jede Zeile ergibt sich aus den `robots.txt`-Regeln für diesen Crawler und aus einem Abruf, der seinen Namen trägt.
- **Kann diese Seite indexiert werden?** Ja oder nein, mit dem genauen Grund: dem Statuscode, einem `noindex`-Tag oder -Header, `robots.txt` oder einer Canonical-URL, die auf eine andere Seite zeigt.

Darauf folgen die Befunde, aufgeteilt in **Probleme** und **Kleinere Punkte**. Jeder Befund nennt, was nicht stimmt, und hat drei Zeilen: **Wo** (das genaue Element, die genaue URL oder der genaue Wert), **Warum das wichtig ist** und **Nächster Schritt** (der Schritt, der zu tun ist).

Die Prüfung umfasst:

- Weiterleitungen und Antwortzeit
- die Canonical-URL und die Sitemap
- was erst vorhanden ist, nachdem JavaScript gelaufen ist (Text, Überschriften, Links, Titel, Canonical-URL, strukturierte Daten), indem das HTML, das der Server sendet, mit der in einem Browser geladenen Seite verglichen wird
- den Titel, die Meta-Beschreibung, die Tags für das Teilen, das Sprach-Tag und das Viewport-Tag
- die Zahl der H1-Überschriften, die Reihenfolge der Überschriften, strukturierte Daten, die sich nicht einlesen lassen, und Platzhaltertext
- Bilder: ein fehlendes alt-Attribut, die Dateigröße, eine Datei, die viel größer ist, als sie angezeigt wird, fehlende Breite und Höhe, ein Bild am Seitenanfang, das auf spätes Laden eingestellt ist, und Bilder, die nicht laden
- Links: defekt, weiterleitend, mit einer Vorschau-Adresse ausgeschrieben, ohne Text oder nur mit JavaScript funktionsfähig

Nach den Befunden zeigt das Ergebnis:

- **Seitengewicht**: die Größe des HTML, seine Tokens als rohes HTML, die Tokens des Seitentexts nach der Umwandlung und die Tokens, bevor der Hauptinhalt beginnt. Token-Zahlen sind Schätzungen.
- **Was geprüft wurde**: wie viele Bilder und Links geprüft wurden, ob das HTML mit der Seite nach der Ausführung von JavaScript verglichen wurde, ob die Website eine `llms.txt`-Datei hat, und die Typen strukturierter Daten auf der Seite.
- **Nicht geprüft**: jede Prüfung, die nicht laufen konnte, mit dem Grund.

Eine Vorschauseite, die für die Suche gesperrt ist, wird als nicht indexierbar gemeldet, denn das ist es, was ein Crawler sieht. Lassen Sie diesen Befund beiseite, wenn die Sperre beabsichtigt ist.

Das Ergebnis bleibt im Chat. Es wird nicht in Ihrer [Library](../library/overview.md) gespeichert.

## Vergleich mit der Seite, die sie ersetzt

Mit einer Adresse der alten Seite kommt im Ergebnis **Vergleich mit der alten Seite** hinzu: was die alte Seite hat und die neue Seite verloren hat. Dieser Teil umfasst Titel, Meta-Beschreibung, H1, Abschnittsüberschriften, Textlänge, interne Links, strukturierte Daten und Canonical-URL, und ob sich der Pfad geändert hat und eine Weiterleitung braucht.

In der Desktop-App kommt im Ergebnis außerdem **Was die alte Seite heute erzielt** hinzu, für die letzten 90 Tage:

- ihre Klicks, Impressionen und durchschnittliche Position bei Google sowie die schützenswerten Suchanfragen, wenn die [Google Search Console](../integrations/google-search-console.md) für das Projekt verbunden ist
- wie viele gespeicherte KI-Antworten sie zitieren und zu welchen Prompts, wenn das Projekt gespeicherte [Sichtbarkeitsergebnisse](../visibility/overview.md) hat

Eine Suchanfrage ist schützenswert bei 10 oder mehr Klicks oder bei einer durchschnittlichen Position in den Top 10 mit 100 oder mehr Impressionen. Ein Prompt ist schützenswert, wenn die alte Seite in 3 oder mehr seiner gespeicherten Antworten und in mindestens 10 % davon zitiert wurde.

Ein Modell vergleicht dann die beiden Seiten. Unter **Auf der neuen Seite gefährdet** warnt es nur dort, wo die neue Seite eine dieser Suchanfragen oder einen dieser Prompts nicht mehr beantwortet, gleich in welcher Formulierung. Ein zweiter Modelldurchlauf prüft jede Warnung gegen beide Seiten, und die Zahlen in einer Warnung stammen aus den Daten, nie vom Modell. Keine Warnungen sind ein normales Ergebnis.

Dieser Teil nutzt das [Modell für Schreibaufgaben](../integrations/hi-moose-mcp.md#modell-fur-schreibaufgaben) und zählt zur Modellnutzung Ihres Tarifs. In einem kostenlosen verwalteten Tarif läuft er nur, wenn ein [lokales Modell](../getting-started/settings.md#local-model) geladen ist.

## Wo sie läuft

- **In der Desktop-App** läuft die Prüfung auf Ihrem Computer. Die Zahl der Läufe ist nicht begrenzt.
- **In der Web-App** läuft die Prüfung in der Cloud von Hi, Moose. Ein Lauf in der Cloud überspringt zwei Bildprüfungen (eine Datei, die viel größer ist, als sie angezeigt wird, und ein Bild am Seitenanfang, das auf spätes Laden eingestellt ist) und den Teil dazu, was die alte Seite erzielt. Das Ergebnis führt sie unter **Nicht geprüft** auf. Läufe in der Cloud sind für jedes Konto begrenzt: 5 pro Minute und 20 pro Tag im kostenlosen Tarif oder 200 pro Tag in bezahlten Tarifen.

Die Abrufe tragen den Namen des jeweiligen Crawlers, kommen aber von Hi, Moose. Eine Regel auf der Website, die einen Crawler anhand seiner Netzwerkadresse zulässt oder sperrt, ist für die Prüfung deshalb nicht sichtbar. Eine Seite hinter einem Passwort wird als solche gemeldet, und die übrigen Prüfungen beschreiben dann das Passwortformular.

## Aus Claude, ChatGPT und anderen MCP-Apps

Dieselbe Prüfung steht einer verbundenen App als Werkzeug `technical_page_check` zur Verfügung. Die [Werkzeug-Referenz](../integrations/hi-moose-mcp/tools.md#technical_page_check) listet seine Eingaben und die Felder des Ergebnisses auf.
