## Code Dokumentation
hier ist ein Beispieldiagram (nur um zu zeigen das es geht)
letztendlich könnten wir hier ein Klassendiagram von unserem Code erstellen
```mermaid 
graph TD
IMU --> interrupt_IMU
HALL_Sensor --> interrupt_HALL
interrupt_HALL & interrupt_IMU --> Steuerung --> aufstehen & balancieren

```