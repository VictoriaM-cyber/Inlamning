# The Wall – Containerized Web Application & Operations

A containerized Python/Flask web application (`wall`) backed by a PostgreSQL database (`wall-db`), deployed and managed on OpenShift/Kubernetes with automated health checks, operational runbooks, and incident documentation.

---

## Repository Structure

```text
├── app/
│ ├── app.py # Flask web application & /health endpoint
│ ├── requirements.txt # Python dependencies (Flask, Gunicorn, psycopg)
│ ├── Containerfile # Non-root container build definition (port 8080)
│ └── start.sh # Gunicorn startup script
├── manifests/ # OpenShift / Kubernetes YAML manifests
├── tester/
│ ├── verifieringsprotokoll.md # Verification test protocol
│ └── bevis/ # Screenshots & command output evidence
├── drift/
│ ├── runbook.md # Operational & troubleshooting procedures
│ └── incidentlogg.md # Incident log & root-cause analysis
└── rapport/
    └── projektrapport.pdf # Final project report
```

---

## Architecture Overview

* **Web Tier (`wall`):** Runs on Python 3.14-slim using Gunicorn on port `8080` as a non-root user (`UID 1001`). Exposes `/health` to verify both application status and active database connectivity.
* **Database Tier (`wall-db`):** PostgreSQL instance exposed internally via a ClusterIP Service on port `5432`.
* **Configuration & Secrets:** Database credentials and connection parameters (`DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`) are injected via Kubernetes/OpenShift Secrets/ConfigMaps.

---

## Quick Start: Build & Deploy

### 1. Build the Container Image
```bash
cd app
podman build -t ghcr.io/victoriam-cyber/the-wall1:latest -f Containerfile .
podman push ghcr.io/victoriam-cyber/the-wall1:latest
```

### 2. Deploy to OpenShift / Kubernetes
Apply all manifests in the `manifests/` directory:
```bash
oc apply -f manifests/
```

### 3. Verify Deployment & Health
Check that Pods, Services, Endpoints, and Routes are active:
```bash
oc get pods,svc,endpoints,route
```
Test the health endpoint via the exposed Route URL:
```bash
curl -i https://wall-student-mugavictoria17-gmail.com.apps.okd.cloud2.se/health
```
*Expected response:* `HTTP/1.1 200 OK`

---

## Operations & Troubleshooting

* **Standard Operations:** See [`drift/runbook.md`](drift/runbook.md) for deployment steps, log inspection, and recovery procedures.
* **Incident History:** See [`drift/incidentlogg.md`](drift/incidentlogg.md) for documented incident analyses (Service selector mismatch, invalid `DB_NAME` configuration, and troubleshooting evidence).
* **Verification:** See [`tester/verifieringsprotokoll.md`](tester/verifieringsprotokoll.md) for test cases and verification results.
