# Gestión de préstamos de una biblioteca municipal

Proyecto Intermodular de 2º DAW (IES Sant Vicent Ferrer de Algemesí, curso 2026-2027).
Autor: Francesc Adrià Cucarella.

Aplicación web para gestionar el catálogo, los socios, los préstamos, las devoluciones,
las renovaciones y la cola de reservas de una biblioteca municipal pequeña.
Todos los datos son ficticios.

## Tecnología

- Laravel 13 (PHP 8.4) con vistas Blade, CSS propio y JavaScript con `fetch()`
- API REST con JSON en `/api/v1`, autenticada con la sesión (Laravel Sanctum)
- PostgreSQL 17
- Docker Compose en local (aplicación, PostgreSQL y Mailpit)
- Despliegue: Render (Docker) + Neon (PostgreSQL), correo con Brevo y tarea diaria con cron-job.org

## Entregas

| Entrega | Fecha | Estado |
|---|---|---|
| 1. Propuesta | 16/10/2026 | Aprobada |
| 2. Diseño | 27/11/2026 | [`docs/entrega2/`](docs/entrega2/) |
| 3. Prototipo funcional | 22/01/2027 | Pendiente |
| 4. Aplicación completa | 12/03/2027 | Pendiente |
| 5. Despliegue y pruebas | 14/05/2027 | Pendiente |

## Documentación del diseño

- [Diseño (PDF)](docs/entrega2/Diseno_PI_Biblioteca_2DAW_FAC.pdf)
- [Diagrama entidad-relación](docs/entrega2/diagrama-er.svg)
- [Prototipos de pantalla](docs/entrega2/prototipos/)

## Ramas

- `main`: siempre desplegable. Render despliega cada cambio que llega aquí.
- Una rama por funcionalidad (`feature/prestamos`, `feature/reservas`…), que se une a `main` cuando funciona.
