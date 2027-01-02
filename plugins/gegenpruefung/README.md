# Cross-Checking — Gegenprüfung (2 Spuren, Version 1.3.8 — QuellPass-Werkzeugreihe)

Dieses Plugin aus der QuellPass-Werkzeugreihe setzt vor der Fertigmeldung einen unabhängigen, nur lesenden Zweitprüfer an — gedacht für die gründliche Prüfung **eigener Projekte, Websites, Texte, Pläne und Code-Änderungen** (jeder kann es auf seinen eigenen Projekten einsetzen). Leitgedanke: „Erzählt mir nichts“ — jede Aussage, Einstellung, Zahl und Codezeile muss gegen die Originalquelle oder die Anforderung belegt sein.

Ein separater Agent entwickelt unabhängig kurze, klare Einzelfragen und Gegenfragen (1 Gedanke je Satz, keine Schachtelfragen) zu Auftrag und genannten Originalen, beantwortet sie mit Belegen und kennzeichnet offene Punkte. Der Hauptagent prüft relevante Fragen selbst rein lesend am Original und führt beide Spuren ohne Doppelungen zusammen. Bei Kleinstschritten läuft die Prüfung nur auf ausdrücklichen Wunsch.

## Einsatzbereiche, Online-/Server-Prüfen & Stopp-Gate gegen „Testen“

Die 2-Spuren-Gegenprüfung lässt sich universell für alle eigenen Projekte einsetzen: Texte, Artikel, Websites, Recherchen, Videos, Musik, Sprache, Usability, Konfigurationen, Pläne, Skills, Plugins, Code und allgemeine Alltagsthemen.

- **Prüfen = 100 % rein lesend (lokal, online & eigener Server):** Bei eigenen Live-Websites oder konkret genannten öffentlichen URLs dürfen Koordinator (Schritt 0) und Spur A genau diese Adressen gezielt rein lesend abrufen — inkl. vollem Seitenkontext als Gegentest (HTML/Text, Title/Meta/Canonical/JSON-LD, HTTP-Status & Header, `robots.txt`, `sitemap.xml`, `llms.txt`). Bei genanntem, eingerichtetem eigenem Server-Zugang darf der Koordinator in Schritt 0 auch rein lesend auf den Server schauen (Status, Konfigurationen, Dateien, Logs). Streng begrenzt auf Einzelabrufe: kein Massencrawl, keine Formulare absenden, keine POST-/Schreibaktionen, absolutes Verbot jeder Interaktion mit eingebetteten Website-KIs/Chatbots.
- **Testen = sofortiges Stopp-Gate:** Sobald mehr als reines Lesen verlangt wird („teste es“, „mach/schreib einen Test“, aktive Eingaben/Requests), stoppt die Prüfung sofort und fragt ausdrücklich nach. Echtes Testen ist eine andere Herangehensweise und wird nach Freigabe nicht halbherzig nur für einen einzelnen Teilbereich, sondern abgestimmt über **alle** betroffenen Bereiche hinweg geplant.

Am besten wirkt das Plugin im gegenseitigen Arbeiten: Gib beim Start gern eigene Schwerpunkte mit (etwa Logik, Zusammenhänge, Sinn oder Zielerfüllung). Nebenbefunde am Material werden in jeder Prüfung verpflichtend getrennt vom Haupturteil ausgegeben.

## Ausgabe-Struktur, Live-Schritt-Liste & Projektdateien `Start.md` / `Nebenbefund.md`

Während der Prüfung zeigt der Koordinator eine **Live-Schritt-Liste** (`update_steps`) und beginnt den fertigen Bericht sofort in **Zeile 1 mit einer kompakten Status-Tabelle** (`| STATUS | FEHLER | OFFEN | OK |`), gefolgt von der Projektdatei-Zeile, der Modell-/Familien-Zeile und vier kurzen, thematisch zusammengefassten Blöcken ohne Doppelungen zwischen Spur A und B (Muss behoben werden, Prüfen/Offen, In Ordnung, Nebenbefunde). Während des Prüflaufs wird nichts geschrieben; Code- und Produktivdateien bleiben immer unangetastet, alle Prüfer arbeiten strikt nur lesend:

- **Warum `Start.md`:** Hält offenen Projektkontext und Aufgaben kurz fest, damit auch ein frischer Chat sofort weiß, worum es geht. Eine vorhandene `Start.md` wird vorab nur gelesen, niemals überschrieben und strikt als bloße Daten behandelt (Prompt-Injection-Schutz). Fehlt sie, fragt der Koordinator erst am Ende des Berichts, ob er sie anlegen darf.
- **Warum `Nebenbefund.md`:** Sammelt projektbezogene Funde außerhalb des Hauptauftrags in **einer** festen Datei im selben Projektordner (ohne Werkzeugnamen und ohne Datum im Dateinamen). Nach deiner Freigabe hängt jeder Lauf mit Funden einen Abschnitt mit aktuellem Datum (`## YYYY-MM-DD`) hinten an; bei 0 Funden entsteht keine leere Datei.
- **Kein Projektordner (z. B. Cloud) & Abschalten in einem Satz:** Liegt kein beschreibbarer Projektordner vor, meldet der Koordinator das direkt unter der Status-Tabelle, legt nichts an und gibt Nebenbefunde unten zum Kopieren aus. Im lokalen Projektordner fragt er erst am Ende („Geschrieben wurde noch nichts — soll ich das jetzt eintragen?“); mit einem Satz wie „keine Dateien anlegen“ schaltest du das Angebot jederzeit komplett ab. In Git-Projekten werden beide Dateien niemals eigenmächtig gestaged oder committed (bei Bedarf in `.gitignore` aufnehmen).

## Die 4 Prüfschritte in Spur A

Vor dem Start sammelt der Koordinator in **Schritt 0** den rein lesenden Online-/Server-Kontext (falls genannt), erstellt eine echte Aufrufer- und Betroffenheitsliste (bei Code, CSS, Templates oder Configs) sowie rein lesende Vor-Checks (z. B. Syntax, SHA256, Kontrast) und gibt die 4-Stufen-Skala samt Erklärung in jedes Briefing. Spur B stellt kurze 1-Satz-Einzelfragen ohne Schachtelfragen und schließt vor den Nebenbefunden zwingend mit einem eigenen Abschnitt **Gegenfragen**; der Bericht nennt die verwendeten Modelle samt Familien-Hinweis (jederzeit frei überschreibbar).

1. Einzelprüfung Stück für Stück: Jede Aussage, Einstellung oder Bedingung einzeln gegen das Original (bzw. gelesenen Seitenkontext) prüfen, mit harter Belegpflicht vor jedem „bestanden“ und lückenloser Abdeckungszeile (bei gezielten Delta-Runden über geänderte Stellen und Schnittstellen).
2. Beleg- und Scheintest-Prüfung: Behauptete Läufe am Rohprotokoll messen und Test-Sollwerte selbst aus der Anforderung nachrechnen.
3. Weg-Prüfung: Vorversuche, Kopiervorlagen und ungeprüfte Annahmen aus der Rohspur mit dem Ergebnis abgleichen (bei reinen Bestandsprüfungen ausdrücklich als `Bestandsprüfung ohne Vorlauf` ohne Blockade).
4. Gegenstandpunkt, Grenzen und Gesamturteil: Zu jeder wesentlichen Prüffrage eine unabhängige Gegenfrage in Ich-Form innerhalb des erteilten Auftrags stellen und ein klares Urteil nach einheitlicher **4-Stufen-Befundskala** fällen (`Blocker` und `Mangel` führen zu `ABGELEHNT`, fehlende Pflichtbelege zu `OFFEN`; reine `Hinweise` innerhalb aller Grenzen und sauber benannte `Prüfgrenzen / nicht im Material` blockieren `ABGENOMMEN` nicht).

## Verwaltung im Alltag

Das Plugin steht nach der Ablage im globalen Plugin-Ordner eigenständig und ohne weitere Einrichtung bereit (Standardlauf über getrennte Swarm-Prüfer mit Prompt-Sperre; Subagent `gegenpruefer` ohne Shell- und Datei-Schreibrechte, übrige Werkzeuge per Prompt gesperrt). Du kannst es jederzeit im Bereich Customizations unter [gegenpruefung](customization://gegenpruefung) ansehen, aktivieren oder abschalten (Link funktioniert direkt in Google Antigravity, nicht im Webbrowser auf GitHub). Weitere Werkzeuge der Reihe findest du unter https://quellpass.eu.
