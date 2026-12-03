# Tägliche TLDR-Newsletter-Zusammenfassung

Ein n8n-Workflow, der ungelesene Newsletter mit dem Betreff **„TLDR“** aus einem Gmail-Postfach abruft, ihre Inhalte zu einer HTML-E-Mail zusammenführt und die Zusammenfassung versendet.

![Übersicht des n8n-Workflows](workflow-overview.png)

## Ablauf

1. Der Workflow startet täglich um **15:45 Uhr**.
2. Er sucht in Gmail nach ungelesenen E-Mails mit „TLDR“ im Betreff.
3. Die vollständigen Inhalte der gefundenen E-Mails werden geladen.
4. Ein JavaScript-Code-Node erzeugt daraus eine HTML-Zusammenfassung.
5. Die Zusammenfassung wird per Gmail versendet.
6. Die gefundenen Nachrichten werden in der aktuellen Version als gelesen markiert.

## Getesteter Ablauf

Der Workflow wurde erfolgreich manuell ausgeführt. Dabei wurden sechs ungelesene TLDR-Nachrichten abgerufen, einzeln geladen, zu einer HTML-E-Mail zusammengeführt, versendet und als gelesen markiert. Der Screenshot zeigt diese erfolgreiche Ausführung.

## Verwendete Technologien

- n8n
- Gmail OAuth2
- Gmail Nodes: Nachrichten suchen, abrufen, versenden und als gelesen markieren
- JavaScript (Code Node)

## Import und Einrichtung

1. In n8n den Workflow über **⋯ → Import from file…** importieren.
2. Für die Gmail-Nodes eigene Gmail-OAuth2-Credentials hinterlegen.
3. Im Node **„Finale E-Mail versenden“** eine eigene Empfängeradresse eintragen.
4. Den Zeitplan bei Bedarf anpassen und den Workflow veröffentlichen.

Die exportierte Datei enthält keine OAuth-Tokens oder Passwörter. Persönliche Zugangsdaten werden nicht mit versioniert.

## Geplante Weiterentwicklungen

- Nachrichten erst nach erfolgreich versendeter Zusammenfassung als gelesen markieren.
- Fehlerbehandlung und Benachrichtigungen bei fehlgeschlagenen Ausführungen ergänzen.
