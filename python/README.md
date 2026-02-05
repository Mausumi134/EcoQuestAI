# 🐍 EcoQuestAI Data Pipeline

Apache Airflow data pipelines for ETL operations, data processing, and scheduled tasks using Astronomer.

## 📋 Overview

This module contains Apache Airflow DAGs for managing data workflows, ETL processes, and scheduled tasks for the EcoQuestAI platform. Built with Astronomer for easy deployment and management.

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Docker Desktop
- Astronomer CLI

### Install Astronomer CLI

```bash
# macOS/Linux
curl -sSL https://install.astronomer.io | sudo bash -s

# Windows (PowerShell)
winget install -e --id Astronomer.Astro
```

### Installation

```bash
# Navigate to python directory
cd python

# Start Airflow locally
astro dev start
```

This spins up 5 Docker containers:
- **Postgres**: Airflow's metadata database
- **Scheduler**: Monitors and triggers tasks
- **DAG Processor**: Parses DAG files
- **API Server**: Serves Airflow UI and API
- **Triggerer**: Handles deferred tasks

Access Airflow UI at `http://localhost:8080`
- Username: `admin`
- Password: `admin`

## 📁 Project Structure

```
python/
├── dags/                          # Airflow DAGs
│   ├── .airflowignore            # Files to ignore
│   └── dag.py                    # Main DAG definitions
├── tests/                         # DAG tests
│   └── dags/
│       └── test_dag_example.py
├── .astro/                        # Astronomer config
│   ├── config.yaml
│   ├── dag_integrity_exceptions.txt
│   └── test_dag_integrity_default.py
├── Dockerfile                     # Astro Runtime image
├── requirements.txt               # Python dependencies
├── packages.txt                   # OS-level packages
├── airflow_settings.yaml          # Local connections/variables
└── example_api.py                 # Example API endpoints
```

## 🛠️ Tech Stack

- **Orchestration**: Apache Airflow
- **Runtime**: Astronomer Runtime
- **Language**: Python 3.8+
- **Database**: PostgreSQL (metadata)
- **Container**: Docker

## 📜 Available Commands

```bash
# Start Airflow
astro dev start

# Stop Airflow
astro dev stop

# Restart Airflow
astro dev restart

# View logs
astro dev logs

# Run pytest
astro dev pytest

# Access Airflow CLI
astro dev run <airflow-command>

# Example: List DAGs
astro dev run dags list

# Example: Trigger DAG
astro dev run dags trigger <dag-id>
```

## 📊 DAG Development

### Creating a DAG

Create a new Python file in `dags/`:

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'ecoquest',
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

with DAG(
    'my_dag',
    default_args=default_args,
    description='My DAG description',
    schedule_interval='@daily',
    start_date=datetime(2024, 1, 1),
    catchup=False,
    tags=['ecoquest'],
) as dag:
    
    def my_task():
        print("Hello from EcoQuestAI!")
    
    task = PythonOperator(
        task_id='my_task',
        python_callable=my_task,
    )
```

### DAG Best Practices

1. **Use meaningful DAG IDs**: `ecoquest_data_sync` not `dag1`
2. **Set proper schedules**: Use cron or presets (`@daily`, `@hourly`)
3. **Add descriptions**: Document what the DAG does
4. **Use tags**: Organize DAGs by category
5. **Handle failures**: Set retries and alerts
6. **Test locally**: Run `astro dev pytest` before deploying

## 🔧 Configuration

### Adding Python Dependencies

Edit `requirements.txt`:

```txt
pandas==2.0.0
requests==2.31.0
sqlalchemy==2.0.0
```

Then restart:

```bash
astro dev restart
```

### Adding OS Packages

Edit `packages.txt`:

```txt
build-essential
libpq-dev
```

### Airflow Connections

Add connections in `airflow_settings.yaml`:

```yaml
connections:
  - conn_id: postgres_default
    conn_type: postgres
    host: localhost
    port: 5432
    login: user
    password: password
    schema: ecoquest
```

Or via UI: Admin → Connections

### Airflow Variables

Add variables in `airflow_settings.yaml`:

```yaml
variables:
  api_url: "http://localhost:6900"
  environment: "development"
```

Or via UI: Admin → Variables

## 🧪 Testing

### Run All Tests

```bash
astro dev pytest
```

### Test Specific DAG

```bash
astro dev pytest tests/dags/test_dag_example.py
```

### DAG Integrity Test

Automatically checks all DAGs for:
- Import errors
- Syntax errors
- Circular dependencies

## 📦 Dependencies

Current dependencies in `requirements.txt`:

```txt
# Add your Python packages here
# Example:
# pandas==2.0.0
# requests==2.31.0
```

## 🚀 Deployment

### Deploy to Astronomer Cloud

1. Create Astronomer account
2. Install Astronomer CLI
3. Login:

```bash
astro login
```

4. Deploy:

```bash
astro deploy
```

### Deploy to Custom Airflow

1. Build Docker image:

```bash
docker build -t ecoquest-airflow .
```

2. Push to registry:

```bash
docker push your-registry/ecoquest-airflow
```

3. Deploy to Kubernetes/Cloud

## 🔍 Monitoring

### Airflow UI

- **DAGs**: View all DAGs and their status
- **Graph View**: Visualize task dependencies
- **Tree View**: See historical runs
- **Gantt Chart**: Analyze task duration
- **Logs**: Debug task failures

### Accessing Logs

```bash
# View all logs
astro dev logs

# Follow logs
astro dev logs -f

# View specific service
astro dev logs scheduler
```

## 🐛 Troubleshooting

### DAG not appearing

1. Check for syntax errors:
```bash
astro dev run dags list
```

2. Check `.airflowignore`
3. Restart scheduler:
```bash
astro dev restart
```

### Import errors

```bash
# Check Python environment
astro dev run python --version

# Install missing packages
# Add to requirements.txt and restart
```

### Port conflicts

Edit `.astro/config.yaml`:

```yaml
project:
  name: ecoquest-airflow
webserver:
  port: 8081  # Change port
postgres:
  port: 5433  # Change port
```

### Database issues

```bash
# Reset database
astro dev kill
astro dev start
```

## 📊 Example DAGs

### Data Sync DAG

Sync data from external sources to database.

### Report Generation DAG

Generate daily/weekly reports.

### Cleanup DAG

Clean up old data and logs.

### Notification DAG

Send alerts and notifications.

## 🔗 Useful Links

- [Astronomer Documentation](https://docs.astronomer.io/)
- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
- [Airflow Best Practices](https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html)
- [TaskFlow API](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/taskflow.html)

## 🤝 Contributing

1. Create DAGs in `dags/` directory
2. Add tests in `tests/dags/`
3. Update `requirements.txt` for dependencies
4. Test locally with `astro dev pytest`
5. Document DAG purpose and schedule

## 📞 Support

For Astronomer CLI issues:
- [Astronomer Support](https://support.astronomer.io/)
- [Community Forum](https://forum.astronomer.io/)

For Airflow questions:
- [Airflow Slack](https://apache-airflow.slack.com/)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/airflow)
