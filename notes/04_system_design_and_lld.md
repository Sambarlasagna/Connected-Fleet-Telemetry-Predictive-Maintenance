# 04 — System Design & Low-Level Design (LLD)

## High-Level Architecture (HLD)
FleetGuard separates **low-latency live inference** from **heavy batch retraining**:
1. **Ingestion & Simulation:** `SimulationRunner` ticks `VehicleState` instances (or external producers publish to Kafka `vehicle-telemetry`).
2. **Inference Service:** `ml_service.py` loads `rf_model.pkl` once and exposes `predict_fast()` (~5 ms, no SHAP) for the hot loop and `predict()` (~2 s, with SHAP) for on-demand detail views.
3. **Storage:** PostgreSQL stores current machine state (`machines`), time-series readings (`telemetry`), prediction history (`predictions`), and active incidents (`alerts`).
4. **API & UI:** FastAPI exposes REST + Prometheus `/metrics`; React polls every 3s during active simulations.
5. **Batch Retraining:** Airflow triggers PySpark + MLflow weekly to retrain on historical data without impacting live API latency.

---

## Low-Level Design (LLD)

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
