<p align="center">
  <img src="assets/logo.svg#gh-light-mode-only" alt="heatbrAIn – Daten für die Wärmewende" width="300">
  <img src="assets/logo-dark.svg#gh-dark-mode-only" alt="heatbrAIn – Daten für die Wärmewende" width="300">
</p>

# Deutsche Adressen

**Offener Datensatz mit allen Adresspunkten (Hauskoordinaten) in Deutschland.**

[![Lizenz: CC BY 4.0](https://img.shields.io/badge/Lizenz-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Datenstand: 08.12.2026](https://img.shields.io/badge/Datenstand-08.12.2026-blue.svg)](#download)


In Deutschland gibt es über 22 Millionen Adressen. Dieser Datensatz enthält **alle
Adresspunkte aller 16 Bundesländer** (inkl. Bayern) einheitlich
mit **Gemeindeschlüssel**, **Gemeindename**, **Ortsteil** und in **Straße**, **Hausnummer** und **Adresszusatz**
getrenntem Adresstext. Er beruht auf den Adressen der [basemap.de](https://basemap.de).

Letzter Datenstand: basemap.de, abgerufen am 08.12.2026.

*[English summary below.](#english-summary)*

## Hintergrund, Feedback-Aufruf und weitere Pläne

Dieser Datensatz ist als Nebenprodukt unserer Gebäude- und Wärmebedarfsdatenbank entstanden. **In unseren** [**heatbrAIn Gebäudedaten**](https://www.heatbrain.eu/building-data) **findet ihr Gebäudedaten, Wärmebedarf, Wärmelast und Sanierungsszenarien für ganz Deutschland.**

Für diese Datenbank brauchten wir Adressdaten für ganz Deutschland mit offener Lizenz. Die
amtlichen Hauskoordinaten veröffentlichen alle Bundesländer außer Bayern jeweils in einem eigenen Portal mit
unterschiedlichen Formaten und Lizenzen.
In der basemap.de sind wir fündig geworden und haben uns entschieden, das Ergebnis
allgemein zugänglich zu machen.

Verbesserungs- und Ergänzungsvorschläge nehmen wir gerne als GitHub-Issue entgegen – oder ihr schreibt uns direkt:

- [heatbrAIn GmbH](https://heatbrain.eu/)
- [Dr.-Ing. Luis Blanco](mailto:luis.blanco@heatbrain.eu), Co-Founder
- [Dr.-Ing. Philip Groesdonk](mailto:philip.groesdonk@heatbrain.eu), Co-Founder

Wir bauen Vorschläge nach Möglichkeit und Kapazität ein. Das könnte zum Beispiel folgende Fragen betreffen:

- Wie können Postleitzahl und amtliche ID deutschlandweit einheitlich integriert werden?
- Welche zusätzlichen Adressparameter wären hilfreich?
- Gibt es Möglichkeiten, auch die Flurstücke zu veröffentlichen?

Wir haben vor, diesen Datensatz im Aktualisierungsturnus unserer Gebäude- und Wärmebedarfsdatenbank regelmäßig zu aktualisieren und ggf. zu verbessern.

## Lagegenauigkeit und Vollständigkeit

Wir haben die Punkte mit den amtlichen Hauskoordinaten von 15 Ländern (alle
außer Bayern) verglichen:

- Der Abstand zwischen basemap.de-Punkt und amtlichem Punkt liegt im Median
  bei 0,14–0,17 m, in Berlin sind die Punkte identisch.
- Mehr als 10 m Abstand haben 2,2 % der Punkte in Niedersachsen, 0,8 % in
  Sachsen und höchstens 0,3 % in allen anderen Ländern.
- Es gibt nur wenige Punkte (insgesamt etwa 100) mit Abständen über 500 m
  in einigen Bundesländern. Ein systematischer Fehler hat sich dabei nicht gezeigt.
- Die Unterschiede zwischen den Datensätzen bezüglich fehlender Adressen sind entweder Pseudoadressen (Qualitätsstufe C in den amtlichen Koordinaten) oder entstehen vermutlich durch abweichende Aktualitäten.

Für Auswertungen auf Gebäude- oder Adressebene reicht die Lage damit in aller
Regel aus.

Für Bayern ist ein solcher Abgleich wegen der fehlenden offenen amtlichen Hauskoordinaten
nicht möglich. Wir gehen dort von einer vergleichbaren Lagegenauigkeit aus.

## Datensatzinhalt

| Spalte | Inhalt | Beispiel | Herkunft |
|---|---|---|---|
| `land` | Länderkürzel | `NW` | basemap.de |
| `gmdschl` | Amtlicher Gemeindeschlüssel (AGS, 8 Stellen) der Gemeinde, in der der Punkt liegt | `05315000` | VG25, Zuordnung durch heatbrAIn |
| `gmd` | Name dieser Gemeinde | `Köln` | VG25 |
| `ort` | Ortsname | `Köln` | basemap.de |
| `ott` | Ortsteil | `Altstadt-Nord` | basemap.de |
| `str` | Straße | `Domkloster` | basemap.de |
| `hnr` | Hausnummer (Zahl als Text, wegen einzelner leerer Einträge und Nummernbereiche) | `4` | aus basemap.de, Zerlegung durch heatbrAIn |
| `adz` | Adresszusatz | leer (bei `Domkloster 2a`: `a`, bei `Dorfstraße 37/7`: `7`) | aus basemap.de, Zerlegung durch heatbrAIn |
| `adresse` | Straße und Hausnummer wie in basemap.de | `Domkloster 4` | basemap.de |
| Geometrie | Lage der Adresse | `POINT (6.95718 50.9413)` | basemap.de, umgerechnet nach WGS84 |

Es gibt keine Kennung (ID), da basemap.de keine enthält und weil wir uns für Bayern, das einzige Bundesland ohne entsprechenden öffentlichen Datensatz, keine ausdenken wollten. Auch in den anderen Ländern konnte keine 100 %ige Übereinstimmung mit den Hauskoordinaten erreicht werden (siehe oben).

## Gemeinde, Ort und Postleitzahl

`gmdschl` und `gmd` werden über die Lage des Punktes in den Gemeindegrenzen
des VG25 (Stand 31.12.2025) bestimmt. 
`ort` ist der Ortsname der basemap.de und kann davon abweichen, z. B. wenn das Feld einen
Teilort der Gemeinde nennt oder für Adressen in der Nähe von Grenzen, wo die VG25-Gemeindegrenzen
nicht genau genug sind und den Punkt der Nachbargemeinde zuordnen.

Die offiziellen Postleitzahlengebiete der Deutschen Post sind leider nicht open data. [Hier](https://hub.arcgis.com/maps/esri-de-content::postleitzahlengebiete-in-deutschland) bei ArcGIS gibt es einen Postleitzahlendatensatz – dieser steht jedoch unter ODbL, was ihn für eine Veröffentlichung lizenzrechtlich inkompatibel mit diesem Datensatz macht. Die mehrmals auftretenden Adressen, die es in vielen größeren Städten oder Gemeinden mit dörflichen Ortsteilen gibt, werden deshalb in diesem Datensatz hier nur mit Orts- und Ortsteilangabe eindeutig. Es bleiben wenige Ausnahmen: 351 Adressen haben mehr als einen Punkt (zusammen 723 Punkte). Die Gründe sind unterschiedlich und aus den Quelldaten nicht eindeutig nachvollziehbar. Wir haben diese Punkte nicht verändert.

## Format

- **Eine Datei pro Bundesland:** GeoJSON (RFC 7946), gzip-komprimiert,
  Punktgeometrie in WGS84 (EPSG:4326) mit 6 Nachkommastellen (ca. 0,1 m).
  Sortiert nach Gemeindeschlüssel, Straße und Hausnummer.
- **Eine Datei für ganz Deutschland:** GeoParquet 1.0 mit denselben Spalten
  und Punkten, Geometrie als WKB in WGS84 (EPSG:4326), zstd-komprimiert. Die
  Länder folgen in der Reihenfolge ihrer Kürzel aufeinander.

## Download

Die Dateien liegen nicht im Repository, sondern als Assets am
[aktuellen Release](https://github.com/heatbrAIn/deutsche-adressen/releases/latest).
Der Link `https://github.com/heatbrAIn/deutsche-adressen/releases/latest/download/<Datei>`
zeigt immer auf die neueste Version.

| Land | Datei | Adresspunkte | Größe |
|---|---|---:|---:|
| Baden-Württemberg | `adresskoordinaten_bw.geojson.gz` | 3.080.485 | 45,0 MB |
| Bayern | `adresskoordinaten_by.geojson.gz` | 3.759.663 | 55,3 MB |
| Berlin | `adresskoordinaten_be.geojson.gz` | 394.301 | 5,6 MB |
| Brandenburg | `adresskoordinaten_bb.geojson.gz` | 864.893 | 12,6 MB |
| Bremen | `adresskoordinaten_hb.geojson.gz` | 176.216 | 2,5 MB |
| Hamburg | `adresskoordinaten_hh.geojson.gz` | 284.338 | 4,1 MB |
| Hessen | `adresskoordinaten_he.geojson.gz` | 1.628.119 | 23,9 MB |
| Mecklenburg-Vorpommern | `adresskoordinaten_mv.geojson.gz` | 517.234 | 7,6 MB |
| Niedersachsen | `adresskoordinaten_ni.geojson.gz` | 2.629.794 | 38,8 MB |
| Nordrhein-Westfalen | `adresskoordinaten_nw.geojson.gz` | 4.446.404 | 64,6 MB |
| Rheinland-Pfalz | `adresskoordinaten_rp.geojson.gz` | 1.401.701 | 20,3 MB |
| Saarland | `adresskoordinaten_sl.geojson.gz` | 334.266 | 4,8 MB |
| Sachsen | `adresskoordinaten_sn.geojson.gz` | 987.516 | 14,6 MB |
| Sachsen-Anhalt | `adresskoordinaten_st.geojson.gz` | 663.788 | 9,8 MB |
| Schleswig-Holstein | `adresskoordinaten_sh.geojson.gz` | 950.533 | 13,7 MB |
| Thüringen | `adresskoordinaten_th.geojson.gz` | 624.412 | 9,2 MB |
| **Summe der Länderdateien** | | **22.743.663** | **332 MB** |
| **Deutschland (GeoParquet)** | `adresskoordinaten_deutschland.parquet` | **22.743.663** | **383,2 MB** |

Prüfsummen: `SHA256SUMS.txt` am Release (`sha256sum -c SHA256SUMS.txt`).

## Lesen

Python (GeoPandas):

```python
import geopandas as gpd

gdf = gpd.read_file("/vsigzip/adresskoordinaten_hb.geojson.gz")
```

GDAL/OGR, z. B. nach GeoPackage:

```
ogr2ogr adresskoordinaten_hb.gpkg /vsigzip/adresskoordinaten_hb.geojson.gz
```

Ohne das Präfix `/vsigzip/` erkennt GDAL die Datei nicht. Alternativ die
Datei entpacken und die `.geojson` in QGIS oder einem
anderen GIS öffnen.

GeoParquet für ganz Deutschland (Python, GeoPandas). Mit `filters` und
`columns` wird nur der benötigte Teil gelesen:

```python
import geopandas as gpd

gdf = gpd.read_parquet("adresskoordinaten_deutschland.parquet")
koeln = gpd.read_parquet(
    "adresskoordinaten_deutschland.parquet",
    columns=["gmdschl", "adresse", "geometry"],
    filters=[("gmdschl", "==", "05315000")],
)
```

Mit GDAL/OGR oder QGIS lässt sich die Datei öffnen, wenn GDAL mit dem
Parquet-Treiber installiert ist.

## Lizenz und Quellenvermerk

Der Datensatz steht unter der
[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
(siehe [LICENSE](LICENSE)). Beide Quellen stehen ebenfalls unter CC BY 4.0.

Bei jeder Nutzung, Weitergabe oder Veröffentlichung dürfte beispielsweise folgender Quellenvermerk alle Pflichten erfüllen:

> Adresskoordinaten: © GeoBasis-DE / [BKG](https://www.bkg.bund.de) (2026)
> [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (basemap.de);
> Gemeindeschlüssel und -namen: © [BKG](https://www.bkg.bund.de) (2026)
> [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), Datenquellen:
> https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/datenquellen_vg25.pdf;
> Aufbereitung: heatbrAIn (2026)
> [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) –
> https://github.com/heatbrAIn/deutsche-adressen

Veränderungshinweis (gefordert vom BKG): Die Daten der basemap.de und des VG25
wurden verändert. Die Adresspunkte wurden aus den Vektorkacheln (Zoomstufe 15)
gelesen, doppelte Punkte entfernt, nach WGS84 umgerechnet, die Hausnummern in
`hnr` und `adz` zerlegt und jedem Punkt Gemeindeschlüssel und Gemeindename des
VG25 (Stand 31.12.2025) zugeordnet.

Die Daten werden ohne Gewähr bereitgestellt.

---

## English summary

> **Open dataset with all address points (house coordinates) in Germany.**

Germany has more than 22 million addresses, but the official house coordinates are
published by each federal state separately, in different formats and under different
licences – and Bavaria does not publish them as open data at all. This dataset brings all
address points together in one consistent format, based on the address layer of
[basemap.de](https://basemap.de) (retrieved 2026-12-08), and adds the official
municipality key and name to every point.

### At a glance

- **Coverage**: All of Germany, 22,743,663 address points
- **Sources**: basemap.de (© GeoBasis-DE / BKG); municipalities from BKG VG25 (as of 2025-12-31)
- **Formats**: One gzipped GeoJSON per federal state (332 MB in total), plus one GeoParquet file for all of Germany (383 MB)
- **Coordinates**: WGS84 (EPSG:4326)
- **Licence**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Updates**: Planned regularly, in step with the update cycle of our building and heat demand database

### Columns

| Column | Content | Example | Source |
|---|---|---|---|
| `land` | State code | `NW` | basemap.de |
| `gmdschl` | Official municipality key (AGS, 8 digits) of the municipality the point lies in | `05315000` | VG25, assigned by heatbrAIn |
| `gmd` | Municipality name | `Köln` | VG25 |
| `ort` | Place name | `Köln` | basemap.de |
| `ott` | Locality / district | `Altstadt-Nord` | basemap.de |
| `str` | Street | `Domkloster` | basemap.de |
| `hnr` | House number (stored as text) | `4` | from basemap.de, split by heatbrAIn |
| `adz` | House number addition | empty (`a` for `Domkloster 2a`, `7` for `Dorfstraße 37/7`) | from basemap.de, split by heatbrAIn |
| `adresse` | Street and house number as in basemap.de | `Domkloster 4` | basemap.de |
| geometry | Location of the address | `POINT (6.95718 50.9413)` | basemap.de, converted to WGS84 |

### Accuracy

- Compared with the official house coordinates of the 15 states that publish them, the
  **median distance is 0.14–0.17 m**; in Berlin the points are identical.
- More than 10 m apart: 2.2 % of the points in Lower Saxony, 0.8 % in Saxony and at most
  0.3 % in every other state.
- For **Bavaria** no such comparison is possible, because there are no open official house
  coordinates. We expect a comparable accuracy.

### Good to know

- **No ID:** basemap.de has none, and we did not want to invent one.
- **No postcodes:** there is no openly licensed postcode dataset compatible with CC BY.
  Addresses are therefore unique only together with `ort` and `ott`; 351 addresses still
  have more than one point (723 points in total), which we left unchanged.
- **Municipality vs. place name:** `gmdschl` and `gmd` come from the point's position
  within the VG25 boundaries. `ort` can differ, e.g. when it names a part of the
  municipality, or near borders where the VG25 boundaries are not precise enough and assign the point to
  the neighbouring municipality.

### Download and quick start

All files are attached to the
[latest release](https://github.com/heatbrAIn/deutsche-adressen/releases/latest), with
checksums in `SHA256SUMS.txt`.

```python
import geopandas as gpd

# one federal state (here: Bremen)
gdf = gpd.read_file("/vsigzip/adresskoordinaten_hb.geojson.gz")

# all of Germany, reading only the rows and columns you need (here: Cologne)
cologne = gpd.read_parquet(
    "adresskoordinaten_deutschland.parquet",
    columns=["gmdschl", "adresse", "geometry"],
    filters=[("gmdschl", "==", "05315000")],
)
```

### Licence and attribution

CC BY 4.0. Please use the attribution given in
[Lizenz und Quellenvermerk](#lizenz-und-quellenvermerk) above.

### About us

This dataset is a by-product of the [heatbrAIn building data](https://www.heatbrain.eu/building-data):
building data, heat demand, heat load and retrofit scenarios for all of Germany.
Suggestions are welcome as a GitHub issue or by email to
[Luis Blanco](mailto:luis.blanco@heatbrain.eu) or
[Philip Groesdonk](mailto:philip.groesdonk@heatbrain.eu).
