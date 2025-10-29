# Bachelor Thesis Proposal  
## Software-in-the-Loop (SIL)-Umgebung für DataTrain

---

## 1. Hintergrund

Im Projekt DataTrain wird ein autonomer Zug entwickelt, dessen Steuerungs- und
Wahrnehmungslogik unter realitätsnahen Bedingungen getestet werden soll. Dazu wird eine
Software-in-the-Loop (SIL)-Umgebung konzipiert, in der die reale Steuerungssoftware innerhalb
einer virtuellen 3D-Umgebung ausgeführt wird. Die Umgebung soll physikalische Eigenschaften
des Zuges, der Strecke und der Infrastruktur abbilden und gleichzeitig Sensorik und
Kommunikation simulieren. Ziel ist es, das Verhalten der Softwarekomponenten reproduzierbar
und sicher zu prüfen, bevor Hardware- und Feldtests erfolgen. Die Arbeit leistet damit einen
Beitrag zur Reproduzierbarkeit, Sicherheit und Systembewertung im Kontext autonomer
Schienenfahrzeuge.

---

## 2. Zielsetzung

Konzeption, Aufbau und Validierung einer SIL-Umgebung für den autonomen Zug mit folgenden
Kernaufgaben:  



### **Kernaufgaben**

1. Entwicklung einer modularen Simulationsarchitektur, die Steuerungssoftware, virtuelle
Sensorik und Anlagenmodell verbindet.  
2. ufbau einer realitätsnahen 3D-Umgebung zur Darstellung von Zugbewegung,
Infrastruktur und Betriebsumgebung.  
3. Definition standardisierter Schnittstellen zwischen Simulation, Wahrnehmung,
Lokalisierung, Planung und Aktorik.  
4. Entwicklung von Test- und Validierungsszenarien, um die Funktionalität, Robustheit und
Sicherheit der Steuerungssoftware zu bewerten.

---

## 3. Methodischer Rahmen

- Analyse bestehender Simulationsframeworks und Auswahl einer geeigneten Umgebung
für die Umsetzung.  
- Modellierung von Fahrzeug, Strecke und Sensorik auf Basis offener Formate. 
- Integration der Steuerungslogik als ausführbare Softwarekomponente (System under Test).  
- Konzeption von Szenarien zur Prüfung von Fahrmanövern, Signalreaktionen und
Störereignissen.  
- Definition von Kennzahlen und Auswertungsmethoden zur Beurteilung von
Systemverhalten, Pünktlichkeit und Sicherheit.  

---

## 4. Erwarteter Output

- Funktionsfähiger SIL-Prototyp mit dokumentierter Architektur.
- Beispielszenarien für Fahrverhalten, Signalverarbeitung und Störungsreaktion.
- Validierungsbericht mit Leistungskennzahlen und Bewertung der Simulationsergebnisse.
- Konzept zur Erweiterung in Richtung Hardware-in-the-Loop (HIL) oder Digital Twin.
---

