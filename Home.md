PhoenixDX Projektstruktur
=========================

Übersicht
---------

Die **PhoenixDX**-Lösung ist ein umfassendes Softwareprojekt für das Spiel Phoenix auf der Welt https://www.erkenfara.com/ mit mehreren Unterprojekten, die modular entwickelt wurden, um eine klare Trennung der Verantwortlichkeiten zu ermöglichen. Dieses Dokument bietet eine Übersicht über die Ordnerstruktur und deren jeweilige Aufgaben innerhalb des Gesamtsystems.

Das Spiel selbst ist auf der Webseite beschrieben und die aktuellen Regeln dort herunterzuladen: https://www.erkenfara.com/index.php?title=Brettspiel

* * *

Projektstruktur
---------------

    PhoenixDX.sln
    |-- PhoenixDX
    |   |-- Content
    |   |-- Drawing
    |   |-- Helper
    |   |-- Program
    |   |-- Structures
    |   |-- PhoenixDX.csproj
    |
    |-- PhoenixModel
    |   |-- Database
    |   |-- dbCrossRef
    |   |-- dbErkenfara
    |   |-- dbPZE
    |   |-- dbZugdaten
    |   |-- EventsAndArgs
    |   |-- ExternalTables
    |   |-- Extensions
    |   |-- Helper
    |   |-- Program
    |   |-- View
    |   |-- ViewModel
    |   |-- PhoenixModel.csproj
    |
    |-- PhoenixWPF
    |   |-- CrossRef
    |   |-- Database
    |       |-- Generatoren
    |   |-- Dialogs
    |   |-- Helper
    |   |-- Host
    |   |-- Pages
    |       |-- Converter
    |   |-- Program
    |   |-- PhoenixWPF.csproj
    |
    |-- Redistribute
    |-- Tests
    |-- wiki.yml
    

* * *

Detaillierte Ordnerbeschreibung
-------------------------------

### 1. **PhoenixDX**

**Zweck:** Kernlogik, Benutzeroberfläche und Spielinhalte für PhoenixDX. Diese Komponente basiert auf **MonoGame** und wird ausschließlich für das Zeichnen der Spielkarte und Inhalte verwendet.
**Unterordner:**
*   **Content**: Ressourcen des Spiels wie Schriftarten, Bilder und andere Medien.
    *   **Fonts**: Enthält Schriftdateien (`.spritefont`), die im Spiel verwendet werden.
    *   **Images**: Enthält Bildressourcen, darunter Unterordner für **Reichsfarben**, **Symbol**, **TilesetN** und **TilesetV**.
*   **Drawing**: Verantwortlich für das Rendern von grafischen Komponenten. Dateien wie `TextureCache.cs` und `WeltDrawer.cs` verwalten die grafische Darstellung.
*   **Helper**: Hilfsklassen wie `FontManager.cs` und `VectorExtensions.cs`, die grafische und mathematische Operationen vereinfachen.
*   **Program**: Einstiegspunkt für die PhoenixDX-Anwendung (`SpielDX.cs`).
*   **Structures**: Definiert Datenstrukturen wie `Bruecke.cs`, `Figur.cs` und `Terrain.cs`, die die optischen Komponenten der Anwendung repräsentieren.

**Wichtige Dateien:**
*   `MappaMundi.cs`: API als Schnittstelle zu WPF 
*   `Program/SpielDX.cs`: DirectX Hauptklasse
*   `Structures/Welt.cs`: Repräsentation der Karte
*   `PhoenixDX.csproj`: Projektdatei für das Hauptprojekt PhoenixDX.

* * *

### 2. **PhoenixModel**

**Zweck:** Datenmodell und Backend-Logik zur Unterstützung der PhoenixDX-Anwendung.
**Unterordner:**
*   **Database**: Beinhaltet Klassen zur Interaktion mit der Datenbank, wie `DatabaseConverter.cs` und `DatabaseInterfaces.cs`.
*   **dbCrossRef**: Access-Datenbank Referenztabellen für Spielelemente wie Einheiten und Kosten (z. B. `Units_crossref.cs`, `Kosten.cs`).
*   **dbErkenfara**: Access-Datenbank enthält Kartendaten
*   **dbPZE**: Access-Datenbank enthält zentrale Daten für die alte Anwendung
*   **dbZugdaten**: Access-Datenbank für das aktuelle Reich im aktuellen Zugmonat 
*   **EventsAndArgs**: Ereignisse und die dazu passenden Argumente
*   **ExternalTables**: Externe Lookup-Tabellen für die Spielmechanik (z. B. `ReichTabelle.cs`) aktuell als Listen oder Dictionaries im Code.
*   **Extensions**: Um die Datenbankklassen möglichst knapp zu gestalten, werden funktionale Extensions verwendet
*   **Helper**: Hilfsklassen für Datenmanipulation, Ereignisargumente und geteilte Eigenschaften.
*   **Program**: Klassen für Benutzereinstellungen, ViewModels und Logging.
*   **View**: Hier findet die Datenmanipulation statt.
*   **ViewModel**: Datenklassen, die nicht 1:1 aus der Datenbank stammen, zB Basisklassen der dbKlassen, Berechnungsklassen für die Darstellung 

**Wichtige Dateien:**
*   `PhoenixModel.csproj`: Projektdatei für PhoenixModel.

* * *

### 3. **PhoenixWPF**

**Zweck:** Benutzeroberfläche (GUI) mit Windows Presentation Foundation (WPF).
**Unterordner:**
*   **CrossRef**: Cross-References für GUI-Komponenten.
*   **Database**: Verarbeitet Dateninteraktionen für die WPF-Anwendung (z. B. `AccessDatabase.cs`, `DatabaseLoader.cs`).
*   **-- Generatoren**: Erzeugung von Klassen aus Datentabellen, Erzeugung von Testdaten in Zug "999"
*   **Dialogs**: WPF-Dialogfenster für Benutzerinteraktionen, wie `PasswordDialog.xaml` und `StartDialog.xaml`.
*   **Helper**: Hilfsklassen für die Verarbeitung von WPF-spezifischer Logik, wie `DrawingWPFinMonoGame.cs` und `FileSystem.cs`.
*   **Host**: Host-spezifische Dateien zur Verwaltung des DirectX Fensters (`HwndMouseEventArgs.cs`, `HwndWrapper.cs`).
*   **Pages**: Enthält WPF-Seiten, um sie in die Tabcontrols oder Dialoge zu laden
*   **-- Converter**: Konvertierung der Werte, um per Databinding der Pages die UI zu steuern
*   **Program**: Kernlogik der WPF-Anwendung.

**Wichtige Dateien:**
*   `Program/SpielWPF.cs`: WPF Hauptklasse für die Steuerung, dort landen alle Events von SpielDX
*   `Program/Main.cs`: Klasse für die Initalisierung und Datenbereitstellung der Anwendung
*   `PhoenixWPF.csproj`: Projektdatei für PhoenixWPF.
*   `App.xaml`: Definition der WPF-Anwendung.
*   `MainWindow.xaml`: Hauptfenster der WPF-Anwendung.

* * *

### 4. **Redistribute**

**Zweck:** Beinhaltet Dateien, die für die Bereitstellung benötigt werden, darunter auch ein aktueller ODBC Treiber

* * *

### 5. **Tests**

**Zweck:** Beinhaltet Testdateien für Unit- und Integrationstests der PhoenixDX-Anwendung.

* * *
Zusammenfassung
---------------

Dieses Dokument gibt eine Übersicht über die Ordnerstruktur und Inhalte der **PhoenixDX**-Lösung. Jeder Hauptordner hat eine spezifische Aufgabe, von **PhoenixDX** für die Kernlogik, über **PhoenixModel** für die Backend-Datenverarbeitung, bis hin zu **PhoenixWPF** für die GUI. Unterstützende Ordner wie **Redistribute** und **Tests** erleichtern Bereitstellung und Qualitätssicherung. Durch die Kenntnis der Aufgaben der einzelnen Ordner können Entwickler effektiv navigieren und zum Projekt beitragen.