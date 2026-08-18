# accommodations_tourism — Base de Datos de Alojamientos Turísticos

## ¿Qué es este proyecto?

Este repositorio contiene un **script SQL de restauración para PostgreSQL** que recrea desde cero una base de datos llamada `accommodations_tourism`. Simula el sistema de reservas de una plataforma de alojamientos turísticos (al estilo Airbnb/Booking), con propietarios, alojamientos, habitaciones, huéspedes, reservas, pagos y reseñas.

El archivo se divide en dos grandes bloques:

1. **Script de restauración completo** (schema + datos de prueba).
2. **Consultas de práctica** de Roberto Alvarado, digitalizadas a partir de capturas de pantalla de pgAdmin y tareas de clase, que ejercitan operaciones típicas de SQL (INSERT, UPDATE, DELETE, JOIN, agregaciones, subconsultas).

## ¿Para qué sirve el código?

### 1. El script de restauración (`accommodation_database_restore.sql`)
Reconstruye toda la base de datos en un servidor PostgreSQL (14+) y hace lo siguiente, en orden:

| Sección | Qué hace |
|---|---|
| **Funciones** | Crea `set_updated_at()`, un trigger genérico que actualiza automáticamente la columna `updated_at` cada vez que se modifica una fila. |
| **Secuencias** | Define los generadores de ID autoincrementales para cada tabla (`accommodations_accommodation_id_seq`, `bookings_booking_id_seq`, etc.). |
| **Tablas** | Crea las 13 tablas del modelo: `owners`, `locations`, `accommodations`, `accommodation_types`, `amenities`, `accommodation_amenities`, `rooms`, `guests`, `bookings`, `booking_guests`, `booking_statuses`, `payments`, `reviews`, `staff_users`. |
| **Datos** | Inserta datos de ejemplo (propietarios, ubicaciones, alojamientos, huéspedes, reservas, pagos, reseñas, habitaciones y usuarios de staff) para poder probar el sistema con información realista. |
| **Restricciones** | Define claves primarias, únicas y de validación (`CHECK`) — por ejemplo, que el precio nunca sea negativo o que la fecha de salida sea posterior a la de entrada. |
| **Índices** | Optimiza las columnas más consultadas (fechas de reserva, IDs de relación, estado de reserva, etc.). |
| **Triggers** | Aplica `set_updated_at()` a las tablas que necesitan registrar su última modificación. |
| **Claves foráneas** | Conecta todas las tablas entre sí, garantizando la integridad referencial del modelo (por ejemplo, que una reserva no pueda existir sin un huésped y un alojamiento válidos). |

### 2. Las consultas de práctica (bloque final)
Es un conjunto de 20 ejercicios SQL progresivos que cubren:
- **CRUD básico**: `INSERT`, `UPDATE`, `DELETE`.
- **Filtros**: `WHERE`, rangos de fechas (`BETWEEN`).
- **Relaciones**: `INNER JOIN` simples y múltiples, `LEFT JOIN` para encontrar registros huérfanos (alojamientos sin reseñas o sin reservas).
- **Agregaciones**: `SUM`, `AVG`, `COUNT`, `GROUP BY`, `HAVING`.
- **Subconsultas**: por ejemplo, encontrar el alojamiento más caro.

## ¿Qué se quiere lograr?

El objetivo del proyecto es doble:

1. **Como base de datos de referencia**: ofrecer un esquema relacional completo y realista de un sistema de gestión hotelera/turística, listo para usarse en proyectos de aprendizaje, prácticas de backend, o como punto de partida para una aplicación real de reservas.
2. **Como material didáctico**: servir de banco de ejercicios prácticos de SQL (consultas de Roberto Alvarado) para reforzar conceptos como joins, agregaciones, subconsultas y operaciones de modificación de datos sobre un modelo de datos con relaciones reales entre 13 tablas.

En conjunto, el archivo permite pasar de **cero a una base de datos funcional con datos de prueba**, y luego **practicar consultas SQL de complejidad creciente** sobre esos mismos datos.

## Cómo usarlo

```bash
# 1. Crear la base de datos
psql -U postgres -c "CREATE DATABASE accommodations_tourism \
  WITH TEMPLATE=template0 ENCODING='UTF8' \
  LOCALE_PROVIDER=libc LOCALE='en_US.UTF-8';"

# 2. Restaurar el schema y los datos
psql -U postgres -d accommodations_tourism -f accommodation_database_restore.sql
```

Una vez restaurada, se pueden ejecutar las consultas del bloque de práctica directamente en pgAdmin o `psql` para explorar y modificar los datos.

## Modelo de datos (resumen de tablas)

- **owners** — propietarios de los alojamientos.
- **locations** — direcciones y coordenadas de cada alojamiento.
- **accommodation_types** — tipo de alojamiento (Hotel, Villa, Cabin, etc.).
- **accommodations** — alojamientos publicados en la plataforma.
- **amenities / accommodation_amenities** — comodidades disponibles por alojamiento (WiFi, piscina, etc.).
- **rooms** — habitaciones individuales dentro de un alojamiento.
- **guests** — huéspedes registrados.
- **bookings** — reservas realizadas.
- **booking_guests** — huéspedes adicionales asociados a una reserva.
- **booking_statuses** — estados posibles de una reserva (Pending, Confirmed, CheckedIn, etc.).
- **payments** — pagos asociados a cada reserva.
- **reviews** — reseñas dejadas por los huéspedes.
- **staff_users** — usuarios del personal administrativo del sistema.
