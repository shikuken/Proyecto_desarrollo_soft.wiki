Calidad y Rendimiento:

[RNF-01] Rendimiento: Operaciones de venta y consulta de stock < 1.5 s P95 con hasta 3
usuarios concurrentes en equipo de gama baja (2 vCPU, 4 GB RAM).

[RNF-02] Capacidad: Catálogo hasta 10k productos, 5k clientes y 100k movimientos con
degradación aceptable.

[RNF-03] Portabilidad: Ejecutable en Windows/Linux sin dependencias propietarias;
instalación en < 30 min.

[RNF-04] Disponibilidad: ≥ 99% en horario laboral; reinicio en < 2 min tras falla del proceso.

Seguridad de datos:

[RNF-05] Respaldo/Restauración: Backup automático diario (archivo comprimido) y
restauración documentada en pasos.

[RNF-06] Privacidad: Datos de clientes protegidos; exportaciones requieren permisos de
Analista o Administrador.

Mantenibilidad y Evolución:

[RNF-7] Arquitectura: Monolito modular (capas dominio/aplicación/infra), API interna clara
para evolucionar a servicios.

[RNF-8] Observabilidad: Logs estructurados y métricas básicas (TPS, latencia) con endpoints
de salud.

