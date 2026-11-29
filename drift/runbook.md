# Operations Runbook – The Wall

## 1. System Overview
* **Web Application (`wall`):** Python/Flask app served via Gunicorn on port `8080` (`USER 1001`). Exposes `/` (main UI) and `/health` (readiness/liveness check verifying DB connectivity).
* **Database (`wall-db`):** PostgreSQL database exposed internally on port `5432`.

---

## 2. Standard Operations

### Deploy / Update Application
```bash
oc apply -f manifests/
oc rollout status deployment/wall
```

### Restart Application (Without Code Changes)
```bash
oc rollout restart deployment/wall
```

### Routine Health Check
```bash
oc get pods,svc,endpoints,route
curl -i https://wall-student-mugavictoria17-gmail-com.apps.okd.cloud2.se /health
```
*Expected status:* `200 OK` and all Pods showing `1/1 Running`.

---

## 3. Troubleshooting Guide

### Symptom A: `/health` returns `HTTP 503 Service Unavailable`
A `503` response means the `wall` container is running, but cannot reach or query `wall-db`.

1. **Check Service Endpoints:**
   ```bash
   oc get endpoints
   ```
   * **If `wall-db` shows `<none>`:** The Service selector labels do not match the `wall-db` Pod labels, or the database Pod is not Ready. Inspect with:
     ```bash
     oc describe svc wall-db
     oc get pods --show-labels
     ```
     *Fix:* Correct the selector labels in `wall-db-svc.yaml` and run `oc apply -f manifests/wall-db-svc.yaml`.

2. **Check Application Logs (if `wall-db` endpoint has an IP):**
   ```bash
   oc logs deployment/wall --tail=50
   ```
   * **If logs show `database "..." does not exist` or authentication errors:** Check the environment variables and Secret values:
     ```bash
     oc describe deployment wall
     ```
     *Fix:* Update `DB_NAME`, `DB_USER`, or `DB_PASSWORD` in the Secret/Deployment manifest, apply changes (`oc apply -f manifests/`), and verify rollout.

---

### Symptom B: Pod in `CrashLoopBackOff` or `ImagePullBackOff`
1. **Inspect Pod events:**
   ```bash
   oc describe pod -l app=wall
   ```
2. **Check startup logs:**
   ```bash
   oc logs -l app=wall --previous
   ```
   * **If `Permission denied` on `start.sh`:** Verify `chmod +x /app/start.sh` is set in `Containerfile` and rebuild the image.
   * **If `ImagePullBackOff`:** Verify the image tag and registry pull permissions in the Deployment manifest.
