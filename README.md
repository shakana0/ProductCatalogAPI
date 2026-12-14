# EcommerceAPI (Basic API vs Optimized API)
This repository contains two versions of EcommerceAPI. Both serve the same product catalog and were built to explore how API optimization, cloud integration and load testing affect an API.
Both APIs are consumed by the separate frontend ProductCatalogUI.

---
## Purpose of the Project
The project compares a Basic API with an Optimized API and looks at how architectural decisions, cloud services and performance techniques affect:

- Response time
- Scalability
- Resilience under load
- Cost efficiency
- Developer experience

It shows how the same domain logic can behave very differently depending on infrastructure, caching, rate limiting and observability.

**Important:** the two versions are **not** tested under identical conditions. The Basic API runs locally against SQL Server in Docker. The Optimized API runs on Azure App Service against Azure SQL Database, behind Azure API Management (APIM). Pagination, indexing, caching, rate limiting and hosting all differ at the same time. The results show the combined effect of all of these, and cannot be attributed to any single change.

---
## ProductCatalogUI - Frontend
<img src="./assets/prodcat1.png" width="500" alt="ProductCatalogUI displaying product cards while targeting API version based on toggle state" />
This view shows the product catalog page in ProductCatalogUI. The frontend selects the API version based on the green toggle button, so you can switch between the two versions.

---

## Clean Architecture Overview
A visual representation of the system's layered structure, from the Web API down to the Domain and Infrastructure layers.

<img src="./assets/architecture.png" width="500" alt="Clean Architecture layers showing Web API, Application, Domain, Infrastructure, Azure APIM, and CI/CD pipeline" />

It shows how each layer interacts according to Clean Architecture principles, with a clear separation of concerns and testability.

---
## Shared Architecture
Both APIs use:

- Clean Architecture (DDD, CQRS + MediatR, EF Core, Repository Pattern)
- Clerk authentication (JWT bearer, `AdminOnly` policy for write endpoints)
- The same domain model and the same endpoints (`GetAll` differs: see below)
- Azure Key Vault via a shared `SecretsProvider`

Secrets are handled differently:
- **Basic:** the license key comes from Key Vault, but the connection string to the local Docker SQL Server is read from `appsettings.Development.json`.
- **Optimized:** both the license key and the connection string come from Key Vault (Managed Identity in Azure, `DefaultAzureCredential` locally).

---
## API Versions

| Feature / Capability                | Basic API               | Optimized API                                         |
|-------------------------------------|-------------------------|-------------------------------------------------------|
| CRUD Endpoints                      | ✔️                      | ✔️                                                    |
| Admin Authentication                | ✔️                      | ✔️                                                    |
| `GET /api/Products`                 | Returns all 5,000 rows  | Paginated (`page`, `pageSize` 1–100, default 20)      |
| Filtering                           | ❌                      | ✔️ (`categoryId`)                                     |
| Database Indexing                   | ❌ (EF default index only) | ✔️ (Composite + INCLUDE index, created manually in Azure SQL) |
| Optimized Query Execution           | ❌                      | ✔️ (Index Seek, no Key Lookup, when filtering on `categoryId`) |
| Database                            | Local Docker SQL        | Azure SQL Database                                    |
| Hosting                             | Local                   | Azure App Service                                     |
| Azure API Management                | ❌                      | ✔️ (gateway)                                          |
| Rate Limiting                       | ❌                      | ✔️ (APIM policy)                                      |
| Response Caching                    | ❌                      | ✔️ (APIM policy)                                      |
| Cloud Logging                       | ❌                      | ✔️ (Application Insights + Serilog)                   |
| CI/CD                               | ❌                      | ✔️ (GitHub Actions: build, publish, deploy; no test step) |
| Purpose                             | Baseline                | Optimized version                                     |

The APIM policies (caching and rate limiting) and the Azure resources are configured in the Azure portal and are not part of this repository.

### SQL Indexing

<img src="./assets/index.png" width="500" alt="Screenshot of Index Seek of IX_Products_CategoryId_Id_Include in SQL database" />

The Optimized API has a composite index on (CategoryId, Id) with included columns to support filtering on `categoryId` combined with `ORDER BY Id` pagination. For those queries SQL Server performs an Index Seek without a Key Lookup, which reduces IO.

Two things to be aware of:
- The index `IX_Products_CategoryId_Id_Include` was created directly in Azure SQL. It is not part of the EF Core model or migrations, which only create the default `IX_Products_CategoryId`. A fresh database created from the migrations will not have it.
- The k6 script does not send `categoryId`, so the load test exercises the unfiltered path (`ORDER BY Id` with `OFFSET/FETCH` on the primary key). The composite index is therefore not what the load test measures.

---
## Load Testing (k6)
### Test setup
<img src="./assets/load.png" width="500" alt="Image of simulated virtual users making requests to the same server at the same time" />

Both k6 scripts use the same load profile:

- Each database contains **5,000 product rows** (seeded with Bogus)
- 50 virtual users
- One request per iteration, followed by `sleep(1)`, so at most 1 request per second per user
- 3 minutes (at most ~9,000 requests)

The amount of data per request differs:
- **Basic** loads and returns all 5,000 rows on every call. The script sends `page` and `pageSize`, but the Basic endpoint ignores them.
- **Optimized** returns one page of 10 rows (`pageSize=10`, a random page between 1 and 5).

Where the APIs run:
- **Basic:** `http://localhost:5001/api/Products`, local API against SQL Server in Docker.
- **Optimized:** through APIM (`/products` with a subscription key), App Service against Azure SQL. All virtual users run from one machine and share one subscription key.

Measured:
- P95 response time
- Failure rate
- Cache hits/misses (k6 counts a response with an `Age` header as a cache hit)
- Rate-limit events (HTTP 429)

The Basic script also reports `query_time` and `db_roundtrips`, but these are random placeholder values (`Math.random()`), not measurements.

## Load Test Dashboards

### Basic API – k6 Dashboard
<img src="./assets/basic.png" width="500" alt="k6 dashboard showing performance metrics for Basic API after load test" />
This shows the k6 dashboard results for the Basic API after running the load test script locally.

### Optimized API – Grafana Cloud Overview
<img src="./assets/optimized1.png" width="500" alt="Grafana Cloud dashboard showing performance overview for Optimized API under load" />
This is the Grafana Cloud dashboard for the Optimized API, showing request rate, response time and failure rate.

### Optimized API – Threshold Analysis
<img src="./assets/optimized2.png" width="500" alt="Grafana Cloud threshold analysis showing cache hits, rate limits, and response time for Optimized API" />
This view shows threshold analysis in Grafana Cloud, with cache efficiency, rate limiting and P95 response time.

---
## Result based on test
- Basic API: higher response times, no caching, and the frontend visibly froze when trying to load all 5,000 products at once.
- Optimized API: lower and more stable P95, caching active via Azure API Management, but heavy rate limiting because all k6 users share the same client.

How to read the numbers:
- Because the setups differ in several ways at once (data per request, index, cache, rate limiting, hosting, database), the difference between the versions cannot be attributed to a single change.
- Rate limiting can make P95 look better than it is. A request rejected with 429 returns very quickly and is included in the response-time statistics. A run with many 429s therefore gets a lower P95 even though fewer requests were actually served. 429 responses should be reported separately, and P95 should be calculated for successful (200) responses only.

## Improvement Opportunities
- Use distributed load testing to simulate realistic client behavior and avoid the bias from all users sharing one client.
- Extend the test duration to capture long-running performance patterns and stability over time.
- Increase the API Management rate-limit threshold to better reflect real production traffic.
- Improve cache hit/miss tracking. The API currently logs `cacheStatus: "unknown"`, and k6 only checks for an `Age` header.
- Expand observability with more custom metrics and logs in Application Insights and Grafana.

---
## Decisions & trade-offs
- **Composite index with INCLUDE instead of several single-column indexes.** One index on (CategoryId, Id) with included columns covers the filter, the sort order and the selected columns. SQL Server can then seek and read the page without Key Lookups. The trade-off is a wider index, which costs more storage and slightly slower writes, and it only helps queries with this exact shape.
- **Caching in APIM instead of in the application.** The gateway answers cached requests without reaching App Service or Azure SQL, and the application code stays stateless. The trade-off is that cache behavior lives in APIM configuration outside the repo, invalidation after writes is time-based (stale data until the TTL expires), and the application cannot see whether a response was a cache hit.
- **Key Vault access through a singleton `SecretsProvider`.** Secrets are resolved once into a singleton `SecretsConfig` and reused. The main benefit is lower latency (no Key Vault round trip per request) and avoiding Key Vault throttling under load. The cost saving per operation is a smaller effect. The trade-off is that a rotated secret is not picked up until the app restarts. Note: the `DbContext` registration in the Optimized API currently calls `SecretsProvider.GetConnectionString()` directly, which reaches Key Vault each time a `DbContext` is created (per request scope). So the caching does not yet cover the connection string (see next steps).

---
## Cost-Aware Cloud Architecture Decisions
When optimizing the API, I also had to design it to run cost-efficiently in Azure.
The Optimized API uses several cloud services (Key Vault, API Management, Application Insights, Azure SQL Database and App Service), and each of them can generate cost under heavy load.
Because of this, I made a few deliberate choices to keep performance high while keeping costs predictable.

### Application Insights Sampling
- During load testing, logging every request becomes expensive. The code configures **fixed-rate sampling at 5%** (`UseSampling(5.0)` on the telemetry processor chain), which keeps about 5% of telemetry.
- Adaptive sampling is also left enabled (`EnableAdaptiveSampling = true`, the SDK default). So this is not "adaptive sampling at 5%": the 5% is the fixed rate, and adaptive sampling can reduce the volume further.
- Because of sampling, request counts in Application Insights are estimates. For the load test, the k6 numbers are the source of truth.

### Efficient Secret Management
- See the Key Vault point under [Decisions & trade-offs](#decisions--trade-offs).

### Balancing Performance and Cost
- These choices aim to keep the API fast, observable and stable under load while avoiding unnecessary Azure consumption.

---
## Known limitations & next steps
- **Re-measure both versions in the same environment, changing one thing at a time.** Run both versions on the same hosting and database tier, then add one change per step: pagination → index → cache → rate limiting. Report each step in its own results table:

  | Step | P95 (200 only) | RPS | Error rate | Number of 429s | Cache hit ratio | Logical reads |
  |------|----------------|-----|------------|----------------|-----------------|---------------|
  | Baseline (no pagination) | | | | | | |
  | + Pagination | | | | | | |
  | + Index | | | | | | |
  | + Cache | | | | | | |
  | + Rate limiting | | | | | | |

  Include `categoryId` in the k6 script for the index step, otherwise the index is never used.
- **Rate limit per subscription key instead of per IP.** This gives fairer limits per client and makes it possible to test with several keys.
- **Infrastructure as code and an OIDC pipeline.** There is no Bicep (or other IaC) in the repo, and the workflow logs in to Azure with a stored service principal secret (`AZURE_CREDENTIALS`). Next step: describe App Service, Azure SQL, Key Vault, APIM (including cache and rate-limit policies) and Application Insights in Bicep, and switch the GitHub Actions login to OIDC (federated credentials). Also add a build and test step before deploy.
- **Add the composite index to EF Core migrations** (`HasIndex(...).IncludeProperties(...)`) so that it is created with the database and not only by hand.
- **Use the cached connection string.** Let the `DbContext` read `SecretsConfig.ConnectionString` instead of calling Key Vault for each request scope.
- **Upgrade to .NET 10 (LTS).** The projects target .NET 9, which reached end of support on November 10, 2026.

---
## How to Run Locally
1. Clone the repository.
2. Start the local SQL Server via Docker (`docker-compose up -d`). The Basic API connects to it through `appsettings.Development.json`.
3. Run either API project from Visual Studio or with `dotnet run`. Basic listens on `http://localhost:5001` and Optimized on `http://localhost:6001`.
   - The Optimized API reads its connection string (`EcommerceDb-Dev`) from Key Vault, so locally you need to be signed in with an Azure account that has access (for example via `az login`).
   - Both APIs read the license key from Key Vault.
4. The frontend (ProductCatalogUI) targets the API version selected by the toggle button.

---
## Tech Stack
- .NET 9
- EF Core
- Azure SQL
- Azure API Management (APIM)
- Azure Application Insights
- Azure App Service
- Azure Key Vault
- Clerk Authentication
- k6 (load testing)
- Grafana Cloud (dashboards & analysis)

---

## Summary
This project shows how cloud-based techniques such as pagination, indexing, gateway caching, rate limiting and observability can be combined to make an API faster and more resilient under load. Because the two versions differ in several ways at once, the measured difference shows the combined effect. The next step is to measure each change on its own.
