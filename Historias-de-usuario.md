-- Catalogos

**HU-01 – Crear clientes**
Como Operador, quiero registrar clientes con datos mínimos, para usarlos en ventas y
seguimiento.
CA:
Dado el formulario de nuevo cliente cuando completo campos obligatorios entonces
puedo guardar y ver el cliente activo.
Y al intentar crear un cliente con NIT/ID repetido entonces recibo un error y no se
duplica.
Prioridad: Must
RF relacionados: RF-01, RF-21

HU-02 – Importar clientes desde CSV
CA: Pre‑validación muestra filas inválidas con motivo; importación no crea registros parciales si
el lote falla.
Prioridad: Should | RF: RF-03

HU-03 – Crear productos
CA: SKU único; no permitir eliminación si hubo ventas; permitir desactivar.
Prioridad: Must | RF: RF-02

–- Inventario

HU-04 – Cargar existencias iniciales
CA: Movimiento de tipo Inicial por producto con costo base.
Prioridad: Must | RF: RF-04

HU-05 – Alertas de stock mínimo
CA: Listado de productos bajo umbral; alerta visible en dashboard.
Prioridad: Should | RF: RF-07

–- Ventas

HU-06 – Crear venta con validación de stock
CA: No permite confirmar si stock insuficiente; reserva temporal hasta confirmar/cancelar.
Prioridad: Must | RF: RF-06, RF-08, RF-09

HU-07 – Cancelar venta y revertir stock
CA: Dentro de la ventana permitida, al anular se revierte inventario y se registra motivo.
Prioridad: Must | RF: RF-10, RF-13

HU-08 – Registrar pagos
CA: Admite contado o crédito simple; saldo visible.
Prioridad: Should | RF: RF-11

–- Reportes y Trazabilidad

HU-09 – Historial por cliente
CA: Filtro por rango de fechas; totales y top productos del cliente.
Prioridad: Must | RF: RF-14, RF-18

HU-10 – Reporte de ventas por producto
CA: Exportación CSV; métricas por periodo.
Prioridad: Should | RF: RF-16, RF-19

HU-11 – Trazabilidad por producto
CA: Ver movimientos e identificación de ventas asociadas.
Prioridad: Should | RF: RF-15

–- Administración

HU-12 – Roles y permisos básicos
CA: Operador no puede borrar productos ni exportar reportes; Analista sí exporta;
Administrador configura parámetros.
Prioridad: Must | RF: RF-20, RF-21