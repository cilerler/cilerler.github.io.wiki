# Run Book: Restarting Failed API Service

## Purpose
This run-book provides steps to safely restart the `user-api` service if it is down or unresponsive in the production Kubernetes cluster.

## Prerequisites
- Access to the Kubernetes cluster via `kubectl`
- Access to production namespace
- Proper role-based access (RBAC) permissions

## Steps

1. **Verify the service is actually down**
   ```pwsh
   kubectl get pods -n prod -l app=user-api
   ```

2. **Check logs for anomalies**

   ```pwsh
   kubectl logs -n prod deployment/user-api --tail=100
   ```

3. **Restart the deployment**

   ```pwsh
   kubectl rollout restart deployment/user-api -n prod
   ```

4. **Verify pods are coming back**

   ```pwsh
   kubectl get pods -n prod -l app=user-api -w
   ```

5. **Run a health check**

   ```pwsh
   curl https://api.yourcompany.com/health/user
   ```

6. **Check Grafana dashboards for anomalies**

   * Visit: `https://grafana.yourcompany.com`
   * Navigate to: `Dashboards > API Services > User API`

## Rollback Plan

If the service does not stabilize:

* Revert to the last known working image:

  ```pwsh
  kubectl set image deployment/user-api user-api=yourregistry/user-api:v1.2.3 -n prod
  ```
* Notify the on-call engineer via Slack or PagerDuty.

## Contact

* Primary: John Smith (`@jsmith` on Slack)
* Backup: Platform Team (#platform-support)
