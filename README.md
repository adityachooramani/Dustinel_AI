# 🏗️ Dustinel AI — Azure Cloud & Security Architecture

**Production Azure backend with zero-trust authentication, Key Vault-managed secrets across 18 services, event-driven AI safety pipeline, and CI/CD via GitHub Actions.**

Built for **Microsoft Imagine Cup 2026** as part of team Sentinel Rhino. I owned the entire cloud infrastructure layer: architecture design, provisioning all 18 Azure services, secrets management, IAM/RBAC, API gateway configuration, backend integration, DevOps, and the GitHub Actions pipeline end-to-end.

**Live app:** https://dustinel-ai.vercel.app

---

## Table of Contents

- [What This Is](#what-this-is)
- [My Contributions](#my-contributions)
- [Architecture](#architecture)
- [Security Architecture](#security-architecture)
- [IAM and RBAC: Identity-Based Access Control](#iam-and-rbac-identity-based-access-control)
- [Secrets Management: Key Vault References](#secrets-management-key-vault-references)
- [Authentication Architecture](#authentication-architecture)
- [AI Pipeline and Event-Driven Alerting](#ai-pipeline-and-event-driven-alerting)
- [API Surface](#api-surface)
- [CI/CD Pipeline](#cicd-pipeline)
- [Service Inventory](#service-inventory)
- [Threat Model](#threat-model)
- [Security Incidents and Response](#security-incidents-and-response)
- [Security Assessment](#security-assessment)
- [What I Would Harden Next](#what-i-would-harden-next)
- [Tech Stack](#tech-stack)
- [Cost Profile](#cost-profile)

---

## What This Is

Dustinel AI is a worker safety and health monitoring platform targeting industrial workers in high-risk environments such as mining, construction, and chemical handling. Before each shift, a worker submits a short safety assessment via a mobile-first PWA:

- Answers work-type questions (mining / blasting / gas / construction / electrical)
- Takes a selfie for PPE compliance detection (helmet, mask, vest)
- Records a 10-second video of their surroundings for hazard detection
- Optionally records a 5-second cough audio sample for respiratory risk screening

Azure AI analyzes all inputs and returns a health score (0 to 100), work-type-specific safety guidelines in the worker's language (with text-to-speech audio), and emergency clinic routing if the risk level is CRITICAL or HIGH. Managers receive real-time dashboard alerts and SMS notifications for high-risk assessments.

The project was pilot tested with a small group of users in a controlled demo environment during the hackathon. Phase 2 is planned to include an IoT smart helmet with edge AI and offline capability.

---

## My Contributions

This was a three-person team. My role was Cloud Infrastructure and DevOps. The following is what I personally built and own.

**Cloud architecture design**
Designed the full 18-service Azure architecture from scratch, including region decisions (Central India primary, East US for OpenAI and Maps due to regional availability), service tier selection, and the split authentication model for two distinct user groups.

**Infrastructure provisioning**
Provisioned all 18 Azure services via CLI and portal: Resource Group, Entra External ID tenant, Key Vault, Cosmos DB (serverless, indexes and TTL configured), Blob Storage (lifecycle policy), App Service (Node 22 LTS), AI Vision, Azure OpenAI, AI Speech, Service Bus, Communication Services, API Management, Azure Functions, Application Insights, Cognitive Search (index + 10 seeded documents), Translator, Maps, and ML Workspace.

**Secrets management**
Wired all 13 service credentials as Key Vault References in App Service so no secret is ever stored in application settings as plaintext. The worker JWT signing key is an RSA 2048 key stored directly in Key Vault and marked non-exportable.

**IAM and RBAC**
Configured all role assignments: Key Vault Administrator for the developer account, Key Vault Secrets User and Crypto User for the App Service Managed Identity. Enabled system-assigned Managed Identity on App Service to eliminate credential-based service authentication.

**API Management**
Configured APIM (Consumption tier) as the single gateway for all API traffic with JWT validation policy applied to protect backend routes.

**CI/CD pipeline**
Set up GitHub Actions for automated deployment to Azure App Service on push to main. Resolved multiple pipeline failures related to Node version, startup command configuration (tsx runtime for TypeScript), and port binding.

**Backend integration**
Wired all Azure AI services into the App Service backend: AI Vision into the checkin controller for PPE and hazard detection, Cognitive Search RAG service for grounded safety document retrieval, OpenAI GPT-4o for safety recommendations, Translator for multilingual output, Speech TTS for audio guidelines, and Service Bus for the alert pipeline to ACS SMS and Socket.IO dashboard.

**Security incident response**
Handled two security incidents during development: rotated all affected credentials after a storage key appeared in terminal output, and purged a committed `.env` file from git history and rotated all secrets after an accidental commit.

---

## Architecture

The assessment pipeline is fully event-driven. The API gateway validates tokens, the App Service orchestrates all AI calls, the Service Bus decouples alert delivery from the critical path, and Application Insights observes the whole chain.

```
                    ┌──────────────────────────────────────────────┐
                    │          WORKER (Mobile PWA)                 │
                    │  Next.js PWA on Vercel + Capacitor Android   │
                    │                                              │
                    │  Phone OTP login → selfie + video upload     │
                    │  → POST /api/v1/checkin                      │
                    └────────────────┬─────────────────────────────┘
                                     │  HTTPS
                                     ▼
                    ┌──────────────────────────────────────────────┐
                    │    Azure API Management (Consumption)        │
                    │    apim-dustinel-prod-inc                    │
                    │                                              │
                    │    JWT validation policy on all routes       │
                    │    Rate limiting + logging                   │
                    └────────────────┬─────────────────────────────┘
                                     │
                                     ▼
                    ┌──────────────────────────────────────────────┐
                    │    Azure App Service (Node 22 LTS)           │
                    │    app-dustinel-prod-api-inc                 │
                    │                                              │
                    │    Managed Identity → Key Vault References   │
                    │    All secrets resolved at runtime           │
                    │                                              │
                    │  POST /api/v1/checkin orchestrates:          │
                    │  ├── Blob Storage: receive selfie + video    │
                    │  ├── AI Vision: PPE detection on selfie      │
                    │  ├── AI Vision: hazard detection on video    │
                    │  ├── Cognitive Search: RAG over safety docs  │
                    │  ├── OpenAI GPT-4o: safety recommendations  │
                    │  ├── Translator: localize to worker's lang  │
                    │  ├── Speech TTS: audio guidelines            │
                    │  └── computeStackedScore() → 0-100 score    │
                    └────────┬──────────────────────┬─────────────┘
                             │                      │
               score CRITICAL/HIGH                  │ response to worker
                             ▼                      ▼
                    ┌──────────────────┐   ┌──────────────────────┐
                    │  Azure Service   │   │  Worker receives:    │
                    │  Bus             │   │  - Health score      │
                    │  Topic:          │   │  - Guidelines text   │
                    │  safety-alerts   │   │  - Audio URL         │
                    │                  │   │  - Clinic routing    │
                    │  → sms-          │   │    (Azure Maps)      │
                    │    dispatcher    │   └──────────────────────┘
                    │  → dashboard-sse │
                    └──────┬───────────┘
                           │
              ┌────────────┴────────────────┐
              ▼                             ▼
    ┌──────────────────┐         ┌──────────────────────┐
    │  Azure           │         │  Manager Dashboard   │
    │  Communication   │         │  Socket.IO real-time │
    │  Services        │         │  alert panel         │
    │  SMS to manager  │         └──────────────────────┘
    └──────────────────┘

                    ┌──────────────────────────────────────────────┐
                    │    Azure Key Vault                           │
                    │    kv-dustinel-prod-inc                      │
                    │    13 secrets — all Key Vault References     │
                    │    RSA 2048 JWT signing key (non-exportable) │
                    └──────────────────────────────────────────────┘

                    ┌──────────────────────────────────────────────┐
                    │    Application Insights + Azure Monitor      │
                    │    Observes all service calls, errors,       │
                    │    latency, and dependency traces            │
                    └──────────────────────────────────────────────┘
```

---

## Security Architecture

### Zero Plaintext Credentials

Every service credential in the system is externalized to Azure Key Vault. The App Service references them as Key Vault References in its application settings, resolved at runtime by the Managed Identity. The environment variable value in App Service configuration looks like:

```
@Microsoft.KeyVault(VaultName=kv-dustinel-prod-inc;SecretName=AZURE-OPENAI-KEY)
```

The actual key value is never written to App Service configuration, never appears in environment dumps, and never exists in any application log. A compromised App Service process cannot enumerate other secrets because the Managed Identity role is `Key Vault Secrets User` only (read a named secret, not list all secrets).

### RSA JWT Signing in Key Vault

Worker authentication uses a custom OTP flow (explained in the Authentication section). The JWT signing key is an RSA 2048 key generated and stored directly inside Key Vault, never exported to disk:

```
Key Name: worker-jwt-signing-key
Type: RSA 2048
Operations: sign + verify only
Exportable: false
```

The App Service signs worker JWTs by calling the Key Vault Crypto API (`sign` operation). The private key material never leaves the HSM boundary. The public key is exposed via a JWKS endpoint:

```
GET https://app-dustinel-prod-api-inc.azurewebsites.net/.well-known/jwks.json
```

APIM and any downstream verifier validate worker tokens against this public key without needing any secret.

### Managed Identity: No Service Principal Secrets

The App Service uses a system-assigned Managed Identity (object ID `f7f67e8c-...`). All Azure service authentication (Key Vault, Cosmos DB, Blob Storage, Service Bus) uses this identity rather than connection strings or API keys where supported. This eliminates an entire class of credential rotation and leakage risk.

---

## IAM and RBAC: Identity-Based Access Control

Role assignments are per-principal and per-resource, not broad subscription-level grants.

| Principal | Resource | Role | Why this role, not a broader one |
|-----------|----------|------|----------------------------------|
| Developer account (`adityaxchooramani@gmail.com`) | Key Vault | Key Vault Administrator | Needed to manage keys and secrets during provisioning. Should be removed post-launch and replaced with a break-glass account. |
| App Service MI (`f7f67e8c-...`) | Key Vault | Key Vault Secrets User | Read named secrets only. Cannot list, create, or delete secrets. |
| App Service MI (`f7f67e8c-...`) | Key Vault | Key Vault Crypto User | Can call sign/verify on keys. Cannot export key material. |
| ML Workspace MI (`4e145872-...`) | Resource Group | Contributor (scoped) | Needed for GPU cluster provisioning. Should be scoped to the ML workspace resource group only. |

No broad `Owner` or `Contributor` roles are assigned to service identities at the subscription level.

---

## Secrets Management: Key Vault References

All 13 service secrets are wired as Key Vault References. The App Service Managed Identity resolves them at startup. No secret exists in App Service configuration as a plaintext value.

| App Setting | Key Vault Secret | Rotated |
|-------------|-----------------|---------|
| `AZURE_AD_CLIENT_SECRET` | `AZURE-AD-CLIENT-SECRET` | Yes — post-incident |
| `COSMOS_KEY` | `COSMOS-KEY` | Yes — post-incident |
| `AZURE_STORAGE_CONNECTION_STRING` | `AZURE-STORAGE-CONNECTION-STRING` | Yes — twice |
| `AZURE_SERVICE_BUS_CONNECTION_STRING` | `AZURE-SERVICE-BUS-CONNECTION` | Yes |
| `AZURE_COMMUNICATION_CONNECTION_STRING` | `AZURE-COMMUNICATION-CONNECTION` | Yes |
| `AZURE_VISION_KEY` | `AZURE-VISION-KEY` | Yes |
| `AZURE_VISION_ENDPOINT` | `AZURE-VISION-ENDPOINT` | — |
| `AZURE_SPEECH_KEY` | `AZURE-SPEECH-KEY` | Yes |
| `AZURE_OPENAI_KEY` | `AZURE-OPENAI-KEY` | March 22 |
| `AZURE_OPENAI_ENDPOINT` | `AZURE-OPENAI-ENDPOINT` | — |
| `AZURE_SEARCH_KEY` | `AZURE-SEARCH-KEY` | March 23 |
| `AZURE_TRANSLATOR_KEY` | `AZURE-TRANSLATOR-KEY` | March 23 |
| `AZURE_MAPS_KEY` | `AZURE-MAPS-KEY` | March 23 |

Key Vault is configured with soft delete (90-day retention) and purge protection enabled, so accidentally deleted secrets are recoverable and cannot be force-purged within the retention window.

---

## Authentication Architecture

The system serves two distinct user groups with different authentication needs, handled by two separate auth paths.

### Path A: Supervisors and Compliance Officers

Authenticated via **Microsoft Entra External ID** (CIAM). MFA is required. Token validation is handled by APIM's JWT validation policy against the OIDC discovery document:

```
https://dustinelstaff.ciamlogin.com/dustinelstaff.onmicrosoft.com/v2.0/.well-known/openid-configuration
```

This path uses Microsoft's managed identity infrastructure so the team does not operate any password storage.

### Path B: Workers (Low-Literacy, No Enterprise Account)

Workers authenticate via **phone OTP**. This path is custom-built because many industrial workers in India do not have email accounts or corporate identities and cannot use a standard OIDC login flow.

The flow:

```
1. Worker enters phone number
   POST /api/v1/auth/worker/request-otp

2. ACS sends SMS OTP to phone number

3. Worker enters OTP
   POST /api/v1/auth/worker/verify-otp

4. App Service verifies OTP against Cosmos DB (WorkerOTPCodes collection)
   OTP records have TTL — expire automatically via Cosmos DB TTL index

5. App Service calls Key Vault sign operation with RSA 2048 key
   Returns signed JWT

6. Worker uses JWT for all subsequent API calls
   APIM validates against JWKS endpoint
```

The OTP codes are stored in Cosmos DB with a `expiresAt` TTL field. Cosmos DB automatically deletes expired documents. No cleanup job is needed.

---

## AI Pipeline and Event-Driven Alerting

### Assessment Pipeline (POST /api/v1/checkin)

When a worker submits their check-in, the App Service orchestrates five Azure AI services in sequence:

**1. PPE and hazard detection (AI Vision)**

The selfie and video frames are passed to Azure AI Vision for object detection. The response is parsed for presence of helmet, safety mask, and high-visibility vest. Missing PPE is a direct risk factor in the health score calculation.

**2. Safety document retrieval (Cognitive Search + RAG)**

`rag.service.ts` queries the `safety-documents` index using semantic search. The query combines the worker's `workType` and detected risk factors. The top 3 matching documents are returned as grounded context. The index contains 10 seeded documents from DGMS, OSHA, WHO, and ILO covering the main work types.

**3. Safety recommendations (OpenAI GPT-4o)**

GPT-4o receives a structured prompt containing the RAG context, PPE detection result, health score, and work type. It returns specific, grounded safety guidelines rather than generic advice.

**4. Translation (Azure Translator)**

The GPT-4o output is translated to the worker's selected language before delivery. Supported languages: Hindi (`hi`), Bengali (`bn`), Tamil (`ta`), Telugu (`te`), Punjabi (`pa`).

**5. Text-to-speech (Azure AI Speech)**

The translated guidelines are converted to audio using `hi-IN-SwaraNeural` (or the appropriate language voice). The audio URL is returned to the worker so the guidelines can be heard without reading.

### Alert Pipeline (Service Bus)

If `computeStackedScore()` returns CRITICAL or HIGH, the App Service publishes a message to the `safety-alerts` Service Bus topic. Two subscriptions consume from it independently:

- `sms-dispatcher` triggers an Azure Function that sends an SMS to the site manager via ACS
- `dashboard-sse` pushes a real-time alert to the manager dashboard via Socket.IO

Decoupling alert delivery through Service Bus means a slow SMS gateway or an offline dashboard does not block the critical path of returning a response to the worker.

### Sample Alert Payload (Service Bus message)

```json
{
  "messageId": "alert-550e8400-e29b-41d4-a716-446655440000",
  "workerId": "worker-7f3a2b1c",
  "siteId": "site-rajasthan-mine-04",
  "timestamp": "2026-03-23T08:14:32.000Z",
  "riskLevel": "CRITICAL",
  "healthScore": 22,
  "workType": "mining",
  "flaggedFactors": [
    "missing_helmet",
    "missing_mask",
    "dusty_environment_detected",
    "high_NDVI_change_in_zone"
  ],
  "ppeSummary": {
    "helmet": false,
    "mask": false,
    "vest": true
  },
  "location": {
    "siteId": "site-rajasthan-mine-04",
    "coordinates": null
  },
  "action": "notify_manager"
}
```

---

## API Surface

All routes are behind the APIM gateway at `https://apim-dustinel-prod-inc.azure-api.net`. JWT validation is enforced by APIM policy on all authenticated routes.

| Prefix | Routes |
|--------|--------|
| `/api/v1/auth` | `POST /worker/request-otp`, `POST /worker/verify-otp`, `POST /login`, `GET /me`, `POST /logout` |
| `/api/v1/checkin` | Worker check-in submission and status |
| `/api/v1/workers` | Worker management (supervisor auth required) |
| `/api/v1/admin` | Admin and supervisor operations |
| `/api/v1/health` | Backend health check |
| `/.well-known/jwks.json` | Public RSA key for JWT verification (unauthenticated) |

### Sample: Request OTP

```bash
curl -X POST https://apim-dustinel-prod-inc.azure-api.net/api/v1/auth/worker/request-otp \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "+919876543210"
  }'
```

```json
{
  "success": true,
  "message": "OTP sent to +919876543210",
  "expiresIn": 300
}
```

### Sample: Worker Check-in

```bash
curl -X POST https://apim-dustinel-prod-inc.azure-api.net/api/v1/checkin \
  -H "Authorization: Bearer <worker-jwt>" \
  -H "Content-Type: application/json" \
  -d '{
    "workerId": "worker-7f3a2b1c",
    "workType": "mining",
    "selfieUrl": "https://stdustinelprod.blob.core.windows.net/shift-images/...",
    "videoUrl": "https://stdustinelprod.blob.core.windows.net/shift-images/...",
    "preferredLanguage": "hi",
    "shiftDuration": 8,
    "yearsOnJob": 4
  }'
```

```json
{
  "jobId": "checkin-550e8400-e29b-41d4-a716-446655440000",
  "healthScore": 67,
  "riskLevel": "MEDIUM",
  "ppeSummary": {
    "helmet": true,
    "mask": true,
    "vest": false
  },
  "guidelines": "खनन कार्य के दौरान सुरक्षा दिशा-निर्देश...",
  "audioUrl": "https://stdustinelprod.blob.core.windows.net/reports/...",
  "nearestClinics": [
    {
      "name": "Rajasthan Occupational Health Centre",
      "distanceKm": 3.2,
      "routeUrl": "https://atlas.microsoft.com/route/..."
    }
  ]
}
```

---

## CI/CD Pipeline

GitHub Actions deploys the Node.js backend to Azure App Service on every push to `main`.

The pipeline went through several iterations before stabilizing. Issues resolved during setup:

- Node version mismatch between local dev and App Service runtime (aligned to Node 22 LTS)
- App Service startup command configuration: `npx tsx src/server.ts` instead of a compiled dist (TypeScript running directly via tsx)
- Port binding: App Service expects port 8080, configured via `PORT` environment variable
- GitHub Actions secret scoping: Azure publish profile stored as a repository secret, not an environment secret, to avoid environment protection rule blocks on the main branch

**Final workflow (`.github/workflows/deploy.yml` structure):**

```yaml
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Deploy to Azure App Service
        uses: azure/webapps-deploy@v3
        with:
          app-name: app-dustinel-prod-api-inc
          publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE }}
          package: .
```

Deployment status is visible in Application Insights within 2 to 3 minutes of a push.

---

## Service Inventory

All 18 services are live in `rg-dustinel-prod-inc` (Central India, with East US for OpenAI and Maps due to regional availability constraints).

| Service | Resource Name | Region | Status |
|---------|--------------|--------|--------|
| Resource Group | `rg-dustinel-prod-inc` | Central India | Live |
| Entra External ID | `dustinelstaff.ciamlogin.com` | Global | Live |
| Azure Key Vault | `kv-dustinel-prod-inc` | Central India | Live |
| Azure Cosmos DB | `cosmos-dustinel-prod-inc` | Central India | Live |
| Azure Blob Storage | `stdustinelprod` | Central India | Live |
| Azure App Service | `app-dustinel-prod-api-inc` | Central India | Live |
| Azure AI Vision | `cv-dustinel-prod-inc` | Central India | Live |
| Azure OpenAI (GPT-4o) | `oai-dustinel-prod-inc` | East US | Live |
| Azure AI Speech | `speech-dustinel-prod-inc` | Central India | Live |
| Azure Service Bus | `sb-dustinel-prod-inc` | Central India | Live |
| Azure Communication Services | `acs-dustinel-prod-inc` | Global | Live — SMS number pending |
| Azure API Management | `apim-dustinel-prod-inc` | Central India | Live |
| Azure Functions | `func-dustinel-prod-inc` | Central India | Live |
| Application Insights | `ai-dustinel-prod-inc` | Central India | Live |
| Azure ML Workspace | `mlw-dustinel-prod-inc` | Central India | Live — GPU quota pending |
| Azure Cognitive Search | `search-dustinel-prod-inc` | Central India | Live — 10 docs seeded |
| Azure Translator | `translator-dustinel-prod-inc` | Central India | Live |
| Azure Maps | `maps-dustinel-prod-inc` | East US | Live |

---

## Threat Model

**1. Credential exfiltration from App Service**
All secrets are Key Vault References resolved at runtime by Managed Identity. No plaintext credential exists in App Service configuration, environment dumps, or deployment artifacts. A compromised application process can read the secrets it needs but cannot enumerate others. Risk: low.

**2. JWT signing key compromise**
The RSA signing key is non-exportable from Key Vault. An attacker with App Service code execution can call `sign()` to mint tokens but cannot extract the private key material. The `verify` path uses the public JWKS endpoint and is read-only. Risk: contained to the duration of the compromise.

**3. OTP brute force**
The custom OTP flow has no explicit rate limiting in the application code. An attacker who can enumerate phone numbers could attempt to brute-force a 6-digit OTP within its 5-minute window. Remediation: add APIM rate limiting policy on `POST /api/v1/auth/worker/request-otp` (e.g., 3 requests per phone number per 10 minutes).

**4. Insecure Direct Object Reference on media uploads**
Workers upload selfies and videos directly to Blob Storage using SAS tokens generated by the backend. If the SAS token scope is not restricted to the worker's own path prefix, a worker could overwrite or read another worker's media. Remediation: scope SAS tokens to `shift-images/{workerId}/` prefix only.

**5. ML script execution path**
The ML Workspace is configured with a Workspace Managed Identity (`4e145872-...`) assigned Contributor at the resource group scope. If the GPU cluster is provisioned and a training job is compromised, the compute identity has broad resource group access. Remediation: scope the ML Workspace identity to the ML Workspace resource only and use data store access tokens for dataset access.

**6. Developer account in Key Vault Administrator role**
The personal developer account holds Key Vault Administrator on the production vault. This should be replaced with a dedicated break-glass account and the personal account removed post-competition. A compromised developer account currently has full key management access to production.

---

## Security Incidents and Response

Both incidents occurred during active development and were resolved before the demo.

### Incident 1 — Storage Connection String in Terminal Output (March 8)

A Cosmos DB or Blob Storage key appeared in terminal output during a debugging session.

Response: all service keys were immediately rotated. The Blob Storage connection string was rotated twice (once as precaution, once after confirming the key had been active in a test script). Key Vault references in App Service picked up the new values automatically on the next request.

### Incident 2 — `.env` Committed to Git (March 21)

A `.env` file containing live credentials was accidentally committed to the repository.

Response: `git filter-repo` was used to purge the file from all commits in git history. The remote was force-pushed to overwrite the history. All secrets present in the file were rotated: Azure AD client secret, Cosmos key, storage connection string, service bus connection, communication services connection, Vision key, Speech key. Vercel environment variables were updated to the new values. Key Vault references in App Service resolved the new secrets automatically.

Both incidents demonstrated that Key Vault References provide a meaningful security layer: even though secrets were momentarily exposed, the Key Vault is the single source of truth and rotation propagated without redeployment.

---

## Security Assessment

Self-assessed against Microsoft's Azure Security Benchmark and common CSPM findings. This covers what a ScoutSuite or Defender for Cloud scan would flag.

| Check | Finding | Severity | Status |
|-------|---------|----------|--------|
| Credential storage | All 13 secrets as Key Vault References, no plaintext in config | Pass | Done |
| Managed Identity usage | App Service uses system-assigned MI, no service principal secret | Pass | Done |
| Key non-exportable | RSA JWT signing key flagged non-exportable in Key Vault | Pass | Done |
| Key Vault soft delete | Enabled, 90-day retention, purge protection on | Pass | Done |
| APIM JWT validation | Policy applied on all authenticated routes | Pass | Done |
| OTP rate limiting | No rate limit on OTP request endpoint | High | Not done |
| Blob SAS token scope | SAS token prefix scope not confirmed per-worker | Medium | Review needed |
| Developer account in KV Admin | Personal account holds production Key Vault Administrator | Medium | Remove post-competition |
| ML Workspace identity scope | Contributor at resource group, should be resource-scoped | Medium | Not done |
| Azure Defender for App Service | Not confirmed enabled | Medium | Not done |
| Cosmos DB IP firewall | Not confirmed — may be open to all Azure IPs | Medium | Review needed |
| Blob Storage public access | Not confirmed `AllowBlobPublicAccess: false` set explicitly | Medium | Review needed |
| Entra External ID MFA | Required for supervisor path | Pass | Done |
| GitHub Actions secrets | Publish profile stored as repository secret, not in code | Pass | Done |

---

## What I Would Harden Next

In priority order.

**Add OTP rate limiting at APIM.** One APIM policy addition limits OTP requests to 3 per phone number per 10 minutes. This closes the brute-force window on the worker auth path. It is the highest-impact, lowest-effort hardening step remaining.

**Scope Blob SAS tokens to per-worker prefix.** Change the SAS token generation to use a `blobPrefix` of `shift-images/{workerId}/` so workers can only upload to their own path. One function change.

**Remove developer account from Key Vault Administrator.** Create a dedicated Entra ID service account as break-glass, assign Key Vault Administrator to that, and remove the personal Google-signed account. Should have happened before go-live.

**Enable Microsoft Defender for App Service.** Costs roughly $15/month and provides real-time threat detection on the compute layer. One toggle in Defender for Cloud.

**Scope ML Workspace identity.** Change the Workspace MI role from Contributor on the resource group to Contributor scoped to the ML Workspace resource only. Reduces blast radius if a training job is compromised when GPU quota is approved.

**Set Cosmos DB network rules.** Restrict Cosmos DB access to the App Service outbound IP range and the Azure Functions outbound IP range. Block all other Azure IPs. Currently the database is likely accessible from any Azure-hosted IP.

**Explicitly set `AllowBlobPublicAccess: false`.** Even if no container has public access enabled today, setting this at the storage account level prevents it from being turned on accidentally.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js PWA (Vercel) + Android (Capacitor) |
| API Gateway | Azure API Management — Consumption tier |
| Application Compute | Azure App Service, Node.js 22 LTS, TypeScript via tsx |
| Async Compute | Azure Functions — Node 20, Consumption |
| AI — Vision | Azure AI Vision S1 |
| AI — Language | Azure OpenAI GPT-4o (East US) |
| AI — Speech | Azure AI Speech S0, `hi-IN-SwaraNeural` |
| AI — Translation | Azure Translator S1 |
| AI — Search | Azure Cognitive Search Basic, semantic search |
| AI — ML | Azure ML Workspace (GPU cluster pending) |
| Database | Azure Cosmos DB — MongoDB API, Serverless |
| Storage | Azure Blob Storage LRS — 3 containers |
| Secrets | Azure Key Vault Standard — RBAC, soft delete, purge protection |
| Identity | Microsoft Entra External ID (supervisors) + custom RSA OTP (workers) |
| Messaging | Azure Service Bus Standard — 1 topic, 2 subscriptions |
| SMS | Azure Communication Services + Infobip Messaging Connect |
| Maps | Azure Maps Gen2 (East US) |
| Observability | Application Insights + Azure Monitor |
| CI/CD | GitHub Actions → Azure App Service deploy |

---

## Cost Profile

Running at demo scale (low traffic):

| Service | Tier | Estimated Monthly |
|---------|------|------------------|
| Azure Cognitive Search | Basic | ~$75 |
| Azure OpenAI (GPT-4o) | Standard | ~$15 to $30 |
| Azure App Service | B1 Basic | ~$13 |
| Azure AI Vision | S1 | ~$10 |
| Azure Translator | S1 | ~$10 |
| Azure AI Speech | S0 | ~$5 |
| Azure Maps | Gen2 | ~$5 |
| Azure Cosmos DB | Serverless | ~$5 to $15 |
| Application Insights | Pay-per-use | ~$2 |
| Azure ML Workspace | Pay-per-use | ~$2 |
| Azure Communication Services | Per SMS | ~$2 |
| Azure Blob Storage | LRS Hot | ~$1 |
| Azure Service Bus | Standard | ~$1 |
| Azure Key Vault | Standard | ~$1 |
| Entra External ID | Free (50K MAU) | $0 |
| APIM | Consumption | ~$0 |
| Azure Functions | Consumption | ~$0 |
| **Total** | | **~$147 to $172/month** |

Cognitive Search Basic at $75/month is the dominant cost. Switching to Free tier (1 index, 50MB) is viable for a demo environment and would bring total cost under $100/month.

---

## License

MIT. Built for Microsoft Imagine Cup 2026 — team Sentinel Rhino.
