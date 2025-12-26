# Tech Stack Overview

Last Updated: 2025-08-09

## Source Control & CI/CD

* **Git:** *(version control)*
* **GitHub:** *(source control, CI/CD via Actions)*
* **Azure DevOps:** *(aka Visual Studio Team Services, for CI/CD pipelines)*

## Runtime

* **.NET:** *(primary execution environment)*
* **Docker:** *(containerization)*
* **Kubernetes:** *(orchestration platform, with Flux GitOps controller)*
* **Dapr:** *(distributed application runtime via sidecars)*

## Infrastructure

* **PowerShell:** *(automation & ops scripting)*
* **Docker Compose:** *(local development orchestration)*
* **Kustomize:** *(K8s manifest customization)*
* **YARP:** *(reverse proxy/gateway)*

## Package Management

* **WinGet:** *(Windows package manager for dev tools)*
* **NuGet:** *(for .NET libraries and dependencies)*
* **Helm:** *(package manager for K8s)*

## Frameworks & Libraries

* **ASP.NET Core:** *(API & web services)*
* **Blazor (Server-side):** *(real-time web UI with SignalR)*
  * **Fluent UI Blazor:** *(UIcomponent library)*
* **Blazor via .NET MAUI:** *(hybrid native and web apps)*
* **Entity Framework Core:** *(ORM for MSSQL)*
* **LINQ:** *(declarative querying for objects, XML, and databases)*
* **RESTier:** *(Open Data abstraction layer)*
* **Kiota:** *(OpenAPI client SDK generator)*
* **Swagger (Swashbuckle):** *(OpenAPI generation for APIs)*
* **Durable Task Framework:** *(orchestration of long-running workflows)*
* **.NET Aspire:** *(opinionated hosting, orchestration, and observability model for distributed apps)*

## Code Documentation & Design

* **Markdown:** *(lightweight documentation)*
* **PlantUML:** *(architecture and sequence diagrams)*
* **DocFX:** *(static documentation generation)*

## Code Quality & Analysis

* **.editorconfig:** *(consistent coding style enforcement across IDEs and CI)*
* **Microsoft Roslyn Analyzers:** *(compile-time checks)*
* **Microsoft DevSkim:** *(security linting)*
* **Microsoft Code Analysis:** *(maintainability and performance hints)*

## Testing

* **MSTest:** *(unit & integration testing framework)*
* **Playwright:** *(end-to-end browser testing)*

## Observability

* **OpenTelemetry:** *(vendor-neutral instrumentation and telemetry collection)*
  * **Prometheus:** *(metrics collection)*
  * **Loki:** *(structured log aggregation)*
  * **Tempo:** *(distributed trace storage)*
  
* **Grafana:** *(observability dashboards)*
  * **Grafana OnCall:** *(alerting & incident response)*

## Messaging (asynchronous communication)

* **RabbitMQ:** *(broker for queues, topics, and pub-sub patterns)*

## Caching (ephemeral, short-lived optimization)

* **Redis:** *(in-memory key-value store, rate limiting, session storage)*

## Storage (persistent, long-lived data)

* **MSSQL (Microsoft SQL Server):** *(relational database)*
* **MongoDB:** *(NoSQL document DB)*
* **Elasticsearch:** *(search & indexing engine)*

## Integration

* **Azure Key Vault:** *(secrets and certificates)*
* **Azure App Configuration:** *(externalized config source)*
* **Azure Storage:** *(Blob, Queue, and Table storage)*
* **Google Maps API:** *(geolocation and mapping services)*
* **OpenAI:** *(AI integration, such as chat or completions)*

## Cloud Providers

* **Microsoft Azure**
* **Google Cloud Platform (GCP)**
