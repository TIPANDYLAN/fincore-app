# Diseño de Dominio y Diagrama de Clases — FinCore MVP

| Atributo del Documento | Detalle Técnico |
| :--- | :--- |
| **Proyecto** | Sistema de Gestión Financiera Personal (**FinCore MVP**) |
| **Fase SDLC** | Fase 2: Diseño de Arquitectura y Modelado de Datos (Paso 2.1) |
| **Estándar de Referencia** | SWEBOK / IEEE 29148 (Trazable a SRS v1.2) |
| **Licencia** | GNU Affero General Public License v3.0 (GNU AGPLv3) |

---

## 1. Propósito del Modelo de Dominio

Este documento define las entidades, objetos de valor (*Value Objects*), servicios de dominio y puertos (*interfaces* de repositorio) que conforman el núcleo desacoplado de **FinCore MVP**, siguiendo **Arquitectura Hexagonal (Ports & Adapters)** (`RNF-02`).

El núcleo de dominio es completamente independiente del framework de interfaz (React/Next.js) y del mecanismo de persistencia (PostgreSQL/Supabase en la nube o `localStorage` en el Modo Demo), garantizando que las reglas contables (`RN-01` a `RN-08`) se ejecuten de manera idéntica en ambos entornos.

---

## 2. Diagrama de Clases (Mermaid)

```mermaid
classDiagram
    direction TB

    class Money {
        -Decimal amount
        -string currency
        +fromString(val, currency)$ Money
        +fromCents(cents, currency)$ Money
        +add(other) Money
        +subtract(other) Money
        +isPositive() boolean
        +toHalfEvenString(decimals) string
        +toDbNumeric() string
    }

    class Account {
        +string id
        +string userId
        +string name
        +AccountType type
        +Money initialBalance
        +Money cachedBalance
        +boolean isActive
        +Date deletedAt
        +archive() void
        +recalculateBalance(movements) Money
    }

    class Category {
        +string id
        +string userId
        +string parentId
        +string name
        +CategoryType type
        +boolean isSystem
        +boolean isActive
        +Date deletedAt
        +archive(hasMovements) void
    }

    class Transaction {
        +string id
        +string userId
        +string accountId
        +string categoryId
        +TxType type
        +Money amount
        +string title
        +string notes
        +Date occurredAt
        +string transferPairId
        +string idempotencyKey
        +Date deletedAt
        +softDelete() void
    }

    class Tag {
        +string id
        +string userId
        +string name
        +Date deletedAt
    }

    class ScheduledPayment {
        +string id
        +string userId
        +string accountId
        +string categoryId
        +string title
        +Money amount
        +Frequency frequency
        +ExecutionMode mode
        +Date nextDueDate
        +PaymentStatus status
        +boolean isActive
        +Date deletedAt
        +activate() void
        +deactivate() void
        +softDelete() void
        +confirmAndAdvance() Transaction
    }

    class Budget {
        +string id
        +string userId
        +string categoryId
        +Date periodMonth
        +Money limitAmount
        +Date deletedAt
        +evaluateUsage(spent) BudgetStatus
    }

    class BalanceCalculator {
        +calculateNetBalance(accounts) Money
        +calculateNetWorth(accounts) Money
        +calculateRealAvailableBalance(netBalance, pendingPayments) Money
    }

    class TransactionRepository {
        <<interface>>
        +create(tx) Promise~void~
        +createTransferPair(outTx, inTx) Promise~void~
        +update(tx) Promise~void~
        +softDelete(id, deletedAt) Promise~void~
        +listFiltered(filter) Promise~Page~Transaction~~
    }

    class AccountRepository {
        <<interface>>
        +getById(id) Promise~Account~
        +listActive(userId) Promise~Account[]~
        +save(account) Promise~void~
    }

    class ScheduledPaymentRepository {
        <<interface>>
        +getPendingForMonth(userId, month) Promise~ScheduledPayment[]~
        +save(payment) Promise~void~
        +confirmPayment(paymentId, tx) Promise~void~
    }

    Account "1" --> "*" Transaction : registra
    Category "1" --> "*" Category : subcategoría (2 niveles)
    Category "1" --> "*" Transaction : clasifica
    Transaction "*" -- "*" Tag : etiqueta
    ScheduledPayment --> Account : cuenta sugerida
    ScheduledPayment --> Category : categoría gasto
    Budget --> Category : límite mensual
    BalanceCalculator ..> Account : lee saldos
    BalanceCalculator ..> ScheduledPayment : descuenta pendientes activos
    Transaction ..> Money : usa
    Account ..> Money : usa
    ScheduledPayment ..> Money : usa
    Budget ..> Money : usa
```

---

## 3. Especificación Detallada de Clases, Atributos y Métodos

### 3.1 Objetos de Valor y Servicios de Dominio

#### `Money` (Value Object)
Encapsula valores monetarios con aritmética decimal exacta (`RN-01`), evitando errores de punto flotante binario (`FLOAT` / `DOUBLE` / `number` sin control). Es inmutable: cada operación aritmética devuelve una nueva instancia.

* **Atributos:**
  * `amount` *(privado, `Decimal`)*: valor numérico exacto de alta precisión.
  * `currency` *(`string`)*: código ISO-4217 de 3 letras (ej. `'USD'`).
* **Métodos:**
  * `fromString(val, currency)` *(estático)*: instancia un `Money` validando formato numérico estricto.
  * `fromCents(cents, currency)` *(estático)*: instancia un `Money` desde enteros escalados/centavos.
  * `add(other)` / `subtract(other)`: suma o resta montos de la misma moneda retornando un nuevo `Money`.
  * `isPositive()`: retorna `true` si el monto es estrictamente mayor a `0.0000`.
  * `toHalfEvenString(decimals)`: formatea el monto a `N` decimales (por defecto `2` en interfaz) aplicando redondeo bancario *Half-Even* (`RN-01`).
  * `toDbNumeric()`: serializa el valor a cadena decimal compatible con `NUMERIC(19, 4)`.

#### `BalanceCalculator` (Domain Service)
Servicio puro sin estado encargado de calcular las métricas financieras consolidadas definidas en `RN-04`, `RN-05` y `RF-15`.

* **Métodos:**
  * `calculateNetBalance(accounts)`: suma los saldos actuales de las cuentas líquidas activas (`cash`, `bank`).
  * `calculateNetWorth(accounts)`: calcula el patrimonio neto total del MVP sumando cuentas activas de liquidez y ahorro/inversión (`cash`, `bank`, `savings`).
  * `calculateRealAvailableBalance(netBalance, pendingPayments)`: descuenta del saldo neto todos los pagos programados activos (`isActive === true`, `deletedAt === null`) en estado `pending` cuyo vencimiento (`nextDueDate`) caiga dentro del ciclo mensual vigente:
    $$\text{Saldo Disponible Real} = \text{Saldo Neto} - \sum(\text{Pagos programados activos pendientes del mes})$$

---

### 3.2 Entidades del Dominio

#### `Account`
Representa cada cuenta financiera del usuario (`RF-02`, `RF-03`, `RN-04`).

* **Atributos:**
  * `id` *(`string` / UUID)*: identificador único de la cuenta.
  * `userId` *(`string` / UUID)*: propietario de la cuenta.
  * `name` *(`string`)*: nombre descriptivo (ej. `"Banco"`, `"Efectivo"`, `"Fondo de Ahorro"`).
  * `type` *(`'cash' | 'bank' | 'savings'`)*: clasificación de cuenta soportada en el MVP.
  * `initialBalance` *(`Money`)*: saldo inicial declarado al crear la cuenta.
  * `cachedBalance` *(`Money`)*: saldo actual materializado para consultas rápidas y validado contra el *ledger*.
  * `isActive` *(`boolean`)*: indica si la cuenta está operativa o archivada (`RF-03`).
  * `deletedAt` *(`Date | null`)*: marca de borrado lógico (`RN-02`).
* **Métodos:**
  * `archive()`: establece `isActive = false` para excluir la cuenta de nuevos movimientos manteniendo intacto su historial.
  * `recalculateBalance(movements)`: aplica la invariante `RN-04`:
    $$\text{Saldo Actual} = \text{Saldo Inicial} + \sum(\text{Ingresos}) - \sum(\text{Gastos}) + \sum(\text{Transferencias entrantes}) - \sum(\text{Transferencias salientes})$$

#### `Category`
Representa el catálogo jerárquico de 2 niveles (Categoría Padre $\rightarrow$ Subcategoría) para ingresos y gastos (`RF-10`, `RN-06`).

* **Atributos:**
  * `id` *(`string` / UUID)*: identificador único.
  * `userId` *(`string` / UUID)*: propietario de la categoría.
  * `parentId` *(`string | null`)*: referencia a la categoría padre (nivel 1) o `null` si es raíz.
  * `name` *(`string`)*: nombre de la categoría o subcategoría.
  * `type` *(`'income' | 'expense'`)*: restringe su uso a ingresos o gastos.
  * `isSystem` *(`boolean`)*: marca categorías reservadas del sistema (ej. *Ajuste de Balance* en `RF-04`).
  * `isActive` *(`boolean`)*: permite archivar categorías sin romper integridad referencial (`RN-06`).
  * `deletedAt` *(`Date | null`)*: marca de borrado lógico.
* **Métodos:**
  * `archive(hasMovements)`: implementa `RN-06`; si existen movimientos vinculados, impide la eliminación física y fuerza el archivado (`isActive = false`).

#### `Transaction`
Unidad atómica e inmutable/auditable del libro mayor (*Core Ledger*) (`RF-05`, `RF-06`, `RF-07`, `RN-02`, `RN-03`).

* **Atributos:**
  * `id` *(`string` / UUID)*: identificador único del asiento.
  * `userId` *(`string` / UUID)*: propietario del movimiento.
  * `accountId` *(`string` / UUID)*: cuenta afectada.
  * `categoryId` *(`string | null`)*: categoría asociada (obligatoria en `income` y `expense`; nula en transferencias internas).
  * `type` *(`'income' | 'expense' | 'transfer_out' | 'transfer_in'`)*: naturaleza contable del movimiento.
  * `amount` *(`Money`)*: monto estrictamente positivo (`> 0`).
  * `title` *(`string`)*: comercio, concepto o descripción breve.
  * `notes` *(`string | null`)*: observaciones opcionales.
  * `occurredAt` *(`Date`)*: fecha y hora efectiva del movimiento.
  * `transferPairId` *(`string | null`)*: UUID compartido por las dos patas (`transfer_out` y `transfer_in`) de una misma transferencia interna (`RN-03`).
  * `idempotencyKey` *(`string | null`)*: clave única por petición para prevenir duplicados por doble clic (`RNF-05`).
  * `deletedAt` *(`Date | null`)*: marca de *soft delete* (`RN-02`).
* **Métodos:**
  * `softDelete()`: establece `deletedAt = new Date()` sin destruir la fila física, disparando el recálculo atómico del saldo.

#### `Tag`
Etiqueta transversal libre (`RF-09`) aplicable a cualquier movimiento independientemente de su categoría.

* **Atributos:** `id`, `userId`, `name`, `deletedAt`.

#### `ScheduledPayment`
Modela obligaciones futuras o recurrentes, tanto manuales como automáticas (`RF-13`, `RF-14`, `RN-02`, `RN-05`).

* **Atributos:**
  * `id` *(`string` / UUID)*: identificador único del compromiso.
  * `userId` *(`string` / UUID)*: propietario.
  * `accountId` *(`string` / UUID)*: cuenta sugerida/asignada para el cargo.
  * `categoryId` *(`string` / UUID)*: categoría de gasto asociada.
  * `title` *(`string`)*: descripción del compromiso (ej. `"Alquiler"`, `"Internet"`).
  * `amount` *(`Money`)*: monto estimado del pago (`> 0`).
  * `frequency` *(`'once' | 'weekly' | 'biweekly' | 'monthly' | 'yearly'`)*: periodicidad del ciclo.
  * `mode` *(`'manual' | 'auto'`)*: indica si requiere confirmación del usuario o ejecución automática al vencimiento.
  * `nextDueDate` *(`Date`)*: fecha del próximo vencimiento.
  * `status` *(`'pending' | 'paid' | 'cancelled'`)*: estado del ciclo actual.
  * `isActive` *(`boolean`)*: permite pausar o reactivar una obligación recurrente sin eliminarla ni perder su configuración.
  * `deletedAt` *(`Date | null`)*: marca de borrado lógico (*soft delete*) para trazabilidad y auditoría.
* **Métodos:**
  * `activate()` / `deactivate()`: habilita o pausa el pago recurrente modificando `isActive`.
  * `softDelete()`: marca `deletedAt` y desactiva el registro sin eliminarlo físicamente.
  * `confirmAndAdvance()`: genera la instancia `Transaction` de tipo `'expense'` correspondiente al pago ejecutado y actualiza `nextDueDate` al siguiente período según `frequency` (o cambia `status` a `'paid'` si `frequency === 'once'`).

#### `Budget`
Define el límite mensual de gasto por categoría y evalúa alertas visuales (`RF-11`, `RF-12`).

* **Atributos:**
  * `id` *(`string` / UUID)*: identificador único.
  * `userId` *(`string` / UUID)*: propietario.
  * `categoryId` *(`string` / UUID)*: categoría de gasto monitoreada.
  * `periodMonth` *(`Date`)*: primer día del mes presupuestado (ej. `2026-11-01`).
  * `limitAmount` *(`Money`)*: tope de gasto mensual (`> 0`).
  * `deletedAt` *(`Date | null`)*: marca de borrado lógico.
* **Métodos:**
  * `evaluateUsage(spent)`: calcula porcentaje de consumo y retorna estado:
    * `normal` ($< 80\%$)
    * `warning` ($\ge 80\%$ y $< 100\%$, alerta ámbar)
    * `exceeded` ($\ge 100\%$, alerta roja)

---

## 4. Puertos (Interfaces de Persistencia) y Multiplicidades

### 4.1 Rol de los Puertos en la Arquitectura Hexagonal
Los puertos (`TransactionRepository`, `AccountRepository`, `ScheduledPaymentRepository`) son contratos definidos en la capa de dominio que declaran **qué operaciones de persistencia requieren los casos de uso**, ocultando el detalle de implementación:
* **Adaptador Producción (`Supabase*Repository`):** implementa los puertos mediante consultas SQL/RPC transaccionales protegidas por RLS (`RNF-01`, `RN-07`).
* **Adaptador Demo (`Local*Repository`):** implementa los mismos puertos operando sobre `localStorage` aislado en el navegador (`RN-08`), permitiendo probar todo el flujo sin tocar la base de datos remota.

### 4.2 Resumen de Multiplicidades

| Relación | Multiplicidad | Semántica de Negocio |
| :--- | :---: | :--- |
| `Account` $\rightarrow$ `Transaction` | `1` a `*` | Una cuenta registra cero o muchos movimientos; cada movimiento afecta a una cuenta. |
| `Category` $\rightarrow$ `Category` | `1` a `*` | Una categoría padre agrupa cero o varias subcategorías (máximo 2 niveles). |
| `Category` $\rightarrow$ `Transaction` | `1` a `*` | Una categoría clasifica múltiples ingresos o gastos; las transferencias no llevan categoría. |
| `Transaction` $\leftrightarrow$ `Tag` | `*` a `*` | Un movimiento puede tener múltiples etiquetas y una etiqueta puede asociarse a muchos movimientos. |
| `ScheduledPayment` $\rightarrow$ `Account` | `*` a `1` | Varios pagos programados pueden apuntar a una misma cuenta sugerida. |
| `ScheduledPayment` $\rightarrow$ `Category` | `*` a `1` | Varios pagos programados pueden imputarse a una misma categoría de gasto. |
| `Budget` $\rightarrow$ `Category` | `*` a `1` | Una categoría puede tener un presupuesto por cada mes calendario (`periodMonth`). |