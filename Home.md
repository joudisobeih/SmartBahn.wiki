**1. Einleitung**

Zweck:
SmartBahn ist ein Programm, das aktuelle Abfahrtsinformationen der Deutschen Bahn für Berliner Stationen liefert. Nutzer geben einen Stationsnamen ein, und erhalten eine Tabelle mit Fahrtrichtung, geplanter Zeit, aktueller Zeit und Verspätung in Minuten.

Zielgruppe:
Endnutzer, Entwickler, Tester

**2. Systemübersicht (Architektur)**

Architekturtyp:
 GUI Programm mit Anbindung an eine öffentliche API(BVGAPI)
Datenfluss:

-Nutzer gibt Stationsnamen ein.

-Programm sendet Anfrage an API.

-Antwort wird analysiert und strukturiert dargestellt.

-Tabelle mit Abfahrten wird angezeigt.

-Diagrammidee (z. B. UML-Komponenten- oder Aktivitätsdiagramm)

**3. Details zum Programmdesign**

Hauptkomponenten:

-Eingabemodul: nimmt Nutzerstation entgegen
-API-Handler: sendet HTTP-Anfrage und verarbeitet JSON
-Parser/Converter: extrahiert relevante Felder: Richtung, geplante/aktuelle Zeit, Verspätung
-Anzeige: tabellarische Darstellung in Konsole/GUI, Kreisdiagramm

Beispielklasse:

public class TripSummary
    {
        public int TotalTrips { get; set; }
        public int TotalDelayed { get; set; }
        public int AverageDelay { get; set; }
        public int TotalCancelled { get; set; }
    }
**4. Schnittstellen / Datenformate**

Input: String mit Stationsnamen

-Output: Tabelle mit:
    Direction	Planned Time	Actual Time	Delay (min),
-Kreisdiagramm mit # On-time Trips, # Cancelled Trips, # Delayed Trips

**5. Verwendete Technologien**

-C# (.NET 6 oder höher)
-BVG Transport REST API
-WinForms oder WPF für die Benutzeroberfläche
-LiveCharts2 oder ScottPlot zur Datenvisualisierung


**6. Offene Punkte / Weiterentwicklung**

-Unterstützung mehrerer Städte
-Prognose von Verspätungen mit einem trainierten ML.NET-Modell