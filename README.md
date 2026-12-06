# PV-Aufnahmefähigkeit im Mittelspannungsnetz

*Modellstudie mit Python und pandapower · CIGRE-MV-Benchmarknetz, stationäre Lastflussszenarien*

![Python 3.11](https://img.shields.io/badge/Python-3.11-blue) ![pandapower 3.2.1](https://img.shields.io/badge/pandapower-3.2.1-orange) ![Lizenz MIT](https://img.shields.io/badge/Lizenz-MIT-green)

## Auf einen Blick

**Frage.** Wie viel zusätzliche PV-Leistung nimmt ein 20-kV-Benchmarknetz bei verteilter Einspeisung auf, und welches Kriterium begrenzt zuerst?

**Ergebnis im Modell.** Bei Verteilung auf 11 Anlagen und voller Gleichzeitigkeit sind 10,2 MW zusätzliche PV zulässig. Ab 10,3 MW überschreitet die höchste Leitungsauslastung 100 %, während die höchste Spannung mit 1,0434 pu noch unter 1,05 pu liegt. Eine feste Begrenzung der Einspeisung auf 70 % erhöht die installierbare Bruttoleistung auf 14,6 MW. Die wirksame Einspeisung an der Grenze bleibt mit 10,22 MW praktisch gleich.

| Kennzahl | Wert | Bedeutung |
| --- | --- | --- |
| Zulässige PV ohne Begrenzung | **10,2 MW** | ab 10,3 MW Leitung über 100 % |
| Zulässige PV mit 70 % | **14,6 MW** | brutto; 10,22 MW wirksam |
| Höchste Spannung bei 10,3 MW | **1,0434 pu** | Grenze 1,05 pu |

![Die höchste Leitungsauslastung sinkt mit wachsender PV zunächst von 70 % auf unter 20 % und steigt danach; ohne Begrenzung wird 100 % kurz oberhalb von 10 MW überschritten, mit 70-%-Begrenzung kurz unterhalb von 15 MW.](results/figures/hosting_capacity_leitung_vs_pv_mw.png)

*Grobes Raster in 1-MW-Schritten; die Grenzwerte im Text stammen aus dem feinen Raster in 0,1-MW-Schritten.*

**Grenzen.** Benchmarknetz mit auf 75 % skalierter Last, stationäre Momentaufnahmen ohne Zeitreihen und ohne Blindleistungsregelung der Wechselrichter. Ohne Jahresenergierechnung lässt sich aus der Begrenzung kein Energiegewinn ableiten.

[Kurzfassung (PDF)](results/reports/P2_PV_Kurzbericht.pdf) · [Notebook als PDF](results/reports/P2_PV_Hosting_Capacity.pdf) · [Notebook](notebooks/P2_PV_Hosting_Capacity.ipynb)

<details>
<summary><b>English summary</b></summary>

This model study estimates the PV hosting capacity of the CIGRE medium-voltage benchmark grid in pandapower with all loads scaled to 75%. With PV distributed over 11 units and full simultaneity, 10.2 MW of additional PV is acceptable; from 10.3 MW the maximum line loading exceeds 100% while the maximum voltage is still 1.0434 pu. A fixed 70% feed-in limit raises the installable gross capacity to 14.6 MW, but the effective feed-in at the limit stays almost unchanged at 10.22 MW. The study uses steady-state snapshots without time series or reactive power control and gives no annual energy figures.

</details>

## Fragestellung und Vorgehen

Grundlage ist das pandapower-Netz `create_cigre_network_mv(with_der=False)` mit 15 Knoten, zwei 25-MVA-Trafos 110/20 kV und 1,03 pu am Netzanschluss. Mit den ursprünglichen Lasten ist der Trafo im Ausgangszustand zu 101,4 % ausgelastet, die niedrigste Spannung beträgt 0,923 pu. Alle Lasten werden deshalb auf 75 % skaliert. Das ist der höchste geprüfte Faktor in 0,05-Schritten, bei dem Trafoauslastung und niedrigste Spannung im Ausgangszustand die Grenzen einhalten. [Skalierungsraster](results/tables/reference_scaling_sweep.csv)

PV-Anlagen sind statische Erzeuger (`sgen`) ohne Blindleistung. Für die Aufnahmefähigkeit wächst die gesamte PV-Leistung, verteilt auf 11 feste Kandidatenknoten, mit GF 1,0 von 0 bis 20 MW. Kritisch sind eine Spannung über 1,05 pu oder unter 0,95 pu sowie eine Leitungs- oder Trafoauslastung über 100 %. Als Warnung gelten eine Spannung über 1,03 pu und eine Leitungsauslastung über 80 %.

| Szenario | PV brutto | GF | PV wirksam | Platzierung |
| --- | --- | --- | --- | --- |
| S0 Referenzfall | 0 MW | – | 0 MW | – |
| S1 | 8 MW | 0,5 | 4 MW | verteilt |
| S2 | 16 MW | 0,75 | 12 MW | verteilt |
| S3 Stressfall | 24 MW | 1,0 | 24 MW | schwaches Netzende |
| S3-M (70 %) | 24 MW | 1,0 | 16,8 MW | schwaches Netzende |

[Szenariotabelle](results/tables/scenario_summary.csv)

## Ergebnisse

### Grenze bei verteilter Einspeisung

Mit wachsender PV sinkt die höchste Leitungsauslastung zunächst von 70,1 % auf 18,6 % bei 4 MW. Danach steigt sie wieder. Bei 10,2 MW beträgt sie 99,25 %, bei 10,3 MW 100,72 %. Die höchste Spannung bleibt bis 8 MW bei 1,03 pu und erreicht bei 10,3 MW 1,0434 pu. Die Grenze von 1,05 pu wird zwischen 11 und 12 MW überschritten. Die Trafoauslastung sinkt im Raster von 74,8 % auf 49,3 % bei 20 MW. Am Netzanschluss bleibt bis 20 MW ein Bezug aus der 110-kV-Ebene; eine Rückspeisung tritt im untersuchten Bereich nicht auf. [Feines Raster](results/tables/hosting_sweep_without_mitigation_fine.csv) · [Grobes Raster](results/tables/hosting_sweep_without_mitigation.csv)

![Die höchste Knotenspannung bleibt bis 8 MW bei 1,03 pu und überschreitet 1,05 pu ohne Begrenzung zwischen 11 und 12 MW, mit 70-%-Begrenzung zwischen 16 und 17 MW.](results/figures/hosting_capacity_spannung_vs_pv_mw.png)

*Höchste Knotenspannung im groben Raster, ohne und mit 70-%-Begrenzung.*

### Szenarien und Stressfall

| Szenario | Max. Spannung | Max. Leitung | Max. Trafo | Bewertung |
| --- | --- | --- | --- | --- |
| S0 | 1,0300 pu | 70,1 % | 74,8 % | unkritisch |
| S1 | 1,0300 pu | 18,6 % | 61,5 % | unkritisch |
| S2 | 1,0544 pu | 125,7 % | 54,6 % | kritisch |
| S3 | 1,1337 pu | 366,8 % | 63,0 % | kritisch |
| S3-M | 1,1048 pu | 245,8 % | 63,0 % | kritisch |

In S2 sind Spannung und Leitungsauslastung gleichzeitig überschritten. Die Ergebnistabelle nennt als ersten Grenztyp nur „Überspannung“, weil die Auswertung gleichzeitige Verletzungen auf eine Kennzeichnung reduziert. Im Stressfall bleiben Spannung und Leitungsauslastung auch mit 70-%-Begrenzung deutlich über den Grenzen. Der Stressfall verwendet andere Knoten als das Raster zur Aufnahmefähigkeit; beide Ergebnisse sind nicht direkt vergleichbar.

### Feste Begrenzung auf 70 %

Mit Begrenzung sind 14,6 MW brutto zulässig (10,22 MW wirksam, Leitung 99,54 %). Bei 14,7 MW brutto (10,29 MW wirksam) liegt die Leitung bei 100,58 %. Die Begrenzung ändert nur das Verhältnis von installierter zu eingespeister Leistung; die zulässige wirksame Einspeisung bleibt bei rund 10,2 MW. Wie viel Energie dabei abgeregelt würde, beantwortet die Studie nicht. [Feines Raster mit Begrenzung](results/tables/hosting_sweep_with_mitigation_fine.csv)

Ein ergänzendes grobes Raster mit GF 0,6, 0,8 und 1,0 zeigt dasselbe Muster: Die Bruttoleistung an der ersten Grenze ändert sich stark (18, 13 und 11 MW), die wirksame Leistung liegt bei 10,4 bis 11,0 MW. [GF-Vergleich](results/tables/gf_limit_summary.csv)

## Validierung

Das Notebook wurde in einem separaten Verzeichnis erneut ausgeführt. Die zehn dabei erzeugten Ergebnistabellen stimmten mit den Dateien im Repository überein.

Handrechnung der wirksamen Leistung: 14,7 MW × 0,70 = 10,29 MW an der Grenze mit Begrenzung, 16 MW × 0,75 = 12 MW in S2. Beide Werte stimmen mit den [Ergebnistabellen](results/tables/final_results_summary.csv) überein.

Eine Vergleichsrechnung mit einem anderen Programm, eine Konvergenzprüfung je Lastfluss und automatisierte Tests sind nicht Teil der Studie.

## Grenzen und offene Punkte

- Das Benchmarknetz bildet kein reales Versorgungsgebiet ab. Die Lastskalierung auf 75 % ist eine gewählte Betriebsannahme ohne Messbezug. Bei der Wahl wurden nur Trafoauslastung und niedrigste Spannung geprüft.
- Die Ergebnisse sind stationäre Momentaufnahmen. GF 1,0 im Raster ist eine ungünstige Annahme; Zeitreihen und eine Jahresenergierechnung fehlen.
- Ohne Blindleistung der Wechselrichter (keine Q(U)- oder cos-φ-Regelung) wird die Spannungsanhebung eher überschätzt.
- Gleichzeitige Grenzverletzungen erhalten nur eine Kennzeichnung, und die Grenzvergleiche verwenden gerundete Werte.
- Eine Prüfung nach VDE-AR-N 4110 oder nach Regeln eines Netzbetreibers sowie eine Kostenbewertung finden nicht statt.

## Reproduktion

Voraussetzung ist Python 3.11. Im Projektverzeichnis unter Linux:

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab notebooks/P2_PV_Hosting_Capacity.ipynb
```

„Run All“ rechnet alle Szenarien und Raster und schreibt die Tabellen und Grafiken nach `results/`. Die Kurzfassung wird aus der [LaTeX-Quelle](results/reports/P2_PV_Kurzbericht.tex) erzeugt.

## Projektstruktur

```text
notebooks/    Ausführbare Studie (Jupyter)
results/
  tables/     Ergebnistabellen (CSV)
  figures/    Grafiken
  reports/    Kurzfassung (PDF und LaTeX) und Notebook als PDF
```

## Quellen und Lizenz

- Netzmodell: `create_cigre_network_mv(with_der=False)` aus [pandapower](https://www.pandapower.org/) (BSD-3-Clause). Quelle des Netzes ist der Abschlussbericht der CIGRE Task Force C6.04.02, „Benchmark Systems for Network Integration of Renewable and Distributed Energy Resources“, Technical Brochure 575, 2014. [Dokumentation der CIGRE-Netze](https://pandapower.readthedocs.io/en/latest/networks/cigre.html)
- Der projekteigene Code steht unter der [MIT-Lizenz](LICENSE).
