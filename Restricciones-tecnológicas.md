Arquitectura monolítica: Un solo servicio (Express) para API y vistas básicas; sin microservicios
ni colas en Fase 1.

Base de datos: SQLite como motor por defecto (archivo .db ). Opción de migrar a PostgreSQL
en Fase 2 sin cambiar dominio (vía Prisma).

ORM y migraciones: Prisma para esquemas versionados, transacciones y portabilidad entre
SQLite/Postgres.

Lenguaje y runtime: Node.js LTS (>=18). Se prohíben dependencias con licencia no compatible.
Frontend: Páginas HTML + Bootstrap (o React si el equipo ya lo domina) consumiendo API vía
fetch ; sin frameworks pesados adicionales.

Autenticación: JWT simple en Fase 1; contraseñas con bcrypt; sin SSO ni OAuth en esta fase.
Despliegue local: npm start en Windows o Linux; sin Docker obligatorio (opcional para Fase
2). Instalación total en < 30 min.

Logs y auditoría: Logs estructurados en archivo local (rotación simple). Auditoría mínima en
tabla AuditLog .

Backups: Copia regular del archivo .db a almacenamiento local/externo (documentado en
README). Sin orquestadores.

Reportes: Generación en servidor con consultas paginadas y exportación a CSV; sin BI externo
en Fase 1.
