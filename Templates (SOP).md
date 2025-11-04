# Standard Operating Procedure: Deploying `user-service` to Production

## Purpose

This SOP outlines the standardized steps for deploying the `user-service` microservice to the production environment.

## Frequency

Ad-hoc (typically 1 to 2 times per week)

## Roles Responsible

* Developer (initiates release)
* DevOps (approves and monitors)

## Prerequisites

* All tests must pass in CI pipeline (MSTest)
* Release tag must exist (e.g. `v1.3.5`)
* No active incidents in production
* Ensure DAPR sidecars are running and healthy in prod
* Redis and RabbitMQ services are healthy

## Procedure

1. **Verify pipeline success**

   * Go to GitHub Actions > `user-service > release-pipeline`
   * Confirm `build`, `test`, and `publish` steps are green
   * Confirm container image is pushed to registry (e.g., ACR or Docker Hub)

2. **Tag the release**

   ```pwsh
   git checkout main;
   git pull origin main;
   git tag v1.3.5;
   git push origin v1.3.5;
   ```

3. **Update image reference in Git repo (Flux)**

   * Modify `kustomization.yaml` or `helm-release.yaml` under the `prod` folder
   * Update the image tag to `v1.3.5`
   * Commit and push the changes

   ```pwsh
   git commit -am "deploy: user-service v1.3.5 to prod";
   git push origin main;
   ```

4. **Flux sync confirmation**

   * Flux will detect the change and reconcile
   * Use the following to verify sync:

     ```pwsh
     flux get kustomizations -A
     flux logs --namespace flux-system --level=info
     ```

5. **Monitor rollout**

   ```pwsh
   kubectl rollout status deployment/user-service -n prod
   ```

6. **Verify service health**

   * API health check:

     ```pwsh
     Invoke-WebRequest -Uri "https://api.yourcompany.com/health/user" -UseBasicParsing
     ```
   * Grafana dashboards:

     * Check error rates, latency, and request volume
     * Confirm no anomalies in logs (via Loki)
     * Confirm spans in Tempo for request traces
     * Monitor service metrics via Prometheus (CPU, memory, HTTP codes)

## Rollback Procedure

1. Find the previous stable tag (e.g. `v1.3.4`)
2. Update image tag in the Git repo as per step 3
3. Push the change and let Flux handle the redeploy
4. Monitor and verify health post-rollback

## Audit Log

All deployments are automatically logged in the #deployments Google Chat space via a webhook configured in the Flux pipeline.

## Last Reviewed

2025-06-16
