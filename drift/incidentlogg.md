# Incident Log – The Wall

This log documents fault-injection scenarios, diagnostic procedures, root-cause analyses, and resolutions performed on the `wall` web application and `wall-db` PostgreSQL database.

---

## Incident 1: Database Service Selector Mismatch

* **Date:** 2026-11-30
* **Affected Components:** `wall-db` Service (`wall-db-svc.yaml`), `wall` Deployment
* **Severity:** High (Application health check failing; service unavailable to users)

### 1. Symptoms
* Calling `/health` returned **`HTTP 503 Service Unavailable`**.
* OpenShift marked the `wall` Pod as **Not Ready**, removing its IP from the `wall` Service endpoints (`<none>`) while the container remained `Running` without restarting.

### 2. Alternative Hypotheses Considered
1. The `wall-db` PostgreSQL Pod had crashed or was out of memory.
2. A label/selector mismatch broke routing between the `wall-db` Service and the `wall-db` Pod.
3. Database credentials (`DB_USER` / `DB_PASSWORD`) in the Secret were incorrect.

### 3. Diagnostic Evidence
* `oc get pods` confirmed both `wall` and `wall-db` containers were `Running`.
* `oc get endpoints` showed `<none>` for the `wall-db` Service, proving traffic could not reach the database Pod.
* `oc describe svc wall-db` and `oc get pods --show-labels` confirmed the Service selector labels did not match the `wall-db` Pod labels.

### 4. Root Cause
The selector labels in `wall-db-svc.yaml` were altered, severing internal Kubernetes/OpenShift Service discovery between the `wall` web application and the `wall-db` Pod.

### 5. Resolution & Verification
1. Restored the matching selector labels in `manifests/wall-db-svc.yaml`.
2. Applied the fix:
   ```bash
   oc apply -f manifests/wall-db-svc.yaml
   ```
3. Verified with `oc get endpoints` that `wall-db` regained its Pod IP (`:5432`) and `curl -i https://wall-student-mugavictoria17-gmail-com.apps.okd.cloud2.se/health` returned `HTTP 200 OK`.

---

## Incident 2: Invalid Database Name (`DB_NAME`) Configuration

* **Date:** 2026-11-30
* **Affected Components:** `wall` Deployment / Environment Configuration, PostgreSQL connection
* **Severity:** High (Application health check failing; service unavailable to users)

### 1. Symptoms
* Calling `/health` returned **`HTTP 503 Service Unavailable`**—producing the exact same external symptom as Incident 1.
* The `wall` Pod failed its readiness probe and was removed from external routing.

### 2. Alternative Hypotheses Considered
1. The `wall-db` Pod or Service had gone down again (network/routing failure).
2. One of the database environment variables (`DB_HOST`, `DB_NAME`, `DB_USER`, or `DB_PASSWORD`) was misconfigured.

### 3. Diagnostic Evidence
* `oc get endpoints` confirmed `wall-db` had an active Pod IP (`10.131.0.205:5432`), ruling out a Service selector or network routing outage.
* `oc logs deployment/wall` showed a PostgreSQL connection error indicating the target database did not exist (`FATAL: database "..." does not exist`).
* `oc describe deployment wall` confirmed `DB_NAME` was set to an invalid database name.

### 4. Root Cause
The `DB_NAME` environment variable in the `wall` Deployment/Secret configuration was changed to a non-existent database name, causing PostgreSQL to reject connection attempts from the application.

### 5. Resolution & Verification
1. Restored the valid `DB_NAME` value in the Secret/Deployment manifest.
2. Applied the updated configuration and triggered a clean rollout:
   ```bash
   oc apply -f manifests/
   oc rollout status deployment/wall
   ```
3. Verified via `oc logs deployment/wall` and `curl -i https://wall-student-mugavictoria17-gmail-com.apps.okd.cloud2.se/health` that `HTTP 200 OK` was restored.

---

## Incident Comparison & Lessons Learned

| Criteria | Incident 1 (Service Routing) | Incident 2 (App Configuration) |
| :--- | :--- | :--- |
| **Failure Layer** | Infrastructure / Kubernetes Networking | Application / Runtime Configuration |
| **Root Cause** | Label mismatch in `wall-db-svc.yaml` | Invalid `DB_NAME` environment variable |
| **Observed Symptom** | `HTTP 503` on `/health`; Pod Not Ready | `HTTP 503` on `/health`; Pod Not Ready |
| **`wall-db` Endpoint** | `<none>` (No backend Pod matched) | Active IP (`10.131.0.205:5432`) |
| **Key Diagnostic Command** | `oc get endpoints` & `oc describe svc` | `oc logs deployment/wall` & `oc describe deploy` |
| **Fix** | Restored selector labels & `oc apply` | Restored `DB_NAME` & rolled out Pod |

### Key Takeaways
* **Identical Symptoms, Different Layers:** Both a broken Service selector (network layer) and a typo in `DB_NAME` (application configuration layer) result in the exact same outward `503 Service Unavailable` response.
* **Fast Triage Workflow:** Checking `oc get endpoints` first immediately separates infrastructure routing issues (`<none>`) from application/database configuration issues (active endpoint IP + error details in `oc logs`).
* **Probe Effectiveness:** Because `/health` actively tests the database connection rather than just checking if the Python process is alive, OpenShift automatically stopped routing traffic to broken Pods during both incidents.
