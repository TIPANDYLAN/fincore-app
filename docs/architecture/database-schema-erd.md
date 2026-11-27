# Modelo Entidad-Relación (ERD) y Esquema SQL PostgreSQL — FinCore MVP

| Atributo del Documento | Detalle Técnico |
| :--- | :--- |
| **Proyecto** | Sistema de Gestión Financiera Personal (**FinCore MVP**) |
| **Fase SDLC** | Fase 2: Diseño de Arquitectura y Modelado de Datos (Paso 2.2) |
| **Estándar de Referencia** | SWEBOK / IEEE 29148 (Trazable a SRS v1.2 y Paso 2.1) |
| **Motor Objetivo** | PostgreSQL 15+ (Supabase BaaS con Row Level Security) |
| **Licencia** | GNU Affero General Public License v3.0 (GNU AGPLv3) |

---

## 1. Propósito del Modelo de Datos

Este documento especifica el diseño lógico y físico de la base de datos relacional para el modo autenticado en nube de **FinCore MVP**, garantizando el cumplimiento estricto de las reglas de negocio financieras (`RN-01` a `RN-07`) y los requerimientos no funcionales de seguridad y rendimiento (`RNF-01`, `RNF-03`, `RNF-05`).

* **Aislamiento de Credenciales:** La autenticación y gestión de contraseñas residen en el esquema protegido `auth.users` de Supabase. La tabla `public.profiles` extiende `auth.users` 1 a 1 con las preferencias del dominio financiero.
* **Precisión Decimal Exacta (`RN-01`):** Todos los montos monetarios se almacenan como `NUMERIC(19, 4)`, prohibiendo tipos de punto flotante binario (`FLOAT` / `DOUBLE`).
* **Trazabilidad y Borrado Lógico (`RN-02`):** Todas las entidades principales registran `created_at`, `updated_at` y `deleted_at` (*soft delete*).

---

## 2. Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    PROFILES ||--o{ ACCOUNTS : "posee"
    PROFILES ||--o{ CATEGORIES : "define"
    PROFILES ||--o{ TAGS : "crea"
    PROFILES ||--o{ TRANSACTIONS : "registra"
    PROFILES ||--o{ SCHEDULED_PAYMENTS : "programa"
    PROFILES ||--o{ BUDGETS : "asigna"

    ACCOUNTS ||--o{ TRANSACTIONS : "afecta"
    ACCOUNTS ||--o{ SCHEDULED_PAYMENTS : "cuenta_sugerida"

    CATEGORIES ||--o{ CATEGORIES : "subcategoria_de (2 niveles)"
    CATEGORIES ||--o{ TRANSACTIONS : "clasifica"
    CATEGORIES ||--o{ SCHEDULED_PAYMENTS : "categoriza"
    CATEGORIES ||--o{ BUDGETS : "limita"

    TRANSACTIONS ||--o{ TRANSACTION_TAGS : "tiene"
    TAGS ||--o{ TRANSACTION_TAGS : "etiqueta"

    PROFILES {
        uuid id PK "FK -> auth.users.id"
        char(3) base_currency
        text display_name
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    ACCOUNTS {
        uuid id PK
        uuid user_id FK
        varchar name
        varchar account_type "cash | bank | savings"
        char(3) currency
        numeric initial_balance "NUMERIC(19,4)"
        numeric cached_balance "NUMERIC(19,4)"
        varchar color
        varchar icon
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    CATEGORIES {
        uuid id PK
        uuid user_id FK
        uuid parent_id FK "Nullable (Nivel 1 o 2)"
        varchar name
        varchar category_type "income | expense"
        boolean is_system
        boolean is_active
        varchar color
        varchar icon
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    TRANSACTIONS {
        uuid id PK
        uuid user_id FK
        uuid account_id FK
        uuid category_id FK "Nullable en transferencias"
        varchar tx_type "income | expense | transfer_out | transfer_in"
        numeric amount "NUMERIC(19,4) > 0"
        varchar title
        text notes
        timestamptz occurred_at
        uuid transfer_pair_id "Vincula par atómico"
        varchar idempotency_key
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    TAGS {
        uuid id PK
        uuid user_id FK
        varchar name
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    TRANSACTION_TAGS {
        uuid transaction_id PK,FK
        uuid tag_id PK,FK
    }

    SCHEDULED_PAYMENTS {
        uuid id PK
        uuid user_id FK
        uuid account_id FK
        uuid category_id FK
        varchar title
        numeric amount "NUMERIC(19,4) > 0"
        varchar frequency "once | weekly | biweekly | monthly | yearly"
        varchar execution_mode "manual | auto"
        date next_due_date
        varchar status "pending | paid | cancelled"
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    BUDGETS {
        uuid id PK
        uuid user_id FK
        uuid category_id FK
        date period_month "Primer día del mes"
        numeric limit_amount "NUMERIC(19,4) > 0"
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
```

---

## 3. Esquema SQL Completo (DDL, Índices, Triggers/RPC y RLS)

### 3.1 Definición de Tablas y Restricciones `CHECK`

```sql
-- Extensiones necesarias
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- 1. Perfil y preferencias del usuario autenticado
CREATE TABLE IF NOT EXISTS public.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  base_currency CHAR(3) NOT NULL DEFAULT 'USD',
  display_name TEXT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ NULL
);

-- 2. Cuentas financieras (liquidez y ahorro/inversión en MVP)
CREATE TABLE IF NOT EXISTS public.accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  name VARCHAR(80) NOT NULL,
  account_type VARCHAR(20) NOT NULL CHECK (account_type IN ('cash', 'bank', 'savings')),
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  initial_balance NUMERIC(19, 4) NOT NULL DEFAULT 0.0000,
  cached_balance NUMERIC(19, 4) NOT NULL DEFAULT 0.0000,
  color VARCHAR(20) NULL,
  icon VARCHAR(40) NULL,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ NULL,
  CONSTRAINT uq_accounts_user_name UNIQUE (user_id, name)
);

-- 3. Categorías jerárquicas de 2 niveles (Ingreso / Gasto)
CREATE TABLE IF NOT EXISTS public.categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  parent_id UUID NULL REFERENCES public.categories(id) ON DELETE RESTRICT,
  name VARCHAR(80) NOT NULL,
  category_type VARCHAR(10) NOT NULL CHECK (category_type IN ('income', 'expense')),
  is_system BOOLEAN NOT NULL DEFAULT FALSE, -- Ej. Ajuste de Balance (RF-04)
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  color VARCHAR(20) NULL,
  icon VARCHAR(40) NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ NULL
);

-- 4. Etiquetas transversales (RF-09)
CREATE TABLE IF NOT EXISTS public.tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  name VARCHAR(50) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ NULL,
  CONSTRAINT uq_tags_user_name UNIQUE (user_id, name)
);

-- 5. Libro mayor de movimientos (Core Ledger)
CREATE TABLE IF NOT EXISTS public.transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  account_id UUID NOT NULL REFERENCES public.accounts(id) ON DELETE RESTRICT,
  category_id UUID NULL REFERENCES public.categories(id) ON DELETE RESTRICT,
  tx_type VARCHAR(15) NOT NULL CHECK (tx_type IN ('income', 'expense', 'transfer_out', 'transfer_in')),
  amount NUMERIC(19, 4) NOT NULL CHECK (amount > 0),
  title VARCHAR(140) NOT NULL,
  notes TEXT NULL,
  occurred_at TIMESTAMPTZ NOT NULL,
  transfer_pair_id UUID NULL, -- Vincula salida y entrada de una transferencia interna (RN-03)
  idempotency_key VARCHAR(128) NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ NULL,
  CONSTRAINT chk_transfer_requires_pair CHECK (
    (tx_type IN ('transfer_out', 'transfer_in') AND transfer_pair_id IS NOT NULL)
    OR
    (tx_type IN ('income', 'expense'))
  ),
  CONSTRAINT chk_non_transfer_has_category CHECK (
    tx_type IN ('transfer_out', 'transfer_in') OR category_id IS NOT NULL
  )
);

-- 6. Relación muchos-a-muchos entre movimientos y etiquetas
CREATE TABLE IF NOT EXISTS public.transaction_tags (
  transaction_id UUID NOT NULL REFERENCES public.transactions(id) ON DELETE CASCADE,
  tag_id UUID NOT NULL REFERENCES public.tags(id) ON DELETE CASCADE,
  PRIMARY KEY (transaction_id, tag_id)
);

-- 7. Pagos programados y recurrentes (RF-13 y RF-14)
CREATE TABLE IF NOT EXISTS public.scheduled_payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  account_id UUID NOT NULL REFERENCES public.accounts(id) ON DELETE RESTRICT,
  category_id UUID NOT NULL REFERENCES public.categories(id) ON DELETE RESTRICT,
  title VARCHAR(140) NOT NULL,
  amount NUMERIC(19, 4) NOT NULL CHECK (amount > 0),
  frequency VARCHAR(15) NOT NULL CHECK (frequency IN ('once', 'weekly', 'biweekly', 'monthly', 'yearly')),
  execution_mode VARCHAR(10) NOT NULL DEFAULT 'manual' CHECK (execution_mode IN ('manual', 'auto')),
  next_due_date DATE NOT NULL,
  status VARCHAR(15) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'cancelled')),
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ NULL
);

-- 8. Presupuestos mensuales por categoría de gasto (RF-11 y RF-12)
CREATE TABLE IF NOT EXISTS public.budgets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  category_id UUID NOT NULL REFERENCES public.categories(id) ON DELETE RESTRICT,
  period_month DATE NOT NULL, -- Primer día del mes, ej. '2026-11-01'
  limit_amount NUMERIC(19, 4) NOT NULL CHECK (limit_amount > 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ NULL,
  CONSTRAINT uq_budgets_user_category_month UNIQUE (user_id, category_id, period_month)
);
```

### 3.2 Índices de Rendimiento e Idempotencia (`RNF-03`, `RNF-05`)

```sql
-- Consultas paginadas del libro mayor ordenadas cronológicamente
CREATE INDEX IF NOT EXISTS idx_tx_user_occurred_desc
  ON public.transactions (user_id, occurred_at DESC)
  WHERE deleted_at IS NULL;

-- Filtrado y recálculo rápido por cuenta
CREATE INDEX IF NOT EXISTS idx_tx_user_account
  ON public.transactions (user_id, account_id)
  WHERE deleted_at IS NULL;

-- Agregación mensual de gastos por categoría para dashboard y presupuestos
CREATE INDEX IF NOT EXISTS idx_tx_user_category_occurred
  ON public.transactions (user_id, category_id, occurred_at)
  WHERE deleted_at IS NULL AND tx_type = 'expense';

-- Prevención de duplicados por doble clic o reintentos
CREATE UNIQUE INDEX IF NOT EXISTS uq_tx_user_idempotency
  ON public.transactions (user_id, idempotency_key)
  WHERE idempotency_key IS NOT NULL AND deleted_at IS NULL;

-- Búsqueda de pagos programados activos pendientes del mes
CREATE INDEX IF NOT EXISTS idx_sched_user_due_status
  ON public.scheduled_payments (user_id, next_due_date, status)
  WHERE deleted_at IS NULL AND is_active = TRUE;
```

### 3.3 Triggers y Funciones RPC Atómicas (`RN-03`, `RN-04`, `RN-06`, `RN-07`)

```sql
-- A. Recálculo exacto de saldo de cuenta desde el ledger activo (RN-04)
CREATE OR REPLACE FUNCTION public.recalculate_account_balance(p_account_id UUID)
RETURNS VOID
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_initial NUMERIC(19, 4);
  v_net_movements NUMERIC(19, 4);
BEGIN
  SELECT initial_balance INTO v_initial
  FROM public.accounts
  WHERE id = p_account_id;

  IF NOT FOUND THEN
    RETURN;
  END IF;

  SELECT COALESCE(SUM(
    CASE
      WHEN tx_type IN ('income', 'transfer_in') THEN amount
      WHEN tx_type IN ('expense', 'transfer_out') THEN -amount
      ELSE 0
    END
  ), 0.0000)
  INTO v_net_movements
  FROM public.transactions
  WHERE account_id = p_account_id
    AND deleted_at IS NULL;

  UPDATE public.accounts
  SET cached_balance = v_initial + v_net_movements,
      updated_at = NOW()
  WHERE id = p_account_id;
END;
$$;

CREATE OR REPLACE FUNCTION public.trg_sync_account_balance()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    PERFORM public.recalculate_account_balance(NEW.account_id);
  ELSIF TG_OP = 'UPDATE' THEN
    PERFORM public.recalculate_account_balance(NEW.account_id);
    IF OLD.account_id <> NEW.account_id THEN
      PERFORM public.recalculate_account_balance(OLD.account_id);
    END IF;
  ELSIF TG_OP = 'DELETE' THEN
    PERFORM public.recalculate_account_balance(OLD.account_id);
  END IF;
  RETURN NULL;
END;
$$;

CREATE TRIGGER after_transaction_change
AFTER INSERT OR UPDATE OR DELETE ON public.transactions
FOR EACH ROW
EXECUTE FUNCTION public.trg_sync_account_balance();

-- B. Transferencia interna atómica entre dos cuentas del usuario (RN-03, RN-07)
CREATE OR REPLACE FUNCTION public.create_atomic_transfer(
  p_from_account_id UUID,
  p_to_account_id UUID,
  p_amount NUMERIC(19, 4),
  p_title VARCHAR(140),
  p_notes TEXT,
  p_occurred_at TIMESTAMPTZ,
  p_idempotency_key VARCHAR(128) DEFAULT NULL
)
RETURNS UUID
LANGUAGE plpgsql
SECURITY INVOKER
AS $$
DECLARE
  v_user_id UUID := auth.uid();
  v_pair_id UUID := gen_random_uuid();
BEGIN
  IF v_user_id IS NULL THEN
    RAISE EXCEPTION 'Usuario no autenticado';
  END IF;

  IF p_from_account_id = p_to_account_id THEN
    RAISE EXCEPTION 'La cuenta origen y destino no pueden ser la misma (RF-06)';
  END IF;

  IF p_amount <= 0 THEN
    RAISE EXCEPTION 'El monto debe ser mayor a cero (RN-01)';
  END IF;

  IF NOT EXISTS (
    SELECT 1 FROM public.accounts
    WHERE id = p_from_account_id AND user_id = v_user_id AND is_active = TRUE AND deleted_at IS NULL
  ) OR NOT EXISTS (
    SELECT 1 FROM public.accounts
    WHERE id = p_to_account_id AND user_id = v_user_id AND is_active = TRUE AND deleted_at IS NULL
  ) THEN
    RAISE EXCEPTION 'Una o ambas cuentas no existen, no pertenecen al usuario o están archivadas';
  END IF;

  INSERT INTO public.transactions (
    user_id, account_id, category_id, tx_type, amount, title, notes, occurred_at, transfer_pair_id, idempotency_key
  ) VALUES (
    v_user_id, p_from_account_id, NULL, 'transfer_out', p_amount, p_title, p_notes, p_occurred_at, v_pair_id, p_idempotency_key
  );

  INSERT INTO public.transactions (
    user_id, account_id, category_id, tx_type, amount, title, notes, occurred_at, transfer_pair_id, idempotency_key
  ) VALUES (
    v_user_id, p_to_account_id, NULL, 'transfer_in', p_amount, p_title, p_notes, p_occurred_at, v_pair_id, NULL
  );

  RETURN v_pair_id;
END;
$$;

-- C. Validación de jerarquía de 2 niveles e integridad referencial en categorías (RN-06)
CREATE OR REPLACE FUNCTION public.trg_validate_category_rules()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
  v_parent_parent_id UUID;
  v_parent_type VARCHAR(10);
BEGIN
  IF TG_OP IN ('INSERT', 'UPDATE') AND NEW.parent_id IS NOT NULL THEN
    IF NEW.parent_id = NEW.id THEN
      RAISE EXCEPTION 'Una categoría no puede ser su propio padre';
    END IF;

    SELECT parent_id, category_type INTO v_parent_parent_id, v_parent_type
    FROM public.categories
    WHERE id = NEW.parent_id;

    IF v_parent_parent_id IS NOT NULL THEN
      RAISE EXCEPTION 'Solo se permiten categorías jerárquicas de máximo 2 niveles';
    END IF;

    IF v_parent_type <> NEW.category_type THEN
      RAISE EXCEPTION 'La subcategoría debe compartir el mismo tipo (income/expense) que su categoría padre';
    END IF;
  END IF;

  IF TG_OP = 'DELETE' THEN
    IF EXISTS (SELECT 1 FROM public.transactions WHERE category_id = OLD.id) THEN
      RAISE EXCEPTION 'No se puede eliminar físicamente una categoría con movimientos asociados; archívela (RN-06)';
    END IF;
  END IF;

  RETURN COALESCE(NEW, OLD);
END;
$$;

CREATE TRIGGER before_category_write_or_delete
BEFORE INSERT OR UPDATE OR DELETE ON public.categories
FOR EACH ROW
EXECUTE FUNCTION public.trg_validate_category_rules();
```

### 3.4 Políticas de Seguridad a Nivel de Fila (RLS — `RNF-01`)

```sql
-- Habilitar RLS en todas las tablas
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.accounts ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.transactions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.transaction_tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.scheduled_payments ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.budgets ENABLE ROW LEVEL SECURITY;

-- Profiles (identificado por id = auth.uid())
CREATE POLICY "profiles_owner_all"
ON public.profiles
FOR ALL
TO authenticated
USING (id = auth.uid())
WITH CHECK (id = auth.uid());

-- Tablas con columna user_id directa
CREATE POLICY "accounts_owner_all"
ON public.accounts
FOR ALL
TO authenticated
USING (user_id = auth.uid())
WITH CHECK (user_id = auth.uid());

CREATE POLICY "categories_owner_all"
ON public.categories
FOR ALL
TO authenticated
USING (user_id = auth.uid())
WITH CHECK (user_id = auth.uid());

CREATE POLICY "tags_owner_all"
ON public.tags
FOR ALL
TO authenticated
USING (user_id = auth.uid())
WITH CHECK (user_id = auth.uid());

CREATE POLICY "transactions_owner_all"
ON public.transactions
FOR ALL
TO authenticated
USING (user_id = auth.uid())
WITH CHECK (user_id = auth.uid());

CREATE POLICY "scheduled_payments_owner_all"
ON public.scheduled_payments
FOR ALL
TO authenticated
USING (user_id = auth.uid())
WITH CHECK (user_id = auth.uid());

CREATE POLICY "budgets_owner_all"
ON public.budgets
FOR ALL
TO authenticated
USING (user_id = auth.uid())
WITH CHECK (user_id = auth.uid());

-- Tabla puente transaction_tags (validación mediante pertenencia de la transacción)
CREATE POLICY "transaction_tags_owner_all"
ON public.transaction_tags
FOR ALL
TO authenticated
USING (
  EXISTS (
    SELECT 1
    FROM public.transactions t
    WHERE t.id = transaction_tags.transaction_id
      AND t.user_id = auth.uid()
  )
)
WITH CHECK (
  EXISTS (
    SELECT 1
    FROM public.transactions t
    WHERE t.id = transaction_tags.transaction_id
      AND t.user_id = auth.uid()
  )
);
```