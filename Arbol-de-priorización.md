## Arbol de priorizacion de atributos

```mermaid
graph TD
  A["Prioridad de Atributos del Sistema"]

  A --> C
  A --> T
  A --> P
  A --> R
  A --> S
  A --> D

  C["Consistencia e Integridad - Peso 30"]
  C --> C1["C1: Concurrencia de ventas (Critico)"]
  C --> C2["C2: Evitar stock negativo (Critico)"]

  T["Trazabilidad y Auditoria - Peso 20"]
  T --> T1["T1: Cambios sensibles registrados (Alto)"]
  T --> T2["T2: Historial cliente/producto (Alto)"]

  P["Portabilidad y Bajo costo - Peso 15"]
  P --> P1["P1: Instalacion en menos de 30 min (Alto)"]
  P --> P2["P2: Sin licencias propietarias (Medio)"]

  R["Rendimiento base - Peso 15"]
  R --> R1["R1: Confirmar venta en menos de 1.5 s P95 (Alto)"]
  R --> R2["R2: Consultas paginadas (Medio)"]

  S["Seguridad - Peso 10"]
  S --> S1["S1: Exportacion restringida por rol (Alto)"]
  S --> S2["S2: Hash de contrasenas (Alto)"]

  D["Disponibilidad y Recuperacion - Peso 10"]
  D --> D1["D1: Reinicio en menos de 2 min (Medio)"]
  D --> D2["D2: Backups diarios verificados (Alto)"]
