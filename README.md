# Distribuidora API — Núcleo Backend (Monolito Modular)

API REST centralizada del **Sistema Integral de Gestión Comercial y Logística** (Arquitectura Cloud-First + Offline-First).

## Stack Técnico
- **Lenguaje / Framework:** Java 21 LTS + Spring Boot 3.x
- **Base de Datos:** PostgreSQL 16+ con Row Level Security (RLS) y migraciones Flyway
- **Almacenamiento de Evidencias:** MinIO / S3 (URLs prefirmadas)
- **Seguridad:** JWT RS256, rotación de Refresh Tokens por dispositivo, auditoría inmutable SHA-256

## Módulos Internos
- `core`: Multi-empresa, sucursales, RBAC (13 roles), sesiones, dispositivos y auditoría.
- `comercial`: Catálogo jerárquico, presentaciones, listas de precios, ofertas y sync offline preventa.
- `wms`: Stock físico/reservado, rotación FEFO por lotes y Kardex inmutable.
- `logistica`: Flota, habilitaciones, hojas de ruta, checklist de carga y evidencias de entrega.
- `compras`: Proveedores, órdenes de compra y recepción física con impacto fiscal.
- `facturacion`: Comprobantes post-picking, integración desacoplada ARCA (CAE) y notas de crédito.
- `finanzas`: Cuenta intermedia `VALORES_A_RENDIR`, rendiciones, cheques y posición fiscal.
- `rrhh`: Legajos cifrados y liquidación histórica (módulo activable).
