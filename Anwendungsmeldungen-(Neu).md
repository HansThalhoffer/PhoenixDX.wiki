Das Fenster „Anwendungsmeldungen“ bietet eine Übersicht über Systemmeldungen der Anwendung sowie detaillierte Informationen zu einer ausgewählten Meldung. Es dient zur Diagnose und Überwachung von Prozessen und zeigt alle relevanten Informationen übersichtlich in zwei Bereichen: einer **Meldungsliste** und einem **Detailbereich**.

**Wichtig**: dieses Fenster wird automatisch angezeigt, wenn ein wesentlicher Fehler in der Anwendung passiert. 

![image](https://github.com/user-attachments/assets/838424f0-d3b3-4872-853d-e346373eea6b)
---

## Aufbau des Fensters

### 1. **Meldungsliste**
Die linke Seite des Fensters enthält eine scrollbare Liste, die alle Systemmeldungen auflistet. Diese Meldungen sind farblich kodiert und in drei Kategorien unterteilt:

#### Kategorien:
1. **Info (grau)**:
   - Statistische Werte oder Rückmeldungen zu abgeschlossenen Aufgaben.
   - Beispiel: „Info 16 Rüstort geladen“.

2. **Warning (blau)**:
   - Fehler in den Daten oder der Anwendung, die automatisch behoben wurden.
   - Beispiel: „Warning [1002/7] Fehlendes Gebäude in der Bauwerktabelle...“.

3. **Error (rot)**:
   - Schwerwiegende Fehler, die nicht automatisch behoben werden konnten und möglicherweise die Anwendung beeinträchtigen.
   - Beispiel: „Error Schwerwiegender Fehler“.

#### Filteroptionen:
Über der Meldungsliste befinden sich Checkboxen, mit denen die angezeigten Kategorien gefiltert werden können:
- **Info**: Anzeigen/Ausblenden von Info-Meldungen.
- **Errors**: Anzeigen/Ausblenden von Fehlermeldungen.
- **Warnings**: Anzeigen/Ausblenden von Warnungen.

---

### 2. **Detailbereich**
Die rechte Seite des Fensters zeigt detaillierte Informationen zu einer ausgewählten Meldung aus der Liste. Der Detailbereich ist in drei Abschnitte unterteilt:

1. **Title**:
   - Der Titel der ausgewählten Meldung, z. B. „Error Schwerwiegender Fehler“.

2. **Message**:
   - Eine ausführliche Beschreibung der Meldung.
   - Beispiel: „Durch einen kosmischen Unglücksfall sind alle Daten futsch.“

3. **Type**:
   - Die Kategorie der Meldung, z. B. „Error“, „Warning“ oder „Info“.

---

## Funktionen

### Interaktive Meldungen
- **Doppelklick**:
  - Ein Doppelklick auf eine Meldung öffnet den Detailbereich und zeigt die zugehörigen Informationen an.
  - Wenn die Meldung Kartenkoordinaten enthält, bewegt sich die Karte automatisch an die angegebene Position.

### Filterung
- Die Filteroptionen erlauben es dem Benutzer, die Anzeige auf bestimmte Kategorien von Meldungen zu beschränken.

### Scrollbare Liste
- Die Liste ist scrollbar, um eine größere Anzahl von Meldungen übersichtlich anzuzeigen.



Das Fenster „Anwendungsmeldungen“ wird genutzt, um:
1. **Fehler und Probleme** in der Anwendung zu überwachen.
2. **Detaillierte Informationen** zu jeder Meldung abzurufen.
3. **Automatisch behobene Fehler** (Warnings) zu überprüfen.
4. **Schwerwiegende Fehler** (Errors) zu identifizieren und darauf zu reagieren.

---