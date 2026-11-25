---
source_hash: 723aeeb938523997c4657fa066cdd2d3750ab24500628df41a5032c35ce2340d
---
!!! note "Maschinell übersetzt"
    Diese Seite wurde von einer KI übersetzt. Maßgeblich ist die englische Fassung.

    [Auf Englisch lesen](https://himoose.com/docs/integrations/hi-moose-mcp/tools/)


# Werkzeug-Referenz

Jedes Werkzeug, das Hi, Moose MCP einer verbundenen App anbietet, mit dem, was es braucht und was zurückkommt. Sie rufen Werkzeuge nicht selbst auf: Die App wählt das Werkzeug anhand Ihrer Anfrage. Diese Seite sagt Ihnen, was Sie anfragen können und was Sie erwarten dürfen.

Jedes Werkzeug außer `list_projects` und `get_result` braucht ein **Projekt**, mit dem Namen, der in Hi, Moose angezeigt wird. Nennen Sie den Projektnamen in Ihrer Anfrage, wenn Sie mehr als ein Projekt haben, zum Beispiel „für das Projekt Acme“.

## Wie lange etwas dauert

| Werkzeug | Übliche Dauer |
|---|---|
| Projekte, Briefings, Entwürfe auflisten | Wenige Sekunden |
| Site-Abdeckung prüfen | Unter einer Minute |
| Seiten der Website finden | Etwa eine Minute; einige Minuten bei einer großen Website |
| Sichtbarkeitsfrage, eine Antwort lesen | Wenige Sekunden |
| Chancenliste | Wenige Sekunden bis eine Minute |
| Lückenanalyse zu einem Wettbewerber | Ein bis zwei Minuten |
| Verfolgungsliste, Sichtbarkeits-Zusammenfassung, Ergebnisliste | Wenige Sekunden |
| Prüfung der Search-Console-Verbindung, Search-Console-Abfrage | Wenige Sekunden |
| Content-Briefing, Entwurf, FAQs, Kernaussagen, Beitragsbild | Ein bis drei Minuten |
| Entwurfsdurchsicht | Ein bis zwei Minuten |
| Technische Seitenprüfung | Ein bis drei Minuten |
| AEO-Audit | Zwei bis vier Minuten |
| Inhaltsaktualisierung | Drei bis sechs Minuten |
| Interne Links | Etwa eine Minute |
| Audio-Episode | 5 Minuten für kurz, 9 für standard, 15 für ausführlich |

Dauert ein Werkzeug länger, als die App wartet, antwortet es mit „läuft noch“ und einer Auftrags-ID. Die App holt die fertige Arbeit dann mit `get_result` ab; bitten Sie sie, erneut nachzusehen, falls sie es nicht tut.

## Projekte und Library

### list_projects

Listet die Hi, Moose-Projekte, an denen Sie arbeiten können. Jedes andere Werkzeug braucht ein Projekt, die App ruft das also meist zuerst auf.

Fragen Sie: „Liste meine Hi, Moose-Projekte auf.“

### list_briefs

Listet die in der Library gespeicherten Content-Briefings eines Projekts, neueste zuerst, bis zu 50. Nutzen Sie es, wenn Sie sich auf ein früher erstelltes Briefing beziehen.

Fragen Sie: „Zeige die gespeicherten Briefings für Acme.“

### list_drafts

Listet die in der Library gespeicherten Entwürfe eines Projekts, neueste zuerst, bis zu 50.

Fragen Sie: „Welche Entwürfe habe ich in Acme?“

### get_result

Holt Arbeit ab, die ein anderes Werkzeug gestartet hat, per Auftrags-ID. Wartet bis zu einer Minute auf den Abschluss. Die App ruft das von selbst auf; Sie brauchen es nur, wenn die App sagt, die Arbeit laufe noch, und Sie sie erneut nachsehen lassen wollen.

## Site-Abdeckung

### check_site_coverage

Prüft den letzten Crawl Ihrer Website auf Seiten, die ein oder mehrere Themen schon abdecken.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| topics | ja | Eine bis fünfzehn kurze Formulierungen, etwa „SBOM-Erstellung für Python“ |
| parentTopic | nein | Das übergeordnete Thema, zu dem die Themen gehören, zur Bewertung teilweiser Abdeckung |

Für jedes Thema antwortet es mit **covered**, **partial**, **uncovered** oder **unknown**, mit den nächstliegenden Seiten-URLs als Beleg und dem Datum des geprüften Crawls. Unknown heißt, dass die Prüfung für dieses Thema nicht laufen konnte, nicht, dass die Website es nicht hat.

Fragen Sie: „Deckt unsere Website SCA vs. SAST schon ab?“

### find_site_pages

Listet alle Seiten aus dem letzten Crawl Ihrer Website auf, die zu einem Thema gehören, für eine Bestandsaufnahme der Inhalte oder eine Prüfung dessen, was schon existiert. Hi, Moose bewertet jede indexierte Seite gegen das Thema, dann prüft ein Modell jeden Kandidaten und verwirft Seiten, die nur ein Wort mit dem Thema gemeinsam haben.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| topic | ja | Eine kurze Formulierung, etwa „SBOM-Erstellung“, bis zu 200 Zeichen |
| limit | nein | Eine kürzere Liste, wenn Sie nur die nächstliegenden Seiten möchten. Ohne diese Angabe erhalten Sie alle zugehörigen Seiten, bis zu 500. |
| urlContains | nein | Nur Seiten, deren URL diesen Text enthält, zum Beispiel „/learn/“ |
| includePassages | nein | Gibt zusätzlich die Passage jeder Seite zurück, die am besten zum Thema passte. Macht das Ergebnis deutlich länger. Standard false. |

Gibt die zugehörigen Seiten zurück, die nächstliegenden zuerst, jeweils mit URL, Titel, Ähnlichkeitswert, Seitentyp und Datumsangaben, dazu die Zahl der geprüften Seiten, ob die Liste gekürzt wurde, und das Datum des Crawls. Nutzen Sie stattdessen `check_site_coverage`, wenn die Frage lautet, ob ein Thema abgedeckt ist.

Fragen Sie: „Liste alle Seiten auf, die wir zur SBOM-Erstellung haben.“

## Content

### create_content_brief

Erstellt ein suchbasiertes Content-Briefing: Ziel, Zielgruppe, Begründung, Keyword-Gruppen, empfohlene Struktur und Vorgaben, gestützt auf Live-Suchergebnisse, Ihren Site-Crawl, Markenrichtlinien und Brand Truth.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| topic | ja | Das Thema, die Frage oder der Arbeitstitel, bis zu 400 Zeichen |
| targetUrl | nein | Die Seite Ihrer Website, für die das Briefing ist |
| templateType | nein | Die Art des Inhalts: „Blog post“, „Landing page“, „Comparison page“, „Guide“ |
| guidance | nein | Anderswo festgelegte Anforderungen: Blickwinkel, Pflichtpunkte, Tonalität. Bis zu 4.000 Zeichen. |
| opportunityId | nein | Die ID einer Zeile aus `visibility_list_opportunities`. Hi, Moose auf dem Host-Gerät schlägt die Zeile nach, ergänzt das Briefing um ihre Belege zur Lücke und liest die Seiten, die die KI-Engines dafür zitiert haben. |
| referenceUrls | nein | Bis zu 6 Seiten-URLs, die die KI-Engines zu diesem Thema zitiert haben, meist die Quellen dieser Chancen-Zeile. Hi, Moose liest jede Seite vollständig und gibt sie dem Briefing als Referenzquelle mit. Funktioniert auf dem Host-Gerät und in der Cloud. |

Gibt das Briefing als Text zurück plus eine Briefing-ID, die das Entwurfs-Werkzeug nutzt. Wird in der Library gespeichert. Startet das Briefing von einer Chance, nennt seine Liste „Verwendete Daten“, wie viele dieser zitierten Seiten gelesen wurden, mit Wortzahlen.

Fragen Sie: „Schreibe ein Content-Briefing für einen Leitfaden zur SBOM-Erstellung für Python-Teams.“

### create_draft

Schreibt einen veröffentlichungsreifen ersten Entwurf aus einem Briefing, in der Stimme Ihrer Marke, gestützt auf das Briefing, Brand Truth und Markenrichtlinien, mit internen Links aus Ihrem Site-Crawl und einem Feinschliff.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| briefId | eines von beiden | Ein in Hi, Moose erstelltes Briefing |
| brief | eines von beiden | Ein anderswo geschriebenes Briefing, als Text, bis zu 60.000 Zeichen |
| briefTitle | nein | Der Arbeitstitel, wenn ein Briefing als Text übergeben wird |
| templateType | nein | Die Art des Inhalts, wenn ein Briefing als Text übergeben wird |
| guidance | nein | Zusätzliche Anforderungen, bis zu 4.000 Zeichen |

Gibt den Entwurf als Text zurück plus eine Entwurfs-ID. Wird in der Library gespeichert.

Fragen Sie: „Schreibe den Artikel aus diesem Briefing.“ oder „Hier ist ein Briefing, das ich geschrieben habe, entwirf es für Acme: ...“

### refresh_content

Aktualisiert Inhalte, die Sie bereits haben. Hi, Moose liest den aktuellen Inhalt, ermittelt die Suchanfrage, auf die er abzielt (oder nutzt die von Ihnen genannte), führt dieselbe Live-Recherche wie für ein Content-Briefing zu dieser Anfrage durch und vergleicht beides: was noch funktioniert, was veraltet wirkt, welche Fakten zu aktualisieren sind, was die rankenden und zitierten Seiten abdecken und Ihr Inhalt nicht, und welche Fragen Suchende stellen, die er nicht beantwortet.

| Eingabe | Erforderlich | Bedeutung |
|---|---|---|
| url | eine von dreien | Die veröffentlichte Seite. Am besten, denn dann vergleicht Hi, Moose genau das, was online ist. |
| draftId | eine von dreien | Ein gespeicherter Entwurf |
| content | eine von dreien | Der aktuelle Inhalt als Text, bis zu 60.000 Zeichen |
| title | nein | Der Titel, wenn Sie den Inhalt als Text übergeben |
| targetQuery | nein | Die Frage oder Suchanfrage, die der aktualisierte Inhalt gewinnen soll, bis zu 200 Zeichen. Ohne Angabe ermittelt Hi, Moose die Hauptanfrage aus dem Inhalt und nennt sie im Ergebnis. |
| templateType | nein | Die Art des Inhalts, etwa „Blogbeitrag“ oder „Landingpage“ |
| guidance | nein | Vorgaben für die Aktualisierung: Abschnitte, die bleiben sollen, Punkte, die dazukommen sollen, Tonalität. Bis zu 4.000 Zeichen. |

Liefert zwei Dinge, beide in der Library gespeichert: ein Aktualisierungs-Briefing (den Vergleich, eine Änderungsliste und ein vollständiges Content-Briefing für die aktualisierte Fassung) und einen überarbeiteten Entwurf, der Struktur, Tonfall und Links beibehält und die Änderungen umsetzt. Laden Sie das Briefing aus der Library als PDF, Word oder Markdown herunter, wenn Sie die Aktualisierung intern begründen müssen.

Fragen Sie: „Aktualisiere https://acme.example/guides/sbom.“ oder „Dieser Artikel ist zwei Jahre alt, aktualisiere ihn für ‚SBOM-Tools‘: ...“

### create_featured_image

Erstellt ein Beitragsbild für einen Artikel, 1200 mal 630, in Ihrem gespeicherten Bildstil, wenn einer festgelegt ist.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| draftId | eines von beiden | Ein in Hi, Moose erstellter Entwurf |
| title und summary | eines von beiden | Der Artikeltitel und eine kurze Zusammenfassung, bis zu 6.000 Zeichen, wenn es keinen Entwurf gibt |
| styleIntent | nein | Ein Wunsch für dieses eine Bild: Stimmung, Szene, Farben. Der gespeicherte Stil gilt weiterhin. |

Gibt das Bild, einen Link zur PNG und einen Alt-Text zurück, der anhand des fertigen Bildes geschrieben wird: Er beschreibt zuerst das Bild und nennt einmal das Thema des Artikels, etwa 125 Zeichen, in der Sprache des Artikels. Die Datei wird auch auf dem Host-Gerät gespeichert.

Fragen Sie: „Erstelle ein Beitragsbild für diesen Entwurf, Abendlicht, keine Personen.“

### create_faqs

Schreibt häufig gestellte Fragen mit Antworten für einen Inhalt, in der Stimme Ihrer Marke, plus FAQPage-Schema-Markup zum Einfügen in die Seite. Bei bezahlten Konten werden die Fragen zuerst aus echtem Suchverhalten recherchiert.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| draftId | eines von beiden | Ein gespeicherter Entwurf |
| url | eines von beiden | Eine veröffentlichte Seite Ihrer Website |
| guidance | nein | Zielgruppe, Fragen, die vorkommen müssen, Tonalität. Bis zu 4.000 Zeichen. |

Fragen Sie: „Schreibe FAQs für https://acme.example/guides/sbom.“

### create_key_points

Schreibt die Kernaussagen eines Inhalts: kurze, zitierfähige Aussagen in der Stimme Ihrer Marke, die Answer Engines übernehmen können.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| draftId | eines von beiden | Ein gespeicherter Entwurf |
| url | eines von beiden | Eine veröffentlichte Seite Ihrer Website |
| guidance | nein | Zielgruppe, Punkte, die vorkommen müssen, Tonalität. Bis zu 4.000 Zeichen. |

Fragen Sie: „Gib mir Kernaussagen für den Entwurf des SBOM-Leitfadens.“

## Audits und Links

### review_draft

Sieht einen Entwurf durch, bevor Sie ihn veröffentlichen, und gibt bis zu fünf Befunde zurück, den wichtigsten zuerst. Es ist eine schnelle redaktionelle Durchsicht auf AEO, SEO und Text, der nach KI klingt. Der Entwurf kann von überall kommen: Google Docs, Word, Ihr CMS oder der Chat. Es eignet sich für eine Person, die in einem Chat fragt, und für einen Agenten, der den Entwurf selbstständig korrigiert.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| content | ja | Der ganze Entwurf als Text oder Markdown, mit Titel, Überschriften und Links, wie sie geschrieben sind. Bis zu 300 KB, etwa 300.000 Zeichen oder 45.000 Wörter. |
| targetQuery | nein | Die Frage oder Suche, die die Seite gewinnen soll, bis zu 200 Zeichen. Ohne Angabe leitet Hi, Moose eine aus dem Entwurf ab und kennzeichnet sie als abgeleitet. |
| contentType | nein | Die Art der Seite, wenn Sie sie kennen: `blog-post`, `glossary-post`, `comparison-page`, `product-page`, `landing-page`, `solutions-page`, `documentation`, `case-study` oder `other`. Ohne Angabe erkennt Hi, Moose die Art aus dem Entwurf. |
| metaDescription | nein | Die für die Seite geschriebene Meta-Beschreibung, bis zu 1.000 Zeichen. Sie wird mit dem Entwurf abgeglichen. |
| title | nein | Der Titel, wenn er nicht die erste Überschrift des Entwurfs ist |
| outline | nein | Nur für einen Entwurf, der in Teilen gesendet wird: die vollständige Liste seiner Überschriften |

Hi, Moose ermittelt zuerst, welche Art von Seite der Entwurf ist und was ihr Leser will, und sieht ihn dann als diese Art von Seite durch. Eine Produktseite, Landingpage oder Lösungsseite wird als Verkaufsseite durchgesehen: Dabei wird nie verlangt, FAQs, einen Zusammenfassungskasten oder mehr Hintergrund zu ergänzen. Das Ergebnis nennt den Inhaltstyp, ob er angegeben oder erkannt wurde und wie sicher die Erkennung ist. Ist die Erkennung unsicher, übergeben Sie `contentType` und fragen Sie erneut.

Übergeben Sie `contentType` immer dann, wenn Ihr Workflow ihn schon kennt. Das sind die Werte:

| contentType | Verwenden für |
|---|---|
| `blog-post` | Ein Artikel, ein Leitfaden oder ein erklärender Text. Ein Artikel, der zwei Ansätze oder Technologien vergleicht, ist weiterhin ein Blogbeitrag. |
| `glossary-post` | Eine Seite, deren Aufgabe es ist, einen Begriff zu definieren |
| `comparison-page` | Eine Verkaufsseite, die Ihr Produkt namentlich genannten Wettbewerbern gegenüberstellt |
| `product-page` | Eine Seite über ein Produkt oder eine Produktfunktion |
| `landing-page` | Eine Kampagnen-, Anmelde-, Download- oder Veranstaltungsseite, die auf eine einzige Handlungsaufforderung ausgerichtet ist |
| `solutions-page` | Eine Seite zu einem Anwendungsfall oder einer Branche |
| `documentation` | Produktdokumentation, ein Tutorial oder eine Einrichtungsanleitung |
| `case-study` | Eine Kundengeschichte |
| `other` | Alles andere, etwa eine Pressemitteilung |

Es prüft fünf Dinge:

- ob der Entwurf dem Leser der Zielanfrage gibt, weswegen er gekommen ist
- ob die Antworten leicht zu finden sind und auch dann noch stimmen, wenn sie für sich allein zitiert werden
- ob wichtige Aussagen belegt sind
- den Titel, die Überschriften, die Linktexte und die Meta-Beschreibung, wenn eine übergeben wird
- Passagen, die nichts Konkretes sagen oder einen früheren Punkt wiederholen

Es nutzt Brand Truth, Markenstimme und Markenrichtlinien des Projekts, wenn sie gespeichert sind.

Zurückgegeben werden nur Befunde, auf denen ein sorgfältiger Redakteur bestehen würde. Ein Entwurf, der nichts braucht, liefert keine Befunde, und das ist ein normales Ergebnis. Bevor ein Befund zurückgegeben wird, prüft Hi, Moose, dass die zitierte Passage Wort für Wort im Entwurf steht, dass der vorgeschlagene Text keine Zahl und keinen Link hinzufügt, die der Entwurf nicht enthält, und, in einem zweiten Lesen des ganzen Entwurfs, dass das Problem echt ist und die Korrektur nicht ändert, was der Entwurf aussagt. Ein Befund, der eine dieser Prüfungen nicht besteht, wird verworfen.

Jeder Befund hat dieselben Felder, damit ein Agent ihn umsetzen kann, ohne jemanden zu fragen:

| Feld | Bedeutung |
|---|---|
| id | `F1`, `F2` und so weiter, der wichtigste zuerst |
| severity | `must_fix` oder `should_fix` |
| area | Zu welcher der fünf Prüfungen er gehört: `intent`, `answer`, `evidence`, `basics` oder `writing` |
| section | Die Überschrift, unter der die Passage steht, oder `Title`, `Opening` oder `Meta description` |
| currentText | Die genaue Passage, wie sie im Entwurf steht. Leer, wenn der Befund etwas Fehlendes betrifft. |
| occurrences | Wie oft diese Passage im Entwurf vorkommt. Über 1 nutzen Sie `section`, um die richtige zu finden. |
| issue | Was nicht stimmt und was es den Leser kostet |
| action | `replace`, `delete`, `insert` oder `add_information` |
| newText | Der einzusetzende Text, für `replace` und `insert` |
| informationNeeded | Für `add_information`: genau, was fehlt und wohin es gehört, etwa die Quelle einer Zahl |

Hi, Moose erfindet nie eine Quelle, eine Zahl oder ein Beispiel, um einen Befund zu schließen. Es macht einen Entwurf auch nie schlechter: Eine Aussage ohne Quelle wird markiert, nie entfernt oder abgeschwächt. Ist die fehlende Information nicht zu finden, bleibt die Passage genau so, wie der Verfasser sie geschrieben hat.

Es ist eine Durchsicht, keine Neufassung: Sie erhalten Befunde, nie einen überarbeiteten Entwurf. Es gibt keine Bewertung, keine Live-Suche und keine Wettbewerberrecherche. Nutzen Sie dafür `run_aeo_audit`. Die Durchsicht wird nicht in der Library gespeichert.

#### Für Agenten-Workflows

Das Ergebnis kommt zweimal zurück: als lesbarer Text und als strukturiertes JSON mit veröffentlichtem Ausgabeschema, sodass sich ein Agent oder ein Skript auf die Feldnamen verlassen kann. Das Schema ist Teil der Werkzeugliste unter `https://mcp.himoose.com/tools.json`.

Neben `findings` enthält das strukturierte Ergebnis:

| Feld | Bedeutung |
|---|---|
| schemaVersion | Die Version der Ergebnisform. Innerhalb einer Version kommen Felder nur hinzu, sie werden nie entfernt oder umbenannt. |
| contentType | Die Art von Seite, als die der Entwurf durchgesehen wurde |
| contentTypeSource | `given`, wenn Sie ihn übergeben haben, `detected`, wenn Hi, Moose ihn ermittelt hat |
| contentTypeConfidence | `high`, `medium` oder `low`, für einen erkannten Typ. Bei `low` übergeben Sie `contentType` und fragen Sie erneut. |
| searchIntent | Was der Leser will: `informational`, `how-to`, `comparison`, `commercial`, `transactional` oder `navigational` |
| targetQuery, targetQueryInferred | Die Anfrage, gegen die der Entwurf durchgesehen wurde, und ob Hi, Moose sie abgeleitet hat |
| summary | Zwei Sätze: was der Entwurf gut macht und was am dringendsten korrigiert werden muss |
| findingCount, mustFixCount | Wie viele Befunde zurückkamen und wie viele davon `must_fix` sind |
| received | Was angekommen ist: Wörter, Überschriften, erste und letzte Überschrift |
| brandContextUsed | Welche von Brand Truth, Markenstimme und Markenrichtlinien die Durchsicht genutzt hat |
| checks | Wie viele mögliche Befunde es gab und wie viele vor dem Ergebnis verworfen wurden |

Ein Befund sieht so aus:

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

So wenden Sie die Befunde auf einen Entwurf an:

1. Vergleichen Sie die Zahlen in `received` mit dem Entwurf, den Sie gesendet haben. Stimmen sie nicht überein, ist ein Teil des Entwurfs nicht angekommen: Senden Sie ihn erneut, bevor Sie etwas ändern.
2. Gehen Sie die Befunde der Reihe nach durch. Suchen Sie `currentText` im Entwurf. Es ist der Text des Entwurfs, wie ein Leser ihn sieht, ein umgekehrter Schrägstrich, den Google Docs vor Zeichen wie `_` oder `#` setzt, ist also nicht enthalten.
3. Tun Sie, was `action` sagt:
    - `replace`: Setzen Sie `newText` an die Stelle von `currentText`.
    - `delete`: Entfernen Sie `currentText`.
    - `insert`: Fügen Sie `newText` direkt nach `currentText` ein, oder in dem in `section` genannten Abschnitt, wenn `currentText` leer ist.
    - `add_information`: Suchen Sie in Ihren Quellen nach dem, was `informationNeeded` nennt, und fügen Sie es dort ein, wo es angegeben ist. Ist es nicht zu finden, lassen Sie die Passage genau so, wie sie ist, und melden Sie den Befund als offen, damit eine Person entscheiden kann. Entfernen Sie die Aussage nie und schwächen Sie sie nie ab.
4. Ändern Sie nichts, was die Befunde nicht nennen, und erfinden Sie nie eine Quelle, eine Zahl oder ein Beispiel.

Eine leere `findings`-Liste bedeutet, dass der Entwurf bei diesen Prüfungen nichts braucht. Lassen Sie ihn, wie er ist.

Eine Entwurfsdurchsicht läuft auf dem Host-Gerät. In verwalteten Tarifen läuft sie in der Cloud von Hi, Moose, wenn kein Host-Gerät online ist. Eine Durchsicht in der Cloud nutzt Brand Truth und Markenstimme, die für das Projekt gespeichert sind, und nicht die Markenrichtlinien, die auf dem Host-Gerät bleiben. Das Ergebnis nennt, welche der drei es genutzt hat.

Das Ergebnis beginnt mit einer Zeile „Received“: die Wortzahl sowie die erste und die letzte Überschrift dessen, was angekommen ist. Vergleichen Sie sie mit Ihrem Entwurf, um zu bestätigen, dass die App alles gesendet hat. Ein Entwurf über der Größengrenze wird abgelehnt, nie gekürzt. Die App sendet ihn dann in Teilen.

Markierungen, die Google Docs oder Word hinterlassen, etwa ein umgekehrter Schrägstrich vor manchen Zeichen oder eine leere erste Zeile in einer Tabelle, werden ignoriert.

Fragen Sie: „Sieh diesen Entwurf durch, bevor ich ihn veröffentliche: ...“ oder „Sieh mein Google Doc ‚SBOM-Leitfaden‘ für die Suchanfrage ‚Tools zur SBOM-Erstellung‘ durch.“ oder „Sieh diesen Entwurf einer Produktseite durch und setze die Korrekturen um: ...“

### technical_page_check

Prüft eine einzelne Seite technisch: ob Such- und KI-Crawler sie abrufen können, ob sie indexiert werden kann und was in ihrem HTML nicht stimmt. Es funktioniert für eine Live-Seite und für eine Vorschau- oder Staging-Seite vor dem Livegang. Die Seite muss nicht zur Website des Projekts gehören.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| url | ja | Die vollständige Adresse der einen Seite, die geprüft werden soll, beginnend mit `https://`. Bis zu 2.000 Zeichen. |
| oldUrl | nein | Die bestehende Seite, die von dieser Seite ersetzt wird, zum Beispiel die Live-Seite, die durch eine neu gestaltete Vorschauseite ersetzt wird. Das Ergebnis vergleicht dann auch die beiden Seiten. |

Die Seitenprüfungen sind feste Regeln, an denen kein Modell beteiligt ist, dieselbe Seite ergibt also dasselbe Ergebnis. Eine Seite, an der nichts falsch ist, liefert keine Befunde, und das ist ein normales Ergebnis.

Das Ergebnis beginnt mit zwei Antworten:

- **Können Crawler die Seite abrufen?** Je eine Zeile für Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot und Perplexity-User. Jede Zeile ergibt sich aus den `robots.txt`-Regeln für diesen Crawler und aus einem Abruf, der seinen Namen trägt.
- **Kann die Seite indexiert werden?** Ja oder nein, mit dem genauen Grund: dem Statuscode, einem `noindex`-Tag oder -Header, `robots.txt` oder einer Canonical-URL, die auf eine andere Seite zeigt.

Eine Vorschauseite, die für die Suche gesperrt ist, wird als nicht indexierbar gemeldet, denn das ist es, was ein Crawler sieht. Lassen Sie diesen Befund beiseite, wenn die Sperre beabsichtigt ist.

Danach prüft es:

- Weiterleitungen und Antwortzeit
- die Canonical-URL und die Sitemap
- was erst vorhanden ist, nachdem JavaScript gelaufen ist (Text, Überschriften, Links, Titel, Canonical-URL, strukturierte Daten), indem das HTML, das der Server sendet, mit der in einem Browser geladenen Seite verglichen wird
- den Titel, die Meta-Beschreibung, die Tags für das Teilen, das Sprach-Tag und das Viewport-Tag
- die Zahl der H1-Überschriften, die Reihenfolge der Überschriften, strukturierte Daten, die sich nicht einlesen lassen, und Platzhaltertext
- Bilder: ein fehlendes alt-Attribut, die Dateigröße, eine Datei, die viel größer ist, als sie angezeigt wird, fehlende Breite und Höhe, ein Bild am Seitenanfang, das auf spätes Laden eingestellt ist, und Bilder, die nicht laden
- Links: defekt, weiterleitend, mit einer Vorschau-Adresse ausgeschrieben, ohne Text oder nur mit JavaScript funktionsfähig
- Seitengewicht für KI-Systeme, die die Seite abrufen: Tokens im rohen HTML, Tokens nach der Umwandlung in Text und Tokens, bevor der Hauptinhalt beginnt

Jeder Befund hat dieselben Felder:

| Feld | Bedeutung |
|---|---|
| id | Die Regel, die ihn gemeldet hat, zum Beispiel `h1_multiple` |
| severity | `problem` oder `minor` |
| area | `crawlable`, `indexable`, `javascript`, `head_tags`, `structure`, `images`, `links`, `page_weight` oder `old_page` |
| issue | Was nicht stimmt |
| where | Das genaue Element, die genaue URL oder der genaue Wert |
| why | Was das Problem kostet |
| next | Der Schritt, der zu tun ist |
| examples | Weitere Stellen, an denen dasselbe Problem auftritt |

Das Ergebnis listet außerdem auf, was geprüft wurde, was nicht geprüft werden konnte und warum, sowie die Fakten zur Seite: Titel, Meta-Beschreibung, Canonical-URL, H1, Wortzahl, Antwortzeit, Weiterleitungen, ob die Website eine `llms.txt`-Datei hat, und die gefundenen Typen strukturierter Daten. Es kommt als lesbarer Text und als strukturiertes JSON mit veröffentlichtem Ausgabeschema zurück, das Teil der Werkzeugliste unter `https://mcp.himoose.com/tools.json` ist.

#### Vergleich mit der Seite, die sie ersetzt

Mit `oldUrl` listet das Ergebnis auch auf, was die alte Seite hat und die neue Seite verloren hat: Titel, Meta-Beschreibung, H1, Abschnittsüberschriften, Textlänge, interne Links, strukturierte Daten und Canonical-URL, und ob sich der Pfad geändert hat und eine Weiterleitung braucht.

Läuft die Prüfung auf einem Host-Gerät, sagt sie auch, was die alte Seite heute erzielt, über die letzten 90 Tage:

- ihre Klicks, Impressionen und durchschnittliche Position bei Google sowie die schützenswerten Suchanfragen, wenn die Search Console für das Projekt verbunden ist
- wie viele gespeicherte KI-Antworten sie zitieren und zu welchen Prompts, wenn das Projekt gespeicherte Sichtbarkeitsergebnisse hat

Eine Suchanfrage ist schützenswert bei 10 oder mehr Klicks oder bei einer durchschnittlichen Position in den Top 10 mit 100 oder mehr Impressionen. Ein Prompt ist schützenswert, wenn die alte Seite in 3 oder mehr seiner gespeicherten Antworten und in mindestens 10 % davon zitiert wurde.

Ein Modell vergleicht dann die beiden Seiten und warnt nur dort, wo die neue Seite eine dieser Suchanfragen oder einen dieser Prompts nicht mehr beantwortet, gleich in welcher Formulierung. Ein zweiter Modelldurchlauf prüft jede Warnung gegen beide Seiten. Die Zahlen in einer Warnung stammen aus den Daten, nie vom Modell. Diese Warnungen haben den Bereich `old_page` und eine ID, die auf `_at_risk` endet. Keine Warnungen sind ein normales Ergebnis.

Dieser Teil nutzt das [Modell für Schreibaufgaben](../hi-moose-mcp.md#modell-fur-schreibaufgaben) und zählt zur Modellnutzung Ihres Tarifs. In einem kostenlosen verwalteten Tarif läuft er nur, wenn auf dem Host-Gerät ein lokales Modell geladen ist. Eine Prüfung, die in der Cloud läuft, überspringt diesen Teil und sagt das im Ergebnis.

#### Wo sie läuft und welche Grenzen gelten

Eine technische Seitenprüfung läuft auf dem Host-Gerät. Hat das Projekt kein Host-Gerät oder ist der Host nicht online, läuft sie in der Cloud von Hi, Moose. Das gilt für jeden Tarif: kostenlos, bezahlt und BYOK. Ein Lauf in der Cloud überspringt zwei Bildprüfungen, die die Desktop-App brauchen (eine Datei, die viel größer ist, als sie angezeigt wird, und ein Bild am Seitenanfang, das auf spätes Laden eingestellt ist), sowie den Vergleich mit dem, was die alte Seite erzielt. Das Ergebnis nennt jede Prüfung, die übersprungen wurde.

Läufe in der Cloud sind für jedes Konto begrenzt: 5 pro Minute und 20 pro Tag im kostenlosen Tarif oder 200 pro Tag in bezahlten Tarifen. Läufe auf einem Host-Gerät werden nicht gezählt. Ein Lauf sendet höchstens 1.000 Anfragen für Bilder und Links und höchstens 300 an eine einzelne Website.

Die Abrufe tragen den Namen des jeweiligen Crawlers, kommen aber von Hi, Moose: vom Host-Gerät oder aus der Cloud, wenn kein Host-Gerät online ist. Eine Regel auf der Website, die einen Crawler anhand seiner Netzwerkadresse zulässt oder sperrt, ist für die Prüfung deshalb nicht sichtbar. Eine Adresse, die einen Benutzernamen oder ein Passwort enthält, wird abgelehnt. Eine Seite hinter einem Passwort wird als solche gemeldet, und die übrigen Prüfungen beschreiben dann das Passwortformular.

Das Werkzeug prüft eine Seite pro Aufruf. Es beurteilt nicht den Text, bewertet die Seite nicht und führt keine Live-Suche aus. Nutzen Sie `review_draft` für den Text und `run_aeo_audit` für das Inhalts-Audit mit Bewertung. Das Ergebnis wird nicht in der Library gespeichert.

Fragen Sie: „Führe eine technische Seitenprüfung für https://preview.acme.example/pricing aus.“ oder „Prüfe https://preview.acme.example/pricing gegen die Seite, die sie ersetzt, https://acme.example/pricing.“

### run_aeo_audit

Führt ein Audit zur Answer Engine Optimization für einen Inhalt aus: eine Bewertung von 100, Bewertungen je Kategorie (Struktur, Extrahierbarkeit, Zitierpotenzial, Vertrauenssignale, Aktualität, Antwortbereitschaft und mehr), die gefundenen Probleme und konkrete Änderungen mit Textvorschlägen.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| url | eines von dreien | Eine Live-Seite. Am besten, weil technische Prüfungen wie der Zugriff für KI-Crawler und Seitendaten nur auf einer Live-Seite laufen. |
| draftId | eines von dreien | Ein gespeicherter Entwurf |
| content | eines von dreien | Der Inhalt als Text, für eine Seite, die noch nicht live ist. Bis zu 50.000 Zeichen. |
| targetQuery | nein | Die Frage oder der Suchprompt, den der Inhalt gewinnen soll, bis zu 200 Zeichen. Ohne Angabe leitet Hi, Moose einen ab. |

Bei bezahlten Konten werden Belege aus der Live-Suche einbezogen.

Fragen Sie: „Prüfe https://acme.example/guides/sbom für die Suchanfrage ‚SBOM generation tools‘.“

### find_internal_links

Plant interne Links für einen Inhalt anhand des Crawls Ihrer eigenen Website. Gibt zwei Listen zurück: Seiten, auf die dieser Inhalt verlinken sollte, jeweils mit dem zu verwendenden Ankertext, und bestehende Seiten, die einen Link auf diesen Inhalt setzen sollten, jeweils mit dem Ankertext für diese Seite. Seiten, die in eine der beiden Richtungen schon verlinkt sind, werden ausgelassen.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| url | eines von dreien | Eine Seite Ihrer Website, live |
| draftId | eines von dreien | Ein gespeicherter Entwurf |
| content | eines von dreien | Der Inhalt als Text, bis zu 50.000 Zeichen |
| title | nein | Der Titel, wenn der Inhalt als Text übergeben wird |

Die Ergebnisse umfassen die bisher gecrawlten Seiten und nennen das Crawl-Datum. Seiten, die seit dem letzten Crawl veröffentlicht wurden, sind nicht enthalten.

Fragen Sie: „Plane interne Links für den Entwurf des SBOM-Leitfadens.“

## KI-Suchsichtbarkeit

### visibility_check_topic

Beantwortet „Erscheinen wir in der KI-Suche zu X?“ aus den Sichtbarkeitsergebnissen, die Hi, Moose gespeichert hat. Stellen Sie die Frage in Ihren eigenen Worten; Hi, Moose ordnet sie den verfolgten Prompts zu, in jeder Sprache.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| question | ja | Das Thema oder die Frage, bis zu 400 Zeichen |
| lookbackDays | nein | Wie viele Tage gespeicherter Ergebnisse gelesen werden. Standard 90. |
| engine | nein | Nur diese Engine, nach Name, etwa „ChatGPT“ |

Gibt je Engine zurück, ob die Marke im letzten Lauf und in einem früheren Lauf erwähnt oder zitiert wurde, die Erwähnungs- und Zitierraten über den Zeitraum, einen kurzen Auszug aus der letzten Antwort, in der die Marke erschien, die zugeordneten Prompts und andere gesehene Marken. Jeder Auszug trägt eine Antwort-ID für das nächste Werkzeug. Die Ergebnisse umfassen nur die verfolgten Prompts auf den verfolgten Engines, nie die gesamte KI-Suche. Es liest gespeicherte Ergebnisse und führt nie neue Prüfungen aus.

Fragen Sie: „Erscheinen wir in der KI-Suche zu SBOM-Erstellung?“

### visibility_get_answer

Holt eine gespeicherte Antwort per Antwort-ID: den Prompt, die Engine, das Datum, ob die Marke erwähnt oder zitiert wurde, die von der Engine gelisteten Quellen, die Notizen der Bewertung und den vollständigen Antworttext. Der Text ist das, was die Engine damals geschrieben hat.

Fragen Sie: „Zeige mir die vollständige ChatGPT-Antwort aus diesem Ergebnis.“

### visibility_list_opportunities

Gibt die priorisierte Arbeitsliste zurück, die Hi, Moose aus gespeicherten Sichtbarkeitsergebnissen baut, dieselben Zeilen wie der Tab Chancen. Jede Zeile nennt die genaue Lücke, den nächsten Schritt in einem Satz, die Priorität mit ihren Gründen, wie beständig die Lücke über Läufe hinweg war, den Aufwand, den vom Team gesetzten Status und eine Chancen-ID.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| lookbackDays | nein | Tage gespeicherter Ergebnisse, die gelesen werden. Standard 7, wie im Tab Chancen. Höchstens 90. |
| limit | nein | Zurückgegebene Zeilen, beste zuerst. Standard 10, höchstens 25. |
| action | nein | Nur eine Art von Zeile: `create-coverage`, `improve-page`, `earn-inclusion`, `correct-description` oder `investigate-change` |
| priority | nein | `high`, `medium` oder `low` |
| includeClosed | nein | Auch Zeilen zurückgeben, die als erledigt, verworfen oder zurückgestellt markiert sind. Standard false. |
| opportunityId | nein | Eine ID aus einem früheren Ergebnis. Gibt statt der Liste die vollständigen Belege für diese eine Zeile zurück. |

Die fünf Arten von Zeilen: **create-coverage** (keine Ihrer Seiten beantwortet einen Prompt, den Wettbewerber gewinnen), **improve-page** (eine Ihrer Seiten wird zitiert oder ist der nächstliegende Treffer, aber die Marke fehlt oder liegt hinten), **earn-inclusion** (eine Drittseite, die die Engines zitieren, nennt Wettbewerber, aber nicht Sie), **correct-description** (Antworten wiederholen eine Aussage über die Marke, die geprüft werden muss) und **investigate-change** (die Marke wurde früher genannt oder zitiert und jetzt nicht mehr).

Fragen Sie: „Woran sollen wir diese Woche für die KI-Suche arbeiten?“ und dann „Zeige mir die Belege für die erste.“

### get_gap_analysis

Vergleicht die KI-Suchsichtbarkeit Ihrer Marke mit der eines verfolgten Wettbewerbers über einen Zeitraum, aus den Antworten, die Hi, Moose gespeichert hat. Es ist derselbe Bericht wie die Schaltfläche Lückenanalyse in der Zeile eines Wettbewerbers unter Sichtbarkeit, Wettbewerb. Es liest gespeicherte Ergebnisse und führt nie neue Prüfungen aus.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| competitor | ja | Der Name oder die Domain des Wettbewerbers. Er muss einer der verfolgten Wettbewerber des Projekts sein. |
| period | nein | Ein Start- und ein Enddatum, `from` und `to`, als YYYY-MM-DD. Standard: die letzten 7 Tage, der Zeitraum, mit dem sich der Bildschirm Sichtbarkeit öffnet. |
| project | nein | Optional, wenn Ihr Konto nur ein Projekt hat. |

Gibt den Share of Voice beider Marken zurück, wie oft jede in Antworten genannt wird, den Anteil an den Nennungen und den Anteil an den Zitaten, den Share of Voice pro Engine, die Themen, bei denen der Wettbewerber häufiger genannt wird, die Quellen, die in Antworten zitiert werden, die den Wettbewerber nennen und Sie nicht, und eine nach Priorität geordnete Liste von Maßnahmen. Jede Maßnahme hat eine Priorität, die Maßnahme selbst, den Grund mit seinen Belegen, eine Art (eine Seite erstellen, eine Seite verbessern, erwähnt werden oder schützen), das Thema, die Engines und die Quellen. Das sind dieselben Spalten wie im Excel- und CSV-Export der App. Hat Hi, Moose ein Werkzeug für die Arbeit, nennt die Maßnahme es ebenfalls: ein Content-Briefing für eine neue Seite, eine Inhaltsaktualisierung für eine Seite, die überarbeitet werden soll, oder FAQs oder Kernaussagen, die auf einer Seite ergänzt werden. Das Ergebnis endet mit einem Link, der den Bericht in Hi, Moose öffnet.

Wird der Wettbewerber nicht verfolgt, entsteht kein Bericht. Das Werkzeug gibt die verfolgten Wettbewerber zurück, damit die App fragen kann, welchen Sie gemeint haben. Der Bericht gehört zu den bezahlten Plänen, auch zu den bezahlten Plänen, bei denen Sie Ihren eigenen OpenRouter-Schlüssel mitbringen. In einem kostenlosen Plan entsteht kein Bericht, und das Werkzeug sagt das, mit einem Link zu den Plänen.

Fragen Sie: „Wie stehen wir in der KI-Suche im Vergleich zu Globex da?“

## Sichtbarkeitsdaten für Berichte und Dashboards

Drei Werkzeuge liefern die gespeicherten Sichtbarkeitsdaten als strukturiertes JSON mit veröffentlichtem Ausgabeschema, sodass sich ein Skill, ein Skript oder ein Dashboard auf die Feldnamen verlassen kann. Sie nehmen dieselben Filter wie der Bildschirm Sichtbarkeit in Hi, Moose. Jede Zahl deckt die verfolgten Prompts auf den verfolgten Engines an den Tagen mit Durchläufen ab, nie die gesamte KI-Suche.

### visibility_list_tracked

Listet auf, was das Projekt verfolgt, und die genauen Werte, die die anderen beiden Werkzeuge als Filter annehmen: jeden verfolgten Prompt mit ID, Themen, Engines und ob er markenbezogen ist oder nicht; die Themen und Engines mit Prompt-Anzahl; die verfolgten Wettbewerber; Markenname, Aliasse und eigene Domains; den Ausführungsplan; und den Zeitraum der gespeicherten Antworten (erster und letzter Tag, gespeicherte Antworten, gesehene Engines und Themen). Die App ruft dieses Werkzeug zuerst auf, wenn Sie ein Thema, eine Engine, einen Prompt, eine Seite oder einen Wettbewerber nennen.

Fragen Sie: „Was verfolgen wir in der KI-Suche für Acme?“

### visibility_get_summary

Liefert die Zahlen hinter dem Sichtbarkeits-Dashboard für einen Zeitraum.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| from, to | nein | Der Zeitraum als JJJJ-MM-TT. Standard: die letzten 30 Tage. Höchstens 400 Tage. |
| lookbackDays | nein | Länge des Zeitraums, wenn from fehlt. Standard 30. |
| topics, engines, prompts | nein | Nur diese Themen, Engines oder Prompts, mit den genauen Werten aus `visibility_list_tracked`. Ein einfacher Engine-Name wie „ChatGPT“ schließt auch die Local-Fetch-Variante ein. |
| promptType | nein | `branded` (der Prompt nennt die Marke, einen Alias oder eine eigene Domain) oder `non-branded` |
| pages | nein | Nur Prompts, deren Antworten eine dieser Seiten zitiert haben, dann alle Engines dieser Prompts. Nimmt Seiten-URLs oder Domains ohne Pfad wie `example.com`, von der eigenen oder jeder anderen Website |
| sentiment | nein | `positive`, `mixed`, `neutral` oder `negative`. Gilt für Antworten, in denen die Marke genannt wurde. |
| narrative | nein | `aligned`, `partial` oder `drifted`, das Narrativ-Urteil gegenüber dem Brand Truth Profile |
| featureParity | nein | `accurate`, `needs-review`, `inaccurate` oder `not-applicable` |
| mentioned, cited | nein | true oder false, um nur Antworten zu behalten, die die Marke nennen oder zitieren, oder nur die, die es nicht tun |
| competitor | nein | Nur Antworten, die diesen Wettbewerber nennen, nach Name |
| citationsList | nein | Für den Block `citations`: `both` (Standard), `domains` oder `pages`. Fordern Sie eine Liste allein an, damit mehr Zeilen in ein Ergebnis passen |
| citationsLimit | nein | Für den Block `citations`: wie viele Zeilen jeder Liste pro Aufruf zurückkommen, die meistzitierten zuerst. Standard 50, bis zu 150 |
| citationsOffset | nein | Für den Block `citations`: überspringt so viele Domains und Seiten, um die vollständigen Listen durchzugehen. Nehmen Sie den `nextOffset` des vorigen Aufrufs |
| minCitations | nein | Für den Block `citations`: nur Domains und Seiten, die im Zeitraum mindestens so oft zitiert wurden |
| citedDomains | nein | Für den Block `citations`: genaue Zahlen nur für diese Domains und ihre Seiten, auch wenn sie selten zitiert wurden |
| mergeEngineVariants | nein | Für den Block `citations`: zählt die Local-Fetch-Variante einer Engine in den Zahlen pro Engine unter dem einfachen Namen der Engine. Standard true |
| sections | nein | Welche Blöcke zurückkommen: `totals` (immer), `engines`, `topics`, `prompts`, `trend` (pro Tag), `competitors` (Share of Voice, pro Engine und Thema, Seiten, von denen Wettbewerber zitiert werden, Prompts, die Wettbewerber gewinnen), `citations` (Seiten und Domains, die die Engines zitieren, eigene Seiten markiert), `mentions` (jede genannte Marke mit Rang und Stimmung). Standard totals, engines und topics. |
| compare | nein | true liefert zusätzlich die Summen für den gleich langen Zeitraum unmittelbar davor |
| compareFrom, compareTo | nein | Ein eigener Vergleichszeitraum |

Jeder Block enthält die Zahl der Antworten, wie viele nicht verfügbar waren, die Nennungen und Zitate, die Nennungs- und Zitierraten, den durchschnittlichen Rang der Marke sowie die Zählungen zu Stimmung, Narrativ und Funktionsparität. Raten sind Anteile der Antworten; nicht verfügbare Antworten bleiben dabei außen vor.

Fragen Sie: „Gib mir die Sichtbarkeits-Zusammenfassung für September im Vergleich zu August, nach Engine und Thema.“ oder „Share of Voice gegenüber den Wettbewerbern für das Thema SBOM, letzte 90 Tage.“

### visibility_list_results

Listet die gespeicherten Antworten auf, eine Zeile pro Prompt, Engine und Durchlauf, neueste zuerst, mit denselben Filtern wie die Zusammenfassung.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| from, to, lookbackDays, topics, engines, prompts, promptType, pages, sentiment, narrative, featureParity, mentioned, cited, competitor | nein | Dieselben Filter wie `visibility_get_summary` |
| fields | nein | `compact` (Standard) oder `full`. Full ergänzt die Begründungen des Bewerters, die von der Engine genannten Quellen, jede genannte Marke mit Rang und Stimmung und einen kurzen Auszug der Antwort. |
| sort | nein | `newest` (Standard) oder `oldest` |
| pageSize | nein | Zeilen pro Seite. Standard 50, höchstens 200. |
| cursor | nein | Der `nextCursor` der vorherigen Seite, mit denselben Filtern |

Jede Zeile enthält die Antwort-ID, das Datum, die Durchlauf-ID, Engine, Thema, Prompt, markenbezogen oder nicht, ob die Marke genannt und zitiert wurde, ihren Rang, die zitierte Seite, die Urteile zu Stimmung, Narrativ und Funktionsparität sowie die genannten und zitierten Wettbewerber. Die Antwort-ID funktioniert mit `visibility_get_answer` für den vollständigen Text.

Fragen Sie: „Liste jede Antwort der letzten zwei Wochen auf, in der ein Wettbewerber genannt wurde und wir nicht, als Tabelle.“ oder „Exportiere die Perplexity-Ergebnisse von Oktober in eine Tabellenkalkulation.“

Das Ausgabeschema jedes Werkzeugs ist Teil der Werkzeugliste, die der Server unter `https://mcp.himoose.com/tools.json` veröffentlicht, Sie können es also dem Assistenten geben, der Ihren Skill oder Ihr Skript schreibt.

## Google Search Console

Zwei Werkzeuge lesen die Leistungsdaten aus der Google Suche für die Search-Console-Property, die in Hi, Moose mit dem Projekt verbunden ist. Die Search Console muss auf dem Host-Gerät des Projekts verbunden sein, in Hi, Moose unter **Verbindungen**. Wie Sie sie verbinden, steht unter [Google Search Console](../google-search-console.md). Das Host-Gerät fragt die Daten bei jeder Anfrage bei Google ab, die Zahlen sind also aktuell. Das Ergebnis läuft wie das Ergebnis jedes anderen Werkzeugs durch den Auftragsdatensatz, wie auf der [Sicherheitsseite](security.md) beschrieben. In der Search Console wird nichts geändert. Jede Person im Team, die Hi, Moose MCP für das Projekt nutzen kann, kann diese Daten lesen.

Das sind Zahlen aus der Google Suche, nicht aus der KI-Suche, halten Sie sie also von den Sichtbarkeitszahlen getrennt. Beide Werkzeuge liefern strukturiertes JSON mit veröffentlichtem Ausgabeschema.

### search_console_get_status

Sagt, ob die Search Console für das Projekt auf seinem Host-Gerät verbunden ist. Es braucht das Projekt und sonst nichts.

Ist die Search Console verbunden, gibt es die Property zurück, das heutige Datum, den ersten Tag mit Daten (etwa 16 Monate zurück), den letzten Tag, dessen Zahlen endgültig sind, und die erlaubten Dimensionen, Suchtypen, Filteroperatoren und Sortierfelder. Ist sie nicht verbunden, sagt es, was in Hi, Moose zu tun ist, um sie zu verbinden. Es fragt nichts bei Google ab.

Fragen Sie: „Ist die Search Console für Acme verbunden?“

### search_console_query

Führt eine Abfrage zur Suchleistung aus. Es nimmt dieselben Felder wie die Search Analytics API von Google, plus drei Ergänzungen, die auf dem Host-Gerät laufen: Vergleich, Sortierung und das Zusammenführen von URLs, die sich nur durch einen `#`-Teil unterscheiden.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| startDate, endDate | ja | Der Zeitraum als YYYY-MM-DD |
| dimensions | nein | Wie die Zeilen gruppiert werden: `query`, `page`, `date`, `country`, `device`, `searchAppearance`. Weglassen für nur die Summen. `date` ergibt einen Tagesverlauf. |
| searchType | nein | `web` (Standard), `image`, `video`, `news`, `discover` oder `googleNews` |
| dimensionFilterGroups | nein | Filter in der Form von Google: Jeder Filter hat eine Dimension, einen Operator (`equals`, `notEquals`, `contains`, `notContains`, `includingRegex`, `excludingRegex`) und einen Ausdruck mit bis zu 4.096 Zeichen. Jeder Filter muss zutreffen. Reguläre Ausdrücke nutzen die RE2-Syntax. |
| aggregationType | nein | `auto` (Standard), `byPage` oder `byProperty` |
| dataState | nein | `final` (Standard) oder `all`, das auch die letzten Tage einschließt, deren Zahlen sich noch ändern |
| rowLimit | nein | Zurückgegebene Zeilen. Standard 100, bis zu 25.000. Ein Ergebnis fasst etwa 850 KB; passen die Zeilen nicht hinein, werden sie gekürzt, und `nextStartRow` sagt, wo es weitergeht. |
| startRow | nein | Zeilen, die übersprungen werden, zum Blättern |
| compare | nein | true vergleicht mit dem gleich langen Zeitraum unmittelbar davor |
| compareStartDate, compareEndDate | nein | Ein eigener Vergleichszeitraum |
| sortBy | nein | `clicks` (Standard), `impressions`, `ctr`, `position` und bei einem Vergleich `clicksChange`, `impressionsChange`, `ctrChange`, `positionChange` |
| sortDirection | nein | `desc` (größte zuerst, Standard) oder `asc`. Standard `asc` für position. |
| mergePageFragments | nein | true rechnet Zeilen wie /page#section zu /page hinzu. Braucht die Dimension page. |

Gibt die Zeilen zurück, jede mit ihren Schlüsseln (ein Wert pro Dimension), Klicks, Impressionen, CTR als Anteil (0.042 sind 4,2 %) und durchschnittlicher Position (niedriger ist besser). Bei einem Vergleich enthält jede Zeile auch die vorherigen Zahlen, die Veränderung und ob sie in beiden Zeiträumen oder nur in einem vorkam, sodass eine verschwundene Suchanfrage weiter aufgeführt wird. Das Ergebnis enthält außerdem die Summen von Google für den gesamten Zeitraum und die Filter, die Summen des Vergleichs und ihre Veränderung, wie viele Zeilen gelesen wurden, einen `nextStartRow` zum Blättern und Hinweise auf jede Grenze, die für das Ergebnis gilt.

Gut zu wissen:

- Google lässt seltene Suchanfragen aus den Zeilen weg, um die suchenden Personen zu schützen, die Zeilen ergeben zusammen also weniger als die Summen. Nutzen Sie die Summen für Gesamtzahlen.
- Die Zahlen eines Tages sind etwa drei Tage später endgültig.
- Die Search Console bewahrt etwa 16 Monate Daten auf.
- Sortierung, Vergleich und Zusammenführen lesen die ersten 25.000 Zeilen, die Google für jeden Zeitraum liefert; Google ordnet sie nach den meisten Klicks zuerst. Das Ergebnis sagt, wenn Google mehr Zeilen hatte, und wie viele Klicks eine ungelesene Zeile höchstens haben kann.
- Ein Vergleich lässt sich nicht mit der Dimension `date` kombinieren.
- Werden Zeilen nach Seite gruppiert oder gefiltert, zählt Google jede in einer Suche gezeigte Seite einzeln, die Summen sind also höher als die Summen für die gesamte Property.
- Länderwerte sind dreibuchstabige Codes wie `usa`. Gerätewerte sind `DESKTOP`, `MOBILE` und `TABLET`.

Fragen Sie: „Was waren letzten Monat unsere 20 wichtigsten Google-Suchanfragen für Acme?“ oder „Welche Suchanfragen haben in den letzten 28 Tagen im Vergleich zu den 28 Tagen davor die meisten Klicks verloren?“

Das Ausgabeschema beider Werkzeuge ist Teil der Werkzeugliste, die der Server unter `https://mcp.himoose.com/tools.json` veröffentlicht.

## Audio

### create_audio

Erstellt eine Episode „Diesen Artikel anhören“: ein gesprochenes Gespräch mit zwei Stimmen über den Inhalt, als MP3 gerendert und von Hi, Moose gehostet, plus das HTML-Snippet für den einbettbaren Player.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| url | eines von dreien | Eine Live-Seite |
| draftId | eines von dreien | Ein gespeicherter Entwurf |
| content und title | eines von dreien | Der Artikel als Text, 1.200 bis 200.000 Zeichen, mit seinem Titel |
| length | nein | `short` (etwa 4 Minuten), `standard` oder `deep`. Standard short. |
| hostVoice, guestVoice | nein | Zwei verschiedene Stimmen. Standard Sulafat und Fenrir. |
| language | nein | Sprache der Erzählung. Standard: die Sprache des Inhalts. |
| focus | nein | Worauf sich das Gespräch konzentrieren soll, bis zu 500 Zeichen |
| theme, layout, color, showTitle, customTitle, showTranscript, hideAttribution | nein | Das Aussehen des Players, siehe unten |

Auf der [Audio-Einstellungsseite](https://himoose.com/hi-moose-mcp/audio/) können Sie jede Stimme anhören, Länge, Sprache und das Aussehen des Players wählen und eine Einstellungszeile kopieren, die Sie in den Chat einfügen. Während die Episode rendert, arbeitet das Host-Gerät an nichts anderem. Sagt das Ergebnis, die Episode rendere noch, holt das nächste Werkzeug sie ein paar Minuten später ab.

Fragen Sie: „Mach aus https://acme.example/guides/sbom eine Audio-Episode, kurz, mit Zephyr und Charon.“

### get_audio_embed

Gibt das Player-Snippet für eine vorhandene Episode zurück, mit neuem Aussehen, wenn Player-Felder übergeben werden. Das Audio wird nicht neu gerendert. Auch der Weg, eine Episode abzuholen, die noch gerendert wurde.

| Eingabe | Pflicht | Bedeutung |
|---|---|---|
| audioId | ja | Die ID der Episode |
| theme | nein | `dark`, `light` oder `auto`. Standard dark. |
| layout | nein | `full` oder `compact`. Standard full. |
| color | nein | Akzentfarbe als Hex, zum Beispiel `#5688b0` |
| showTitle, customTitle | nein | Eine Titelzeile anzeigen oder einen eigenen Titel setzen |
| showTranscript | nein | Den Transkript-Knopf anzeigen. Standard true. |
| hideAttribution | nein | Die Zeile „Audio by Hi, Moose“ ausblenden. Nur in bezahlten Plänen. |

Fragen Sie: „Gib mir den kompakten hellen Player für diese Episode.“

## Was die Werkzeuge nicht können

Sie können keine Einstellungen oder Teammitglieder ändern, nicht ändern, was Hi, Moose verfolgt, keine Sichtbarkeitsläufe starten, nichts in der Google Search Console ändern und nichts löschen. Für Dashboards und Automatisierung nutzen Sie die [Hi, Moose API](../developer-api.md).
