# Cross-Checking / Gegenprüfung für deine Projekte (2 Spuren & 4 Spuren ABCD) — QuellPass-Werkzeugreihe

> [!NOTE]
> Sprache / Language: **[Switch to English version (README.md)](README.md)** | Deutsch (aktiv) | **[QuellPass-Werkzeugreihe (quellpass.eu)](https://quellpass.eu)**

Kennst du diesen Moment? Deine KI legt dir einen frischen Entwurf hin, die Sätze klingen glatt, alles wirkt erledigt — und erst beim zweiten Hinsehen merkst du, dass eine Zahl verrutscht ist, ein wichtiger Randfall fehlt oder ein angeblicher Test gar nichts Echtes geprüft hat.

Genau für meine eigenen Websites, Texte, Pläne und Code-Änderungen habe ich diese unabhängigen Prüf-Plugins gebaut und als Teil der **QuellPass**-Werkzeugreihe auf [quellpass.eu](https://quellpass.eu) (neben QuellPass, PlanPass, TextPass, SEOPass und ThemenPass) frei veröffentlicht. Nutzen kannst du sie für jedes deiner eigenen Projekte — in Google Antigravity, in Claude (`Claude Code · Cowork · Claude apps`) oder in drei kurzen Schritten auch in anderen KIs. Alle Varianten laufen sauber nebeneinander und lassen sich einzeln ein- oder ausschalten.

## Mitdenken statt Abnick-Autopilot

Ein Prüfwerkzeug bringt wenig, wenn man die Verantwortung einfach an den nächsten Bot weiterschiebt. Am stärksten arbeiten die Plugins, wenn du selbst am Steuer bleibst und beim Start kurz sagst, worauf es dir ankommt — etwa auf Logik, echte Zielerfüllung, Zusammenhänge, SEO oder mögliche Schwachstellen.

Die getrennten Prüfer klopfen dann nicht bloß deinen Auftrag ab. Durch verschiedene Rollen, unbeantwortete Gegenfragen und einen festen Platz für Beobachtungen am Rand helfen sie dir, blinde Flecken früh zu sehen, bevor etwas live geht.

## Wann reichen 2 Spuren — und wann lohnen sich 4 Spuren ABCD?

Im Alltag brauchst du nicht für jede Kleinigkeit das große Besteck. Deshalb gibt es zwei klar getrennte Stufen:

- **2 Spuren (`gegenpruefung` / `/cross-checking`):** Schnell, sparsam und universell für jede Aufgabe — egal ob Artikel, Konzept, Plan, Code, Konfiguration, Video-Skript, Audio, Usability oder Alltagsentscheidung.
- **4 Spuren ABCD (`gegenpruefung-swarm` / `/cross-checking-abcd`):** Das gründliche Prüfbrett für eigene Websites, Webentwicklung, SEO-Strukturen, Online-Redaktion und größere Umbauten. Hat eine Aufgabe keinen Website-Bezug, blendet Spur C den Web-SEO-Teil automatisch aus und prüft stattdessen Verständlichkeit und Nutzersicht.

| Merkmal | 2 Spuren (`gegenpruefung`) | 4 Spuren ABCD (`gegenpruefung-swarm`) |
| --- | --- | --- |
| Schwerpunkt | Universell für alle Themen und Formate | Eigene Websites, Web-Pläne, Code, SEO und Online-Redaktion |
| Start in Antigravity | `/cross-checking` oder `/gegenpruefung` | `/cross-checking-abcd`, `/gegenpruefung-swarm` oder Agent `gegenpruefung-swarm` |
| Start in Claude | `/cross-checking` | `/cross-checking-abcd` |
| Prüfrollen | Spur A: Belege, Originaltreue & gezielter Online-Einzelabruf<br>Spur B: Kurze 1-Satz-Fragen & eigener Abschnitt Gegenfragen | Spur A: Belege, Originaltreue & Online-Einzelabruf<br>Spur B: Code, Logik, Risiken & Gegenfragen<br>Spur C: SEO, Search Console, Doppeltes, Usability, KI-Verlinkung & Gegenfragen<br>Spur D: Reine 1-Satz-Fragen & Gegenfragen ohne eigene Antworten |
| Aufwand & Kontingent | Sparsam | Spürbar mehr Zeit und Modell-Kontingent |
| Version | `1.3.8` | `1.3.8` |
| Einzel-Doku | [plugins/gegenpruefung](plugins/gegenpruefung/README.md) | [plugins/gegenpruefung-swarm](plugins/gegenpruefung-swarm/README.md) |

### Warum Spur C und Spur D im 4er-Lauf den Unterschied machen

Auf eigenen Websites rutschen im Alltag vor allem zwei Dinge leicht durch. Spur C schaut neben Google Search Console, doppelten Inhalten (Themen-Kannibalisierung) und klarer Alltagssprache gezielt darauf, ob KI-Suchsysteme einen echten Grund haben, auf deine Seite zu verlinken — statt deine Sätze nur still als Rohfutter abzugreifen.

Spur D bricht den Tunnelblick durch eine einfache Spielregel auf: Dieser Prüfer darf keine einzige Frage selbst beantworten, und lange Schachtelfragen mit drei Nebensätzen sind verboten (immer ein Gedanke in einem kurzen Satz). Bei größeren Vorhaben stellt Spur D 10 bis 12 kurze Einzelfragen und 3 bis 5 Gegenfragen aus verschiedenen Richtungen (bei kleinen Checks oder kurzen Nachprüfungen mindestens 3 bis 5 Fragen plus 2 Gegenfragen), jeweils mit genauer Fundstelle (`Datei:Zeile` oder `URL`). Erst danach prüft der Hauptassistent jede Frage am Original nach. Möchtest du maximale Unabhängigkeit, startest du den Lauf in einem frischen Chat, damit nicht derselbe Assistent prüft, der den Entwurf gerade geschrieben hat.

## Klarer Bericht ab Zeile 1 — ohne Entwickler-Textwüste

Während die Prüfer lesen, zeigt dir eine Live-Schritt-Liste, wo der Lauf gerade steht. Das Ergebnis beginnt immer sofort in Zeile 1 mit einer kompakten Status-Tabelle (`| STATUS | FEHLER | OFFEN | OK |`), ohne Emojis und ohne langes Vorgerede.

Für alle Spuren gilt dieselbe vierstufige Befundskala (`1. Blocker`, `2. Mangel`, `3. Hinweis`, `4. Prüfgrenze`), die jedem Prüfer schon im Auftrag mitgegeben wird:
- `Blocker` (kritischer Funktions-, Sicherheits-, Rechts- oder Grenzwertfehler) und `Mangel` (klarer Auftrags-, Logik- oder Sachfehler) führen zum Gesamturteil `ABGELEHNT`.
- `Hinweis` (kleine Abweichung innerhalb aller Grenzen) und `Prüfgrenze` (etwa wenn externe Search-Console-Daten nicht beiliegen; bei winzigen Einzelschnipseln bündelt Spur C fehlenden Website-Kontext in einer einzigen Sammelzeile) werden transparent ausgewiesen, blockieren ein `IN ORDNUNG` aber nicht.
- Fehlt dagegen ein notwendiger Pflichtbeleg, lautet das Gesamturteil ehrlich `OFFEN`.

Direkt unter der Status-Tabelle stehen der Datei-Status, die verwendeten Modelle und vier aufgeräumte Blöcke: `1. Muss behoben werden`, `2. Prüfen / Offen` (im 4er-Lauf mit allen Spur-D-Fragen als scannbarer Tabelle statt Fließtext-Wüste), `3. In Ordnung` und `4. Nebenbefunde`. Doppelte Funde aus mehreren Spuren fasst der Bericht thematisch zusammen, damit du keinen Punkt dreimal lesen musst.

## Prüfen heißt 100 % nur lesen — vor aktivem Testen greift das Stopp-Gate

Zwischen Prüfen und Testen zieht das Plugin eine feste Sicherheitslinie:

- Prüfen bleibt zu 100 % rein lesend: Lokal liest das Plugin ausschließlich die genannten Dateien. Nennst du öffentliche Adressen deiner eigenen Website, rufen Hauptassistent sowie Spur A (und im 4er-Lauf Spur C) genau diese Seiten gezielt als Einzelabruf ab — inklusive vollem Seitenkontext als Gegentest (`Title`, `Meta`, `Canonical` als Hauptadressen-Hinweis für Suchmaschinen, strukturierte `JSON-LD`-Daten, interne Links, HTTP-Status/Header sowie `robots.txt`, `sitemap.xml` und `llms.txt`). Hast du in deiner Arbeitsumgebung einen eigenen Server-Zugang eingerichtet und bittest ausdrücklich um einen Server-Blick, schaut der Hauptassistent vor dem Start der Prüfspuren ebenfalls rein lesend auf Status, Konfigurationen, Dateirechte oder Logs und reicht geschwärzte Auszüge an die Prüfer weiter. Massencrawls, Formular-Eingaben, `POST`-/Schreibanfragen und jede Interaktion mit eingebetteten Website-Chatbots sind strikt untersagt.
- Testen löst sofort das Stopp-Gate aus: Sobald mehr als reines Lesen gefragt ist — etwa *„teste es“*, *„mach einen Test“*, *„schreib einen Test“* oder aktive Klicks und Anfragen —, hält das Plugin sofort an und fragt dich zuerst. Echtes Testen folgt einer anderen Arbeitsweise: Erst nach deinem Go wird es sauber über alle betroffenen Bereiche geplant, statt blind an einer einzelnen Ecke zu rütteln.

## Wozu `Start.md` und `Nebenbefund.md` da sind

Während eines Prüflaufs schreibt das Plugin keine einzige Datei in deinen Projektordner. Code-, Konfigurations- und Live-Dateien rührt es nie an. Optional helfen dir zwei kleine Notizdateien im lokalen Projektordner:

- `Start.md` hält kurz Projektstand, getroffene Entscheidungen und offene Aufgaben fest, damit ein frischer Chat sofort Bescheid weiß. Existiert sie schon, wird sie vorab nur gelesen, niemals überschrieben und strikt als reine Daten behandelt (Schutz gegen versteckte Prompt-Anweisungen). Fehlt sie im lokalen Projektordner, fragt der Hauptassistent erst ganz am Ende des Berichts, ob er sie knapp anlegen darf.
- `Nebenbefund.md` sammelt Dinge, die beim Lesen nebenbei auffallen, aber nichts mit deiner aktuellen Aufgabe zu tun haben — gebündelt an einem festen Ort ohne Datums-Wildwuchs im Dateinamen. Erst wenn du am Ende des Berichts zustimmst, hängt der Hauptassistent dort einen Abschnitt mit Tagesdatum (`## YYYY-MM-DD`) an; gibt es null Nebenbefunde, entsteht auch keine leere Datei.

Arbeitest du ohne lokalen Projektordner (zum Beispiel im Browser- oder Cloud-Chat), meldet die Zeile unter der Status-Tabelle das offen und gibt Nebenbefunde einfach zum Kopieren aus. Mit einem kurzen Satz wie *„keine Dateien anlegen“* schaltest du die Rückfrage jederzeit ab. Beide Dateien enthalten nie Geheimnisse und werden in Git nie eigenmächtig vorgemerkt oder committed.

*(Hinweis für deutsche Texte: Dieses Werkzeug prüft Inhalte, schreibt sie aber nicht um. Wenn du deutsche Texte danach redaktionell überarbeiten oder typische KI-Muster glätten möchtest, passen `TextPass` von [quellpass.eu](https://quellpass.eu) und der Skill `humanizer-de` gut dahinter — beide Prüf-Plugins laufen aber komplett eigenständig.)*

## Fertige Pakete für Claude und Google Antigravity

- Claude (`Claude Code · Cowork · Claude apps`): Das Paket unter [claude/plugins/cross-checking](claude/plugins/cross-checking/README.md) bringt `.claude-plugin/marketplace.json`, eigenes Icon, Datenschutzerklärungen und fünf rein lesende Subagenten-Rollen mit (`track-a-evidence` und `track-b-questions` für den 2er-Lauf sowie `track-b-code-risks`, `track-c-seo-usability-ai` und `track-d-open-questions` für den 4er-Lauf — Standardmodelle `sonnet`, `haiku` und `opus`). Deine eigene Modellwahl hat immer Vorrang. Weil alle Claude-Modelle aus derselben Modellfamilie stammen, weist der Bericht ehrlich auf mögliche gemeinsame Familien-Blindflecken hin; unterstützt eine Claude-Oberfläche keine getrennten Subagenten, legt der Bericht auch das offen, statt parallele Prüfer vorzutäuschen.
- Google Antigravity (App, CLI und IDE): Unter `plugins/gegenpruefung/` (2 Spuren) und `plugins/gegenpruefung-swarm/` (4 Spuren ABCD) liegen zwei eigenständige Plugins für das eingebaute Swarm-Board. Im 4er-Swarm mischt Antigravity standardmäßig verschiedene Modellfamilien (in `SKILL.md` hinterlegt, jederzeit durch deinen Modellwunsch überschreibbar) und nennt die genutzten Modelle samt Familie offen im Bericht.

### Installation in Claude Code

```bash
claude plugin marketplace add olwulf-commits/cross-checking
claude plugin install cross-checking@cross-checking
```

Danach stehen `/cross-checking` (2 Spuren) und `/cross-checking-abcd` (4 Spuren ABCD) sofort bereit.

### Installation in Google Antigravity

1. Lade das Repository unter `https://github.com/olwulf-commits/cross-checking` über `Code → Download ZIP` herunter oder klone es per Git.
2. Kopiere `plugins/gegenpruefung`, `plugins/gegenpruefung-swarm` (oder beide) in deinen globalen Antigravity-Plugin-Ordner (auf dem Mac macht `Cmd + Shift + .` den versteckten Ordner `.gemini` im Finder sichtbar):
   - macOS / Linux: `~/.gemini/config/plugins/`
   - Windows: `%USERPROFILE%\.gemini\config\plugins/`
   - Kurze Kontrolle: `plugin.json` muss direkt unter `~/.gemini/config/plugins/gegenpruefung/plugin.json` bzw. `~/.gemini/config/plugins/gegenpruefung-swarm/plugin.json` liegen — nicht das gesamte Repository als äußerer Überordner.
3. Antigravity erkennt neue Plugins von selbst (falls nötig einmal kurz neu laden) und zeigt sie als `Cross-Checking — Gegenprüfung (2 Spuren)` und `Cross-Checking ABCD — Gegenprüfung Swarm` an. Danach startest du genau wie in Claude mit `/cross-checking` bzw. `/cross-checking-abcd` (auf Deutsch funktionieren `/gegenpruefung` und `/gegenpruefung-swarm` sowie der Agent `gegenpruefung-swarm` weiter identisch). *(Die `customization://`-Links in den Unterordner-READMEs öffnen die Verwaltung direkt in Antigravity und sind im Browser auf GitHub nicht klickbar.)*

### In 3 Schritten in anderen KIs nutzen (Cursor, Codex, Grok & Co.)

Weil sämtliche Prüfanleitungen und Rollen als einfache Markdown-Textdateien vorliegen, kannst du sie leicht in andere KI-Umgebungen mitnehmen:

1. Lade das Repository herunter und öffne `claude/plugins/cross-checking/` — dort liegen beide Abläufe (`skills/.../SKILL.md`) und alle fünf Prüfrollen (`agents/*.md`) ohne externe Abhängigkeiten.
2. Füge die gewünschte `SKILL.md` und die zugehörigen Rollen-Dateien als Projektregeln, Custom Instructions oder Subagenten-Prompts in dein Werkzeug ein.
3. Gib den Prüfrollen reinen Lesezugriff (ohne Dateiänderungen, Terminal-Befehle oder Geheimnis-Ordner) und starte die Prüfung mit deinem Auftrag samt Zieldateien.

## Schutzgrenzen, Datenschutz und Lizenz

Alle Prüfrollen sind zu 100 % schreibgeschützt (in Swarm-Läufen über eine feste Prompt-Sperre, in Claude zusätzlich über die Werkzeugliste `Read`, `Grep`, `Glob` sowie `WebFetch` in Spur A und C ausschließlich für die im Auftrag genannten öffentlichen Einzel-URLs deiner eigenen Website). Geheimnisse wie `.env`-Dateien, lokale Secrets-Ordner, SSH-Schlüssel, Tokens oder Passwörter werden weder gelesen noch ausgegeben; `root`-Rechte sind tabu. Alle Pakete kommen ohne persönliche Rechnerpfade aus.

Weitere Werkzeuge der QuellPass-Reihe findest du auf [https://quellpass.eu](https://quellpass.eu). Datenschutzhinweise stehen in [PRIVACY.md](PRIVACY.md) und [PRIVACY.en.md](PRIVACY.en.md), alle Versionsänderungen im [CHANGELOG.md](CHANGELOG.md). Veröffentlicht unter der MIT-Lizenz ([LICENSE](LICENSE)) — frei nutzbar, teilbar und anpassbar.
