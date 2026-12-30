# Gegenprüfung-Plugins (2-Spuren & 4-Spuren ABCD-Swarm)

> [!NOTE]
> Sprache / Language: **[Switch to English version (README.md)](README.md)** | Deutsch (aktiv)

Ein KI-Entwurf liest sich oft rund, auch wenn irgendwo eine Zahl verrutscht, ein Randfall fehlt oder ein Test zu wenig prüft. Genau hier helfen diese beiden eigenständigen Prüf-Plugins weiter. Sie sind kein Autopilot zum blinden Abnicken, sondern ein Werkzeug für echtes gegenseitiges Arbeiten zwischen Mensch und KI. Beide laufen problemlos nebeneinander und lassen sich jederzeit einzeln ein- oder ausschalten.

## Gegenseitiges Arbeiten statt Blindflug

Die Plugins entfalten ihren echten Wert, wenn du beim Thema bleibst und selbst mitdenkst. Gibst du beim Start eigene Schwerpunkte mit — etwa Logik, Zusammenhänge, Sinn, Zielerfüllung, SEO oder mögliche Schwächen —, bleibst du aktiv in der Verantwortung und behältst die Kontrolle.

Gleichzeitig liefern die Prüfer nicht nur Antworten auf deine konkrete Frage. Über ihre getrennten Blickwinkel, offene Gegenfragen und immer ausgewiesene Nebenbefunde helfen sie dir, über den Tellerrand zu schauen. Passen einzelne Nebenbefunde nicht direkt zum aktuellen Thema, werden sie für später genannt und direkt in eine eigene Nebenplan-Datei geschrieben — sauber getrennt vom eigentlichen Prüfurteil, ohne vom Hauptauftrag abzulenken.

## Welches Plugin passt zu welcher Aufgabe?

Beide Plugins haben eine klare Rolle, damit du je nach Aufgabe das passende Werkzeug wählen kannst:

- **`gegenpruefung` (2 Spuren) — universell für wirklich alles:** Geeignet für jede Art von Aufgabe im Alltag, egal ob Texte, Artikel, Pläne, Code, Konfigurationen, Video, Audio, Musik, Sprache, Usability oder ganz allgemeine Themen.
- **`gegenpruefung-swarm` (4 Spuren ABCD) — besonders stark fürs Web:** Gebaut vor allem für Webentwicklung, Website-Projekte, Web-Pläne und Online-Redaktion, etwa vor einem größeren Theme-Umbau, neuen Funktionen, Plugins oder zentralen Artikeln (bei Themen ohne Web-Bezug blendet Spur C den SEO-Teil sauber aus).

| Merkmal | `gegenpruefung` (2 Spuren) | `gegenpruefung-swarm` (4 Spuren ABCD) |
| --- | --- | --- |
| Schwerpunkt | Universell für alle Themen und Formate | Webentwicklung, Web-Pläne, Websites und Online-Redaktion |
| Start | `/gegenpruefung` | `/gegenpruefung-swarm` oder Custom Agent `gegenpruefung-swarm` |
| Prüfspuren | Spur A (Belege, Neon Medium), Spur B (allgemeine Fragen, Neon Low) | Spur A (Belege, Neon Medium), Spur B (Code & Risiken, Carbon High), Spur C (SEO, Search Console, Usability & KI-Sichtbarkeit, Hydrogen XHigh), Spur D (mind. 5 Fragen + 2 Gegenfragen ohne Antworten, Carbon High) |
| Verbrauch | Sparsam | Spürbar mehr Zeit und Kontingent |
| Version | `1.1.0` | `1.1.0` |
| Details | [plugins/gegenpruefung](plugins/gegenpruefung/README.md) | [plugins/gegenpruefung-swarm](plugins/gegenpruefung-swarm/README.md) |

## Alltagssprache, Nebenbefunde und die Spuren C und D

Beide Plugins sind nicht nur für Entwickler gedacht, sondern für alle, die KI-Ergebnisse verlässlich verstehen und prüfen möchten. Jede Rückmeldung beginnt mit einem klaren Gesamturteil (`ABGENOMMEN`, `ABGELEHNT` oder `OFFEN`), zeigt danach einzelne Funde mit genauer Stelle, nennt immer den Block „Nebenbefunde“ getrennt vom Haupturteil (themenfremde Funde landen zusätzlich direkt in einem eigenen Nebenplan) und bündelt zum Schluss alles, was bereits stimmt.

In `gegenpruefung-swarm` decken Spur C und Spur D Bereiche ab, die im Alltag leicht durchrutschen. Bei Website- und Content-Themen schaut Spur C auf SEO, Google Search Console, doppelte Inhalte (Duplicate Content und Themen-Kannibalisierung), Usability und KI-Lesbarkeit. Das Ziel dabei ist klar: Seiten so aufbauen, dass KI-Systeme auf die Quelle verlinken, statt den Inhalt nur still als Rohdaten abzugreifen.

Spur D folgt einer einfachen Spielregel: Sie lässt jede Frage bewusst unbeantwortet. Stattdessen sammelt sie mindestens fünf offene Fragen und mindestens zwei grundlegende Gegenfragen. Das macht den Unterschied. Weil das Modell sich keine bequemen Antworten zurechtlegen kann, treffen diese Fragen oft genau die blinden Flecken. Erst danach geht der Koordinator jede Frage einzeln am Original durch. Wer besonders unabhängig prüfen möchte, startet `gegenpruefung-swarm` über das Agent-Menü in einem frischen Chat, damit nicht derselbe Agent koordiniert, der den Entwurf gerade erstellt hat.

## Ergänzung für deutsche Texte

Die beiden Plugins prüfen Inhalte, schreiben aber selbst keine Texte um. Für die redaktionelle Überarbeitung deutscher Texte und zum Glätten typischer KI-Schreibmuster lassen sich optional `/textpass` und `/humanizer-de` ergänzend dazunehmen. Beide Prüf-Plugins bleiben davon unabhängig und funktionieren jederzeit allein.

## Nativ für Google Antigravity

Dieses Repository ist direkt als Plugin-Sammlung für Google Antigravity (App, CLI und IDE) aufgebaut und nutzt Custom Agents sowie das eingebaute Swarm-Board. Für die voreingestellten Modellstufen (`gemini-4-neon-medium`, `gemini-4-carbon-high`, `gemini-4-hydrogen-xhigh` und `gemini-4-neon-low`) braucht man ein passendes Antigravity-Kontingent. Bei Bedarf lassen sich die Modelle in der jeweiligen `SKILL.md` leicht anpassen.

## Übertragbar auf Codex, Claude Code und Cursor

Das Rollen- und Prüfprinzip (Belege am Original, getrennte Fachspuren, Nebenbefunde und offene Gegenfragen ohne eigene Antworten) lässt sich gut auf andere KI-Umgebungen übertragen. Nur das parallele Mischen verschiedener Gemini-Modellfamilien ist eine Besonderheit von Antigravity. In anderen Systemen baut man die Spuren einfach mit den dort verfügbaren Modellen und parallelen Agenten nach:

| Zielsystem | Was beim Umbau angepasst wird |
| --- | --- |
| OpenAI Codex | Rollen aus `SKILL.md` übernehmen, statt `swarm` parallele Subagenten oder getrennte Läufe nutzen und Modellnamen auf OpenAI umstellen. |
| Claude Code | Agenten unter `.claude/agents/*.md` und Abläufe als Slash-Commands unter `.claude/commands/*.md` ablegen, parallele Subagenten nutzen und Modellnamen auf Claude umstellen. |
| Cursor / andere Agenten | Rollen (`Spur A–D`) als getrennte Rules oder Prompts verwenden und Lese- sowie Geheimnisschutz über die dortigen Berechtigungen absichern. |

Eigene Portierungen lassen sich später übersichtlich neben `plugins/` ablegen, etwa unter `variants/codex/` oder `variants/claude-code/`. Aktuell enthält dieses Repository ausschließlich die nativen Antigravity-Plugins.

## Installation in Google Antigravity

1. Auf GitHub über Code → Download ZIP herunterladen oder das Repository klonen.
2. Den gewünschten Plugin-Ordner (`plugins/gegenpruefung`, `plugins/gegenpruefung-swarm` oder beide) in den globalen Plugin-Ordner kopieren. Weil `.gemini` ein versteckter Ordner ist, hilft auf dem Mac im Finder die Tastenkombination `Cmd + Shift + .`:
   - macOS / Linux: `~/.gemini/config/plugins/`
   - Windows: `%USERPROFILE%\.gemini\config\plugins\`
   - Zur kurzen Kontrolle sollte `plugin.json` danach direkt unter `~/.gemini/config/plugins/gegenpruefung/plugin.json` bzw. `~/.gemini/config/plugins/gegenpruefung-swarm/plugin.json` liegen, nicht das gesamte Repository als ein einziger Oberordner.
3. Nach dem Kopieren erkennt Antigravity neue Plugins von selbst. Sollte ein Plugin in der Oberfläche noch nicht auftauchen, hilft ein kurzes Neuladen der App.
4. Im Chat startest du die Prüfung mit `/gegenpruefung` oder `/gegenpruefung-swarm` oder wählst im Agent-Menü direkt `gegenpruefung-swarm`. Die `customization://`-Links in den einzelnen Plugin-READMEs öffnen die Plugin-Verwaltung direkt in Antigravity und sind im GitHub-Webbrowser nicht klickbar.

## Schutzgrenzen und Lizenz

Alle Prüfer lesen nur mit und verändern keine Dateien. In Swarm-Läufen hält eine klare Prompt-Sperre diese Grenze ein; der Koordinator lässt Produktivdateien unangetastet und legt höchstens geschwärzte temporäre Auszüge oder bei themenfremden Nebenbefunden eine eigene Nebenplan-Datei im vorgesehenen Plan-Ordner an. Geheimnisse wie `.env`-Dateien, lokale Secrets-Ordner, SSH-Schlüssel, Tokens oder Passwörter bleiben unangetastet und werden nicht ausgegeben. Beide Plugins kommen ohne persönliche Rechnerpfade aus und laufen eigenständig.

Im Ordner [docs/](docs/README.md) entsteht später eine gemeinsame zweisprachige HTML-Übersichtsseite für GitHub Pages. Alle Änderungen und Versionssprünge beider Plugins stehen im [CHANGELOG.md](CHANGELOG.md). Das gesamte Paket steht unter der MIT-Lizenz ([LICENSE](LICENSE)) und darf frei genutzt, geteilt und an andere KI-Instanzen angepasst werden.
