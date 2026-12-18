# DAX und Filterkontext

[Projektübersicht](README.md) · [Prüfprotokoll](Validierung.md)

Die folgenden DAX-Beispiele bilden die dokumentierte Rechenlogik nach. Sie sind für das Portfolio rekonstruiert. Feldnamen wie `UnitPrice` sind beim Übertragen mit dem jeweiligen Modell abzugleichen.

## 1 · Jede Bestellposition einmal bewerten

```dax
Total Revenue =
SUMX ( FactOrders, FactOrders[Quantity] * FactOrders[UnitPrice] )

Total Units = SUM ( FactOrders[Quantity] )

Orders = DISTINCTCOUNT ( FactOrders[OrderID] )

Average Order Value = DIVIDE ( [Total Revenue], [Orders] )
```

Der Preis gehört zur jeweiligen Position. Ich multipliziere deshalb zuerst je Zeile und summiere anschließend. Bei 321.150 USD und 305 Bestellungen ergeben sich 1.052,95 USD je Bestellung. Die Division durch 530 Stück würde eine andere Frage beantworten.

## 2 · Was bedeutet „Anteil“?

```dax
Category Share =
DIVIDE (
    [Total Revenue],
    CALCULATE ( [Total Revenue], REMOVEFILTERS ( DimProduct[Category] ) )
)
```

| Auswahl | Zähler für Bikes | Nenner | Anteil |
|---|---:|---:|---:|
| Alle Regionen | 189.174 | 321.150 | 58,91 % |
| Europa | 95.986 | 156.896 | 61,18 % |

Die Regionsauswahl bleibt erhalten. Bei zusätzlicher Beschränkung auf eine einzelne passende SKU kann der Anteil 100 % erreichen. Das ist bei diesem Nenner beabsichtigt.

## 3 · Welche Tage zählen?

```dax
Revenue YTD =
CALCULATE ( [Total Revenue], DATESYTD ( DimDate[Date] ) )

Revenue 30D =
CALCULATE (
    [Total Revenue],
    DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -30, DAY )
)
```

Am 29. Februar 2024 umfasst das 30-Tage-Fenster den 31. Januar bis einschließlich 29. Februar. Eine Übereinstimmung mit dem Februarumsatz allein belegt deshalb die Zeitlogik noch nicht. Als Gegenprobe diente der 1. bis 30. April mit 21.837 USD. Für 2023 fehlen Vergleichsdaten. Ein leeres Vorjahr ist fachlich korrekt.

## 4 · Warum ein Iterator die Menge verfälschen kann

Die Kontrollrechnung über 16 Produkte wiederholte ohne Kontextübergang dieselbe Gesamtsumme von 530 Stück 16-mal. Das Resultat von 8.480 war ein bewusst provozierter Fehler. Ein Measure innerhalb des Iterators übernimmt den jeweiligen Produktkontext.

```dax
Units Check =
SUMX ( VALUES ( DimProduct[ProductSKU] ), [Total Units] )
```

Nur eine einzelne SKU zu prüfen hätte den Fehler verdeckt. Für AC-LGT-612 lieferten beide Varianten 33 Stück.

## 5 · Preisannahme testen

Bei gleichbleibenden Mengen und unverändertem Produktmix entspricht eine Preisanhebung um 10 % einem rechnerischen Mehrumsatz von 32.115 USD. Das Modell enthält weder Nachfrageelastizitäten noch Kosten. Eine Aussage zum Gewinn lässt sich daraus nicht ableiten.
