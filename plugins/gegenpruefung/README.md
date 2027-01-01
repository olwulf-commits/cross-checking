# Gegenprüfung (2 Spuren — QuellPass-Werkzeugreihe)

Dieses Plugin aus der QuellPass-Werkzeugreihe setzt vor der Fertigmeldung einen unabhängigen, nur lesenden Zweitprüfer an. Leitgedanke: „Erzählt mir nichts“ — jede Aussage, Einstellung, Zahl und Codezeile muss gegen die Originalquelle oder die Anforderung belegt sein.

Ein separater Agent entwickelt unabhängig mehrere offene Fragen und Gegenfragen zu Auftrag und genannten Originalen, beantwortet sie mit Belegen und kennzeichnet offene Punkte. Der Hauptagent testet relevante Fragen selbst und führt beide Spuren zusammen. Bei Kleinstschritten läuft die Prüfung nur auf ausdrücklichen Wunsch.

## Einsatzbereiche und Arbeitsweise

Die 2-Spuren-Gegenprüfung lässt sich universell für wirklich alles einsetzen: Texte, Artikel, Recherchen, Videos, Musik, Sprache, Usability, Konfigurationen, Pläne, Skills, Plugins, Code und allgemeine Alltagsthemen.

Am besten wirkt das Plugin im gegenseitigen Arbeiten: Gib beim Start gern eigene Schwerpunkte mit (etwa Logik, Zusammenhänge, Sinn oder Zielerfüllung). Nebenbefunde am Material werden in jeder Prüfung verpflichtend getrennt vom Haupturteil ausgegeben.

## Ausgabe-Struktur, Live-Schritt-Liste & Projektdateien `Start.md` / `Nebenbefund.md`

Während der Prüfung zeigt der Koordinator eine **Live-Schritt-Liste** (`update_steps`) und beginnt den fertigen Bericht sofort in **Zeile 1 mit einem unübersehbaren 2-Zeilen-Ergebniskasten** (`ERGEBNIS: ABGELEHNT` / `PRÜFEN (OFFEN)` / `IN ORDNUNG (ABGENOMMEN)` samt Zähler), gefolgt von vier kurzen, alltagssprachlichen Blöcken (Muss behoben werden, Prüfen/Offen, In Ordnung, Nebenbefunde). Direkt in **Zeile 2 des Ergebniskastens** steht der kurze Status zu den beiden optionalen Merkdateien (während des Prüflaufs wird nichts geschrieben; Code- und Produktivdateien bleiben immer unangetastet, alle Prüfer arbeiten strikt nur lesend):

- **Warum `Start.md`:** Hält offenen Projektkontext und Aufgaben kurz fest, damit auch ein frischer Chat sofort weiß, worum es geht. Eine vorhandene `Start.md` wird vorab nur gelesen, niemals überschrieben und strikt als bloße Daten behandelt (Prompt-Injection-Schutz). Fehlt sie, fragt der Koordinator erst am Ende des Berichts, ob er sie anlegen darf.
- **Warum `Nebenbefund.md`:** Sammelt projektbezogene Funde außerhalb des Hauptauftrags in **einer** festen Datei im selben Projektordner (ohne Werkzeugnamen und ohne Datum im Dateinamen). Nach deiner Freigabe hängt jeder Lauf mit Funden einen Abschnitt mit aktuellem Datum (`## YYYY-MM-DD`) hinten an; bei 0 Funden entsteht keine leere Datei.
- **Kein Projektordner (z. B. Cloud) & Abschalten in einem Satz:** Liegt kein beschreibbarer Projektordner vor, meldet der Koordinator das direkt in Zeile 2 des oberen Ergebniskastens, legt nichts an und gibt Nebenbefunde unten zum Kopieren aus. Im lokalen Projektordner fragt er erst am Ende („Geschrieben wurde noch nichts — soll ich das jetzt eintragen?“); mit einem Satz wie „keine Dateien anlegen“ schaltest du das Angebot jederzeit komplett ab. In Git-Projekten werden beide Dateien niemals eigenmächtig gestaged oder committed (bei Bedarf in `.gitignore` aufnehmen).

## Die 4 Prüfschritte in Spur A

Vor dem Start erstellt der Koordinator in **Schritt 0** eine echte Aufrufer- und Betroffenheitsliste (bei Code, CSS, Templates oder Configs) sowie harte Vor-Checks (z. B. Syntax, SHA256, Kontrast) und gibt die 4-Stufen-Skala samt Erklärung in jedes Briefing. Spur B schließt vor den Nebenbefunden zwingend mit einem eigenen Abschnitt **Gegenfragen**, und der Bericht nennt die verwendeten Modelle samt Familien-Hinweis (jederzeit frei überschreibbar).

1. Einzelprüfung Stück für Stück: Jede Aussage, Einstellung oder Bedingung einzeln gegen das Original prüfen, mit harter Belegpflicht vor jedem „bestanden“ und lückenloser Abdeckungszeile (bei gezielten Delta-Runden über geänderte Stellen und Schnittstellen).
2. Beleg- und Scheintest-Prüfung: Behauptete Läufe am Rohprotokoll messen und Test-Sollwerte selbst aus der Anforderung nachrechnen.
3. Weg-Prüfung: Vorversuche, Kopiervorlagen und ungeprüfte Annahmen aus der Rohspur mit dem Ergebnis abgleichen (bei reinen Bestandsprüfungen ausdrücklich als `Bestandsprüfung ohne Vorlauf` ohne Blockade).
4. Gegenstandpunkt, Grenzen und Gesamturteil: Zu jeder wesentlichen Prüffrage eine unabhängige Gegenfrage in Ich-Form innerhalb des erteilten Auftrags stellen und ein klares Urteil nach einheitlicher **4-Stufen-Befundskala** fällen (`Blocker` und `Mangel` führen zu `ABGELEHNT`, fehlende Pflichtbelege zu `OFFEN`; reine `Hinweise` innerhalb aller Grenzen und sauber benannte `Prüfgrenzen / nicht im Material` blockieren `ABGENOMMEN` nicht).

## Verwaltung im Alltag

Das Plugin steht nach der Ablage im globalen Plugin-Ordner eigenständig und ohne weitere Einrichtung bereit (Standardlauf über getrennte Swarm-Prüfer mit Prompt-Sperre; Subagent `gegenpruefer` ohne Shell- und Datei-Schreibrechte, übrige Werkzeuge per Prompt gesperrt). Du kannst es jederzeit im Bereich Customizations unter [gegenpruefung](customization://gegenpruefung) ansehen, aktivieren oder abschalten (Link funktioniert direkt in Google Antigravity, nicht im Webbrowser auf GitHub). Weitere Werkzeuge der Reihe findest du unter https://quellpass.eu.
