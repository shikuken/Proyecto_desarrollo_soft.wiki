```mermaid
flowchart TB
  O["Operador"] --> CU1["Gestionar Cliente\nCrear / Consultar / Actualizar"]
  O --> CU2["Gestionar Producto\nRegistrar / Actualizar / Consultar"]
  O --> CU3["Registrar Venta\nValida stock, calcula total, actualiza inventario"]
  A["Analista"] --> CU4["Reportes y Exportaciones"]
```