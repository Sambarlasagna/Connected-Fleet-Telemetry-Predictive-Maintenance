# 04 — System Design & Low-Level Design (LLD)

## High-Level Architecture (HLD)

```mermaid
flowchart LR
    subgraph Live["Loop 1: Real-Time Inference"]
        SIM["Simulator / Vehicles"] -->|"JSON event"| KAFKA["Kafka (vehicle-telemetry)"]
        SIM -->|"Direct DB mode"| API["FastAPI Backend"]
        KAFKA --> CONS["Kafka Consumer"]
        CONS -->|"predict_fast (~5ms)"| ML["RandomForest + SHAP"]
        API -->|"predict_fast / SHAP (~2s)"| ML
        CONS --> DB[("PostgreSQL")]
        API <--> DB
        UI["React Dashboard"] <-->|"REST + 3s poll"| API
    end

    subgraph Batch["Loop 2: Weekly Retraining (Airflow)"]
        AF["Airflow DAG"] -->|"Export CSV"| SP["PySpark (3h/24h features)"]
        SP --> TR["sklearn Sweep + MLflow"]
        TR -->|"Promote best"| ML
    end

    subgraph Ops["Loop 3: Observability"]
        API -->|"/metrics & /api/metrics/fleet"| PROM["Prometheus"]
        PROM --> GRAF["Grafana"]
    end
```

### Component Summary

| Component | Layer | Responsibility | Latency / Cadence |
|---|---|---|---|
| `SimulationRunner` + `VehicleState` | Ingestion | Generates 4 sensor signals + rolling buffers | `1x`–`5x` ticks/sec |
| `producer.py` / `consumer.py` | Streaming | Buffers events in Kafka, computes 50-row DB stats | Real-time (`~5 ms` inference) |
| `ml_service.py` | Inference | `predict_fast()` for ticks; `predict()` + SHAP for UI | `~5 ms` fast / `~2 s` SHAP |
| `FastAPI` (`backend/`) | API | Serves REST endpoints, runs simulator, exports `/metrics` | `< 50 ms` (except SHAP) |
| `React` (`frontend/`) | UI | Polls fleet status & renders charts + SHAP bars | `3 s` polling interval |
| `Airflow` + `PySpark` + `MLflow` | Retraining | Weekly data export, rolling features, sweep & promotion | Weekly (Sun 2:00 AM UTC) |

---

## Live Sequence Diagram

```mermaid
sequenceDiagram
    participant UI as React Dashboard
    participant API as FastAPI (simulation.py)
    participant SIM as SimulationRunner
    participant ML as ml_service.py
    participant DB as PostgreSQL

    UI->>API: POST /api/simulation/start
    API->>SIM: runner.start(machines 1..10)
    loop Every tick (1 / speed sec)
        SIM->>SIM: vehicle.tick() + feature_vector()
        SIM->>ML: predict_fast(27 features)
        ML-->>SIM: (prob, risk_level, action)
        SIM->>DB: INSERT telemetry + predictions, UPDATE machines/alerts
    end
    loop Every 3s while running
        UI->>API: GET /api/fleet & /api/vehicles
        API->>DB: SELECT latest fleet & machine states
        DB-->>UI: Updated cards & risk levels
    end
    UI->>API: GET /api/vehicles/{id}/prediction
    API->>ML: predict(features) with SHAP TreeExplainer
    ML-->>UI: Top 8 SHAP feature contributions
```

---

## Low-Level Design (LLD) — Core Classes & Modules

```mermaid
classDiagram
    class SimulationRunner {
        -Lock _lock
        -Thread _thread
        -Dict~int, VehicleState~ _vehicles
        +bool is_running
        +int tick_count
        +start(get_db, machine_ids, scenario, speed, demo)
        +stop()
        +reset_db(db)
        +get_status()
        -_run_loop()
    }

    class VehicleState {
        +int machine_id
        +str scenario
        +float degradation
        -deque _short_buf
        -deque _long_buf
        +tick() Dict
        +feature_vector() Dict
        +telemetry_row() Dict
        +set_scenario(scenario)
    }

    class MLService {
        -_model Pipeline
        -_explainer TreeExplainer
        -_feature_cols List~str~
        +predict_fast(features) Tuple
        +predict(features) Tuple
        -_classify(prob) Tuple
    }

    SimulationRunner "1" *-- "10" VehicleState : manages
    SimulationRunner --> MLService : calls predict_fast()
```

### 1. Simulation Engine (`simulator/`)
- **`scenarios.py`:** Pure, stateless functions (`scenario_normal`, `scenario_overheat`, `scenario_voltage_spike`, `scenario_bearing_wear`, `scenario_degradation`, `scenario_random_fault`) that take `(sensors, degradation)` and return Gaussian-noised sensor values shifted by degradation `d ∈ [0.0, 1.0]`. Also defines `DEMO_SCRIPT`.
- **`vehicle.py` (`VehicleState`):** Stateful per-machine object storing:
  - `sensors` dict, `degradation`, `scenario`, `model_idx`, `age`
  - `_short_buf` (`deque(maxlen=60)`) approximating 3h rolling window
  - `_long_buf` (`deque(maxlen=240)`) approximating 24h rolling window
  - `set_scenario()` pre-warms both buffers with projected fault readings so ML predictions react immediately without waiting 240 ticks.
  - `feature_vector()` builds the 27-feature dict (`4` raw + `16` rolling mean/std + `5` error counts + `model_idx` + `age`).
- **`runner.py` (`SimulationRunner`):** Thread-safe singleton (`threading.Lock`, `threading.Event`) managing `VehicleState` objects for Machines `1..10`, ticking at `interval = 1.0 / speed`, calling `predict_fast()`, updating `machines` + `telemetry` + `predictions` + `alerts`, and committing per tick.

### 2. Kafka Streaming Pipeline (`streaming/`)
- **`producer.py`:** Lazy singleton (`_producer = None`, `_kafka_unavailable` flag). Serializes JSON with `key=machine_id` so all events for a vehicle land in order on the same Kafka partition (`acks="all"`, `retries=3`).
- **`consumer.py`:** Standalone worker polling `vehicle-telemetry` (`auto_offset_reset="latest"`). For each event:
  1. Inserts raw row into `telemetry`.
  2. Runs `build_features(event, db)` — queries `machines` metadata and `AVG`/`STDDEV` over the last 50 `telemetry` rows.
  3. Calls `predict_fast(features)` (~5 ms) and updates `machines`, `predictions`, and auto-opens/auto-resolves `alerts`.

### 3. ML Inference (`backend/app/services/ml_service.py`)
- **Lazy Singleton:** `_model`, `_explainer`, `_feature_cols` are loaded once from `rf_model.pkl` and `model_meta.json` (auto-detecting Docker `/app/ml/model` vs. local `../../../ml/model`).
- **Two Paths:**
  - `predict_fast(features)` → `predict_proba(x)[0][1]` (~5 ms)
  - `predict(features)` → `predict_proba` + `scaler.transform(x)` → `shap.TreeExplainer.shap_values()` → top 8 features by `|SHAP|` (fallback to `rf.feature_importances_`).
- **Risk Classification (`_classify`):**
  - `prob >= 0.70` → `critical`
  - `prob >= 0.40` → `at_risk`
  - `< 0.40` → `healthy`

### 4. Backend Process & Module Execution
- Only `uvicorn app.main:app` runs in `start.ps1` (plus `consumer.py` in `docker compose up`).
- All `routes/`, `ml_service.py`, and `simulator/` files are imported into that single FastAPI process and triggered by HTTP requests from `frontend/src/services/api.js`.

---

## Key Design Tradeoffs
1. **No SHAP in the hot loop:** Running SHAP on 10–20 vehicles every tick (`~2s × 10 = 20s/tick`) would stall real-time ingestion. Skipping SHAP in `predict_fast()` keeps ticks at ~5 ms/vehicle, while `GET /api/vehicles/{id}/prediction` computes SHAP on-demand.
2. **Direct DB fallback in `runner.py`:** `_KAFKA_AVAILABLE = False` lets local `.\start.ps1` dev mode work without running a separate `consumer.py` process.
3. **Compressed rolling windows in simulator:** `60` and `240` ticks stand in for `3h` and `24h` so fault progressions are visible in 15–90 seconds during demos.
4. **Polling (`3s`) vs. WebSockets:** `FleetDashboard.jsx` polls `/api/fleet` and `/api/vehicles` every 3s while `is_running` is true — simpler state sync and zero persistent socket overhead for a dashboard.

