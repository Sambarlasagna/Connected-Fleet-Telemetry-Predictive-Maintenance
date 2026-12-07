# 01 — Project Overview & End-to-End Workflow

## What FleetGuard Does
FleetGuard is an end-to-end **predictive maintenance platform** for connected vehicle fleets. It simulates real-time vehicle sensor telemetry (`volt`, `rotate`, `pressure`, `vibration`), predicts mechanical failure risk using a trained **RandomForest** model, explains *why* a vehicle is at risk using **SHAP**, and surfaces everything through a live **React** dashboard with **Prometheus + Grafana** observability and **Airflow + PySpark + MLflow** weekly retraining.

---

## The 3-Loop Workflow

### Loop 1: Real-Time Monitoring & Prediction *(runs every tick)*
```
VehicleState (simulator/)
   │  Generates volt, rotate, pressure, vibration + fault degradation curves
   ▼
Kafka (producer.py → broker/zookeeper → consumer.py)
   │  [or Direct DB shortcut in .\start.ps1 dev mode]
   ▼
Feature Engineering + predict_fast() (~5 ms)
   │  Builds 27 rolling features → RandomForest outputs failure_probability + risk_level
   ▼
PostgreSQL (telemetry, predictions, machines, alerts)
   │
   ▼
FastAPI (backend/) ──► React Dashboard (frontend/)
   ▲                       polls every 3s while simulation runs;
   └── on-demand SHAP ◄──── clicking a vehicle runs full predict() (~2s)
```

### Loop 2: Automated Weekly Retraining *(Sundays 2:00 AM UTC via Airflow)*
```
Airflow DAG (airflow/dags/fleetguard_retrain_dag.py)
   │
   ├─► 1. data_freshness_check    — short-circuits if < 500 new telemetry rows
   ├─► 2. export_telemetry        — dumps PostgreSQL telemetry to CSV
   ├─► 3. spark_preprocessing     — PySpark cleans data + quality scoring
   ├─► 4. spark_feature_eng       — PySpark computes true 3h & 24h rolling features
   ├─► 5. train_baseline          — trains default RandomForest, logs to MLflow
   ├─► 6. hyperparameter_sweep    — trains 4 more configs, compares AUC-ROC
   ├─► 7. promote_best_model      — promotes highest-AUC model to Production
   └─► 8. notify_complete         — updates model_meta.json & summary report
```

### Loop 3: Observability & Deployment *(Ops)*
- **Prometheus** scrapes `/metrics` (HTTP latency/counts) and `/api/metrics/fleet` (fleet risk counts) every 15s.
- **Grafana** (`:3000`) visualizes Prometheus metrics on a pre-built FleetGuard dashboard.
- **GitHub Actions** (`.github/workflows/deploy.yml`) runs backend/frontend tests, builds Docker images to GHCR, and deploys to AWS EC2 via SSH.
- **Terraform** (`deploy/terraform/main.tf`) provisions the AWS VPC, subnet, security group, EC2 `t3.medium`, Elastic IP, and S3 bucket.

---

## Two Ways to Run Locally

| | `.\start.ps1` (Dev / Hybrid) | `docker compose up -d` (Full Stack) |
|---|---|---|
| **In Docker** | `postgres`, `zookeeper`, `kafka` | All services (`postgres`, `zookeeper`, `kafka`, `seeder`, `backend`, `consumer`, `frontend`, `prometheus`, `grafana`) |
| **Backend & Frontend** | Run natively on Windows (`uvicorn --reload`, `npm run dev`) | Run in containers (`uvicorn`, Nginx static build) |
| **Hot Reload** | Yes | Requires `--build` |
| **Kafka `consumer.py`** | Not started (uses `Direct DB` mode) | Started automatically |
| **Prometheus & Grafana** | Not started | Started automatically (`:9090`, `:3000`) |

---

## Simulation Modes
- **Idle (default):** Dashboard shows the seeded PostgreSQL snapshot; nothing ticks until started.
- **Normal Simulation:** Applies one chosen fault scenario (`normal`, `overheat`, `voltage_spike`, `bearing_wear`, `degradation`, `random_fault`) to Machines `001`–`010` at `1x`, `2x`, or `5x` speed.
- **Demo Mode (`DEMO_SCRIPT`):** Runs a choreographed, staggered timeline of *different* faults across Machines `001`–`010` (~90s at `1x`, ~18s at `5x`) for live demos.
- **Reset:** Wipes simulation-added telemetry/predictions and restores the seeded baseline.
