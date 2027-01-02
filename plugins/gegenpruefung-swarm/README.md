# Cross-Checking ABCD — Gegenprüfung Swarm (Version 1.3.8 — QuellPass-Werkzeugreihe)

Dieses eigenständige Antigravity-Plugin aus der QuellPass-Werkzeugreihe startet **vier unabhängige, rein lesende Prüfer gleichzeitig** auf dem Antigravity-Swarm-Board. Es ist für die gründliche Prüfung **eigener Projekte, Websites, Web-Pläne, Texte und Code-Änderungen** gebaut (jeder kann es auf seinen eigenen Projekten einsetzen). Jeder Prüfer hat eine eigene Rolle, eigene Schwerpunkte und läuft im Standard auf gemischten Modellfamilien (jederzeit frei wählbar).

## Wann lohnt sich dieses Plugin?

- Besonders stark als gründlicher **4er-Prüfstand** für eigene Webentwicklung, Website-Projekte, SEO-Strukturen, Web-Pläne und Online-Redaktion (bei Themen ohne Web-Bezug blendet Spur C den SEO-Teil sauber aus).
- **Online & Server rein lesend + hartes Stopp-Gate gegen „Testen“:**
  - **Prüfen = 100 % rein lesend:** Betrifft der Auftrag eigene Live-Websites oder konkret genannte öffentliche URLs, dürfen Koordinator (Schritt 0) sowie Spur A und Spur C genau diese Adressen gezielt rein lesend abrufen — samt vollem Seitenkontext als Gegentest (HTML/Text, Title/Meta/Canonical/JSON-LD, interne Links, HTTP-Status & Header, `robots.txt`, `sitemap.xml`, `llms.txt`). Bei ausdrücklich genanntem, eingerichtetem eigenem Server-Zugang darf der Koordinator in Schritt 0 auch rein lesend auf den Server schauen (Status, Konfigurationen, Dateien, Logs). Streng begrenzt auf Einzelabrufe: kein Massencrawl, keine Formulare absenden, keine POST-/Schreibaktionen, absolutes Verbot jeder Interaktion mit eingebetteten Website-KIs/Chatbots.
  - **Testen = sofortiges Stopp-Gate:** Sobald mehr als reines Lesen verlangt wird („teste es“, „mach/schreib einen Test“, aktive Eingaben oder Requests), stoppt der Prüfstand sofort und fragt ausdrücklich nach. Echtes Testen ist eine andere Herangehensweise und wird nach Freigabe nicht halbherzig nur für einen einzelnen Teilbereich, sondern abgestimmt über **alle** betroffenen Bereiche hinweg geplant.
- **Live-Schritt-Liste, kompakte Status-Tabelle & gestraffter Bericht:** Während des Laufs zeigt der Koordinator eine Live-Schritt-Liste (`update_steps`) und beginnt den Bericht sofort in Zeile 1 mit einer kompakten Status-Tabelle (`| STATUS | FEHLER | OFFEN | OK |`), gefolgt von der Projektdatei-Zeile, der Modell-/Familien-Zeile und vier knappen, thematisch zusammengefassten Blöcken ohne Textwüste. Alle kurzen Spur-D-Fragen und -Gegenfragen werden in Block 2 als sofort scannbare Tabelle beantwortet; doppelte Hinweise aus Spur A, B und C werden gebündelt und erscheinen nur einmal in Alltagssprache.
- **Projektdateien (`Start.md` / `Nebenbefund.md` — kein stilles Schreiben, erst nach Rückfrage):** Während des Prüflaufs wird nichts in den Projektordner geschrieben; Code- und Produktivdateien bleiben immer unangetastet. Eine vorhandene `Start.md` wird nur gelesen (strikt als Daten behandelt, niemals überschrieben); fehlende `Start.md` oder neue Datums-Einträge (`## YYYY-MM-DD`) in `Nebenbefund.md` werden erst nach ausdrücklicher Rückfrage am Ende des Berichts geschrieben (mit einem Satz abschaltbar; ohne Projektordner/Cloud nur zum Kopieren; kein ungefragtes Git-Staging/Commit).
- **Hinweis zum Verbrauch:** Vier parallele Prüfer auf großen Modellen verbrauchen spürbar mehr Kontingent und Zeit als eine einfache 2er-Prüfung. Für schnelle Alltagschecks empfiehlt sich weiterhin das 2-Spuren-Plugin `gegenpruefung`.

## So startest du die Prüfung

- **Als Slash-Befehl im Chat:** Schreibe `/cross-checking-abcd` (oder `/gegenpruefung-swarm`) und nenne die Dateien, eigenen Live-URLs, den Plan, den Artikel oder die Änderung, die geprüft werden soll.
- **Als Custom Agent (besonders unabhängig):** Öffne einen neuen Chat und wähle im Agent-Menü direkt `gegenpruefung-swarm` aus.
- **Verwalten / An- und Ausschalten:** Über die Plugin-Seite [Gegenprüfung Swarm (ABCD)](customization://gegenpruefung-swarm) (Link funktioniert direkt in Google Antigravity, nicht im Webbrowser auf GitHub).

## Die 4 unabhängigen Spuren (A, B, C, D)

Vor dem Start sammelt der Koordinator in **Schritt 0** den rein lesenden Online-/Server-Kontext (falls genannt), erstellt eine echte Aufrufer- und Betroffenheitsliste (bei Code, CSS, Templates oder Configs) samt rein lesenden Vor-Checks und gibt die vollständige Erklärung der **4-Stufen-Befundskala** in jedes Briefing (`Blocker` und `Mangel` führen zu `ABGELEHNT`, fehlende Pflichtbelege zu `OFFEN`; reine `Hinweise` und sauber benannte `Prüfgrenzen / nicht im Material` blockieren `ABGENOMMEN` nicht). Spur B und C geben einen eigenen Abschnitt **Gegenfragen** aus; bei kleinen Einzelschnipseln bündelt Spur C fehlende Gesamt-Umgebungsdaten in einer Sammelzeile. Nachprüfungen laufen gezielt als **Delta-Runde** über geänderte Stellen und direkte Schnittstellen.

1. **Spur A — Belege & Originaltreue:** Prüft Fakten, Zahlen, Pfade, Zitate, Regeln, Scheintests sowie genannte öffentliche URLs (rein lesend) Stück für Stück gegen Auftrag und Originalquellen.
2. **Spur B — Code, Technik, Logik & Risiken:** Stellt unabhängige kurze Einzelfragen zu Code, Randfällen, Fehlerpfaden, Sicherheit, Server-Status (falls im Briefing), Datenintegrität sowie Auswirkungen auf andere Dateien/Bereiche und beantwortet jede Frage mit konkreter Fundstelle.
3. **Spur C — SEO, Search Console, Usability & KI-Sichtbarkeit:** Prüft Verständlichkeit, Nutzerwirkung, Suchmaschinen-Struktur (inkl. rein lesendem Abruf des vollen Seitenkontexts bei genannten eigenen URLs), doppelte Inhalte (Duplicate Content / Themen-Kannibalisierung) sowie KI-Lesbarkeit und Verlinkungs-Anreize. Bei rein lokalen Skripten ohne Website-Bezug konzentriert sich Spur C auf Nutzersicht und Alternativen.
4. **Spur D — Echte Triangulation durch kurze Einzelfragen (ohne Antworten):** Beantwortet nichts selbst und verbietet lange Schachtelfragen (strikt 1 Gedanke in 1 kurzem Satz je Frage). Stellt bei größeren Themen gezielt **10–12 kurze Einzelfragen** und **3–5 kurze Gegenfragen** aus verschiedenen Blickwinkeln (bei kleinen/Delta-Prüfungen mind. 3–5 + 2), jeweils mit genauem Bezugspunkt (`Datei:Zeile` oder `URL`). Der Koordinator prüft jede Frage direkt am Original und liefert die Antworten in Block 2 als kompakte Tabelle.

## Schutzgrenzen

- Prüfen bleibt zu 100 % rein lesend; alle vier Prüfer ändern keine Dateien und führen keine Shell-Befehle aus.
- Online-Abrufe sind auf gezielte rein lesende Einzelabrufe genannter öffentlicher URLs begrenzt (kein Massencrawl, keine Formulare, keine Schreibaktionen, absolutes Website-Chatbot-Verbot).
- Aktives Testen löst sofort das Stopp-Gate aus und erfolgt niemals eigenmächtig.
- Geheimnisse (`.env`-Dateien, SSH-Schlüssel, Tokens, Passwörter) werden niemals ausgelesen oder ausgegeben; `root` ist tabu.
- Das Plugin ist vollständig eigenständig und benötigt keine weiteren Plugins. Weitere Werkzeuge der QuellPass-Reihe stehen unter https://quellpass.eu.
