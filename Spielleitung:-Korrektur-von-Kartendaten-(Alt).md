Dieses Fenster wird von der Spielleitung genutzt, um die Daten eines **Kleinfeldes** in der Spielkarte zu pflegen und zu korrigieren. Es bietet die Möglichkeit, Details wie Gelände, zugehörige Reiche, Rüstorte, Baupunkte und Flussverbindungen zu bearbeiten. Zudem erlauben die Tabs „BW1“ und „BW2“ die Korrektur von Bauwerken wie Wällen und Straßen, die auf dem Kleinfeld vorhanden sind.

Issues: [#25](../Issues/25)

![image](https://github.com/user-attachments/assets/dd49a042-dfee-4e59-80b1-2bdcbba8387d)


---

## Aufbau des Fensters

### 1. **Tabs**
Das Fenster enthält drei Tabs:
- **Allgemein**: Bearbeitung grundlegender Daten des Kleinfeldes wie Gelände, Reiche, Koordinaten und Flüsse.
- **BW1**: Korrektur und Pflege von Bauwerken auf dem Kleinfeld (z. B. Wälle, Straßen).
- **BW2**: Zusätzliche Funktionen zur Korrektur weiterer Bauwerkstypen.

---

### 2. **Allgemein (aktiver Tab)**

#### **Kleinfeld-Informationen**
- **GF (Großfeld)** und **KF (Kleinfeld)**: Numerische Werte, die die Koordinaten des Kleinfeldes beschreiben.
- **X, Y**: Die Kartenkoordinaten des Kleinfeldes für die Zeichenroutine der Altanwendung

#### **Dropdown-Menüs**
- **Gelände**: Auswahl des Geländetyps für das Kleinfeld (z. B. Ebene, Gebirge, Wald).
- **Reich**: Auswahl des Reiches, zu dem das Kleinfeld gehört.
- **Rüstort**: Angabe eines Rüstortes, falls dieser auf dem Kleinfeld vorhanden ist.

#### **Weitere Felder**
- **BP (Baupunkte)**: Die aktuellen Baupunkte des Kleinfeldes (z. B. für Befestigungen).
- **Namen**: Der Name des Kleinfeldes (optional).
- **geplündert**: Ein Feld zur Angabe, ob das Kleinfeld geplündert wurde.

#### **Flussverbindungen**
Es gibt Eingabefelder für Flussverbindungen in verschiedene Richtungen:
- **Fluss W (West)**, **Fluss NW (Nordwest)**, **Fluss SW (Südwest)**, **Fluss SO (Südost)**, **Fluss O (Ost)**, **Fluss NO (Nordost)**.

---

### 3. **Funktionen**
- **Load**: Lädt die Daten des aktuell ausgewählten Kleinfeldes zur Bearbeitung.
- **Save**: Speichert die bearbeiteten Daten des Kleinfeldes.

---

### 4. **Spezielle Aktionen**
- **Weltreset**: Eine Funktion, um möglicherweise die gesamte Karte oder spezifische Daten zurückzusetzen.
- **Change Map on Fly**: Eine Checkbox, um Änderungen direkt auf der Karte anzuwenden.
- **Change Map on Fly only Reich**: Eine Checkbox, die Änderungen nur für das zugewiesene Reich anwendet.
