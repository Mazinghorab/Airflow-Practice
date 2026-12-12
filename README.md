# Airflow-Practice

A hands-on learning, building, and testing Apache Airflow data pipelines and DAGs.

## Project Structure

```text
Airflow-Practice/
├── DAGs/               # Apache Airflow DAG definitions
├── .gitignore          # Git ignore rules (includes .venv)
└── README.md           # Project documentation
```

## Prerequisites

* **Python**: Check `.python-version` for the exact version used in this project.
* **Package Manager**: `pip` or [`uv`](https://docs.astral.sh/uv/).

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Mazinghorab/Airflow-Practice.git
   cd Airflow-Practice
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
   *(On Windows, use `.venv\Scripts\activate`)*

3. **Install dependencies**
   ```bash
   pip install -e .
   ```
   *(Or if you are using `uv`: `uv sync`)*

## Running Apache Airflow & Using the UI

### Quick Start (Standalone Mode)

Run these commands from the `Airflow-Practice` root directory to load the DAGs inside `DAGs/` and launch the Airflow Web UI:

```bash
# 1. Activate your virtual environment (skip if already active)
source .venv/bin/activate

# 2. Point Airflow to your repo's DAGs/ folder and hide default examples
export AIRFLOW__CORE__DAGS_FOLDER="$(pwd)/DAGs"
export AIRFLOW__CORE__LOAD_EXAMPLES=False

# 3. Start the API server (UI), scheduler, DAG processor, and triggerer
airflow standalone
```

### Logging In to the UI

1. Open **`http://localhost:8080`** in your browser.
2. Sign in with username **`admin`** and the password printed near the top of your terminal output on the first run.
3. On subsequent runs, read the saved password anytime with:

   ```bash
   cat "${AIRFLOW_HOME:-$HOME/airflow}/simple_auth_manager_passwords.json.generated"
   ```

> **Tip:** To skip the login screen during local development, set `export AIRFLOW__CORE__SIMPLE_AUTH_MANAGER_ALL_ADMINS=True` before running `airflow standalone`.

### Optional: Run Services Separately

If you prefer separate terminal logs instead of `airflow standalone`, initialize the database once and run each process in its own terminal (with `.venv` activated and the same environment variables set):

```bash
# Run once
airflow db migrate

# Start in separate terminals
airflow api-server --port 8080
airflow scheduler
airflow dag-processor
airflow triggerer
```
