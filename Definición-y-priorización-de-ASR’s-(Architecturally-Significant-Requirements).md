1. Consistencia de datos (Integridad ACID)

2. Escenario C1: Cuando dos operadores confirman ventas que afectan el mismo producto
entonces el stock resultante es correcto y no negativo y la transacción de la segunda venta falla
con mensaje claro si no hay stock. Métrica: 0 “stock negativos” en pruebas de concurrencia.

3. Decisiones: Uso de transacciones, bloqueos/optimistic locking en capas de dominio; validación a
nivel de DB.

4. Trazabilidad/Auditoría

5. Escenario T1: Cuando se modifica el precio de un producto entonces se registra quién, cuándo y
el valor previo/nuevo y el evento es consultable en < 2 s.

6. Decisiones: Bitácora normalizada con IDs de correlación por operación; logs estructurados.


7. Portabilidad y Bajo Costo

8. Escenario P1: Cuando se despliega en Windows o Linux entonces la instalación se realiza en < 30
min con un solo paquete y sin licencias.

9. Decisiones: Monolito ejecutable (Runtime común), DB embebida/ligera por defecto (p. ej., SQLite
o Postgres en contenedor opcional), empaquetado único.

10. Rendimiento Base

11. Escenario R1: Cuando se registra una venta con 10 líneas entonces la confirmación tarda < 1.5 s
P95 en hardware modesto.

12. Decisiones: Índices en SKU/cliente/fecha, caché de catálogos, consultas paginadas.

13. Disponibilidad/Recuperación

14. Escenario D1: Cuando la app se cierra inesperadamente entonces se recupera en < 2 min y no
hay pérdida de datos confirmados. Copias de seguridad automáticas diarias verificables.

15. Decisiones: Migraciones de esquema versionadas, backups programados, guía de restauración.

16. Seguridad

17. Escenario S1: Cuando un usuario sin rol Analista intenta exportar datos entonces el sistema lo
bloquea y registra el intento.

18. Decisiones: AutZ por rol a nivel de caso de uso; secreto de sesión en archivo seguro; hash de
contraseña.

19. Mantenibilidad/ Evolutividad

20. Escenario M1: Cuando se agrega “sucursales” en Fase 2 entonces no se reescribe la lógica de
ventas/inventario; se extiende agregando “tenant/sede” en entidades y reportes.

21. Decisiones: Dominio rico (entidades/servicios de dominio), repositorios, casos de uso; separación
capa UI.
