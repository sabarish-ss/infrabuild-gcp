# infrabuild-gcp

**Single-config MLOps reference blueprint on Google Cloud Platform** — Terraform (`dev` / `qa` / `prod`), a 6-step Python training pipeline (BigQuery → GCS → `LinearRegression`), FastAPI inference on Cloud Run, and GitHub Actions branch-promotion CI/CD.

> **Status:** Reference blueprint only — **no live deployed endpoint**.  
> **Default branch:** `main` (consolidated blueprint; `dev` is preserved separately as the starting environment branch for `.github/workflows/cicd.yml`).

![infrabuild-gcp Architecture](ml-repo-architecture-v2.svg)

---

## Core Design Principle: One `config.yaml` + Strict Layer Separation

Every environment (`dev`, `qa`, `prod`) is defined in the root [`config.yaml`](config.yaml). Neither Terraform nor Python hardcodes resource names, schemas, or sizing.

| Layer | Owner | Reads `config.yaml` via | Responsibility |
| :--- | :--- | :--- | :--- |
| **Infrastructure** | Terraform (`terraform/`) | `config.tf` (`yamldecode`, override with `-var="active_env=..."`) | Artifact Registry, BigQuery dataset & table, 2 GCS buckets (`data`, `artifacts`), 2 service accounts (`cicd`, `runtime`), project IAM bindings |
| **ML Pipeline** | Python (`ML-code/`) | `config_loader.py` (`ACTIVE_ENV` env var or `active_env` fallback) | Synthetic data → BigQuery → versioned GCS export → clean → transform → train & upload `model.joblib` (`latest/` + `v_<timestamp>/`) |
| **Inference Runtime** | FastAPI + Docker (`Dockerfile`) | `config_loader.py` (bundled with `config.yaml`) | Loads `MODEL_PATH` or `gs://<artifacts_bucket>/models/latest/model.joblib`; serves `/health`, `/predict`, and static `./frontend/index.html` at `/` |
| **App Deployment & Promotion** | GitHub Actions (`.github/workflows/cicd.yml`) | `ACTIVE_ENV=${{ github.ref_name }}` + `terraform/terraform-output.json` | Runs `pytest`, executes pipeline, builds & pushes Docker image, runs `gcloud run deploy`, and optionally merges into `next_branch_name` |

> **Ownership boundary:** **Terraform intentionally does not create or manage Cloud Run.** Cloud Run services are created and updated exclusively via `gcloud run deploy` in `.github/workflows/cicd.yml`, using per-environment flags (`min_instances`, `max_instances`, `cpu`, `memory`, `timeout_seconds`, `concurrency`) from `config.yaml`.

---

## Environment Matrix (`config.yaml`)

All three environments share the same `asia-south1` region, `mlapp` prefix, BigQuery schema (`f1`–`f5` + target `T`, all `FLOAT`/`NULLABLE`), and read-only `runtime_roles` (`storage.objectViewer`, `bigquery.dataViewer`, `bigquery.jobUser`).

| Setting | `dev` | `qa` | `prod` |
| :--- | :--- | :--- | :--- |
| `dataset_delete_on_destroy` | `true` | `false` | `false` |
| `bucket_force_destroy` | `true` | `false` | `false` |
| GCS retention (`data` / `artifacts`) | `3d` / `7d` | `7d` / `14d` | `30d` / `90d` |
| Cloud Run instances (`min` / `max`) | `0` / `2` | `0` / `5` | `1` / `20` |
| Cloud Run sizing (`cpu` / `memory`) | `1` / `512Mi` | `1` / `1Gi` | `1` / `1Gi` |
| `cicd_roles` storage / AR | `storage.admin`, `artifactregistry.admin` | `storage.admin`, `artifactregistry.admin` | `storage.objectAdmin`, `artifactregistry.writer` |
| Auto-promotion (`push_to_next_branch`) | `true` → `qa` | `true` → `prod` | `false` |

---

## Repository Layout

```text
.
├── config.yaml                  # Single source of truth for dev, qa, prod
├── Dockerfile                   # python:3.11-slim Cloud Run image (copies ML-code/ + config.yaml)
├── ml-repo-architecture-v2.svg  # Architecture diagram
├── flowchart.md                 # Repo flowchart
├── terraform/
│   ├── config.tf                # Loads config.yaml -> local.config
│   ├── main.tf                  # AR, BigQuery, GCS, SAs, IAM + 9 outputs (requires Terraform >= 1.5.0)
│   ├── terraform-output.json    # Exported dev outputs read by CI/CD (no .tfstate committed)
│   └── config-generator/        # Optional: exports ml_app_env.txt from config.yaml (no GCP resources)
├── ML-code/
│   ├── config_loader.py         # Loads config.yaml, derives buckets/SAs/feature_columns
│   ├── run_pipeline.py          # 6-step pipeline entrypoint
│   ├── generate_data.py         # Synthetic 100-row dataset generator
│   ├── bq_ingestion.py          # Writes DataFrame to BigQuery
│   ├── gcs_ingestion.py         # Exports BigQuery -> versioned GCS CSV
│   ├── clean.py                 # Validates required columns, drops nulls/duplicates
│   ├── transformation.py        # Splits features (f1..f5) and target (T)
│   ├── train.py                 # Fits LinearRegression, uploads model.joblib to GCS only
│   ├── vertex_train.py          # Optional Vertex AI custom training job entrypoint
│   ├── inference.py             # FastAPI app: /health, /predict, / (frontend)
│   ├── frontend/index.html      # Minimal static UI served at "/"
│   └── requirements.txt         # Python dependencies
├── tests/
│   ├── conftest.py              # Adds ML-code/ to sys.path
│   ├── test_clean.py            # Null drop + missing-column validation tests
│   └── test_inference.py        # /health + /predict tests with mocked local joblib model
├── .github/workflows/cicd.yml   # 4-job pipeline: test -> pipeline -> deploy -> push-code
├── GUIDE/                       # 10-part Terraform + CI/CD implementation reference
└── new-project-template/        # Clean starter copy with YOUR_PROJECT_ID_* placeholders
```

---

## CI/CD Flow (`.github/workflows/cicd.yml`)

Triggered on `push` to `dev`, `qa`, or `prod`, or manually via `workflow_dispatch`:

1. **`test`** — Installs `ML-code/requirements.txt` on Python `3.11` and runs `python -m pytest tests/ -v`.
2. **`pipeline`** — Sets `ACTIVE_ENV=${{ github.ref_name }}`, parses `terraform/terraform-output.json` into env vars, authenticates via `secrets.GCP_SA_KEY`, and runs `python ML-code/run_pipeline.py`.
3. **`deploy`** — Re-reads `terraform/terraform-output.json` and `cloud_run` settings from `config.yaml`, builds/pushes `$ARTIFACT_REPO_URL/app:${{ github.sha }}`, and runs `gcloud run deploy app`.
4. **`push-code`** — Reads `push_to_next_branch` / `next_branch_name` from `config.yaml`; if enabled, merges into the next branch with `[skip ci]`.

Only one GitHub secret is required: `GCP_SA_KEY`.

---

## Quick Start

### 1. Run Offline Unit Tests (no GCP credentials required)

```bash
pip install -r ML-code/requirements.txt
python -m pytest tests/ -v
```

### 2. Provision Infrastructure (per environment)

Requires Terraform ≥ `1.5.0`, `gcloud` CLI, and Application Default Credentials.

```bash
cd terraform
terraform init -reconfigure
terraform plan -var="active_env=dev"
terraform apply -var="active_env=dev"
terraform output -json > terraform-output.json
```

Outputs consumed by CI/CD: `project_id`, `region`, `dataset_id`, `table_id`, `data_bucket`, `artifacts_bucket`, `artifact_repo_url`, `cicd_service_account`, `runtime_service_account`.

### 3. Run Pipeline & API Locally

```bash
# Full ML pipeline (requires GCP auth + provisioned BigQuery/GCS)
ACTIVE_ENV=dev python ML-code/run_pipeline.py

# Inference API (set MODEL_PATH to a local .joblib file to run without GCS)
cd ML-code
MODEL_PATH=/path/to/model.joblib uvicorn inference:app --reload --port 8080
```

---

## Local Verification & Security Notes

- **Verified offline (`Python 3.10.11`, no GCP credentials):** `python -m pytest tests/ -v` → **`4 passed in 2.77s`** (`test_clean_drops_nulls`, `test_clean_requires_columns`, `test_predict_returns_float`, `test_health_ok`).
- **YAML config fix:** Removed a stray unquoted `"config.yaml"` token on line 1 of `config.yaml` that broke `yaml.safe_load()` during pytest collection; `config_loader.load_config()` now parses `dev`, `qa`, and `prod` cleanly.
- **Not run locally:** `terraform validate` / `terraform plan` (Terraform CLI not installed in verification environment) and GCP pipeline/Cloud Run deploy (no credentials attached).
- **Repo hygiene:** No `.tfstate`, `.terraform/`, `.env`, service-account keys, or secret patterns are tracked in git.

---

## Further Documentation

| Path | Contents |
| :--- | :--- |
| [`GUIDE/README.md`](GUIDE/README.md) | 10-part Terraform + CI/CD reference (`01-introduction.md` → `10-terraform-cicd-flowchart.md`) |
| [`GUIDE/06-terraform-workflow.md`](GUIDE/06-terraform-workflow.md) | Terraform init / plan / apply / output workflow |
| [`terraform/config-generator/README.md`](terraform/config-generator/README.md) | Optional env-file export module (`ml_app_env.txt`) |
| [`new-project-template/README.md`](new-project-template/README.md) | How to bootstrap a new project from the template folder |
