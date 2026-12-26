# Velo-Sensoren Zürich – Betriebsstatus

Jupyter-Notebook, das für die automatischen Velo-Zählstellen der Stadt Zürich auswertet, **an welchen Tagen ein Sensor laut Standortliste hätte zählen sollen, aber ausgefallen ist**. Die Beurteilung erfolgt getrennt für jede Fahrtrichtung (`IN` / `OUT`).

Vorschaubild aus dem Notebook zur Ausfallrate der Sensoren im 2026: ![Anteil ausgefallener Sensoren im Verlauf des 2026 von ca. 5% anfangs Jahr bis ca. 20% gegen Jahresende](docs/Funktionsunfaehige_Messrichtungen_2026-12-26.png)

## Was wird ausgewertet?

Eine Messrichtung eines Standorts gilt an einem Tag als **funktionsunfähig**, wenn

1. der Standort an diesem Tag gemäss Standortliste **aktiv** ist, und
2. diese Richtung **keine Daten** liefert (kein einziger Viertelstundenwert), **oder**
3. die Tagessumme der Richtung **unter 1 % des mittleren Tagesvolumens** dieser Richtung im Berichtsjahr liegt.

Das mittlere Tagesvolumen wird pro Sensor und Richtung über die Tage mit Velos (> 0) gebildet. Mit `MITTEL_NUR_TAGE_MIT_VELOS = False` zählen stattdessen alle Tage mit Messwerten.

## Ergebnisse

- Tabelle pro Standort und Richtung (Ausfalltage, Anteil, Ausfälle der letzten 30 Tage), sortiert nach der Summe der Ausfälle beider Richtungen
- Vergleich der beiden Richtungen pro Standort
- Gesamtübersicht und Monatstabelle
- Heatmap (Sensor × Tag) nur mit Sensoren, die im Berichtszeitraum aktiv waren
- Balkendiagramm der Ausfallanteile und Zeitreihe des Anteils defekter Messrichtungen
- CSV-Export der Übersicht und des Tagesstatus (`velo_sensoren_status_<JAHR>_uebersicht.csv`, `…_tage.csv`)

## Datenquellen

| Daten | Quelle |
|---|---|
| Standorte und Sensoren | Geoportal Stadt Zürich: *Standorte der automatischen Fuss- und Velozählungen* (WFS, GeoJSON, `view_eco_standorte`) |
| Verkehrszählungen | Open Data Zürich: *Verkehrszählungen – Werte Fussgänger und Velo* (`<JAHR>_verkehrszaehlungen_werte_fussgaenger_velo.csv`, Viertelstundenwerte) |
| Weitere Infos | https://data.stadt-zuerich.ch/dataset/geo_standorte_der_automatischen_fuss__und_velozaehlungen |

Bitte die Nutzungsbedingungen der Datenquellen beachten. Die Rohdaten sind nicht Teil dieses Repositories, das Notebook lädt sie beim Ausführen selbst herunter.

Bitte nehmt Rücksicht auf die Datenquelle. Der Cache im Notebook verhindert unnötige Downloads - und kann, abhängig von euerer Nutzung, recht umfangreich werden.

## Voraussetzungen

- Python 3.10 oder neuer
- Pakete: `pandas`, `numpy`, `matplotlib`, `requests`, `jupyter`

```bash
pip install pandas numpy matplotlib requests jupyter
```

## Verwendung

```bash
git clone git@github.com:caolaf/velo-sensoren-zuerich.git
cd velo-sensoren-zuerich
jupyter notebook velo_sensoren_status.ipynb
```

Danach «Run All Cells» ausführen. Beim ersten Lauf werden die Daten heruntergeladen (die CSV-Datei ist recht gross).

## Konfiguration

Alle Einstellungen stehen in der ersten Code-Zelle:

| Einstellung | Bedeutung |
|---|---|
| `JAHR` | Berichtsjahr; bestimmt auch die URL der Werte-Datei |
| `SCHWELLE` | Anteil am mittleren Tagesvolumen, unter dem ein Tag als defekt gilt (Standard `0.01`) |
| `MITTEL_NUR_TAGE_MIT_VELOS` | Mittelwert nur über Tage mit Velos (> 0) bilden |
| `FORCE_REFRESH` | Cache ignorieren und alles neu laden |
| `COL_ID`, `COL_VON`, `COL_BIS`, `COL_NAME`, `COL_VELO`, `COL_RICHTUNG_IN`, `COL_RICHTUNG_OUT` | Spalten der Standortliste; bei `None` werden sie automatisch erkannt (Ergebnis siehe Abschnitt 2 des Notebooks) |

## Zwischenspeicher

Heruntergeladene Daten werden im Ordner `Cache/` abgelegt:

| Datei | Neu geladen |
|---|---|
| `bikes-<JAHR>.csv` (laufendes Jahr) | höchstens einmal pro Tag |
| `bikes-<JAHR>.csv` (übrige Jahre) | nur einmalig |
| `locations.json` | höchstens einmal pro Woche |

Der Ordner ist von Git ausgeschlossen (`.gitignore`). Schlägt ein Download fehl, wird eine vorhandene Cache-Datei verwendet.

## Einschränkungen

- Eine Richtung, die bei einem sonst laufenden Standort seit Jahresbeginn komplett ausfällt, kann nicht erkannt werden, weil sie sich nicht von einem Sensor ohne zweite Richtung unterscheiden lässt.
- Ein Standort, der in der Standortliste nicht als Velo markiert ist und im Berichtsjahr nie Velo-Daten geliefert hat, wird nicht berücksichtigt.
- `IN` und `OUT` entsprechen den Bezeichnungen der Werte-Datei. Die Richtungsnamen in der Heatmap stammen aus der Standortliste, sofern entsprechende Spalten vorhanden sind.

## Lizenz

[MIT](LICENSE)
