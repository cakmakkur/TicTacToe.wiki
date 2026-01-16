TicTacToe Dokumentation

Das Kanban-Board besteht aus den Spalten Backlog, Development, Testing, Code Review und Done.
Jede User Story wird als eigene Karte mit eindeutiger ID angelegt.
Beim Start der Bearbeitung wird die Karte auf „Development“ verschoben und ein Feature-Branch erstellt.
Nach Abschluss der Implementierung wird ein Pull Request erstellt und die Karte auf „Code Review“ verschoben.
Nach erfolgreichem Merge und CI/CD-Build wird die Karte auf „Done“ gesetzt.