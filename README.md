# Eingangsrechnungen mit n8n auf Rechenfehler prüfen

Fünf fiktive Belege, drei Nodes, keine Zugangsdaten. Dieser kleine Workflow zeigt, wie man unplausible Rechnungsbeträge vor der Weiterverarbeitung markiert. Er sendet keine Daten und legt keine Buchungen an.

## Ausprobieren

1. [summencheck.json](summencheck.json) herunterladen und in einen leeren n8n-Workflow importieren. Die JavaScript-Code-Node muss verfügbar sein.
2. Manuell starten und in „Summen vergleichen“ die Ausgabe ansehen.
3. Im zweiten Knoten bei C den Bruttowert von 47500 auf 47600 Cent ändern und neu starten. C sollte nun rechnerisch stimmen.

| Beispiel | Erwartete Ausgabe |
|---|---|
| A · 400 € netto plus 76 € | Rechnerisch stimmig |
| B · 100 € netto plus 7 € | Rechnerisch stimmig |
| C · 400 € plus 76 €, angegeben sind 475 € | Summe weicht ab |
| D · gemischte Sätze | Steuersatz prüfen |
| E · fehlender Steuerbetrag | Centbeträge prüfen |

## Übernahme in eigene Testabläufe

Der letzte Knoten erwartet pro Beleg ein Element mit waehrung (EUR), netto, steuer und brutto (nichtnegative ganze Centbeträge bis 10¹²) sowie satz (7 oder 19 als Zahl). Das Ergebnis steht in ergebnis, die einzelnen Hinweise in gruende. Die Steuer wird einmal auf Basis des gesamten Nettowerts gerundet. Bei Rundung pro Position können Abweichungen korrekt sein.

Der Test verarbeitet bereits extrahierte Werte. Er liest weder XML noch PDF, erkennt keine Dubletten und prüft keine gesetzlichen Anforderungen. Bitte nur mit synthetischen Testdaten ausprobieren.

## Was passiert nach dem Summencheck?

[Den Belegtest herunterladen](belegtest.json) und in einen eigenen leeren n8n-Workflow importieren. Starte ihn manuell und öffne die Ausgabe von „Explain the next review step“. Die fünf Fälle sind unabhängig voneinander und verwenden Beispielwerte in Cent. Der bisherige Summencheck bleibt unverändert.

| Fall | Beispiel | Erwartete Ausgabe |
|---|---|---|
| A | 400 € netto und 76 € Steuer, 476 € brutto | CANDIDATE · Original und Lieferant prüfen |
| B | Dieselben Beträge, aber 475 € brutto | REVIEW · 100 Cent Differenz |
| C | 100 € zu 7 % und 100 € zu 19 % | REVIEW · zwei Steuersätze |
| D | Dieselbe Datei wurde bereits verarbeitet | SKIP · überspringen |
| E | Die vorige Übergabe ist ungeklärt | HOLD · zuerst im Zielsystem nachsehen |

Ändere im zweiten Knoten bei B den Wert 47500 auf 47600 und starte erneut. Nun kommen A und B für eine weitere Prüfung infrage. Bei C bleibt die Summe trotz richtigem Bruttobetrag ein Sonderfall für die Vorlage.

Das Beispiel setzt die Dateistatus für D und E künstlich. Es liest keine Dateien, speichert keine Prüfsummen, erkennt selbst keine Dubletten und legt keine Belege an. Die Beispielrechnung wird auf Belegebene gerundet. Andere Rundungsverfahren können abweichen. Verwende nur Testdaten.

Wie der Import mit Originaldatei funktioniert, zeigen die Anleitungen für [Lexware Office](https://rechnungsfenster.de/wissen/zugferd-n8n-lexware-office) und [sevdesk](https://rechnungsfenster.de/wissen/zugferd-n8n-sevdesk).

## Vom Summencheck zum Belegentwurf

Wie kommt die ZUGFeRD-Datei aus dem Postfach mit dem Original in die Buchhaltung? Probieren Sie die Musterrechnung aus Beispiel A mit dem passenden Praxisratgeber aus.

- [Lexware Office mit n8n – Entwurf anlegen und PDF zuordnen](https://rechnungsfenster.de/wissen/zugferd-n8n-lexware-office)
- [sevdesk mit n8n – Konto auswählen, PDF hochladen und Entwurf speichern](https://rechnungsfenster.de/wissen/zugferd-n8n-sevdesk)

## Weiterführendes Projekt

Wir entwickeln [Rechnungsfenster](https://rechnungsfenster.de/automatisierung). Unser kostenpflichtiges n8n-Paket verarbeitet Eingangsrechnungen aus dem Postfach und erstellt Entwürfe mit Originaldatei für Lexware Office oder sevdesk 2.0. Das Beispiel hier funktioniert eigenständig.
