# FinCore — Sistema de Gestión Financiera Personal

Aplicación de control patrimonial diario construida bajo **Arquitectura Hexagonal (Clean Architecture)**, aritmética decimal exacta y doble modo de persistencia (**Nube con PostgreSQL/Supabase** y **Modo Demo Sandbox en LocalStorage**).

## Características Principales (MVP v1.2)
- **Doble Modo de Operación:** Autenticación segura con aislamiento multi-tenant en PostgreSQL/Supabase (RLS) o **Modo Demo interactivo** local sin registro con reinicio de datos de prueba (*seed*).
- **Precisión Financiera (`RN-01`):** Cálculos monetarios exactos (`NUMERIC(19, 4)` / decimal sin punto flotante binario) con redondeo bancario *Half-Even*.
- **Control Patrimonial y Liquidez Real (`RN-04`, `RN-05`):** Gestión de cuentas (Efectivo, Débito/Bancaria, Ahorro/Inversión) diferenciando el **Saldo Neto** del **Saldo Disponible Real** tras descontar compromisos pendientes del mes.
- **Libro Mayor Inmutable y Auditable (`RN-02`, `RN-03`):** Registro de ingresos, gastos y transferencias internas atómicas (neutras en reportes), con trazabilidad y borrado lógico (*soft delete*).
- **Presupuestos y Pagos Programados:** Límites mensuales por categoría con alertas visuales (80% y 100%) y ejecución/confirmación de pagos recurrentes.

## Documentación del Proyecto (SDLC)
- [Fase 1: Especificación de Requerimientos de Software (SRS v1.2)](./docs/SRS.md)
- **Fase 2: Diseño de Arquitectura y Modelado de Datos**
  - [Paso 2.1: Diseño de Dominio, Puertos y Diagrama de Clases](./docs/architecture/domain-class-diagram.md)
  - [Paso 2.2: Modelo Entidad-Relación (ERD), Esquema SQL PostgreSQL y Políticas RLS](./docs/architecture/database-schema-erd.md)
  - *Paso 2.3: Arquitectura Hexagonal y Diagramas de Secuencia (Próximamente)*
  - *Paso 2.4: Diagramas de Flujo y Wireframes Base (Próximamente)*

## Licencia
Este proyecto está licenciado bajo los términos de **GNU Affero General Public License v3.0 (GNU AGPLv3)**. Consulta el archivo [LICENSE](./LICENSE) para más detalles.