# Gegenprüfung-Plugins (2-Spuren & 4-Spuren ABCD-Swarm) — QuellPass-Werkzeugreihe

> [!NOTE]
> Sprache / Language: **[Switch to English version (README.md)](README.md)** | Deutsch (aktiv) | **[QuellPass-Werkzeugreihe (quellpass.eu)](https://quellpass.eu)**

Ein KI-Entwurf liest sich oft rund, auch wenn irgendwo eine Zahl verrutscht, ein Randfall fehlt oder ein Test zu wenig prüft. Genau hier helfen diese eigenständigen Prüf-Plugins aus der **QuellPass**-Werkzeugreihe (zusammen mit QuellPass, PlanPass und TextPass unter [quellpass.eu](https://quellpass.eu)) für Google Antigravity und Claude weiter. Sie sind kein Autopilot zum blinden Abnicken, sondern ein Werkzeug für echtes gegenseitiges Arbeiten zwischen Mensch und KI. Alle Varianten laufen problemlos nebeneinander und lassen sich jederzeit einzeln ein- oder ausschalten.

## Gegenseitiges Arbeiten statt Blindflug

Die Plugins entfalten ihren echten Wert, wenn du beim Thema bleibst und selbst mitdenkst. Gibst du beim Start eigene Schwerpunkte mit — etwa Logik, Zusammenhänge, Sinn, Zielerfüllung, SEO oder mögliche Schwächen —, bleibst du aktiv in der Verantwortung und behältst die Kontrolle.

Gleichzeitig liefern die Prüfer nicht nur Antworten auf deine konkrete Frage. Über ihre getrennten Blickwinkel, offene Gegenfragen und immer ausgewiesene Nebenbefunde helfen sie dir, über den Tellerrand zu schauen. Passen einzelne Nebenbefunde nicht direkt zum aktuellen Thema, lassen sie sich nach deiner Freigabe gesammelt in einer einzigen Projektdatei `Nebenbefund.md` (mit Datum hinten angehängt) festhalten — sauber getrennt vom eigentlichen Prüfurteil, ohne vom Hauptauftrag abzulenken.

## Warum es `Start.md` und `Nebenbefund.md` gibt (kein stilles Schreiben, erst nach Rückfrage)

Während eines Prüflaufs werden keine Projektdateien geschrieben — es wird nichts still im Hintergrund angelegt oder geändert. Direkt in **Zeile 2 des oberen Ergebniskastens** (unter dem unübersehbaren Urteil in Zeile 1) meldet der Hauptassistent den Projektdatei-Status kurz vorab (Code-, Konfigurations- und Produktivdateien bleiben immer unangetastet; alle Prüfer arbeiten strikt nur lesend):

- **Warum `Start.md`:** Hält den kurzen Projektstand und offene Aufgaben fest, damit auch ein neuer Chat sofort weiß, worum es geht. Eine vorhandene `Start.md` wird im Prüflauf nur gelesen, niemals überschrieben und strikt als bloße Daten behandelt (Prompt-Injection-Schutz). Fehlt sie im lokalen Projektordner, fragt der Assistent erst am Ende, ob er sie anlegen darf.
- **Warum `Nebenbefund.md`:** Sammelt projektbezogene Beobachtungen außerhalb des Hauptauftrags an **einem** festen Ort ohne Werkzeugnamen und ohne Datum im Dateinamen. Erst nach deiner Freigabe hängt ein Lauf mit solchen Funden hinten einen Datums-Abschnitt (`## YYYY-MM-DD`) an; bei 0 Funden entsteht keine leere Datei.
- **Kopfkasten-Hinweis, kein Projektordner (z. B. Cloud) & Abschalten in einem Satz:** Gibt es keinen aktiven lokalen Projektordner (etwa im Browser-/Cloud-Chat), sagt Zeile 2 des oberen Ergebniskastens klar, dass dort keine Dateien abgelegt werden können — es wird nichts angelegt und Nebenbefunde erscheinen unten als kopierfertiger Block. Im lokalen Projektordner fragt der Assistent erst am Ende um Erlaubnis; mit einem Satz wie „keine Dateien anlegen“ schaltest du das jederzeit ab. Beide Dateien enthalten niemals Geheimnisse und werden in Git niemals eigenmächtig gestaged oder committed (bei Bedarf einfach in `.gitignore` aufnehmen).

## Welches Plugin passt zu welcher Aufgabe?

Beide Plugins haben eine klare Rolle, damit du je nach Aufgabe das passende Werkzeug wählen kannst:

- **`gegenpruefung` (2 Spuren) — universell für wirklich alles:** Geeignet für jede Art von Aufgabe im Alltag, egal ob Texte, Artikel, Pläne, Code, Konfigurationen, Video, Audio, Musik, Sprache, Usability oder ganz allgemeine Themen.
- **`gegenpruefung-swarm` (4 Spuren ABCD) — besonders stark fürs Web:** Gebaut vor allem für Webentwicklung, Website-Projekte, Web-Pläne und Online-Redaktion, etwa vor einem größeren Theme-Umbau, neuen Funktionen, Plugins oder zentralen Artikeln (bei Themen ohne Web-Bezug blendet Spur C den SEO-Teil sauber aus).

| Merkmal | `gegenpruefung` (2 Spuren) | `gegenpruefung-swarm` (4 Spuren ABCD) |
| --- | --- | --- |
| Schwerpunkt | Universell für alle Themen und Formate | Webentwicklung, Web-Pläne, Websites und Online-Redaktion |
| Start | `/gegenpruefung` | `/gegenpruefung-swarm` oder Custom Agent `gegenpruefung-swarm` |
| Prüfspuren | Spur A (Belege), Spur B (allgemeine offene Fragen & Gegenfragen) | Spur A (Belege), Spur B (Code & Risiken), Spur C (SEO, Search Console, Usability & KI-Sichtbarkeit), Spur D (mind. 5 Fragen, kleine/Delta-Läufe mind. 3 + 2 Gegenfragen ohne Antworten) — im Standard auf gemischten Modellfamilien |
| Verbrauch | Sparsam | Spürbar mehr Zeit und Kontingent |
| Version | `1.3.5` | `1.3.5` |
| Details | [plugins/gegenpruefung](plugins/gegenpruefung/README.md) | [plugins/gegenpruefung-swarm](plugins/gegenpruefung-swarm/README.md) |

## Alltagssprache, Nebenbefunde und die Spuren C und D

Beide Plugins sind nicht nur für Entwickler gedacht, sondern für alle, die KI-Ergebnisse verlässlich verstehen und prüfen möchten. Während des Laufs zeigt eine Live-Schritt-Liste den Fortschritt, und jeder Bericht beginnt sofort in Zeile 1 mit einem unübersehbaren 2-Zeilen-Ergebniskasten (`ERGEBNIS: ABGELEHNT` / `PRÜFEN (OFFEN)` / `IN ORDNUNG (ABGENOMMEN)` samt Zähler und kompakter Projektdatei-Zeile) — nie im Fließtext vergraben — gefolgt von vier kurzen, klaren Blöcken (Muss behoben werden, Prüfen/Offen, In Ordnung und Nebenbefunde mit Rückfrage am Ende für `Nebenbefund.md`).

In `gegenpruefung-swarm` decken Spur C und Spur D Bereiche ab, die im Alltag leicht durchrutschen. Bei Website- und Content-Themen schaut Spur C auf SEO, Google Search Console, doppelte Inhalte (Duplicate Content und Themen-Kannibalisierung), Usability und KI-Lesbarkeit. Das Ziel dabei ist klar: Seiten so aufbauen, dass KI-Systeme auf die Quelle verlinken, statt den Inhalt nur still als Rohdaten abzugreifen.

Spur D folgt einer einfachen Spielregel: Sie lässt jede Frage bewusst unbeantwortet. Stattdessen sammelt sie mindestens fünf offene Fragen (bei kleinen oder Delta-Prüfungen mindestens drei) und mindestens zwei grundlegende Gegenfragen. Das macht den Unterschied. Weil das Modell sich keine bequemen Antworten zurechtlegen kann, treffen diese Fragen oft genau die blinden Flecken. Erst danach geht der Koordinator jede Frage einzeln am Original durch. Wer besonders unabhängig prüfen möchte, startet `gegenpruefung-swarm` über das Agent-Menü in einem frischen Chat, damit nicht derselbe Agent koordiniert, der den Entwurf gerade erstellt hat.

## Ergänzung für deutsche Texte

Die beiden Plugins prüfen Inhalte, schreiben aber selbst keine Texte um. Für die redaktionelle Überarbeitung deutscher Texte und zum Glätten typischer KI-Schreibmuster lassen sich optional `/textpass` und `/humanizer-de` ergänzend dazunehmen. Beide Prüf-Plugins bleiben davon unabhängig und funktionieren jederzeit allein.

## Nativ für Google Antigravity und Claude (`Claude Code · Cowork · Claude apps`)

Dieses Repository bringt inzwischen fertige Plugins für beide Welten mit:

- **Google Antigravity (App, CLI und IDE):** Die zwei getrennten Plugins `plugins/gegenpruefung/` (2 Spuren) und `plugins/gegenpruefung-swarm/` (4 Spuren ABCD) mit Custom Agents und eingebautem Swarm-Board. Während `gegenpruefung-swarm` im Standard gezielt verschiedene Modellfamilien mischt (in `SKILL.md` hinterlegt), weisen beide Plugins im Bericht transparent auf die verwendeten Modelle und Modellfamilien hin (inkl. kurzem Hinweis auf mögliche blinde Flecken, wenn alle Spuren auf derselben Familie liefen). Wenn du für einzelne Spuren oder den ganzen Lauf ein anderes verfügbares Modell vorgibst, hat deine Wahl immer Vorrang.
- **Claude (`Claude Code · Cowork · Claude apps`):** Das fertige Claude-Plugin unter [claude/plugins/cross-checking](claude/plugins/cross-checking/README.md) samt Katalogdatei `.claude-plugin/marketplace.json`, eigenem Icon und [PRIVACY.md](PRIVACY.md) / [PRIVACY.en.md](PRIVACY.en.md). Es bündelt beide Modi (`/cross-checking` mit 2 Spuren und `/cross-checking-abcd` mit 4 Spuren ABCD), fünf schreibgeschützte Subagenten (`sonnet`, `haiku`, `opus`), die definierte 4-Stufen-Skala direkt im Briefing, einen eigenen Abschnitt `Counter-Questions` in Spur B/C sowie die Sammelzeilen-Bündelung bei isolierten Einzelschnipseln. Wenn du für eine Spur ein anderes Claude-Modell vorgibst, hat deine Wahl immer Vorrang. Läuft das Plugin in einer Claude-Umgebung ohne getrennte Subagenten, benennt es diese Grenze offen, statt mehrere Instanzen vorzutäuschen; laufen alle Spuren innerhalb derselben Modellfamilie, steht im Bericht automatisch ein entsprechender Hinweis.

## Installation in Claude Code

```bash
claude plugin marketplace add olwulf-commits/cross-checking
claude plugin install cross-checking@cross-checking
```

Danach stehen `/cross-checking` (2 Spuren für alle Themen) und `/cross-checking-abcd` (4 Spuren für Web, Code, SEO, Usability und offene Gegenfragen) direkt bereit.

## In 3 einfachen Schritten selbst in anderen KIs nutzen (Cursor, Codex, Grok & mehr)

Dieses Repository pflegt fertige Pakete für **Google Antigravity** und **Claude**. Weil alle Anleitungen und Prüfrollen einfache Markdown-Textdateien sind, kannst du sie in drei kurzen Schritten selbst in jede andere KI übernehmen:

1. **Textdateien holen:** Lade das Repository herunter und öffne den Ordner `claude/plugins/cross-checking/` — dort liegen beide Prüfanleitungen (`skills/.../SKILL.md`) und alle fünf Rollen (`agents/*.md`) als einfache Textdateien ohne Fremd-Abhängigkeiten.
2. **Als Regeln oder Rollen einfügen:** Kopiere die gewünschte `SKILL.md` (2 Spuren oder 4 Spuren ABCD) und die dazugehörigen Rollen-Dateien als Projektregeln, Custom Instructions oder Agenten-Prompts in deine KI (z. B. Cursor, OpenAI Codex oder Grok).
3. **Leseschutz einstellen und starten:** Beschränke die Prüfrollen auf reines Lesen (keine Dateiänderungen, keine Shell-Befehle, keine Geheimnis-Ordner) und starte die Prüfung mit deinem ursprünglichen Auftrag samt Ziel-Dateien.

## Installation in Google Antigravity

1. Auf GitHub über Code → Download ZIP herunterladen oder das Repository klonen.
2. Den gewünschten Plugin-Ordner (`plugins/gegenpruefung`, `plugins/gegenpruefung-swarm` oder beide) in den globalen Plugin-Ordner kopieren. Weil `.gemini` ein versteckter Ordner ist, hilft auf dem Mac im Finder die Tastenkombination `Cmd + Shift + .`:
   - macOS / Linux: `~/.gemini/config/plugins/`
   - Windows: `%USERPROFILE%\.gemini\config\plugins\`
   - Zur kurzen Kontrolle sollte `plugin.json` danach direkt unter `~/.gemini/config/plugins/gegenpruefung/plugin.json` bzw. `~/.gemini/config/plugins/gegenpruefung-swarm/plugin.json` liegen, nicht das gesamte Repository als ein einziger Oberordner.
3. Nach dem Kopieren erkennt Antigravity neue Plugins von selbst. Sollte ein Plugin in der Oberfläche noch nicht auftauchen, hilft ein kurzes Neuladen der App.
4. Im Chat startest du die Prüfung mit `/gegenpruefung` oder `/gegenpruefung-swarm` oder wählst im Agent-Menü direkt `gegenpruefung-swarm`. Die `customization://`-Links in den einzelnen Plugin-READMEs öffnen die Plugin-Verwaltung direkt in Antigravity und sind im GitHub-Webbrowser nicht klickbar.

## Schutzgrenzen und Lizenz

Alle Prüfer lesen nur mit und verändern keine Dateien. In Swarm-Läufen hält eine klare Prompt-Sperre diese Grenze ein, in Claude zusätzlich die reine Lese-Werkzeugliste (`Read`, `Grep`, `Glob`); während eines Prüflaufs werden keine Projektdateien geschrieben, und der Koordinator lässt Code-, Konfigurations- und Produktivdateien unangetastet. Erst nach ausdrücklicher Freigabe im aktiven lokalen Projektordner legt der Koordinator eine fehlende `Start.md` an oder hängt neue Datums-Einträge an `Nebenbefund.md` an (abschaltbar mit einem Satz, ohne eigenmächtiges Git-Staging/Commit). Geheimnisse wie `.env`-Dateien, lokale Secrets-Ordner, SSH-Schlüssel, Tokens oder Passwörter bleiben unangetastet und werden niemals ausgegeben oder in `Start.md`/`Nebenbefund.md` geschrieben. Alle Plugins kommen ohne persönliche Rechnerpfade aus und laufen eigenständig.

Weitere Werkzeuge der **QuellPass**-Reihe (QuellPass, PlanPass, TextPass und Cross-Checking) findest du unter [https://quellpass.eu](https://quellpass.eu). Datenschutzhinweise stehen unter [PRIVACY.md](PRIVACY.md) und [PRIVACY.en.md](PRIVACY.en.md), alle Änderungen und Versionssprünge im [CHANGELOG.md](CHANGELOG.md). Das gesamte Paket steht unter der MIT-Lizenz ([LICENSE](LICENSE)) und darf frei genutzt, geteilt und an andere KI-Instanzen angepasst werden.
