# PeakFlow Validierungs- und Übergabenotiz

Jesco-Joachim Schnebel · Advanced Power BI · aktualisiert am 03.12.2026

**Bericht:** `peakflow_advanced_final.pbix` setzt das Projekt aus S1–S3 fort. Categories beantwortet, welche Produktkategorien zum Umsatz beitragen. Regions zeigt die Umsatzentwicklung und Periodenvergleiche. Customers zeigt, welche Kunden innerhalb einer Auswahl den höchsten Umsatz erzielen.

## Checkpoint 1 · Modell und Filterkontext

Aus 320 Quellzeilen bleiben nach der Bereinigung 305 Bestellungen. Die aktiven 1:n-Beziehungen filtern in eine Richtung von DimProduct (ProductSKU), DimCustomer (CustomerID) und DimDate (Date) zu FactOrders (ProductSKU, CustomerID, OrderDate).

- **Measures:** Total Revenue summiert mit SUMX je Bestellzeile Menge × Stückpreis. Total Units summiert Quantity. Die Bestellanzahl zählt unterschiedliche OrderID. Average Order Value teilt Umsatz durch Bestellanzahl.
- **Geprüft:** 321.150 USD, 305 Bestellungen und 530 Stück ohne Filter. Europe: 156.896 USD. North America: 164.254 USD. Bei Europe liefert die Nordamerika-Benchmark durch Ersetzen des Regionsfilters 164.254 USD. Die Variante mit KEEPFILTERS bildet eine leere Schnittmenge.
- **Entscheidung zum Nenner:** Category Share hebt den Kategoriefilter auf und erhält Region und eine separate SKU-Auswahl. Bikes: 58,91 % gesamt, 61,18 % in Europe. Mit Europe und AC-LGT-612 ergeben beide geprüften Anteil-Varianten 100 %. Ein Nenner über alle Regionen würde eine andere Frage beantworten, nämlich den Beitrag zum regionsübergreifenden Umsatz.

## Checkpoint 2 · Zeitvergleich und Rangfolge

- **Regions:** Februar 11.730 USD, Januar 7.316 USD, YTD Februar 19.046 USD und MoM 60,33 % in der Anzeige. Revenue YTD wertet Total Revenue über DATESYTD aus. In der Berechnungsgruppe gibt Current das gewählte Measure zurück, YTD wertet es über das Jahr bis zum Stichtag aus. Der Vorjahresvergleich bleibt leer, weil 2023 fehlt.
- **Rollierende 30 Tage:** 31.01.–29.02.2024 ergeben 11.730 USD laut Karte und Bestelldetails. Die DAX-Gegenprobe für 01.–30.04.2024 ergibt 21.837 USD.
- **Customers:** Europe und Q1 2024 ergeben für C-0043 Rang 1 mit 12.653 USD. Das Ranking vergleicht CustomerIDs innerhalb der Auswahl. Gleiche Umsätze teilen sich einen Rang.

## Checkpoint 3 · Interaktion und Preisszenario

- Der Feldparameter wechselt zwischen Umsatz und Stückzahl. Die separate Kennzahlauswahl verwendet SELECTEDVALUE und SWITCH. Gelöschte und mehrfache Kennzahlauswahl ergaben Revenue und 321.150 USD ohne Regionsfilter. Ohne passende Bestellungen ergab die DAX-Prüfung BLANK.
- **Szenario:** 0 % ergibt 321.150 USD. +10 % ergibt 353.265 USD, also +32.115 USD bei 530 Stück. Die Schaltfläche Reset stellt alle Regionen, Revenue, Total Revenue und 0 % wieder her.
- **Annahmen:** Nur Onlinebestellungen 2024, keine Kostendaten. Das Szenario hält Mengen und Produktmix konstant und berechnet die rechnerische Umsatzwirkung.

## Checkpoint 4 · Sicherheit, Aktualisierung und Performance

**Desktop-Rollentests mit RegionalConsumer:** Europe 156.896 USD / 145 Bestellungen. North America 164.254 USD / 160 Bestellungen. Director 321.150 USD / 305 Bestellungen. Unbekannte Identität: keine Bestellzeilen und leere Kennzahlen. FactOrders wird anhand der Regionszuordnung in UserRegion gefiltert. UserRegion zeigt innerhalb der Rolle nur die Zuordnungen der Testidentität.

**Quelle und Refresh:** Die Finaldatei nutzt `peakflow_online_orders_dirty.csv` und `user_region_training.csv` aus dem lokalen Projektordner. Für einen Refresh auf einem anderen Rechner beide CSVs aus dem Abgabeordner herunterladen und unter Datei → Optionen und Einstellungen → Datenquelleneinstellungen neu zuordnen. Danach Start → Aktualisieren und auf Übersicht bei beendeter Rollenansicht 321.150 USD / 305 / 530 prüfen. Desktop-Refresh nach Umstellung bestätigt. Bei einer historischen Korrektur den berichtigten Export vollständig neu importieren und den betroffenen Zeitraum abstimmen. Service-Refresh und Zugriff mit autorisierter Viewer-/App-Identität stehen aus. Vorgesehen ist Viewer-/App-Zugriff mit RegionalConsumer.

**Performance – kontrollierter Vergleich vom 03.12.2026:** Auf Categories wurde ausschließlich die Kategorietabelle aus der Kandidatenkopie entfernt. Die übrigen Visualdefinitionen auf dieser Seite sind gegenüber der Baseline unverändert. Ausgangslage: alle Regionen, Total Revenue, Revenue, keine SKU-Auswahl und 0 % Preisanpassung. Gemessen wurde jeweils dasselbe Balkendiagramm „Umsatz nach Produktkategorie (USD)“ (Visual-ID `819718923300eec80033`) beim Wechsel von allen Regionen zu Europe. Pro Datei wurden drei Europe-Wechsel aufgezeichnet; dazwischen wurde Europe abgewählt und das vollständige Laden abgewartet. Die Rückwechsel auf alle Regionen sind im Export enthalten, werden aber nicht als Europe-Messungen ausgewertet.

| Variante | Angezeigte Gesamtdauer der drei Europe-Wechsel | Median |
| --- | --- | --- |
| Baseline | 220 / 125 / 155 ms | 155 ms |
| Candidate | 211 / 147 / 114 ms | 147 ms |

Die erste Messung und die beiden Wiederholungen werden getrennt erkennbar beibehalten; eine geleerte Cache-Ausgangslage wurde nicht nachgewiesen. Die erste Messung weist in beiden Varianten 5 ms DAX-Abfragezeit aus. In den Wiederholungen ist keine separate DAX-Abfragezeit ausgewiesen; dies wird nicht als gemessene 0 ms interpretiert.

**Evidenz:** `Performance_Baseline_2026-12-03.json` und `Performance_Candidate_2026-12-03.json` sowie die während der Prüfung abgelesenen Screenshots. Aus den Start-/Endzeitpunkten der Visual-Container ergeben sich Baseline 220 / 124 / 155 ms und Candidate 210 / 146 / 114 ms. Die Abweichung zur Oberfläche beträgt höchstens 1 ms; die Tabelle verwendet durchgehend die angezeigten Werte. Die Europe-Ereignisse sind jeweils das erste, dritte und fünfte Ereignis dieses Visuals. Die älteren Exporte `1_`, `2_` und `3_PowerBIPerformanceData.json` gehören zur früheren Messreihe und sind nicht die Grundlage dieses Vergleichs.

**Korrektheit:** Ohne Regionsfilter zeigen beide Varianten 321.150 USD, mit Europe 156.896 USD. Im Candidate wurden für Europe zusätzlich Bikes 95.986 USD, Components 48.881 USD, Accessories 6.152 USD und Clothing 5.877 USD bestätigt. Die Werte summieren sich auf 156.896 USD. Ohne Regionsfilter beträgt der Bikes-Umsatz 189.174 USD.

**Bewertung und Entscheidung:** Der angezeigte Median des Candidate liegt 8 ms (rund 5,2 %) unter der Baseline. Die Laufzeitbereiche überlappen deutlich, und drei Durchläufe je Variante belegen keinen verlässlichen dauerhaften Performancevorteil. Deshalb bleibt die Kategorietabelle als nützliche Detailansicht in der Finaldatei erhalten. Der Vergleich dokumentiert eine geprüfte Änderung mit unveränderten Ergebnissen, keine zugesicherte Beschleunigung.
