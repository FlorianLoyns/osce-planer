# OSCE-Planer

**Rotationspläne für OSCE-Prüfungen erstellen – automatisch, über mehrere Tage, exportierbar, offline**

[![Code: MIT](https://img.shields.io/badge/Code-MIT-green.svg)](LICENSE) [![Inhalte: CC BY-SA 4.0](https://img.shields.io/badge/Inhalte-CC%20BY--SA%204.0-blue.svg)](LICENSE-CONTENT.md)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue)](https://florianloyns.github.io/osce-planer/index.html)
![Keine Abhängigkeiten](https://img.shields.io/badge/Abh%C3%A4ngigkeiten-keine-brightgreen)

Hier klicken zum Ausprobieren: [index.html](https://florianloyns.github.io/osce-planer/index.html)

<img src="docs/screenshot-rotationsplan.png" alt="OSCE-Rotationsplan – Oberfläche" width="640">

*Oberfläche: Einstellungen, Schülerliste und Vorschau mit editierbaren Pausenzeiten (Screenshot vom Stand vor der Mehrtages-Erweiterung)*

---

> Ein schlankes Werkzeug für die Planung von OSCE-Prüfungen in der generalistischen Pflegeausbildung – mit automatischer Rotationslogik, Aufteilung auf mehrere Prüfungstage, drei Word-Exporten und editierbaren Pausenzeiten. Alles in einer einzigen HTML-Datei, ohne Installation, offline nutzbar.

---

## Inhalt

- [Worum geht es](#worum-geht-es)
- [Was es kann](#was-es-kann)
- [Mehrere Prüfungstage](#mehrere-prüfungstage)
- [Schutz vor falschen Dokumenten](#schutz-vor-falschen-dokumenten)
- [Die drei Exporte](#die-drei-exporte)
- [Rotationslogik](#rotationslogik)
- [Beispiel-Namenslisten](#beispiel-namenslisten)
- [Schnellstart](#schnellstart)
- [Technisches](#technisches)

---

## Worum geht es

OSCE-Prüfungen (Objective Structured Clinical Examination) erfordern eine präzise Rotationsplanung: Wer prüft wen, wann, an welcher Station? Bei mehreren Gruppen und unterschiedlichen Gruppengrößen wird das schnell unübersichtlich – und wenn ein ganzer Jahrgang nicht an einen einzigen Tag passt, kommt die Frage dazu, wer an welchem Tag antritt.

Dieses Tool übernimmt beides automatisch: die Aufteilung auf die verfügbaren Prüfungstage und die Rotationsplanung nach einem Latin-Square-Algorithmus, der sicherstellt, dass jede Schülerin und jeder Schüler jede Station genau einmal durchläuft. Die fertige Planung lässt sich in drei verschiedenen Word-Dokumenten exportieren: für die Gesamtübersicht, für die Prüfer und für die Stationsbeschilderung.


## Was es kann

- **Automatische Rotationsplanung** nach Latin-Square-Algorithmus
- **Aufteilung auf bis zu fünf Prüfungstage** aus einer einzigen Namensliste
- **Stationsbezeichnungen** (optional) – erscheinen als Überschrift in den Prüfer-Listen
- **Gleichmäßige Gruppenverteilung** – z. B. 18 Schüler auf 3 Gruppen à 6 statt 8 + 8 + 2
- **Zufällige Reihenfolge** per Shuffle-Funktion (optional) – mischt auch über die Tage hinweg
- **Leerplätze sichtbar machen** – unbesetzte Rotationsplätze erscheinen als eigene Zeile mit eigener Stationsfolge
- **Editierbare Pausenzeiten** – jede Gruppenpause einzeln anpassbar, pro Tag, Folgezeiten aktualisieren sich live; das gemeinsame Pausenfeld fragt nach, bevor es einzeln gesetzte Werte überschreibt
- **Drei Word-Exporte** mit automatischen Dateinamen (Rotationsplan, Prüfer-Listen, Stationsschilder)
- **Schülernamen per Paste aus Excel** einfügen – mit Live-Zähler und Eingabevalidierung
- Vollständige **Zeitberechnung** mit Start- und Endzeit sowie Gesamtdauer je Tag
- **Schutz vor veralteten Exporten** – siehe unten


## Mehrere Prüfungstage

Zwei Kurse an einem Tag zu prüfen ist selten machbar. Statt zwei Planungen von Hand zusammenzustückeln, gibt man die Anzahl der verfügbaren Tage an und wirft **alle** Namen in dieselbe Liste.

**So läuft die Aufteilung:**

1. Aus der Gruppengröße ergibt sich die minimal nötige Anzahl an Gruppen
2. Diese Gruppen werden möglichst gleichmäßig auf die Tage verteilt – die Tage unterscheiden sich um höchstens eine Gruppe
3. Die Namen werden gleichmäßig auf alle Gruppen verteilt (maximal ein Schüler Unterschied)
4. Ist Shuffle aktiv, wird **vor** der Aufteilung gemischt – die Namen verteilen sich dann auch über die Tage hinweg zufällig

Warum die Gruppenzahl minimal bleibt: Die Länge des längsten Tages entspricht `ceil(Gruppen / Tage)` Zeitblöcken. Zusätzliche Gruppen zu bilden – etwa damit beide Tage exakt gleich viele bekommen – verlängert deshalb nur den kürzeren Tag, ohne den längeren zu verkürzen.

**Beispiel:** 45 Namen, 8 Stationen, 2 Tage ergibt 6 Gruppen mit den Größen 8 · 8 · 8 · 7 · 7 · 7. Tag 1 bekommt drei Gruppen mit 24 Personen, Tag 2 drei Gruppen mit 21 Personen – beide Tage laufen von 07:30 bis 14:00 Uhr. An einem einzigen Tag wären es sechs Gruppen am Stück bis 20:45 Uhr.

Vor dem Generieren zeigt eine Vorschau die geplante Aufteilung mit Gruppenzahl, Kopfzahl, Uhrzeiten und Gesamtdauer je Tag; liegt bereits ein aktueller Plan vor, zeigt sie dessen tatsächliche Zeiten samt individuell angepasster Pausen. In der Ergebnisansicht wechselt man per Tab zwischen den Tagen; die Pausen bleiben pro Tag einzeln editierbar. Reichen die Namen nicht für die angegebene Tageszahl, meldet das Tool das und plant auf weniger Tage.


## Schutz vor falschen Dokumenten

Ein Rotationsplan mit falschem Datum fällt erst auf, wenn er ausgedruckt an der Wand hängt. Deshalb greifen mehrere Sicherungen:

- **Veralteter Plan wird gesperrt.** Sobald nach dem Generieren eine planrelevante Einstellung geändert wird – Datum, Startzeit, Stationen, Namen –, erscheint ein Hinweis, die Vorschau tritt zurück und alle drei Export-Schaltflächen werden deaktiviert, bis neu generiert wurde. Pausenzeiten und die Leerplatz-Anzeige wirken weiterhin sofort und lösen die Sperre nicht aus.
- **Steuerzeichen werden entfernt.** Aus Word oder Excel kopierte Namen können unsichtbare Zeichen enthalten, die in XML nicht erlaubt sind und die erzeugte .docx unlesbar machen. Sie werden beim Einlesen herausgefiltert.
- **Zahlenfelder werden zurechtgerückt statt still ersetzt.** Wer 0 Minuten oder 100 Stationen eingibt, sieht den korrigierten Wert im Feld. Leere Pflichtfelder und fehlende Datumsangaben verhindern das Generieren mit einem konkreten Hinweis.
- **Sammelwarnung vor dem Generieren.** Doppelte Namen, Tage über zehn Stunden oder über Mitternacht hinaus und eine reduzierte Tageszahl werden in einer einzigen Rückfrage aufgeführt.


## Die drei Exporte

| Export | Format | Für wen |
|---|---|---|
| **Rotationsplan** | Querformat A4 | Koordination – Gesamtübersicht aller Gruppen |
| **Prüfer-Listen** | Hochformat A4, eine Seite pro Station | Prüfer – wer kommt wann, Leerlauf-Zeiten sichtbar |
| **Stationsschilder** | Querformat A4 | Aushang – Stationsnummer + Hinweis „Bitte Ruhe" |

Bei mehreren Prüfungstagen liefern Rotationsplan und Prüfer-Listen weiterhin **je eine Datei**, die alle Tage enthält – mit Seitenumbruch zwischen den Tagen. Die Stationsschilder tragen nur Nummern und Hinweistexte und sind an allen Tagen identisch; sie werden deshalb nur einmal erzeugt.

### Rotationsplan
Jede Gruppe erhält eine eigene Tabelle mit Kopfzeile (Zeitfenster), Gruppenheader und Schülerzeilen. Zwischen den Gruppen erscheinen die Pausenzeiten kursiv und in Grau. Bei mehreren Tagen beginnt jeder Tag auf einer neuen Seite, die Überschrift nennt „Tag 1 von 2". Die Fußzeile trägt Druckdatum und Seitenzahl – wie in den Prüfer-Listen.

<img src="docs/screenshot-word-rotationsplan.png" alt="Word-Export Rotationsplan" width="560">

*Word-Export: Rotationsplan im Querformat mit Gruppenübersicht und Zeitfenstern (Screenshot vom Stand vor der Mehrtages-Erweiterung)*

### Prüfer-Listen
Pro Station eine Seite. Ist für eine Station eine Bezeichnung hinterlegt, lautet die Überschrift „Station 3: Blutdruckmessung"; ohne Bezeichnung bleibt es bei „Station 3". Listet alle Prüfungszeiträume chronologisch mit Schülername, Gruppe und Uhrzeit. Leerlauf-Slots und Pausenzeiten zwischen Gruppen werden separat ausgewiesen. Bei mehreren Tagen sind die Seiten nach Tag gruppiert – erst alle Stationen von Tag 1, dann alle von Tag 2 –, sodass man Prüfenden die Seiten ihres Tages geschlossen aushändigen kann.

<img src="docs/screenshot-word-prueferlisten.jpg" alt="Word-Export Prüfer-Listen" width="560">

*Word-Export: Prüfer-Liste pro Station mit chronologischem Ablauf und Leerlauf-Anzeige (Screenshot vom Stand vor der Mehrtages-Erweiterung)*

### Stationsschilder
Je ein Schild pro Station (mit Hinweis „Eintreten erst nach Signalton") plus Zusatzschilder: „Prüfung – Bitte Ruhe", „Pausenraum – Prüfer/innen" und „Aufenthalt – Auszubildende".


## Rotationslogik

Die Rotation folgt einem **Latin-Square-Prinzip**: Schülerin `r` ist in Zeitfenster `s` an Station `(r + s) mod n`. Damit durchläuft jede Person jede Station genau einmal, und keine Station ist doppelt belegt.

Bei aktivierter gleichmäßiger Verteilung werden die Gruppen so aufgeteilt, dass die Differenz zwischen größter und kleinster Gruppe minimal ist (maximal 1 Schüler Unterschied).

Ist eine Gruppe kleiner als die Stationsanzahl, bleiben Rotationsplätze unbesetzt. Diese Leerplätze lassen sich einblenden: Jeder nicht belegte Startversatz erscheint dann als eigene Zeile mit vollständiger Stationsfolge – lesbar wie eine Schülerzeile, nur ohne Namen. So ist auf einen Blick erkennbar, welche Station wann frei ist.


## Beispiel-Namenslisten

Zwei Textdateien zum Ausprobieren, ein Name pro Zeile im Format `Nachname, Vorname`:

| Datei | Umfang | Wofür |
|---|---|---|
| [`schueler-namen.txt`](schueler-namen.txt) | 20 Namen | Einzeltag-Planung |
| [`schueler-namen-45.txt`](schueler-namen-45.txt) | 45 Namen | Aufteilung auf mehrere Tage |

> **Hinweis:** Sämtliche Namen in diesen Dateien sind frei erfunden. Ähnlichkeiten mit realen Personen sind rein zufällig und nicht beabsichtigt. Die Listen dienen ausschließlich dem Test der Planungslogik.


## Schnellstart

1. [`index.html`](index.html) herunterladen oder [online testen](https://florianloyns.github.io/osce-planer/index.html)
2. Im Browser öffnen – funktioniert lokal ohne Server
3. Einstellungen vornehmen, Anzahl der Prüfungstage wählen, Schülernamen eintragen – Stationsbezeichnungen bei Bedarf im Aufklapper ergänzen
4. Verteilungsvorschau prüfen, dann Plan generieren
5. Pausenzeiten bei Bedarf je Tag anpassen, dann exportieren


## Technisches

Eine einzelne HTML-Datei – kein Build, kein Framework, kein Server, keine externen Abhängigkeiten. Läuft vollständig im Browser, auch offline.

- Keine Datenübertragung, kein Tracking (DSGVO-konform)
- Word-Export als natives OOXML (.docx) – keine externe Bibliothek
- ZIP/OOXML vollständig in purem JavaScript implementiert (CRC32, stored compression)
- Kompatibel mit Microsoft Word, LibreOffice und Google Docs
- Responsive Layout (Desktop + Mobilgeräte) mit Druckstylesheet – beim Browserdruck werden alle Prüfungstage ausgegeben, nicht nur der sichtbare

**Weg vom handgeschriebenen Rotationsplan, hin zur automatisierten OSCE-Planung.**

---

## Impressum

Verantwortlich: Florian Loyns. Pflichtangaben nach § 5 DDG und Kontakt: [Impressum](https://florianloyns.com/Impressum/)

## Lizenz

[MIT](LICENSE) für den Quelltext · [CC BY-SA 4.0](LICENSE-CONTENT.md) für die didaktischen Inhalte (Fälle, Fragen, Texte, Grafiken).

Nutzen, anpassen und weitergeben ist ausdrücklich erwünscht — auch im kommerziellen Kontext. Bei den Inhalten gilt: Namensnennung und Weitergabe bearbeiteter Fassungen unter denselben Bedingungen.
