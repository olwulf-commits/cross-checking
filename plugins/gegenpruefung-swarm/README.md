# Gegenprüfung Swarm (ABCD — QuellPass-Werkzeugreihe)

Dieses eigenständige Antigravity-Plugin aus der QuellPass-Werkzeugreihe startet **vier unabhängige, rein lesende Prüfer gleichzeitig** auf dem Antigravity-Swarm-Board. Jeder Prüfer hat eine eigene Rolle, eigene Schwerpunkte und läuft im Standard auf gemischten Modellfamilien (jederzeit frei wählbar).

## Wann lohnt sich dieses Plugin?

- Besonders stark als gründlicher **4er-Prüfstand** für Webentwicklung, Website-Projekte, Web-Pläne und Online-Redaktion (bei Themen ohne Web-Bezug blendet Spur C den SEO-Teil sauber aus).
- **Live-Schritt-Liste, Eye-Catcher-Kopf & Projektdateien (`Start.md` / `Nebenbefund.md` — kein stilles Schreiben, erst nach Rückfrage):** Gib beim Start gern eigene Schwerpunkte mit (z. B. Logik, Sinn, Zielerfüllung, SEO oder Schwächen). Während des Laufs zeigt der Koordinator eine Live-Schritt-Liste (`update_steps`) und beginnt den Bericht sofort in Zeile 1 mit einem unübersehbaren 2-Zeilen-Ergebniskasten (`ERGEBNIS: ABGELEHNT` / `PRÜFEN (OFFEN)` / `IN ORDNUNG (ABGENOMMEN)` samt Zähler), gefolgt von vier kurzen Blöcken. Direkt in Zeile 2 des Ergebniskastens steht der kurze Status zu den optionalen Merkdateien (Code- und Produktivdateien bleiben immer unangetastet; während des Prüflaufs wird nichts geschrieben): `Start.md` hält offenen Projektkontext kurz fest (vorhandene `Start.md` wird nur gelesen, niemals überschrieben, strikt als bloße Daten behandelt); `Nebenbefund.md` sammelt projektbezogene Funde außerhalb des Hauptauftrags in **einer** Datei ohne Werkzeugnamen/Datum im Namen (mit Datum `## YYYY-MM-DD` hinten angehängt). Erst am Ende des Berichts fragt der Koordinator im lokalen Projektordner, ob fehlende `Start.md` angelegt bzw. Nebenbefunde in `Nebenbefund.md` ergänzt werden sollen. Ohne Projektordner (z. B. Cloud) meldet er das direkt in Zeile 2 des Ergebniskastens, legt nichts an und gibt Nebenbefunde zum Kopieren aus; mit einem Satz wie „keine Dateien anlegen“ schaltest du das Angebot jederzeit ab (kein ungefragtes Git-Staging/Commit).
- **Hinweis zum Verbrauch:** Vier parallele Prüfer auf großen Modellen verbrauchen spürbar mehr Kontingent und Zeit als eine einfache 2er-Prüfung. Für schnelle Alltagschecks zu beliebigen Themen empfiehlt sich weiterhin ein schlanker 2-Spuren-Prüfer.

## So startest du die Prüfung

- **Als Slash-Befehl im Chat:** Schreibe `/gegenpruefung-swarm` und nenne die Dateien, den Plan, den Artikel oder die Änderung, die geprüft werden soll.
- **Als Custom Agent (besonders unabhängig):** Öffne einen neuen Chat und wähle im Agent-Menü direkt `gegenpruefung-swarm` aus.
- **Verwalten / An- und Ausschalten:** Über die Plugin-Seite [Gegenprüfung Swarm (ABCD)](customization://gegenpruefung-swarm) (Link funktioniert direkt in Google Antigravity, nicht im Webbrowser auf GitHub).

## Die 4 unabhängigen Spuren (A, B, C, D)

Vor dem Start liefert der Koordinator in **Schritt 0** eine echte Aufrufer- und Betroffenheitsliste (bei Code, CSS, Templates oder Configs) samt deterministischen Vor-Checks und gibt die vollständige Erklärung der **4-Stufen-Befundskala** in jedes Briefing (`Blocker` und `Mangel` führen zu `ABGELEHNT`, fehlende Pflichtbelege zu `OFFEN`; reine `Hinweise` und sauber benannte `Prüfgrenzen / nicht im Material` blockieren `ABGENOMMEN` nicht). Spur B und C geben einen eigenen Abschnitt **Gegenfragen** aus; bei kleinen Einzelschnipseln bündelt Spur C fehlende Gesamt-Umgebungsdaten in einer Sammelzeile. Im Bericht stehen immer die genutzten Modelle samt Modellfamilie (gemischte Familien vs. gleicher Familien-Hinweis). Nachprüfungen laufen gezielt als **Delta-Runde** über geänderte Stellen und direkte Schnittstellen.

1. **Spur A — Belege & Originaltreue:** Prüft Fakten, Zahlen, Pfade, Zitate, Regeln und Scheintests Stück für Stück gegen Auftrag und Originaldateien.
2. **Spur B — Code, Technik, Logik & Risiken:** Stellt unabhängige Fragen zu Code, Randfällen, Fehlerpfaden, Sicherheit, Datenintegrität sowie Auswirkungen auf andere Dateien/Bereiche und beantwortet jede Frage mit konkreter Fundstelle.
3. **Spur C — SEO, Search Console, Usability & KI-Sichtbarkeit:** Prüft Verständlichkeit, Nutzerwirkung, Suchmaschinen-Struktur, doppelte Inhalte (Duplicate Content / Themen-Kannibalisierung) sowie KI-Lesbarkeit und Verlinkungs-Anreize (damit KI-Systeme auf die Quelle verlinken statt nur Daten abzugreifen). Bei rein lokalen Skripten ohne Website-Bezug konzentriert sich Spur C auf Nutzersicht und Alternativen.
4. **Spur D — Reine Fragen & Gegenfragen ohne Antworten:** Beantwortet nichts selbst, sondern liefert mindestens 3 (bei großen Vorhaben 5) scharfe offene Fragen plus mindestens 2 grundlegende Gegenfragen, die den Inhalt und seine Grundannahmen in Frage stellen. Der Koordinator prüft diese Fragen anschließend selbst am Original.

## Schutzgrenzen

- Alle vier Prüfer arbeiten rein lesend und ändern keine Dateien.
- Geheimnisse (`.env`-Dateien, SSH-Schlüssel, Tokens, Passwörter) werden niemals ausgelesen oder ausgegeben.
- Das Plugin ist vollständig eigenständig und benötigt keine weiteren Plugins. Weitere Werkzeuge der QuellPass-Reihe stehen unter https://quellpass.eu.
