## Requisitos Funcionales.

**[RF-01] Crear/editar/eliminar clientes con campos mínimos: NIT/ID, nombre/razón social,**
**contacto, email, teléfono, dirección, estado (activo/inactivo).**
Criterio de aceptación: Se pueden crear, editar y desactivar clientes. La desactivación impide
ventas nuevas sin borrar histórico.

**[RF-02] Crear/editar/eliminar productos con SKU, nombre, categoría, costo, precio, unidad,**
**stock mínimo y estado (activo/inactivo).**
Criterio: No se permite eliminar si existe historial de ventas; solo desactivar.

**[RF-03] Importación CSV/Excel de clientes y productos con mapeo de columnas y validación**
**previa.**
Criterio: Reporte de pre‑validación (registros válidos, inválidos, motivo de error) y operación de
importación atómica por lote.

**[RF-04] Registro de existencias iniciales por producto (fecha, lote opcional, cantidad, costo**
**unitario base).**

**[RF-05] Entradas y salidas de inventario (compra, ajuste, venta), con motivo y usuario que**
**ejecuta la operación.**
