# Gegenprüfung Swarm (ABCD)

Dieses eigenständige Antigravity-Plugin startet **vier unabhängige, rein lesende Prüfer gleichzeitig** auf dem Antigravity-Swarm-Board. Jeder Prüfer hat eine eigene Rolle, eigene Schwerpunkte und läuft auf einer klar zugewiesenen Modellstufe.

## Wann lohnt sich dieses Plugin?

- Besonders stark als gründlicher **4er-Prüfstand** für Webentwicklung, Website-Projekte, Web-Pläne und Online-Redaktion (bei Themen ohne Web-Bezug blendet Spur C den SEO-Teil sauber aus).
- **Gegenseitiges Arbeiten, Nebenbefunde & Nebenplan:** Gib beim Start gern eigene Schwerpunkte mit (z. B. Logik, Sinn, Zielerfüllung, SEO oder Schwächen). Nebenbefunde werden in jeder Prüfung verpflichtend ausgegeben (sauber getrennt vom Haupturteil); passen sie nicht direkt zum aktuellen Thema, werden sie für später genannt und vom Koordinator direkt in eine eigene Nebenplan-Datei geschrieben.
- **Hinweis zum Verbrauch:** Vier parallele Prüfer auf großen Modellen verbrauchen spürbar mehr Kontingent und Zeit als eine einfache 2er-Prüfung. Für schnelle Alltagschecks zu beliebigen Themen empfiehlt sich weiterhin ein schlanker 2-Spuren-Prüfer.

## So startest du die Prüfung

- **Als Slash-Befehl im Chat:** Schreibe `/gegenpruefung-swarm` und nenne die Dateien, den Plan, den Artikel oder die Änderung, die geprüft werden soll.
- **Als Custom Agent (besonders unabhängig):** Öffne einen neuen Chat und wähle im Agent-Menü direkt `gegenpruefung-swarm` aus.
- **Verwalten / An- und Ausschalten:** Über die Plugin-Seite [Gegenprüfung Swarm (ABCD)](customization://gegenpruefung-swarm) (Link funktioniert direkt in Google Antigravity, nicht im Webbrowser auf GitHub).

## Die 4 unabhängigen Spuren (A, B, C, D)

Vor dem Start liefert der Koordinator in **Schritt 0** eine echte Aufrufer- und Betroffenheitsliste (bei Code, CSS, Templates oder Configs) samt deterministischen Vor-Checks und gibt die vollständige Erklärung der **4-Stufen-Befundskala** in jedes Briefing (`Blocker` und `Mangel` führen zu `ABGELEHNT`, fehlende Pflichtbelege zu `OFFEN`; reine `Hinweise` und sauber benannte `Prüfgrenzen / nicht im Material` blockieren `ABGENOMMEN` nicht). Spur B und C geben einen eigenen Abschnitt **Gegenfragen** aus; bei kleinen Einzelschnipseln bündelt Spur C fehlende Gesamt-Umgebungsdaten in einer Sammelzeile. Im Bericht stehen immer die genutzten Modelle samt Modellfamilie (gemischte Familien vs. gleicher Familien-Hinweis). Nachprüfungen laufen gezielt als **Delta-Runde** über geänderte Stellen und direkte Schnittstellen.

1. **Spur A — Belege & Originaltreue (`gemini-4-neon-medium`):** Prüft Fakten, Zahlen, Pfade, Zitate, Regeln und Scheintests Stück für Stück gegen Auftrag und Originaldateien.
2. **Spur B — Code, Technik, Logik & Risiken (`gemini-4-carbon-high`):** Stellt unabhängige Fragen zu Code, Randfällen, Fehlerpfaden, Sicherheit, Datenintegrität sowie Auswirkungen auf andere Dateien/Bereiche und beantwortet jede Frage mit konkreter Fundstelle.
3. **Spur C — SEO, Search Console, Usability & KI-Sichtbarkeit (`gemini-4-hydrogen-xhigh`):** Prüft Verständlichkeit, Nutzerwirkung, Suchmaschinen-Struktur, doppelte Inhalte (Duplicate Content / Themen-Kannibalisierung) sowie KI-Lesbarkeit und Verlinkungs-Anreize (damit KI-Systeme auf die Quelle verlinken statt nur Daten abzugreifen). Bei rein lokalen Skripten ohne Website-Bezug konzentriert sich Spur C auf Nutzersicht und Alternativen.
4. **Spur D — Reine Fragen & Gegenfragen ohne Antworten (`gemini-4-carbon-high`):** Beantwortet nichts selbst, sondern liefert mindestens 3 (bei großen Vorhaben 5) scharfe offene Fragen plus mindestens 2 grundlegende Gegenfragen, die den Inhalt und seine Grundannahmen in Frage stellen. Der Koordinator prüft diese Fragen anschließend selbst am Original.

## Schutzgrenzen

- Alle vier Prüfer arbeiten rein lesend und ändern keine Dateien.
- Geheimnisse (`.env`-Dateien, SSH-Schlüssel, Tokens, Passwörter) werden niemals ausgelesen oder ausgegeben.
- Das Plugin ist vollständig eigenständig und benötigt keine weiteren Plugins.
