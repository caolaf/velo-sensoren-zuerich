# Mitwirken

Danke für dein Interesse an diesem Projekt! Rückmeldungen, Fehlermeldungen und Verbesserungsvorschläge sind willkommen.

## Fehler melden oder Ideen einbringen

Eröffne ein [Issue](../../issues/new/choose) und wähle die passende Vorlage. Hilfreich sind:

- das **Berichtsjahr** (`JAHR`) und die Python- und Paketversionen,
- die vollständige **Fehlermeldung** oder ein Screenshot,
- bei Auffälligkeiten in den Daten: die **Sensor-ID** und der betroffene **Zeitraum**.

Sicherheitsrelevante Meldungen bitte nicht als öffentliches Issue, sondern über *Security → Report a vulnerability* im Repository.

## Änderungen vorschlagen (Pull Request)

1. Repository forken und einen Branch anlegen (`git switch -c mein-vorschlag`).
2. Notebook lokal ausführen und prüfen, dass es vom ersten bis zum letzten Schritt fehlerfrei durchläuft.
3. Änderungen mit einer verständlichen Commit-Nachricht festhalten.
4. Pull Request eröffnen und kurz beschreiben, **was** sich ändert und **warum**.

Bei grösseren Änderungen lohnt es sich, vorher ein Issue zu eröffnen, damit wir die Richtung abstimmen können.

## Richtlinien

- **Keine Ausgaben im Notebook committen.** Vor dem Commit alle Ausgaben löschen (*Kernel → Restart & Clear Output*), zum Beispiel automatisch mit [`nbstripout`](https://github.com/kynan/nbstripout).
- **Keine Daten committen.** Der Ordner `Cache/` und die CSV-Exporte bleiben ausserhalb des Repositories (`.gitignore`).
- **Konfiguration in der ersten Code-Zelle** halten. Neue Einstellungen dort mit kurzem Kommentar ergänzen und im README dokumentieren.
- **Definition von «funktionsunfähig» nicht stillschweigend ändern.** Änderungen an der Beurteilungslogik bitte im Pull Request begründen und im README nachführen.
- **Abhängigkeiten sparsam halten.** Neue Pakete nur, wenn sie wirklich nötig sind, und in `requirements.txt` eintragen.
- Texte und Kommentare im Notebook sind auf Deutsch. Beiträge auf Englisch sind in Issues willkommen.

## Hinweis zum Hash-Verfahren

Dieses Repository verwendet SHA-256 als Git-Hash-Verfahren. Zum Klonen und Pushen braucht es eine Git-Version mit SHA-256-Unterstützung (ab Git 2.30). Ein Fork behält das Verfahren des Originals bei.

## Lizenz

Mit einem Beitrag erklärst du dich einverstanden, dass er unter der [MIT-Lizenz](LICENSE) des Projekts veröffentlicht wird.
