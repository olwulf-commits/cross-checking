# Datenschutzhinweis für Cross-Checking (Gegenprüfung)

Stand: 1. Januar 2027

[English version](PRIVACY.en.md)

Die Cross-Checking-Plugins (Gegenprüfung) von Olaf Wulf bestehen aus Anweisungen und Prüfrollen für die unabhängige Qualitätskontrolle von Entwürfen, Plänen, Code, Texten und Webseiten. Das Paket betreibt keinen eigenen Server, keine Datenbank und keine Analyse- oder Trackingdienste.

Durch die Nutzung der Plugins erhält Olaf Wulf keinen Zugriff auf eingegebene Texte, Code, Dateien, Prüfberichte oder persönliche Daten. Das Paket speichert keine Nutzereingaben beim Herausgeber und übermittelt keine Daten eigenständig an den Herausgeber.

Die verwendete KI-Anwendung (z. B. Claude, Claude Code oder Google Antigravity) verarbeitet Eingaben, Dateien und Ausgaben nach den Bedingungen und Datenschutzhinweisen ihres jeweiligen Anbieters. Cross-Checking verändert diese Verarbeitung oder die dort geltenden Speicherfristen nicht.

Alle Prüfrollen arbeiten strikt nur lesend und dürfen keine `.env`-Dateien, Secrets-Ordner, SSH-Konfigurationen, Schlüssel oder Passwörter auslesen oder ausgeben. Betrifft ein Prüfauftrag ausdrücklich genannte öffentliche URLs eigener Websites (oder einen vom Nutzer eingerichteten eigenen Server-Zugang), erfolgen ausschließlich gezielte, rein lesende Einzelabrufe über die jeweilige KI-Anwendung der nutzenden Person (kein Massencrawl, keine Formulare, keine Schreibaktionen, kein Kontakt mit Website-Chatbots und sofortiges Stopp-Gate vor jedem aktiven Testen). Während des Prüflaufs werden keine Projektdateien geschrieben; der Hauptassistent meldet den Projektdatei-Status direkt unter der oberen Status-Tabelle vorab und legt eine fehlende `Start.md` oder neue Datums-Einträge in `Nebenbefund.md` in einem aktiven lokalen Projektordner erst nach ausdrücklicher Freigabe der nutzenden Person lokal in deren eigener Umgebung an (mit einem Satz abschaltbar; ohne lokalen Projektordner werden keine Dateien angelegt; Code- und Produktivdateien bleiben unangetastet).

Bei freiwilligen Kontaktaufnahmen oder öffentlichen GitHub-Beiträgen erhält der Herausgeber die dort mitgeteilten Informationen zur Bearbeitung des Anliegens (Rechtsgrundlage: Art. 6 Abs. 1 Buchst. f DSGVO). Sie werden gelöscht, sobald sie für die Bearbeitung und gesetzliche Pflichten nicht mehr erforderlich sind. Bitte veröffentlichen Sie keine vertraulichen Texte oder persönlichen Daten Dritter.

Verantwortlicher und Kontakt: Olaf Wulf, Adalbert-Stifter-Straße 12, 30655 Hannover, E-Mail: hallo (AT) meine-kaffeewelt.de. Sie haben das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Widerspruch sowie Beschwerde bei einer Datenschutzaufsichtsbehörde (z. B. beim Landesbeauftragten für den Datenschutz Niedersachsen). Weitere Informationen zur QuellPass-Werkzeugreihe stehen unter https://quellpass.eu.
