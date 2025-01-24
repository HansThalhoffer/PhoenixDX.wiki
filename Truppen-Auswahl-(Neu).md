Das Fenster **„Figurenverwaltung“** dient zur Verwaltung und Anzeige von militärischen Einheiten auf der Karte. Es listet Truppenverbände, ihre Standorte, Stärke und Ausrüstung in einer tabellarischen Form auf. Die Informationen ermöglichen eine **strategische Planung und Koordination** von Truppenbewegungen und Kämpfen.

![image](https://github.com/user-attachments/assets/f9b9ad7d-e630-457d-89c5-076489627beb)
---
## **Aufbau des Fensters**

### **Navigationsleiste (oben)**
Das Fenster enthält mehrere **Tabs** zur Organisation verschiedener Verwaltungsfunktionen:
- _Eigenschaften_: Detaillierte Eigenschaften des ausgewählten Objekts (Spielfigur, Rüstort, Kleinfeld).
- _Infos_: Status-Updates oder Nachrichten.
- **Figuren**: **Aktiver Tab**, zeigt Truppen und ihre Details.
- _Rüstorte_: Verwaltung und Standorte von militärischen Stützpunkten.

---

### **2. Tabellarische Übersicht**
Die zentrale Tabelle listet die vorhandenen **militärischen Einheiten** mit ihren spezifischen Attributen auf. Die **Spalten der Tabelle** sind:

1. **ID**:
   - Eindeutige Kennung der Einheit.

2. **Typ**:
   - Art der Truppe, z. B. „Krieger“.
   - Zusätzliche Ausrüstungen wie „Leichte Katapulte“, „Schwere Katapulte“, "Pferde", "Garde" und "Gold" werden hier ebenfalls angezeigt.

3. **Stärke**:
   - Anzahl der Soldaten oder Kampfkraft der Einheit.
   - Beispiele: **5.000, 3.000, 2.000**.

4. **Katapulte**:
   - Zeigt an, ob die Einheit Katapulte besitzt.
   - Unterscheidung zwischen **Leichten (LK)** und **Schweren Katapulten (SK)**.
   - Beispiel: „+ 11 LK“ (11 leichte Katapulte).

5. **Koordinaten**:
   - Standort der Einheit auf der Karte in **X/Y-Format**.
   - Beispiele: **205/37, 305/4, 204/37**.

6. **Beschriftung** (derzeit leer):
   - Individuellen Markierung oder Beschreibung der Einheit für Charaktere und Zauberer. Kann durch den Nutzer bearbeitet werden.

7. **Charakter (Charakternamen)**:
   - Name des Charakters für Charaktere und Zauberer. Kann durch den Nutzer bearbeitet werden.

8. **Spieler (Spielernamen)**:
   - Name des Spielers für gerüstete Charaktere und Zauberer. Kann durch den Nutzer bearbeitet werden.
---

### **3. Einheiten-Typen und Zusammensetzung**
Die Liste zeigt verschiedene **Truppentypen** und deren Ergänzungen:
- **Normale Krieger-Einheiten** mit einer bestimmten Stärke.
- **Krieger mit Katapulten**:
  - Manche Einheiten besitzen **Leichte Katapulte (LK)** oder **Schwere Katapulte (SK)**.
- **Krieger mit Pferden**:
  - Einige Einheiten haben zusätzlich **Pferde** für bessere Mobilität.

---

## **Funktionalität des Fensters**
- **Anzeige aller Truppen auf der Karte**:
  - Jede Einheit wird mit Standort, Truppenstärke und Ausrüstung dargestellt.
  - Durch die Auswahl einer Einheit, springt die Karte zu der ausgewählten Einheit

- **Sortierung aller Truppen auf der Karte**:
  - Die Liste kann sortiert werden durch ein Klick auf die Überschrift der jeweiligen Spalte
  
- **Strategische Verwaltung**:
  - Übersicht über Kampfkraft, Spezialausrüstung und Positionen zur besseren Truppenplanung.

- NOCH NICHT UMGESEZT: **Filterbare Einheitenliste**:
  - Der Benutzer kann gezielt nach bestimmten Truppen suchen und deren Standorte analysieren.
---

# Beschreibung des Kontextmenüs zur Truppenfilterung

![image](https://github.com/user-attachments/assets/d95af1a7-7892-43d5-b1b5-644e9d481a87)

Das **Kontextmenü** dient der **Filterung und Anzeige von Truppen** in der **Einheitenliste**. Durch Auswahl einer der Optionen kann der Benutzer die sichtbaren Truppen auf bestimmte Typen oder Eigenschaften eingrenzen, um eine bessere Übersicht und gezieltere Verwaltung zu ermöglichen.

---

## **Funktionalität des Menüs**
Das Menü bietet verschiedene **Filteroptionen**, um bestimmte Truppenarten oder Gruppen hervorzuheben. Die verfügbaren Optionen sind:

1. **Alle zeigen** (✔ Aktiviert)  
   - Standardoption: Zeigt **alle Truppen** ohne Einschränkung an.

2. **Alle ohne Befehl zeigen**  
   - Zeigt nur **Truppen, die keinen aktiven Befehl** haben.
   - Praktisch, um vergessene oder ungenutzte Einheiten zu identifizieren.

3. **Nur Charaktere**  
   - Filtert die Liste, sodass nur **charaktergebundene Einheiten** angezeigt werden.

4. **Nur Kreaturen**  
   - Zeigt nur **Kreaturen oder nicht-menschliche Truppen**.

5. **Nur Krieger**  
   - Filtert die Liste auf **Kriegertruppen**.

6. **Nur Reiter**  
   - Zeigt nur **berittene Einheiten** (z. B. Kavallerie).

7. **Nur Schiffe**  
   - Filtert die Liste, um nur **Schiffseinheiten** anzuzeigen.

8. **Nur Zauberer**  
   - Zeigt nur **magiebegabte Einheiten**.

9. **Nur Fernkämpfer**  
   - Filtert die Liste, um **Bogenschützen, Katapulte oder andere Fernkampfeinheiten** anzuzeigen.

10. **Nur Truppen mit Gold**  
   - Zeigt nur **Truppen, die Gold besitzen**.
   - Nützlich, um wirtschaftliche oder strategische Truppenbewegungen zu planen.

---

- **Schnelle Übersicht**: Truppen nach Typ oder Status filtern, um gezielt zu agieren.
- **Effiziente Befehlsverwaltung**: Identifizieren von Einheiten ohne aktiven Auftrag.
- **Strategische Entscheidungen**: Planung von Bewegung, Kampf oder Ressourcennutzung anhand bestimmter Truppenkategorien.


## **Anwendungsbereich**
Dieses Fenster wird für folgende Zwecke genutzt:
1. **Truppenkoordination**:
   - Verwaltung von Kampfeinheiten und deren strategische Positionierung.
   
2. **Planung von Angriffen und Verteidigung**:
   - Analyse von Truppenstärken und Ausrüstung zur Vorbereitung von Kämpfen.

3. **Überwachung von Truppenbewegungen**:
   - Erkennen, welche Einheiten sich wo befinden.

