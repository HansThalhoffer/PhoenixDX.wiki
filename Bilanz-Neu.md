Die Bilanz ist in mehrere Teile untergliedert. Truppen und Goldbesitz befinden sich nun in unterschiedlichen Fenstern.

# Beschreibung des Fensters „Schatzkammer“
Am unteren Rand des Fensters befinden sich zwei **Tabs**, mit denen der Benutzer zwischen verschiedenen Ansichten wechseln kann:
- **Historische Bilanzen**: Zeigt das Diagramm mit den finanziellen Entwicklungen über die Monate hinweg.
- **Schenkungen**: Vermutlich eine separate Ansicht für detaillierte Informationen über erhaltene oder gegebene Schenkungen.

![image](https://github.com/user-attachments/assets/0318e487-f814-4610-8306-ee6c8dc9be28)
## 1. **Historische Bilanzen**
Das Fenster „Schatzkammer“ bietet eine grafische Darstellung der historischen Entwicklungen von Einnahmen, Ausgaben und Vermögenswerten im Reich über mehrere Monate hinweg. Es dient zur Analyse von Trends und Ereignissen, die den Reichsschatz beeinflusst haben. Das Diagramm zeigt ein **Liniendiagramm** mit verschiedenen Datenpunkten, die durch Symbole hervorgehoben werden. Auf der **x-Achse** sind die Monate dargestellt, und auf der **y-Achse** werden die Geldbeträge angezeigt.

#### Angezeigte Daten:
Die dargestellten Werte beziehen sich auf den Reichsschatz und andere finanzielle Aktivitäten:
- **Reichsschatz** (blaue Linie mit Kreisen): Der aktuelle Stand des Vermögens in jedem Monat.
- **Einnahmen** (grünes Symbol): Beträge, die in den Schatz hinzugefügt wurden.
- **Schenkungen erhalten** (gelbes Quadrat): Beträge, die durch Schenkungen ins Reich kamen.
- **Plünderungen** (orangefarbenes Quadrat): Einnahmen aus Plünderungen.
- **Verschenkt** (pinkes Dreieck): Geldbeträge, die aus dem Schatz verschenkt wurden.
- **Verrüstet** (lila Dreieck): Beträge, die aufgrund von Verrüstungen verloren gingen.

#### Tooltip
Wenn ein Datenpunkt im Diagramm angeklickt oder ausgewählt wird, erscheint ein **Tooltip**, der zusätzliche Details zum Monat und den einzelnen Kategorien anzeigt. In diesem Beispiel sind die Informationen für **Monat 125**:
- **Reichsschatz**: Gesamtmenge
- **Verrüstet**: Gold ausgegeben für Rüstgüter
- Andere Kategorien (z. B. „Einnahmen“, „Schenkungen erhalten“, „Plünderungen“, „Verschenkt“): Keine Daten vorhanden (`NaN`).
---

## 2. **Schenkungen**

Der Tab „Schenkungen“ bietet eine tabellarische Übersicht über alle erhaltenen und gegebenen Schenkungen innerhalb des Reiches. Die Tabelle enthält Details zu den einzelnen Transaktionen, einschließlich der beteiligten Parteien, der Beträge und des Monats, in dem die Schenkung stattfand.

### Spalten der Tabelle

Die Tabelle ist in mehrere Spalten unterteilt, die folgende Informationen anzeigen:

1. **Bezeichner**: Eine numerische Kennung für jede Transaktion, sortiert in absteigender Reihenfolge (höhere Nummern entsprechen neueren Transaktionen).
2. **Schenkung bekommen**: Gibt die Menge (in Zahlen) an, die von der jeweiligen Partei als Schenkung erhalten wurde. In den dargestellten Daten beträgt dieser Wert immer **0**.
3. **Schenkung bekommen (Name)**: Der Name der Partei, die die Schenkung erhalten hat. In diesem Beispiel ist dies immer **Theostelos**.
4. **Schenkung an**: Der Betrag, der von der angegebenen Partei geschenkt wurde.
5. **Schenkung an (Name)**: Der Name der Partei, an die die Schenkung erfolgte.
6. **Monat**: Der Monat, in dem die jeweilige Schenkung durchgeführt wurde.

***

## 3. TODO **Erwartete Einnahmen**

Der Tab zeigt eine Liste von Geländetypen und deren jeweilige Einnahmen in Goldstücken (GS). Die Informationen sind in drei Spalten organisiert:
- **Geländetyp**: Der Name des Geländes und die Einnahmen pro Einheit (z. B. „Tiefland (1000 GS)“).
- **Einheitenanzahl**: Eine Eingabespalte, in der der Benutzer die Anzahl der besetzten Geländeeinheiten eingeben kann.
- **Einnahmen**: Automatisch berechnete Gesamteinnahmen basierend auf der Anzahl der Einheiten und dem Basiswert des Geländetyps.

#### Aufgelistete Geländetypen:
1. Tiefland (1000 GS)
2. Tieflandwald (800 GS)
3. Tieflandwüste (300 GS)
4. Tieflandsumpf (300 GS)
5. Hochland (800 GS)
6. Bergland (500 GS)
7. Gebirge (200 GS)
8. Burgen (1000 GS)
9. Städte (2000 GS)
10. Festungen (3000 GS)
11. Hauptstadt (5000 GS)
12. FSHpst (6000 GS)

Am unteren Ende dieses Bereichs befindet sich ein Feld für die **Gesamteinnahmen**, in dem die Summe aller Geländeeinnahmen angezeigt wird. 
