# 03 — Database Schema (`database/schema.sql`)

FleetGuard uses **PostgreSQL 16** with 4 core tables and 2 performance indexes.

---

## Entity Relationship Diagram

```mermaid
erDiagram
    machines ||--o{ telemetry : "generates"
    machines ||--o{ predictions : "receives"
    machines ||--o{ alerts : "triggers"

    machines {
        INTEGER machine_id PK
        VARCHAR_50 machine_name
        VARCHAR_50 model
        INTEGER age
        VARCHAR_20 risk_level
        FLOAT failure_probability
        TIMESTAMP updated_at
    }

    telemetry {
        SERIAL id PK
        INTEGER machine_id FK
        TIMESTAMP timestamp
        FLOAT volt
        FLOAT rotate
        FLOAT pressure
        FLOAT vibration
    }

    predictions {
        SERIAL id PK
        INTEGER machine_id FK
        FLOAT failure_probability
        VARCHAR_20 risk_level
        TEXT recommended_action
        JSONB explanation
        TIMESTAMP created_at
    }

    alerts {
        SERIAL id PK
        INTEGER machine_id FK
        VARCHAR_20 risk_level
        TEXT message
        BOOLEAN resolved
        TIMESTAMP created_at
    }
```

---

## Tables

### 1. `machines`
Stores the current state and latest risk summary for each vehicle in the fleet (seeded with 100 vehicles; Machines `1`–`10` are active in live simulations).

| Column | Type | Constraints / Default | Purpose |
|---|---|---|---|
| `machine_id` | `INTEGER` | `PRIMARY KEY` | Unique vehicle ID (`1`..`100`) |
| `machine_name` | `VARCHAR(50)` | `NOT NULL` | Display name (e.g. `Machine 001`) |
| `model` | `VARCHAR(50)` | `NOT NULL` | Vehicle model (`Model A`..`Model D`) |
| `age` | `INTEGER` | `NOT NULL` | Vehicle age in years (used as ML feature) |
| `risk_level` | `VARCHAR(20)` | `NOT NULL DEFAULT 'healthy'` | `healthy`, `at_risk`, or `critical` |
| `failure_probability` | `FLOAT` | `NOT NULL DEFAULT 0.0` | Latest ML probability (`0.0` to `1.0`) |
| `updated_at` | `TIMESTAMP` | `DEFAULT NOW()` | Last update timestamp |

### 2. `telemetry`
Time-series log of raw sensor readings (written every simulation tick or Kafka event).

| Column | Type | Constraints / Default | Purpose |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Auto-increment row ID |
| `machine_id` | `INTEGER` | `NOT NULL REFERENCES machines(machine_id)` | Foreign key to `machines` |
| `timestamp` | `TIMESTAMP` | `NOT NULL` | Reading timestamp (UTC) |
| `volt` | `FLOAT` | | Voltage sensor reading (baseline ~170) |
| `rotate` | `FLOAT` | | Rotation speed (baseline ~450) |
| `pressure` | `FLOAT` | | Pressure reading (baseline ~100) |
| `vibration` | `FLOAT` | | Vibration level (baseline ~40) |

### 3. `predictions`
Historical audit log of ML predictions and SHAP explanations.

| Column | Type | Constraints / Default | Purpose |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Auto-increment row ID |
| `machine_id` | `INTEGER` | `NOT NULL REFERENCES machines(machine_id)` | Foreign key to `machines` |
| `failure_probability` | `FLOAT` | `NOT NULL` | Predicted failure probability |
| `risk_level` | `VARCHAR(20)` | `NOT NULL` | `healthy` (`<0.4`), `at_risk` (`0.4–0.69`), `critical` (`>=0.7`) |
| `recommended_action` | `TEXT` | | Actionable maintenance recommendation |
| `explanation` | `JSONB` | | Top SHAP feature contributions (computed on-demand in API; `{}` during fast streaming) |
| `created_at` | `TIMESTAMP` | `DEFAULT NOW()` | Prediction timestamp |

### 4. `alerts`
Tracks active and resolved critical-risk alerts per machine.

| Column | Type | Constraints / Default | Purpose |
|---|---|---|---|
| `id` | `SERIAL` | `PRIMARY KEY` | Auto-increment row ID |
| `machine_id` | `INTEGER` | `NOT NULL REFERENCES machines(machine_id)` | Foreign key to `machines` |
| `risk_level` | `VARCHAR(20)` | `NOT NULL` | Alert severity (`critical`) |
| `message` | `TEXT` | | Human-readable alert message |
| `resolved` | `BOOLEAN` | `DEFAULT FALSE` | Auto-resolved (`TRUE`) when machine drops below `critical` |
| `created_at` | `TIMESTAMP` | `DEFAULT NOW()` | Alert creation timestamp |

---

## Indexes
- `idx_telemetry_machine ON telemetry(machine_id, timestamp DESC)` — speeds up fetching the latest `N` telemetry rows per vehicle (used by charts and `consumer.py`'s rolling 50-row `AVG`/`STDDEV` query).
- `idx_predictions_machine ON predictions(machine_id)` — speeds up per-machine prediction lookups and `reset_db()`.

