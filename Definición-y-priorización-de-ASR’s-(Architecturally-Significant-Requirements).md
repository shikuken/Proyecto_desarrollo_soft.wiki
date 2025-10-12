## Atributos y Escenarios de Calidad

**1. Consistencia de datos (Integridad ACID)**

- Escenario C1: Cuando dos operadores confirman ventas que afectan el mismo producto
entonces el stock resultante es correcto y no negativo y la transacción de la segunda venta falla
con mensaje claro si no hay stock. Métrica: 0 “stock negativos” en pruebas de concurrencia.

- Decisiones: Uso de transacciones, bloqueos/optimistic locking en capas de dominio; validación a
nivel de DB.

**2. Trazabilidad/Auditoría**

- Escenario T1: Cuando se modifica el precio de un producto entonces se registra quién, cuándo y
el valor previo/nuevo y el evento es consultable en < 2 s.

- Decisiones: Bitácora normalizada con IDs de correlación por operación; logs estructurados.


**3. Portabilidad y Bajo Costo**

- Escenario P1: Cuando se despliega en Windows o Linux entonces la instalación se realiza en < 30
min con un solo paquete y sin licencias.

- Decisiones: Monolito ejecutable (Runtime común), DB embebida/ligera por defecto (p. ej., SQLite
o Postgres en contenedor opcional), empaquetado único.

**4. Rendimiento Base**

- Escenario R1: Cuando se registra una venta con 10 líneas entonces la confirmación tarda < 1.5 s
P95 en hardware modesto.

- Decisiones: Índices en SKU/cliente/fecha, caché de catálogos, consultas paginadas.

**5. Disponibilidad/Recuperación**

- Escenario D1: Cuando la app se cierra inesperadamente entonces se recupera en < 2 min y no
hay pérdida de datos confirmados. Copias de seguridad automáticas diarias verificables.

- Decisiones: Migraciones de esquema versionadas, backups programados, guía de restauración.

**6. Seguridad**

- Escenario S1: Cuando un usuario sin rol Analista intenta exportar datos entonces el sistema lo
bloquea y registra el intento.

- Decisiones: AutZ por rol a nivel de caso de uso; secreto de sesión en archivo seguro; hash de
contraseña.

**7. Mantenibilidad/ Evolutividad**

- Escenario M1: Cuando se agrega “sucursales” en Fase 2 entonces no se reescribe la lógica de
ventas/inventario; se extiende agregando “tenant/sede” en entidades y reportes.

- Decisiones: Dominio rico (entidades/servicios de dominio), repositorios, casos de uso; separación
capa UI.
