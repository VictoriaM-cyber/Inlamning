**Environment:** OpenShift / Kubernetes  
**Date:** 2026-11-29  
**Tester:** *[The-Wall]*  

---

## Test Summary

| Test ID | Test Case | Command / Method | Expected Result | Actual Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Pod & Container Startup | `oc get pods` | `wall` and `wall-db` are `1/1 Running` with `0` restarts | Both pods `1/1 Running` | **PASS** | `tester/bevis/tc01-pods.png` |
| **TC-02** | Internal Service Discovery | `oc get endpoints` | Both `wall` (`:8080`) and `wall-db` (`:5432`) have active Pod IPs | Active endpoints assigned | **PASS** | `tester/bevis/tc02-endpoints.png` |
| **TC-03** | External Route & UI Access | `curl -I https://wall-student-mugavictoria17-gmail-com.apps.okd.cloud2.se /` | `HTTP/1.1 200 OK` | `200 OK` | **PASS** | `tester/bevis/tc03-route.png` |
| **TC-04** | Health Endpoint (Normal) | `curl -i https://wall-student-mugavictoria17-gmail-com.apps.okd.cloud2.se /health` | `HTTP/1.1 200 OK` (DB connected) | `200 OK` | **PASS** | `tester/bevis/tc04-health-ok.png` |
| **TC-05** | Database Persistence | Post message via UI -> `oc delete pod -l app=wall` -> reload UI | Message persists after web pod recreation | Message remained intact | **PASS** | `tester/bevis/tc05-persistence.png` |
| **TC-06** | Fault Injection: Broken DB Service | Break selector in `wall-db-svc.yaml` -> check `/health` & endpoints | `/health` returns `503`; `wall` marked Not Ready | `503 Service Unavailable`; recovered after fix | **PASS** | `tester/bevis/tc06-incident1.png` |
| **TC-07** | Fault Injection: Invalid `DB_NAME` | Set invalid `DB_NAME` -> check `/health` & `oc logs` | `/health` returns `503`; logs show DB error | `503 Service Unavailable`; recovered after fix | **PASS** | `tester/bevis/tc07-incident2.png` |

---

## Conclusion
All core functional, persistence, and resilience requirements have been verified. Health probes accurately isolate failing application pods from receiving user traffic during database outages, and recovery procedures in `drift/runbook.md` restore normal `200 OK` operation.

