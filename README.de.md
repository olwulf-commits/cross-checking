# Gegenprüfung-Plugins (2-Spuren & 4-Spuren ABCD-Swarm)

> [!NOTE]
> Sprache / Language: **[Switch to English version (README.md)](README.md)** | Deutsch (aktiv)

Ein KI-Entwurf liest sich oft rund, auch wenn irgendwo eine Zahl verrutscht, ein Randfall fehlt oder ein Test zu wenig prüft. Genau hier helfen diese eigenständigen Prüf-Plugins für Google Antigravity und Claude weiter. Sie sind kein Autopilot zum blinden Abnicken, sondern ein Werkzeug für echtes gegenseitiges Arbeiten zwischen Mensch und KI. Alle Varianten laufen problemlos nebeneinander und lassen sich jederzeit einzeln ein- oder ausschalten.

## Gegenseitiges Arbeiten statt Blindflug

Die Plugins entfalten ihren echten Wert, wenn du beim Thema bleibst und selbst mitdenkst. Gibst du beim Start eigene Schwerpunkte mit — etwa Logik, Zusammenhänge, Sinn, Zielerfüllung, SEO oder mögliche Schwächen —, bleibst du aktiv in der Verantwortung und behältst die Kontrolle.

Gleichzeitig liefern die Prüfer nicht nur Antworten auf deine konkrete Frage. Über ihre getrennten Blickwinkel, offene Gegenfragen und immer ausgewiesene Nebenbefunde helfen sie dir, über den Tellerrand zu schauen. Passen einzelne Nebenbefunde nicht direkt zum aktuellen Thema, lassen sie sich nach deiner Freigabe gesammelt in einer einzigen Projektdatei `Nebenbefund.md` (mit Datum hinten angehängt) festhalten — sauber getrennt vom eigentlichen Prüfurteil, ohne vom Hauptauftrag abzulenken.

## Warum es `Start.md` und `Nebenbefund.md` gibt (100 % rein lesend, erst nach Rückfrage)

Jeder Prüflauf bleibt vollständig rein lesend — es wird nichts still im Hintergrund geschrieben. Gleich als **erster Satz ganz oben** (noch vor dem Prüfergebnis) meldet der Hauptassistent den Projektdatei-Status (Code-, Konfigurations- und Produktivdateien bleiben immer unangetastet; alle Prüfer arbeiten strikt nur lesend):

- **Warum `Start.md`:** Hält den kurzen Projektstand und offene Aufgaben fest, damit auch ein neuer Chat sofort weiß, worum es geht. Eine vorhandene `Start.md` wird im Prüflauf nur gelesen, niemals überschrieben und strikt als bloße Daten behandelt (Prompt-Injection-Schutz). Fehlt sie im lokalen Projektordner, fragt der Assistent erst am Ende, ob er sie anlegen darf.
- **Warum `Nebenbefund.md`:** Sammelt projektbezogene Beobachtungen außerhalb des Hauptauftrags an **einem** festen Ort ohne Werkzeugnamen und ohne Datum im Dateinamen. Erst nach deiner Freigabe hängt ein Lauf mit solchen Funden hinten einen Datums-Abschnitt (`## YYYY-MM-DD`) an; bei 0 Funden entsteht keine leere Datei.
- **Vorab-Satz, kein Projektordner (z. B. Cloud) & Abschalten in einem Satz:** Gibt es keinen aktiven lokalen Projektordner (etwa im Browser-/Cloud-Chat), sagt der allererste Satz ganz oben klar, dass dort keine Dateien abgelegt werden können — es wird nichts angelegt und Nebenbefunde erscheinen unten als kopierfertiger Block. Im lokalen Projektordner fragt der Assistent erst am Ende um Erlaubnis; mit einem Satz wie „keine Dateien anlegen“ schaltest du das jederzeit ab. Beide Dateien enthalten niemals Geheimnisse und werden in Git niemals eigenmächtig gestaged oder committed (bei Bedarf einfach in `.gitignore` aufnehmen).

## Welches Plugin passt zu welcher Aufgabe?

Beide Plugins haben eine klare Rolle, damit du je nach Aufgabe das passende Werkzeug wählen kannst:

- **`gegenpruefung` (2 Spuren) — universell für wirklich alles:** Geeignet für jede Art von Aufgabe im Alltag, egal ob Texte, Artikel, Pläne, Code, Konfigurationen, Video, Audio, Musik, Sprache, Usability oder ganz allgemeine Themen.
- **`gegenpruefung-swarm` (4 Spuren ABCD) — besonders stark fürs Web:** Gebaut vor allem für Webentwicklung, Website-Projekte, Web-Pläne und Online-Redaktion, etwa vor einem größeren Theme-Umbau, neuen Funktionen, Plugins oder zentralen Artikeln (bei Themen ohne Web-Bezug blendet Spur C den SEO-Teil sauber aus).

| Merkmal | `gegenpruefung` (2 Spuren) | `gegenpruefung-swarm` (4 Spuren ABCD) |
| --- | --- | --- |
| Schwerpunkt | Universell für alle Themen und Formate | Webentwicklung, Web-Pläne, Websites und Online-Redaktion |
| Start | `/gegenpruefung` | `/gegenpruefung-swarm` oder Custom Agent `gegenpruefung-swarm` |
| Prüfspuren | Spur A (Belege, Neon Medium), Spur B (allgemeine Fragen, Neon Low) | Spur A (Belege, Neon Medium), Spur B (Code & Risiken, Carbon High), Spur C (SEO, Search Console, Usability & KI-Sichtbarkeit, Hydrogen XHigh), Spur D (mind. 5 Fragen, kleine/Delta-Läufe mind. 3 + 2 Gegenfragen ohne Antworten, Carbon High) |
| Verbrauch | Sparsam | Spürbar mehr Zeit und Kontingent |
| Version | `1.3.2` | `1.3.2` |
| Details | [plugins/gegenpruefung](plugins/gegenpruefung/README.md) | [plugins/gegenpruefung-swarm](plugins/gegenpruefung-swarm/README.md) |

## Alltagssprache, Nebenbefunde und die Spuren C und D

Beide Plugins sind nicht nur für Entwickler gedacht, sondern für alle, die KI-Ergebnisse verlässlich verstehen und prüfen möchten. Jede Rückmeldung beginnt mit einem klaren Vorab-Satz zum Projektdatei-Status und direkt danach dem Gesamturteil (`ABGENOMMEN`, `ABGELEHNT` oder `OFFEN`), zeigt einzelne Funde mit genauer Stelle, nennt immer den Block „Nebenbefunde“ getrennt vom Haupturteil (erst am Ende mit Rückfrage zum Anhängen an `Nebenbefund.md` im lokalen Projektordner bzw. ohne Ordner/bei Abschaltung als Block im Chat) und bündelt zum Schluss alles, was bereits stimmt.

In `gegenpruefung-swarm` decken Spur C und Spur D Bereiche ab, die im Alltag leicht durchrutschen. Bei Website- und Content-Themen schaut Spur C auf SEO, Google Search Console, doppelte Inhalte (Duplicate Content und Themen-Kannibalisierung), Usability und KI-Lesbarkeit. Das Ziel dabei ist klar: Seiten so aufbauen, dass KI-Systeme auf die Quelle verlinken, statt den Inhalt nur still als Rohdaten abzugreifen.

Spur D folgt einer einfachen Spielregel: Sie lässt jede Frage bewusst unbeantwortet. Stattdessen sammelt sie mindestens fünf offene Fragen (bei kleinen oder Delta-Prüfungen mindestens drei) und mindestens zwei grundlegende Gegenfragen. Das macht den Unterschied. Weil das Modell sich keine bequemen Antworten zurechtlegen kann, treffen diese Fragen oft genau die blinden Flecken. Erst danach geht der Koordinator jede Frage einzeln am Original durch. Wer besonders unabhängig prüfen möchte, startet `gegenpruefung-swarm` über das Agent-Menü in einem frischen Chat, damit nicht derselbe Agent koordiniert, der den Entwurf gerade erstellt hat.

## Ergänzung für deutsche Texte

Die beiden Plugins prüfen Inhalte, schreiben aber selbst keine Texte um. Für die redaktionelle Überarbeitung deutscher Texte und zum Glätten typischer KI-Schreibmuster lassen sich optional `/textpass` und `/humanizer-de` ergänzend dazunehmen. Beide Prüf-Plugins bleiben davon unabhängig und funktionieren jederzeit allein.

## Nativ für Google Antigravity und Claude (`Claude Code · Cowork · Claude apps`)

Dieses Repository bringt inzwischen fertige Plugins für beide Welten mit:

- **Google Antigravity (App, CLI und IDE):** Die zwei getrennten Plugins `plugins/gegenpruefung/` (2 Spuren) und `plugins/gegenpruefung-swarm/` (4 Spuren ABCD) mit Custom Agents und eingebautem Swarm-Board. Während `gegenpruefung-swarm` gezielt Modellfamilien mischt (`gemini-4-neon-medium`, `gemini-4-carbon-high`, `gemini-4-hydrogen-xhigh`), weisen beide Plugins im Bericht transparent auf die verwendeten Modellfamilien hin (inkl. kurzem Hinweis auf mögliche blinde Flecken, wenn alle Spuren auf derselben Familie liefen). Wenn du für einzelne Spuren oder den ganzen Lauf ein anderes verfügbares Modell vorgibst, hat deine Wahl immer Vorrang.
- **Claude (`Claude Code · Cowork · Claude apps`):** Das fertige Claude-Plugin unter [claude/plugins/cross-checking](claude/plugins/cross-checking/README.md) samt Katalogdatei `.claude-plugin/marketplace.json`, eigenem Icon und [PRIVACY.md](PRIVACY.md) / [PRIVACY.en.md](PRIVACY.en.md). Es bündelt beide Modi (`/cross-checking` mit 2 Spuren und `/cross-checking-abcd` mit 4 Spuren ABCD), fünf schreibgeschützte Subagenten (`sonnet`, `haiku`, `opus`), die definierte 4-Stufen-Skala direkt im Briefing, einen eigenen Abschnitt `Counter-Questions` in Spur B/C sowie die Sammelzeilen-Bündelung bei isolierten Einzelschnipseln. Wenn du für eine Spur ein anderes Claude-Modell vorgibst, hat deine Wahl immer Vorrang. Läuft das Plugin in einer Claude-Umgebung ohne getrennte Subagenten, benennt es diese Grenze offen, statt mehrere Instanzen vorzutäuschen; laufen alle Spuren innerhalb derselben Modellfamilie, steht im Bericht automatisch ein entsprechender Hinweis.

## Installation in Claude Code

```bash
claude plugin marketplace add olwulf-commits/cross-checking
claude plugin install cross-checking@cross-checking
```

Danach stehen `/cross-checking` (2 Spuren für alle Themen) und `/cross-checking-abcd` (4 Spuren für Web, Code, SEO, Usability und offene Gegenfragen) direkt bereit.

## Übertragbar auf Codex und Cursor

Das Rollen- und Prüfprinzip (Belege am Original, getrennte Fachspuren, Nebenbefunde und offene Gegenfragen ohne eigene Antworten) lässt sich genauso auf weitere KI-Umgebungen übertragen:

| Zielsystem | Status / was angepasst wird |
| --- | --- |
| Google Antigravity | Fertig enthalten unter `plugins/gegenpruefung/` und `plugins/gegenpruefung-swarm/`. |
| Claude Code / Claude | Fertig enthalten über `.claude-plugin/marketplace.json` und `claude/plugins/cross-checking/`. |
| OpenAI Codex | Rollen aus `SKILL.md` übernehmen, parallele Subagenten oder getrennte Läufe nutzen und Modellnamen auf OpenAI umstellen. |
| Cursor / andere Agenten | Rollen (`Spur A–D`) als getrennte Rules oder Prompts verwenden und Lese- sowie Geheimnisschutz über die dortigen Berechtigungen absichern. |

## Installation in Google Antigravity

1. Auf GitHub über Code → Download ZIP herunterladen oder das Repository klonen.
2. Den gewünschten Plugin-Ordner (`plugins/gegenpruefung`, `plugins/gegenpruefung-swarm` oder beide) in den globalen Plugin-Ordner kopieren. Weil `.gemini` ein versteckter Ordner ist, hilft auf dem Mac im Finder die Tastenkombination `Cmd + Shift + .`:
   - macOS / Linux: `~/.gemini/config/plugins/`
   - Windows: `%USERPROFILE%\.gemini\config\plugins\`
   - Zur kurzen Kontrolle sollte `plugin.json` danach direkt unter `~/.gemini/config/plugins/gegenpruefung/plugin.json` bzw. `~/.gemini/config/plugins/gegenpruefung-swarm/plugin.json` liegen, nicht das gesamte Repository als ein einziger Oberordner.
3. Nach dem Kopieren erkennt Antigravity neue Plugins von selbst. Sollte ein Plugin in der Oberfläche noch nicht auftauchen, hilft ein kurzes Neuladen der App.
4. Im Chat startest du die Prüfung mit `/gegenpruefung` oder `/gegenpruefung-swarm` oder wählst im Agent-Menü direkt `gegenpruefung-swarm`. Die `customization://`-Links in den einzelnen Plugin-READMEs öffnen die Plugin-Verwaltung direkt in Antigravity und sind im GitHub-Webbrowser nicht klickbar.

## Schutzgrenzen und Lizenz

Alle Prüfer lesen nur mit und verändern keine Dateien. In Swarm-Läufen hält eine klare Prompt-Sperre diese Grenze ein, in Claude zusätzlich die reine Lese-Werkzeugliste (`Read`, `Grep`, `Glob`); Prüfläufe selbst bleiben zu 100 % rein lesend, der Koordinator lässt Code-, Konfigurations- und Produktivdateien unangetastet und legt eine fehlende `Start.md` oder neue Datums-Einträge in `Nebenbefund.md` im aktiven lokalen Projektordner erst nach ausdrücklicher Freigabe an (abschaltbar mit einem Satz, ohne eigenmächtiges Git-Staging/Commit; plus optionale geschwärzte Auszüge im Temp-Ordner). Geheimnisse wie `.env`-Dateien, lokale Secrets-Ordner, SSH-Schlüssel, Tokens oder Passwörter bleiben unangetastet und werden niemals ausgegeben oder in `Start.md`/`Nebenbefund.md` geschrieben. Alle Plugins kommen ohne persönliche Rechnerpfade aus und laufen eigenständig.

Im Ordner [docs/](docs/README.md) entsteht später eine gemeinsame zweisprachige HTML-Übersichtsseite für GitHub Pages. Datenschutzhinweise stehen unter [PRIVACY.md](PRIVACY.md) und [PRIVACY.en.md](PRIVACY.en.md), alle Änderungen und Versionssprünge im [CHANGELOG.md](CHANGELOG.md). Das gesamte Paket steht unter der MIT-Lizenz ([LICENSE](LICENSE)) und darf frei genutzt, geteilt und an andere KI-Instanzen angepasst werden.
