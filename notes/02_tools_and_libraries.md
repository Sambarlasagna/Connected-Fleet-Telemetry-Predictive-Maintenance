# 02 — Tools & Libraries Reference

Every tool in FleetGuard has a dedicated role across the **Core App**, **Streaming/Batch Data**, **MLOps**, **Observability**, and **Infrastructure** layers.

| Tool / Library | Layer | What It Does in FleetGuard | Why It Is Used |
|---|---|---|---|
| **Python 3.12 + FastAPI** | Backend API | Serves REST endpoints (`/api/fleet`, `/api/vehicles`, `/api/simulation`, `/api/mlflow`, `/api/metrics`) and hosts the `SimulationRunner` thread. | Async-ready, fast, automatic OpenAPI/Swagger docs at `/docs`. |
| **SQLAlchemy** | ORM / DB Driver | Manages PostgreSQL connection pooling (`SessionLocal`, `get_db`) and executes SQL queries. | Clean session lifecycle and dependency injection in FastAPI. |
| **PostgreSQL 16** | Database | Stores `machines`, `telemetry`, `predictions` (with `JSONB` SHAP), and `alerts`. | Reliable relational store with `JSONB` support and fast time-ordered indexing. |
| **React 18 + Vite** | Frontend | 4-page dashboard (`LandingPage`, `FleetDashboard`, `MachineDetail`, `AnalyticsPage`) with `axios` polling every 3s during live simulations. | Fast dev server, clean component state, instant UI updates. |
| **Apache Kafka (`cp-kafka:7.5.0`)** | Real-Time Streaming | Buffers live JSON telemetry events on the `vehicle-telemetry` topic (`producer.py` → `consumer.py`). | Absorbs high-throughput sensor bursts and decouples vehicle ingestion from DB/ML processing. |
| **Apache Zookeeper** | Cluster Coordination | Tracks Kafka broker health, topic partitions, and leader election (`cp-zookeeper:7.5.0`). | Required by Kafka 7.5.0 in Zookeeper mode to maintain cluster metadata. |
| **`kafka-python-ng`** | Kafka Client | Python client used by `streaming/producer.py` and `streaming/consumer.py`. | Lightweight Python interface for producing/consuming JSON messages. |
| **PySpark 3.5** | Batch Processing | Cleans historical CSV exports and computes true 3h & 24h rolling window features (`spark/`). | Scales to millions of historical rows where single-node Pandas would run out of memory. |
| **scikit-learn (`RandomForest`)** | ML Model | `Pipeline(StandardScaler + RandomForestClassifier)` trained on 27 features to output `failure_probability`. | Strong tabular performance (0.9762 AUC-ROC), fast inference (~5 ms), works with `TreeExplainer`. |
| **SHAP (`TreeExplainer`)** | Explainability | Computes per-feature contribution values (`predict()`) to explain *why* a vehicle is flagged as risky. | Builds operator trust by turning black-box probabilities into top sensor drivers. |
| **MLflow 3.x** | Experiment Tracking | Logs training runs, hyperparameters, metrics (AUC, F1, Precision, Recall), and manages model promotion. | Prevents overwriting good models blindly; surfaces run history in `/analytics`. |
| **Apache Airflow 2.9** | Orchestration | Runs the 8-step `fleetguard_model_retrain` DAG every Sunday at 2:00 AM UTC (`airflow/`). | Automates freshness checks, Spark jobs, training sweeps, and model promotion with retries. |
| **Prometheus** | Metrics | Scrapes `/metrics` (HTTP latency/counts) and `/api/metrics/fleet` every 15s. | Time-series monitoring of both system health and fleet business metrics. |
| **Grafana** | Dashboards | Connects to Prometheus and renders the pre-provisioned `fleetguard.json` dashboard (`:3000`, `admin`/`fleetguard`). | Visual alerting and real-time operational visibility. |
| **Docker & Docker Compose** | Containers | Packages `backend`, `frontend`, `consumer`, `seeder`, `postgres`, `kafka`, `zookeeper`, `prometheus`, `grafana`. | Reproducible local and production environments with layer caching. |
| **Terraform** | Infrastructure as Code | Provisions AWS VPC, public subnet, security group, EC2 `t3.medium`, Elastic IP, and S3 bucket (`deploy/terraform/main.tf`). | Single-command, reproducible cloud infrastructure. |
| **GitHub Actions** | CI/CD | Runs backend/frontend tests on PRs/pushes, builds & pushes Docker images to GHCR, and deploys to EC2 via SSH. | Blocks broken code from reaching production and automates releases. |

---

## Possible Future Enhancement: OpenTelemetry
- Prometheus currently covers **metrics** (counters, gauges, latency histograms), but not **distributed traces**.
- Adding **OpenTelemetry** (`opentelemetry-instrumentation-fastapi`, `sqlalchemy`, `kafka`) + **Jaeger / Grafana Tempo** would trace a single event end-to-end across `Producer → Kafka → Consumer → ML → PostgreSQL` and pinpoint latency bottlenecks (e.g., SQL vs. 2s SHAP computation).
