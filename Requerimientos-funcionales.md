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

**[RF-08] Carrito de venta: seleccionar cliente, productos, cantidades, precio unitario calculado,**
**descuentos simples por línea o totales.**
Criterio: Validación en tiempo real de stock; bloqueo si no hay existencias suficientes.

**[RF-09] Confirmación de venta: al confirmar, descarga de inventario y generación de**
**comprobante con numeración interna**.

**[RF-10] Cancelación/Anulación de venta con motivo, restaurando stock (según política**
**temporal configurable).**

**[RF-11] Registro de pagos (contado vs. crédito simple): monto, método (efectivo/transferencia/**
**otro), saldo del documento.**

**[RF-12] Emisión de comprobante imprimible/PDF con datos de la operación; no fiscal en esta**
**fase.**

**[RF-13] Bitácora de eventos por entidad (cliente, producto, inventario, venta): creación, edición,**
**confirmación, anulación, importaciones.**

**[RF-14] Historial por cliente: listado de transacciones, totales, productos más comprados,**
**frecuencia.**

**[RF-15] Trazabilidad por producto: movimientos de inventario, ventas asociadas, rotación (días**
**de inventario, ventas por periodo).**

**[RF-16] Ventas totales por rango de fechas, por cliente y por producto.**

**[RF-17] Rotación de inventario: ventas/costo promedio, días de cobertura (stock actual /**
**consumo promedio diario).**

**[RF-18] Rendimiento comercial: top clientes, top productos, margen bruto estimado (precio −**
**costo); filtros por periodo.**

**[RF-19] Exportación de reportes a CSV/Excel.**

**[RF-20] Usuarios y roles básicos (Administrador, Operador de ventas, Analista). Permisos por**
**módulo/acción.**

**[RF-21] Parametrizaciones: numeraciones internas, políticas de anulación, umbrales de stock,**
**moneda.**

