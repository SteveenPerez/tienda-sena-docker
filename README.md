# Tienda de Steveen Pérez — Despliegue Multi-Contenedor con Docker Compose

Aplicación web de catálogo de productos desplegada mediante contenedores Docker (`v3.0`), compuesta por frontend en Nginx, API REST en Node.js/Express, base de datos MySQL 8.4 con persistencia en volumen y gestor web Adminer.

## Arquitectura del Sistema

```text
[Navegador] ──► :8080 (web: Nginx) ──► :3000 (api: Node.js) ──► :3306 (db: MySQL 8.4)
     │                                                                  ▲
     └────────► :8081 (adminer) ────────────────────────────────────────┘
                                                                 [Volumen: datos]