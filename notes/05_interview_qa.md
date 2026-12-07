# 05 — Interview Q&A Guide

### 1. Walk me through FleetGuard end-to-end in 60 seconds.
> "FleetGuard is a predictive maintenance platform for connected vehicle fleets. On the **live path**, simulated or streamed vehicle telemetry (`volt`, `rotate`, `pressure`, `vibration`) flows through Kafka (or direct DB in local dev) into a RandomForest model that computes 27 rolling-window features and predicts failure probability in ~5 ms, updating PostgreSQL and a live React dashboard. When an operator clicks a vehicle, FastAPI runs SHAP `TreeExplainer` on-demand to show which sensors drove the risk score. On the **batch path**, an Airflow DAG runs weekly to export historical data, engineer 3h/24h rolling features with PySpark, run a hyperparameter sweep logged in MLflow, and promote the highest-AUC model. Everything is containerized with Docker, monitored via Prometheus and Grafana, tested/deployed with GitHub Actions, and provisioned on AWS with Terraform."

---

### 2. What is the difference between Kafka and PySpark here?
- **Kafka** is on the **real-time inference path**: it acts as a high-throughput buffer/queue between telemetry producers and the ML consumer (`consumer.py`) so spikes don't drop events or overload PostgreSQL. It moves individual JSON events in real time without doing heavy math.
- **PySpark** is on the **offline retraining path**: Airflow triggers it weekly to scan large batches of historical data, clean anomalies, and compute 3h/24h rolling features across all machines where single-machine Pandas would run out of memory.

---

### 3. Why use Kafka at all? Can't vehicles write straight to PostgreSQL?
For 10–20 vehicles in local dev, direct DB writes work fine (which is why `runner.py` has a `Direct DB` mode). At real fleet scale (thousands of trucks sending readings every second):
1. PostgreSQL would hit write locks and slow down dashboard `SELECT` queries.
2. Any DB/ML hiccup would block or drop incoming telemetry; Kafka buffers events safely and lets multiple consumers scale horizontally.
3. Multiple downstream services (ML consumer, S3 archiver, alert engine) can consume the same Kafka topic independently without polling Postgres.

---

### 4. Why does Zookeeper exist if Kafka Brokers already handle topics?
Brokers handle the **data** (receiving, storing, serving messages), while Zookeeper historically handled **cluster metadata & distributed consensus** — tracking which brokers are alive, who the cluster Controller is, and who owns partition leadership during failures (preventing split-brain). *(Note: Modern Kafka introduces KRaft mode to remove Zookeeper; this stack uses Confluent Kafka 7.5.0 in Zookeeper mode.)*

---

### 5. Why do you have both `predict_fast()` and `predict()`?
`RandomForest.predict_proba()` takes **~5 ms**, while `shap.TreeExplainer.shap_values()` takes **~2 seconds**. Running SHAP for every vehicle on every simulation tick would bottleneck the pipeline. So the streaming/simulator loop calls `predict_fast()` to keep risk levels updated in real time, and SHAP is computed **on-demand** only when a user inspects a specific machine.

---

### 6. Why are there both `3h` and `24h` rolling features, and how does the simulator handle them?
- **3h mean/std** catches sudden spikes or acute faults (e.g., `voltage_spike`).
- **24h mean/std** catches gradual wear (e.g., `bearing_wear` vibration creeping up).
- Because a live demo can't wait 24 real hours, `VehicleState` compresses them to `deque(maxlen=60)` and `deque(maxlen=240)` and pre-warms the buffers on scenario switches (`set_scenario()`).

---

### 7. What is the difference between Airflow and PySpark?
- **Airflow** is the **orchestrator / scheduler** (the "manager" that runs the 8-step DAG every Sunday at 2 AM, handles freshness short-circuiting and retries).
- **PySpark** is the **distributed compute engine** (the "worker" Airflow invokes to clean data and engineer rolling features).

---

### 8. How does the React dashboard update live without WebSockets?
`FleetDashboard.jsx` runs a `useEffect` watching `simStatus?.is_running`. While active, it polls FastAPI every **3 seconds** (`setInterval(refresh, 3000)`) for `/api/fleet`, `/api/vehicles`, and `/api/simulation/status`. Switching sort/filter options only reorders React state in the browser and never interrupts the backend simulation thread.

---

### 9. How could you add distributed tracing?
Right now Prometheus handles metrics (`/metrics` and `/api/metrics/fleet`). To trace individual requests or telemetry events end-to-end across `Producer → Kafka → Consumer → ML → PostgreSQL`, we could add **OpenTelemetry** (`opentelemetry-instrumentation-fastapi`, `sqlalchemy`, `kafka`) exporting to **Jaeger** or **Grafana Tempo**.
