# 09 · PeakFlow | Vertriebsanalyse und KPI-Validierung

**Jesco-Joachim Schnebel · Advanced Power BI · Onlinegeschäft 2024**  
Power Query · Datenmodellierung · DAX · Row-Level Security · Performance Analyzer

![Umsatz im Onlinegeschäft nach Region](umsatz.svg)

**Woran erkennt der Vertrieb, dass eine Kennzahl auch nach einem Filterwechsel stimmt?** Ich habe die Bestelldaten bereinigt, ein Sternschema aufgebaut und die Kennzahlen anschließend mit Bestellzeilen, regionalen Summen und gezielt gewählten Filterkombinationen abgeglichen.

[Prüfprotokoll der vier Sprints](Validierung.md) · [DAX-Beispiele](Kennzahlen.md) · [Kontrollwerte als CSV](Kontrollwerte.csv)

## 1 · Vom Export zum Bericht

Aus 320 Quellzeilen blieben nach der Bereinigung 305 Bestellungen. Produkt, Kunde und Datum filtern die Bestellungen jeweils über eine aktive 1:n-Beziehung. Die Filter laufen von den Dimensionen zur Faktentabelle.

| Dimension | Schlüssel in der Dimension | Ziel in FactOrders |
|---|---|---|
| DimProduct | ProductSKU | ProductSKU |
| DimCustomer | CustomerID | CustomerID |
| DimDate | Date | OrderDate |

Ich berechne den Umsatz aus Menge und Stückpreis je Bestellposition. Für den durchschnittlichen Bestellwert verwende ich eindeutige Bestellnummern. Die Gegenprobe ergibt 321.150 USD geteilt durch 305 Bestellungen und damit **1.052,95 USD je Bestellung**.

## 2 · Welche Entscheidung unterstützt jede Berichtsseite?

| Seite | Frage | Geprüftes Ergebnis |
|---|---|---|
| Categories | Welchen Anteil haben Fahrräder am Umsatz der gewählten Region? | 58,91 % insgesamt und 61,18 % in Europa |
| Regions | Wie entwickelt sich der Umsatz gegenüber Januar? | Februar 11.730 USD, +60,33 % zum Vormonat, 19.046 USD seit Jahresbeginn |
| Customers | Wer führt das Ranking innerhalb der Auswahl an? | Europa, erstes Quartal 2024, C-0043 mit 12.653 USD auf Rang 1 |

Bei den Kategorien behalte ich die regionale Auswahl im Nenner bei. Beim Ranking vergleiche ich Kunden innerhalb der Auswahl und lasse gleiche Umsätze denselben Rang teilen. Für das Vorjahr bleibt die Anzeige leer, weil der Export erst 2024 beginnt.

## 3 · Interaktion und Szenario

Ein Feldparameter wechselt zwischen Umsatz und Stückzahl. Die separate Kennzahlauswahl fällt bei fehlender oder mehrfacher Auswahl auf Umsatz zurück. Bei einer Preiserhöhung von 10 % ergeben sich rechnerisch 353.265 USD bei unverändert 530 Stück. Der Reset stellt alle Regionen, Umsatz und 0 % Preisänderung wieder her.

## 4 · Wer sieht welche Daten?

| Testidentität in Power BI Desktop | Bestellungen | Umsatz |
|---|---:|---:|
| Europa | 145 | 156.896 USD |
| Nordamerika | 160 | 164.254 USD |
| Direktion | 305 | 321.150 USD |
| Unbekannte Identität | Keine sichtbaren Zeilen | Leer |

Die Rolle RegionalConsumer verwendet die Zuordnung in UserRegion. Ich habe auch den Fall einer unbekannten Identität geprüft. Die Desktop-Aktualisierung wurde getestet. Die Prüfung mit einer Viewer-Identität im Power BI Service bleibt offen.

## 5 · Sollte die Detailtabelle entfallen?

Ich entfernte in einer Vergleichskopie nur die Kategorietabelle und maß dasselbe Balkendiagramm beim Wechsel auf Europa. Der Median sank von 155 auf 147 ms. Die drei Messungen je Variante überlappten deutlich. Ich behielt deshalb die Detailansicht bei. Das [Messprotokoll](Validierung.md) enthält alle sechs Einzelwerte und den Abgleich mit den Exportzeiten.

## Umfang der Veröffentlichung

Die Dokumentation beschreibt die geprüfte Arbeitsmappe `peakflow_advanced_final.pbix`. Die Rohdateien, Benutzerzuordnungen und die PBIX sind hier nicht enthalten. Die [Google-Sheets-Analyse für Q1 2025](https://github.com/jescojoachimschnebel/PeakFlow-Umsatzanalyse-Q1-2025) behandelt einen anderen Zeitraum und Datenbestand.

[Zurück zum Portfolio](https://github.com/jescojoachimschnebel)
