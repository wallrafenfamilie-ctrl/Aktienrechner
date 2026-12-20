# Aktien-Cockpit 5.3.0 – Interactive Cockpit

## Neu in 5.3 – ETF-Vergleich mit Zinseszins
- Theoretisches ETF-Vergleichsdepot mit standardmäßig 7,5 % jährlicher Zielrendite (gewählter Langfrist-Richtwert, angelehnt an MSCI ACWI IMI in EUR: 7,56 % annualisiert seit Ende 1998, Stand 30.10.2026). Kein tatsächlicher ETF-Kursverlauf und keine garantierte Rendite. Vergleich vor persönlichen Steuern; eigene Challenge-Gewinne bleiben nach erfassten Steuern und Gebühren.
- Beide Reiter bleiben: **taggenau** (Standard) verwendet geometrische taggenaue Rendite ab tatsächlicher Einzahlung; **ganzjährig** behandelt alle bekannten Nettoeinzahlungen des jeweiligen Jahres fiktiv als bereits am 1. Januar verfügbar. Daher ist das zweite Modell ausdrücklich kein realistischer Einzahlungszeitpunkt-Vergleich.
- ETF-Vergleichskapital des Folgejahres = vorheriger theoretischer ETF-Wert inkl. Modellgewinnen. Nicht die tatsächlichen Handelsergebnisse bestimmen die Vergleichsbasis. Rendite für Teiljahre: (1 + Jahresrendite)^(Tage / Tage im Kalenderjahr) − 1. Einzahlungsdatum zählt mit; Schaltjahre werden korrekt berücksichtigt. Jahreserträge werden auf Cent gerundet, dann fortgeführt. Nur externe Ein- und Auszahlungen verändern die Vergleichseinlagen. Falls eine Entnahme den theoretisch verfügbaren Wert übersteigt, wird der ungedeckte Betrag negativ fortgeführt und erzielt bis zur Deckung keine positive Rendite.
- Im geöffneten Jahresreiter kann die Rendite unabhängig je Jahr von 0 bis 100 % geändert und auf Standard zurückgesetzt werden. Dieselbe Jahresrendite gilt für beide Modelle; Änderungen berechnen das betreffende Jahr und Folgejahre neu. Alte unveränderte Standardrendite 7 % wird auf 7,5 % migriert; andere gespeicherte Standardrenditen bleiben erhalten.
- Jahresendziel und heutiger Vergleich sind getrennt. Jahres- und Gesamtvergleich zum heutigen Stand = tatsächlich realisierte Nettoergebnisse nach Zusatzkosten minus theoretische Gewinne bis zum gleichen Stichtag. Eigenvergleichswert enthält keine unrealisierte Wertentwicklung und keine normalen Zinsen. Nicht mit dem tatsächlichen Depotmarktwert verwechseln.
- Laufendes Jahresendziel und Folgejahresvorschau unterstellen, dass keine weiteren Kapitalbewegungen hinzukommen. Keine fiktiven monatlichen Einzahlungen hinterlegt. In 2026 beginnt das taggenaue Modell mit der ersten bekannten Einzahlung; kein Gewinnziel für die davor liegende Zeit.
- Zusatzkosten, Überträge und beide Modelle bleiben erhalten: positives Defizit erhöht das Folgejahresziel, ein Überschuss reduziert es. Verluste und Kosten werden nur einmal berücksichtigt, Kosten werden nicht in die theoretische ETF-Rendite kapitalisiert (sie verändern den Vergleich der eigenen Ergebnisse).
- Alle bisherigen Daten, Kosten, Trades, Cashberechnung, Watchlist und Backup-Schlüssel bleiben erhalten. Neue Jahresrenditen sind in JSON-Backups enthalten. Keine persönlichen Daten im Paket.

## Bereits in 5.1 enthalten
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
4. Im Kopf muss 5.3.0 stehen. Die lokale Speicherkennung bleibt unverändert; Daten werden auf demselben Browser/Origin weiter genutzt. Backup nur importieren, falls Daten fehlen.

## Unverändert
Steuerkorrekturen erhöhen das rechnerisch verfügbare Cash und zählen vollständig zur ETF-Challenge; normale Zinszahlungen bleiben von der Challenge ausgeschlossen. Ein- und Auszahlungen, Verkäufe und bestehende Backups behalten ihre bisherige Logik. Keine persönlichen Daten im Paket. Keine Cloud-Synchronisierung.
