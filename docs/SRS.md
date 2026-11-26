# Especificación de Requerimientos de Software (SRS)
**Estándar IEEE 830 / ISO 29148 — Sistema de Gestión Financiera Personal (FinCore MVP)**

| Atributo del Documento | Detalle Técnico y de Gobernanza |
| :--- | :--- |
| **Fase SDLC** | Fase 1: Elicitación y Análisis de Requerimientos |
| **Versión / Estado** | Versión 1.2 (Línea Base Aprobada) |
| **Proyecto** | Sistema de Gestión Financiera Personal — Arquitectura Escalable (`Web First -> Mobile Ready`) |
| **Metodología SDLC** | Desarrollo Iterativo e Incremental guiado por SWEBOK / IEEE 29148 |
| **Stack Objetivo** | Frontend Web (React / Next.js + TypeScript), Backend / BaaS (Supabase / PostgreSQL), Adaptador Local Demo (`localStorage` / `IndexedDB`), Capa de Dominio desacoplada (Arquitectura Hexagonal) |
| **Licenciamiento** | GNU Affero General Public License v3.0 (`GNU AGPLv3`) |
| **Propósito** | Definir la línea base del alcance del MVP (incluyendo Modo Autenticado y Modo Demo Sandbox), reglas de negocio contables, requerimientos funcionales (RF), no funcionales (RNF) e historias de usuario. |

---

## 1. Propósito, Visión y Contexto del Proyecto

El presente documento establece la Especificación de Requerimientos de Software (SRS) correspondiente a la Fase 1 del Ciclo de Vida de Desarrollo de Software (SDLC) para el Sistema de Gestión Financiera Personal. El proyecto nace de la necesidad de contar con una herramienta de control patrimonial diario de alta precisión numérica, libre de fricciones en el registro cotidiano y arquitectónicamente preparada para evolucionar desde una aplicación web personal hasta una plataforma multiusuario con soporte móvil nativo o híbrido.

* **Problema Central:** Las aplicaciones comerciales suelen ocultar la lógica de cálculo de saldos, carecen de trazabilidad inmutable ante ediciones o presentan rigidez para separar el dinero disponible real del dinero comprometido en pagos programados.
* **Solución Propuesta (MVP):** Un núcleo financiero basado en *ledger* (libro mayor simplificado de movimientos) con aritmética decimal exacta, gestión de cuentas líquidas/ahorro, categorización jerárquica, presupuestos mensuales, control de compromisos recurrentes y un Modo Demo interactivo con almacenamiento local temporal para evaluación sin registro.
* **Valor Estratégico:** Servir simultáneamente como herramienta de uso diario en producción real y como pieza central de portafolio de ingeniería de software, permitiendo probar el sistema al instante sin fricción de registro y demostrando el poder de la Arquitectura Hexagonal mediante adaptadores intercambiables (Supabase vs. Storage Local).

---

## 2. Alcance del Producto: Definición del MVP vs. Fases Futuras

Para garantizar una entrega funcional rápida, verificable y libre de sobreingeniería temprana (YAGNI), se delimita estrictamente qué entra en la Versión 1.2 (MVP) y qué queda diferido para iteraciones posteriores.

| Módulo / Capacidad | Incluido en MVP (v1.2) | Diferido a Post-MVP (v2.0+) | Justificación Técnica y de Negocio |
| :--- | :--- | :--- | :--- |
| **Autenticación, Perfil y Modo Demo** | Registro/Login individual con aislamiento en nube (RLS en Supabase), moneda base configurable (ej. USD) y Modo Demo Sandbox con datos genéricos precargados y persistencia local temporal. | Multimoneda con tasas de cambio automáticas en tiempo real, perfiles familiares compartidos y migración directa de sesión Demo a cuenta registrada. | Permite validar seguridad multi-tenant en producción y ofrece acceso inmediato "cero fricción" para pruebas y portafolio. |
| **Gestión de Cuentas** | CRUD de cuentas líquidas y de ahorro (Efectivo, Cuenta Bancaria/Débito, Ahorro/Inversión), saldo inicial, estado activo/archivado y cálculo dinámico de balance. | Cuentas de pasivo / Tarjetas de Crédito (ciclos de facturación, fechas de corte/pago, cupos) y sincronización bancaria vía Open Banking. | Establece las entidades contables de liquidez base sin introducir todavía la complejidad contable de pasivos revolventes. |
| **Libro de Movimientos (Ledger)** | Registro de Ingresos, Gastos y Transferencias entre cuentas propias con fecha efectiva, descripción, categoría y notas. | División de transacciones (*Split transactions*) en múltiples categorías y adjunto de recibos OCR. | El 95% del uso diario ocurre aquí; debe ser rápido, atómico y auditable. |
| **Categorías y Etiquetas** | Árbol de categorías de 2 niveles (`Categoría Padre -> Subcategoría`) diferenciadas por tipo (`Ingreso`/`Gasto`) + etiquetas libres. | Reglas automáticas de autocategorización basadas en historial o ML. | Proporciona granularidad analítica sin saturar la interfaz de captura. |
| **Pagos Programados y Recurrentes** | Definición de compromisos futuros o recurrentes (suscripciones, servicios, obligaciones), alertas visuales de vencimiento, modalidad automática o manual y cálculo de *Saldo Disponible Real*. | Ejecución automática en segundo plano mediante cron jobs con conciliación bancaria. | Vital para evitar gastar dinero que ya está comprometido para gastos fijos del mes. |
| **Presupuestos** | Asignación de límites mensuales por categoría de gasto con barra de progreso (consumido vs. presupuestado) y alertas al 80% y 100%. | Presupuestos acumulativos (*rollover*) y proyecciones de flujo de caja a 12 meses. | Convierte el registro pasivo en una herramienta activa de disciplina financiera. |
| **Analítica y Exportación** | Dashboard mensual (Ingresos vs. Gastos, flujo neto, top categorías, evolución de patrimonio) y exportación a CSV/Excel. | Reportes PDF personalizados con gráficos avanzados e inteligencia predictiva. | Brinda visibilidad inmediata del estado financiero y portabilidad total de los datos. |

---

## 3. Reglas de Negocio Financieras (RNF-NEG)

Las siguientes reglas gobiernan el dominio financiero de la aplicación. Estas reglas son invariantes del negocio: deben residir en la capa de dominio/persistencia y aplicarse de manera idéntica tanto en el modo autenticado (PostgreSQL/Supabase) como en el modo demo (almacenamiento local).

| ID Regla | Nombre | Definición Formal e Invariante Contable |
| :--- | :--- | :--- |
| **RN-01** | **Precisión Decimal Exacta** | Ningún monto monetario puede almacenarse o calcularse usando tipos de punto flotante binario (`FLOAT`, `DOUBLE`, `number` estándar sin control). En base de datos se usará `NUMERIC(19, 4)` (y enteros en centavos o librerías decimales en el cliente/dominio) con redondeo *Half-Even* (redondeo bancario) a 2 decimales para visualización. |
| **RN-02** | **Inmutabilidad Histórica y Auditoría** | Todo movimiento financiero registra timestamps de creación (`created_at`) y última modificación (`updated_at`). La eliminación desde la interfaz de usuario ejecuta un borrado lógico (*soft delete* vía `deleted_at`) o un asiento de reverso para preservar la trazabilidad del saldo histórico. |
| **RN-03** | **Naturaleza de las Transferencias** | Una transferencia entre dos cuentas del mismo usuario (ej. `Banco -> Efectivo`) **NO** constituye ni un ingreso ni un gasto. Genera dos movimientos vinculados atómicamente (salida en cuenta origen, entrada en cuenta destino por el mismo monto) y tiene efecto neutro (`0.00`) en los reportes de ingresos, gastos y patrimonio neto. |
| **RN-04** | **Cálculo de Saldo de Cuenta** | El saldo actual de una cuenta es siempre igual a: $\text{Saldo Inicial} + \sum(\text{Ingresos confirmados}) - \sum(\text{Gastos confirmados}) + \sum(\text{Transferencias entrantes}) - \sum(\text{Transferencias salientes})$. No se permite editar el saldo actual arbitrariamente sin generar una transacción de `Ajuste de Saldo`. |
| **RN-05** | **Saldo Disponible Real vs. Saldo Neto** | El sistema distinguirá entre **Saldo Neto / Contable** (dinero actualmente disponible en cuentas activas) y **Saldo Disponible Real** ($\text{Saldo Neto} - \sum(\text{Pagos programados pendientes dentro del ciclo mensual vigente})$). |
| **RN-06** | **Integridad Referencial de Categorías** | No se permite eliminar físicamente una categoría que tenga movimientos asociados. Si el usuario desea retirarla, debe archivarse (`is_active = false`) o reasignar sus movimientos previos a otra categoría. |
| **RN-07** | **Atomicidad Transaccional** | Toda operación que afecte múltiples registros (como una transferencia entre cuentas o la confirmación de un pago programado) debe ejecutarse de forma atómica (transacción ACID en PostgreSQL o actualización transaccional de estado en almacenamiento local). Si falla una parte, se revierte toda la operación. |
| **RN-08** | **Aislamiento y Volatilidad del Modo Demo** | Los datos generados o modificados durante una sesión en **Modo Demo** residen exclusivamente en el almacenamiento local temporal del navegador (`localStorage` / `sessionStorage`). Nunca se envían ni persisten en la base de datos remota (Supabase) y pueden restablecerse a su estado inicial genérico (*seed*) en cualquier momento. |

> **Nota Arquitectónica sobre Consistencia y Adaptadores (RN-04 y RN-08):**
> 1. En producción (Supabase), mantener una columna `cached_balance` actualizada mediante triggers transaccionales o funciones RPC en PostgreSQL garantiza lecturas instantáneas sin sacrificar la verdad única del *ledger*.
> 2. Gracias a la Arquitectura Hexagonal (RNF-02), el Modo Demo se implementa inyectando un `LocalStorageRepositoryAdapter` en lugar del `SupabaseRepositoryAdapter`, reutilizando exactamente las mismas entidades y casos de uso del dominio.

---

## 4. Requerimientos Funcionales (RF)

Los requerimientos funcionales describen los comportamientos específicos que el sistema debe ejecutar, clasificados según el método **MoSCoW** (*Must Have*, *Should Have*, *Could Have*).

### 4.1 Módulo de Autenticación, Acceso Demo y Gestión de Cuentas

| ID | Requerimiento | Descripción Detallada | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-01** | Registro e Inicio de Sesión | El sistema debe permitir al usuario autenticarse de forma segura mediante correo electrónico y contraseña (y proveedores OAuth opcionales), manteniendo sesiones persistentes con tokens JWT refrescables para guardar su información en la nube. | **Must Have** |
| **RF-01B** | Acceso a Modo Demo Interactivo | Desde la pantalla de acceso, el usuario podrá elegir ingresar directamente a un **Modo Demo** sin crear cuenta ni ingresar credenciales. El sistema cargará un conjunto de datos financieros genéricos de ejemplo (cuentas, movimientos, categorías, presupuestos y pagos programados) almacenados temporalmente en el navegador para que pueda operar, crear, editar y probar todas las funcionalidades. | **Must Have** |
| **RF-01C** | Indicador y Reinicio de Sesión Demo | Mientras el usuario opere en Modo Demo, la interfaz mostrará un banner visible indicando que los datos son temporales y locales, ofreciendo dos acciones rápidas: **Restablecer datos de prueba** (volver al *seed* inicial) y **Crear cuenta / Iniciar sesión** para salir del modo demo. | **Must Have** |
| **RF-02** | Creación de Cuentas Financieras | El usuario podrá crear cuentas especificando: nombre, tipo (`Efectivo`, `Cuenta Bancaria/Débito`, `Ahorro/Inversión`), moneda, saldo inicial e identificador visual (color/icono). | **Must Have** |
| **RF-03** | Edición y Archivado de Cuentas | El usuario podrá modificar los metadatos de una cuenta y archivarla cuando deje de utilizarla. Una cuenta archivada no aparece en los selectores de nuevos movimientos, pero conserva su historial en reportes pasados. | **Must Have** |
| **RF-04** | Ajuste Manual de Saldo | El sistema proveerá una acción dedicada para cuadrar el saldo real de una cuenta frente al saldo registrado, generando automáticamente un movimiento en la categoría de sistema `Ajuste de Balance`. | **Should Have** |

### 4.2 Módulo de Transacciones (Core Ledger)

| ID | Requerimiento | Descripción Detallada | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-05** | Registro de Ingreso / Gasto | El usuario podrá registrar un movimiento indicando: tipo (`Ingreso`/`Gasto`), monto ($> 0$), cuenta afectada, categoría/subcategoría, fecha y hora de la transacción, título/comercio y nota opcional. | **Must Have** |
| **RF-06** | Registro de Transferencia Interna | El usuario podrá transferir fondos entre dos cuentas activas distintas, especificando cuenta origen, cuenta destino, monto y fecha. El sistema validará que $\text{origen} \neq \text{destino}$. | **Must Have** |
| **RF-07** | Edición y Eliminación Segura | El usuario podrá editar los datos de un movimiento existente (manteniendo validación de monto $> 0$) o eliminarlo (*soft delete*), recalculando de forma inmediata y atómica los saldos de las cuentas involucradas. | **Must Have** |
| **RF-08** | Búsqueda y Filtrado Multicriterio | El libro de movimientos permitirá filtrar por rango de fechas, cuenta, tipo de movimiento, categoría, rango de montos y búsqueda de texto libre por descripción o nota, con paginación eficiente. | **Must Have** |
| **RF-09** | Etiquetado Transversal (Tags) | El usuario podrá asociar una o más etiquetas personalizadas (ej. `#gym`, `#quito`, `#reembolsable`) a cualquier movimiento para análisis cruzados independientes de la categoría. | **Could Have** |

### 4.3 Módulo de Categorías, Presupuestos y Compromisos

| ID | Requerimiento | Descripción Detallada | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-10** | Gestión de Categorías Jerárquicas | El sistema proveerá un catálogo inicial de categorías estándar y permitirá crear, editar y archivar categorías padre y subcategorías asociadas exclusivamente a `Ingreso` o `Gasto`. | **Must Have** |
| **RF-11** | Configuración de Presupuestos Mensuales | El usuario podrá definir un monto límite mensual por categoría de gasto. El sistema calculará en tiempo real el monto ejecutado, el remanente y el porcentaje de consumo. | **Must Have** |
| **RF-12** | Alertas Visuales de Presupuesto | El sistema destacará visualmente las categorías cuyo gasto supere el `80%` (advertencia ámbar) y el `100%` (alerta roja) del presupuesto asignado para el mes en curso. | **Should Have** |
| **RF-13** | Gestión de Pagos Programados | El usuario podrá registrar obligaciones futuras o recurrentes (periodicidad: única, semanal, quincenal, mensual, anual) indicando fecha de próximo vencimiento, monto estimado y cuenta sugerida, siendo posible seleccionar si el pago se ejecutará automáticamente al llegar la fecha o requiere confirmación manual. | **Must Have** |
| **RF-14** | Confirmación de Pago Programado | Con una sola acción (`Marcar como pagado`), el sistema convertirá el compromiso pendiente en una transacción real ejecutada en la fecha actual (o seleccionada) y avanzará la fecha del próximo ciclo si es recurrente. | **Must Have** |

### 4.4 Módulo de Analítica, Dashboard y Portabilidad

| ID | Requerimiento | Descripción Detallada | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-15** | Dashboard Ejecutivo Mensual | Pantalla principal que muestre: Patrimonio Neto Total, Saldo Neto Total, Saldo Disponible Real (descontando compromisos del mes), Ingresos del mes, Gastos del mes y Flujo Neto (Ahorro del mes). | **Must Have** |
| **RF-16** | Visualizaciones Gráficas | El dashboard incluirá: (a) Gráfico de distribución de gastos por categoría (dona/barras) y (b) Gráfico comparativo de evolución mensual Ingresos vs. Gastos de los últimos 6 meses. | **Must Have** |
| **RF-17** | Exportación de Datos | El usuario podrá exportar el historial filtrado de transacciones a formato CSV estándar (UTF-8 con BOM) y/o Excel (`.xlsx`) para respaldo externo o auditoría. | **Could Have** |

---

## 5. Requerimientos No Funcionales (RNF)

Los requerimientos no funcionales definen los atributos de calidad, restricciones técnicas, estándares de seguridad y criterios de arquitectura necesarios para que el sistema sea robusto y mantenible.

| ID | Atributo de Calidad | Especificación Técnica y Métrica de Aceptación |
| :--- | :--- | :--- |
| **RNF-01** | **Seguridad y Aislamiento (RLS)** | En modo autenticado, todas las tablas en PostgreSQL/Supabase deben tener habilitado **Row Level Security (RLS)** estricto, garantizando a nivel de motor de base de datos que un usuario solo acceda a registros donde `user_id = auth.uid()`. En Modo Demo, ninguna petición de escritura se envía al backend. |
| **RNF-02** | **Arquitectura Desacoplada** | El código debe separar la lógica de negocio (casos de uso, entidades, puertos/interfaces de repositorio) de los adaptadores de persistencia (`SupabaseAdapter` para usuarios registrados y `LocalStorageAdapter` para el Modo Demo), siguiendo Arquitectura Hexagonal / Clean Architecture. |
| **RNF-03** | **Rendimiento y Latencia** | El tiempo de respuesta de consultas del dashboard y listado paginado de movimientos (50 registros) debe ser inferior a `300 ms` bajo condiciones normales de red. Se implementarán índices compuestos en `(user_id, transaction_date DESC)` y `(user_id, account_id)`. |
| **RNF-04** | **Diseño Responsivo (Mobile-First)** | La interfaz web debe ser completamente funcional y ergonómica en pantallas móviles (desde `360px` de ancho) y escritorio (hasta `1920px+`), optimizando el flujo de registro rápido de gastos desde el smartphone. |
| **RNF-05** | **Integridad e Idempotencia** | Las operaciones financieras críticas deben ser idempotentes frente a dobles clics accidentales en la UI (*debouncing* / bloqueo de botón en envío + validación de estado). |
| **RNF-06** | **Mantenibilidad y Documentación** | El código fuente se mantendrá en un repositorio Git estructurado bajo convenciones estándar (*Conventional Commits*), tipado estricto con TypeScript y pruebas unitarias sobre las reglas de negocio financieras (cálculo de saldos, transferencias y redondeos). |
| **RNF-07** | **Cumplimiento de Licencia** | Todo el código fuente del proyecto se distribuirá bajo los términos de la licencia **GNU AGPLv3**, incluyendo el archivo `LICENSE` en la raíz del repositorio y encabezados correspondientes. |

---

## 6. Historias de Usuario y Criterios de Aceptación (Backlog MVP)

A continuación se detallan las historias de usuario prioritarias redactadas bajo el formato estándar (*Como / Quiero / Para*) junto con criterios de aceptación verificables en formato Gherkin (*Dado / Cuando / Entonces*).

### HU-00: Elección de Modo de Acceso (Cuenta Registrada vs. Demo Local)
**Como** visitante o evaluador del sistema, **quiero** elegir entre iniciar sesión para guardar mis datos en la nube o entrar a una demo interactiva con datos genéricos locales, **para** probar el funcionamiento completo de la aplicación sin tener que registrarme primero.
* **Dado** que estoy en la pantalla de bienvenida/login, **cuando** selecciono `Probar Demo`, **entonces** accedo inmediatamente al dashboard poblado con datos financieros ficticios coherentes (cuentas, movimientos, presupuestos y pagos programados) almacenados temporalmente en mi navegador.
* **Dado** que estoy navegando en Modo Demo y registro un nuevo gasto o creo una cuenta, **cuando** recargo la página, **entonces** mis cambios de prueba se mantienen en el almacenamiento local temporal sin haber realizado llamadas de escritura al servidor.
* **Dado** que estoy en Modo Demo y presiono `Restablecer Demo`, **entonces** el almacenamiento local temporal se limpia y se vuelve a cargar el conjunto de datos genéricos originales.
* **Dado** que estoy en Modo Demo y decido `Iniciar Sesión / Crear Cuenta`, **entonces** el sistema me redirige al flujo de autenticación real y cambia el adaptador de persistencia hacia la base de datos en la nube (Supabase).

### HU-01: Gestión de Cuentas Financieras
**Como** usuario del sistema, **quiero** crear y administrar mis distintas cuentas (efectivo, banco, ahorro) con sus saldos iniciales, **para** centralizar mi patrimonio en un solo lugar.
* **Dado** que estoy autenticado (o en modo demo), **cuando** creo una cuenta de tipo `Banco` con saldo inicial `500.00`, **entonces** la cuenta aparece activa en mi resumen con saldo `500.00` y suma al patrimonio neto.
* **Dado** que creo una cuenta de tipo `Ahorro` con saldo inicial `1200.00`, **entonces** el sistema la registra como activo líquido/ahorro y suma `1200.00` en el cálculo del patrimonio neto global.
* **Dado** que intento crear una cuenta sin nombre o con un formato numérico inválido, **entonces** el sistema bloquea el envío y muestra un mensaje claro de validación.

### HU-02: Registro Rápido y Edición de Gastos e Ingresos
**Como** usuario cotidiano, **quiero** registrar o corregir un ingreso o gasto en menos de 15 segundos seleccionando cuenta, monto, categoría y fecha, **para** mantener mis finanzas al día sin fricción.
* **Dado** que registro un gasto de `12.50` en la cuenta `Efectivo` bajo la categoría `Alimentación`, **cuando** guardo el movimiento, **entonces** el saldo de `Efectivo` disminuye exactamente en `12.50` y el total gastado del mes aumenta en `12.50`.
* **Dado** que intento registrar un movimiento con monto igual a `0` o negativo, **entonces** el sistema rechaza la operación indicando que el monto debe ser mayor a cero.
* **Dado** que edito posteriormente el monto de ese gasto de `12.50` a `15.00`, **entonces** el saldo de la cuenta `Efectivo` se ajusta automáticamente por la diferencia (`-2.50`) sin duplicar registros.
* **Dado** que intento editar posteriormente el monto de ese gasto de `12.50` a un monto igual a `0` o negativo, **entonces** el sistema rechaza la operación indicando que el monto debe ser mayor a cero.

### HU-03: Transferencias entre Cuentas Propias
**Como** usuario que mueve dinero entre sus cuentas (ej. retiro de cajero o traslado a cuenta de ahorro), **quiero** registrar transferencias internas, **para** que mis saldos reflejen la realidad sin distorsionar mis estadísticas de gastos.
* **Dado** que tengo `300.00` en `Banco` y `20.00` en `Efectivo`, **cuando** registro una transferencia de `50.00` de `Banco` hacia `Efectivo`, **entonces** `Banco` pasa a `250.00`, `Efectivo` pasa a `70.00`, y el reporte mensual de gastos e ingresos permanece inalterado.
* **Dado** que selecciono la misma cuenta como origen y destino, **entonces** el sistema impide guardar la transferencia.

### HU-04: Control de Pagos Programados y Saldo Disponible Real
**Como** usuario con obligaciones financieras fijas, **quiero** registrar mis pagos programados del mes (automáticos o con confirmación) y ver cuánto dinero tengo realmente libre, **para** evitar gastar fondos comprometidos.
* **Dado** que tengo un saldo neto líquido de `800.00` y un pago programado pendiente de `Alquiler` por `350.00` dentro del mes actual, **cuando** consulto el dashboard, **entonces** visualizo un **Saldo Neto** de `800.00` y un **Saldo Disponible Real** de `450.00`.
* **Dado** que ejecuto la acción `Confirmar Pago` sobre el compromiso de `Alquiler`, **entonces** se crea un gasto real por `350.00` en la cuenta seleccionada, el compromiso pasa a estado pagado (o avanza al siguiente mes si es recurrente) y el Saldo Neto y Disponible Real quedan ambos en `450.00`.

### HU-05: Seguimiento de Presupuestos por Categoría
**Como** usuario disciplinado, **quiero** asignar límites mensuales de gasto por categoría y ver mi progreso en tiempo real, **para** corregir desviaciones antes de fin de mes.
* **Dado** que fijo un presupuesto de `200.00` para `Comida y Restaurantes` en el mes actual y llevo gastados `165.00` (`82.5%`), **cuando** veo la tarjeta de presupuestos, **entonces** el indicador se muestra en estado de advertencia (ámbar) indicando `35.00` disponibles.
* **Dado** que registro un nuevo gasto de `40.00` en esa categoría (total `205.00` / `102.5%`), **entonces** el indicador cambia a alerta crítica (rojo) mostrando un exceso de `5.00`.

### HU-06: Consulta de Dashboard y Exportación de Respaldo
**Como** propietario de mis datos financieros, **quiero** visualizar un resumen mensual consolidado con gráficos y poder exportar mis movimientos a CSV/Excel, **para** analizar mi evolución y conservar respaldos locales.
* **Dado** que tengo movimientos registrados en el mes actual, **cuando** abro el dashboard, **entonces** veo métricas exactas de Ingresos, Gastos, Flujo Neto, gráficos de distribución y evolución de los últimos 6 meses.
* **Dado** que aplico un filtro de fechas en el historial de movimientos y presiono `Exportar`, **entonces** se descarga un archivo legible con todos los campos del libro mayor respetando los decimales exactos.

---

## 7. Matriz de Trazabilidad y Siguientes Pasos (Fase 2)

Con la aprobación de esta especificación (**SRS v1.2**), se cierra la **Fase 1 del SDLC** y se habilita el inicio de la **Fase 2: Diseño de Arquitectura y Modelado de Datos**, cuyos entregables directos serán:

1. **Modelo Entidad-Relación (ERD) y Esquema SQL en PostgreSQL:** Definición de tablas (`users`, `accounts`, `categories`, `transactions`, `tags`, `transaction_tags`, `scheduled_payments`, `budgets`), restricciones `CHECK`, índices y políticas RLS.
2. **Diseño de Arquitectura Hexagonal (Dual Persistence):** Estructura de carpetas desacoplada (`Domain`, `Application/UseCases`, `Infrastructure/SupabaseAdapter` & `LocalStorageDemoAdapter`, `Presentation/UI`).
3. **Prototipo Wireframe de Baja/Media Fidelidad:** Flujos de pantalla para Pantalla de Bienvenida (Login vs. Demo), Dashboard, Registro Rápido y Gestión de Compromisos.