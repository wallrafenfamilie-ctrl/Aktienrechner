# Aktien-Cockpit 5.1.0 – Interactive Cockpit

## Neu in 5.1
- Budget und Stückzahl sind im Kaufrechner und im Watchlist-Rechner automatisch gekoppelt. Die zuletzt geänderte Größe gibt die Berechnungsart vor. Bei Budgetberechnung werden ganze Stücke inklusive Kaufgebühr gekauft; Restbudget wird angezeigt. Stückzahlen lassen sich bei Bedarf auch exakt eingeben.
- Kursziele 3, 5, 8, 10, 12, 15, 18 und 20 %, individuelles Kursziel, Wunsch-Nettogewinn, Stop und Trailing, Chance/Risiko. Schieberegler und direkte Zahleneingabe; Ergebnisse aktualisieren sich sofort.
- Unter Gekauft: Kursziele & Nettogewinne direkt mit offenem Bestand und anteiligen Kaufgebühren. Kein Wechsel in die Watchlist nötig.
- Meine Aktienhistorie mit bisherigen Käufen und Nettoverkäufen, auch über getrennte Positionen hinweg, sofern Wertpapierkennungen bzw. Namen eindeutig sind.
- Gesamt-Break-even je Aktie im Bereich Erfolg: bisheriges realisiertes Nettoergebnis mit offenen Kaufkosten verbinden, Wunsch-Gesamtgewinn wählen. Auto-Auswahl aus offenen Positionen oder manuelle Eingabe. Nicht zugeordnete Steuerkorrekturen werden nicht einzelnen Aktien zugerechnet.
- Erklärungen zu den Handelsstrategien, Schieber im Nachkauf-Simulator, Live-Vorschau bei Stop- und Gewinnplanung.
- CSV-Verkaufsprüfung erkennt negative Stückzahlen im Export und verlangt eine passende Wertpapieridentität. Käufe werden weiterhin nicht einzeln abgeglichen.

Die neuen Rechner sind Simulationen und ändern keine Buchungen. Zukünftige Steuern sind Schätzungen; im neuen Rechner kann alternativ ohne weitere Steuer gerechnet werden. Nicht automatisch berücksichtigt sind Verlusttöpfe, Freibeträge und Spread. Ausführungskurse sind nicht garantiert.

## Update auf GitHub Pages
1. In der bisherigen App zuerst ein aktuelles JSON-Backup exportieren.
2. ZIP entpacken und alle neun Dateien im vorhandenen GitHub-Pages-Hauptverzeichnis ersetzen. Den Repository-Pfad nicht ändern.
3. GitHub Pages veröffentlichen lassen, App komplett schließen, erneut öffnen und gegebenenfalls aktualisieren.
4. Im Kopf muss 5.1.0 stehen. Die lokale Speicherkennung bleibt unverändert; Daten werden auf demselben Browser/Origin weiter genutzt. Backup nur importieren, falls Daten fehlen.

## Unverändert
Steuerkorrekturen erhöhen das rechnerisch verfügbare Cash und zählen vollständig zur ETF-Challenge; normale Zinszahlungen bleiben von der Challenge ausgeschlossen. Ein- und Auszahlungen, Verkäufe und bestehende Backups behalten ihre bisherige Logik. Keine persönlichen Daten im Paket. Keine Cloud-Synchronisierung.
