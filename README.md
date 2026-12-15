# Aktien-Cockpit 4.9.11

## Steuerkorrektur als neue Kapitalbuchung
- Neue Buchungsart **Steuerkorrektur** zusätzlich zu Einzahlung, Auszahlung, Gewinn/Verlust und Zinsen.
- Steuerkorrekturen erhöhen das rechnerisch verfügbare Cash und das Gesamtkapital.
- Steuerkorrekturen zählen als Ergebnis zur ETF-Challenge und verringern das noch offene Jahresziel.
- Steuerkorrekturen werden nicht als eigene Einzahlung erfasst.
- Normale Zinszahlungen erhöhen weiterhin das Cash, bleiben aber ausdrücklich von der ETF-Challenge ausgeschlossen.
- Bereits erfasste Buchungen und bestehende Daten bleiben erhalten; die JSON-Importprüfung akzeptiert nun auch Steuerkorrekturen.

## Update
Vor dem Update ein JSON-Backup exportieren. Alle neun Dateien in das GitHub-Pages-Hauptverzeichnis hochladen und vorhandene Dateien ersetzen. Danach die App vollständig schließen und erneut öffnen, damit der neue Service-Worker geladen wird.

## Technische Hinweise
Die lokale Speicherkennung bleibt unverändert, damit vorhandene Daten übernommen werden.


4.9.11: Cash-Abgleich als separate Buchungsart (nur freies Cash; kein Gewinn, keine Einzahlung und keine ETF-Challenge-Wirkung). Steuerkorrektur zählt vollständig einmalig zum freien Cash und zum ETF-Challenge-Ergebnis; normale Zinsen bleiben ausgeschlossen.
