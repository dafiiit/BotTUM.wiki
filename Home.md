## Code Dokumentation
```mermaid 
graph TD
IMU --> interrupt_IMU
HALL_Sensor --> interrupt_HALL
interrupt_HALL & interrupt_IMU --> Steuerung --> aufstehen & balancieren

```