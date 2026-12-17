<div align="center">

# LucidRF

**AI-powered platform for detecting and removing jamming noise from Software Defined Radio (SDR) recordings.**

Upload a raw I/Q capture, and LucidRF decides whether it is jammed, cleans it with a deep-learning denoiser, and shows you the before and after.

![Angular](https://img.shields.io/badge/Angular_21-DD0031?logo=angular&logoColor=white)
![NgRx](https://img.shields.io/badge/NgRx-BA2BD2?logo=ngrx&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?logo=minio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Nx](https://img.shields.io/badge/Nx_monorepo-143055?logo=nx&logoColor=white)

<img src="docs/images/demo.gif" alt="LucidRF demo: sign in, upload a jammed I/Q capture, watch it get processed, and open the ML analysis" width="900" />

<sub>Sign in → open a team → upload a jammed <code>.cf32</code> capture → the pipeline detects the jamming, denoises it and opens the analysis.</sub>

</div>

---

## Table of contents

- [The problem](#the-problem)
- [What LucidRF does](#what-lucidrf-does)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [The ML pipeline](#the-ml-pipeline)
- [Tech stack](#tech-stack)
- [Engineering highlights](#engineering-highlights)
- [Getting started](#getting-started)
- [Repository layout](#repository-layout)

## The problem

SDR receivers store what they hear as raw **I/Q samples** (in-phase and quadrature): complex numbers that keep both the amplitude and the phase of the signal. These recordings are valuable for research, testing and signal analysis, but captures taken in the field are often ruined by **barrage jamming**: wideband noise that covers the whole band.

Classic DSP filters (moving averages, notch and band-pass filters) work well against static, predictable noise, but barrage interference is dynamic and overlaps the signal in both time and frequency. The files also tend to be large binaries that are awkward to store, share and process.

## What LucidRF does

- **Two-stage ML pipeline.** A lightweight logistic-regression "gatekeeper" scores every capture for jamming. Only captures above the threshold are sent to the expensive 1D U-Net denoiser, so clean files never pay for GPU/CPU-heavy reconstruction.
- **Before/after analysis.** For every processed capture, the platform stores the cleaned I/Q file and a side-by-side spectrogram, plus quality metrics (jamming probability, attenuation, PAPR change, spectral-flatness reduction).
- **Large-file handling.** Uploads and downloads go straight from the browser to object storage through short-lived presigned URLs (the Valet Key pattern). The API never streams the heavy bytes.
- **Team workspaces.** Users collaborate in teams with folders and files. Team roles (Owner, Manager, Member) are enforced by a permission matrix, and every file operation checks team membership.
- **Secure accounts.** Admins invite users, who receive a temporary password by email and must set their own on first login. Sessions use short-lived access tokens plus rotating refresh tokens with reuse detection.
- **Admin and observability.** An admin portal for user management, and a monitoring page that embeds a Grafana dashboard fed by Prometheus metrics and service health checks.
- **Live status in the UI.** Files move through `Pending → Uploaded → Processing → Available` (or `Failed`); the UI polls the status, shows a toast when processing finishes, and opens the analysis.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/screens/ml-analysis-jammed.png" alt="ML analysis of a jammed capture with before/after spectrogram" /></td>
    <td width="50%"><img src="docs/images/screens/ml-analysis-clean.png" alt="ML analysis of a clean capture" /></td>
  </tr>
  <tr>
    <td align="center"><b>Jammed capture.</b> 100% jamming probability, so the U-Net denoiser runs. The spectrogram shows the barrage noise floor removed and the signal band preserved.</td>
    <td align="center"><b>Clean capture.</b> The gatekeeper scores it as clean, so no denoising is applied and no compute is wasted.</td>
  </tr>
  <tr>
    <td><img src="docs/images/screens/team-files.png" alt="Team file browser" /></td>
    <td><img src="docs/images/screens/team-members.png" alt="Team member management with roles" /></td>
  </tr>
  <tr>
    <td align="center"><b>Team workspace.</b> Folders, SDR files with processing status, and per-file actions.</td>
    <td align="center"><b>Team members.</b> Invite by email or username and manage Owner / Manager / Member roles.</td>
  </tr>
  <tr>
    <td><img src="docs/images/screens/overview.png" alt="Overview of teams" /></td>
    <td><img src="docs/images/screens/admin-users.png" alt="Admin user management" /></td>
  </tr>
  <tr>
    <td align="center"><b>Overview.</b> All workspaces and teams the user belongs to.</td>
    <td align="center"><b>Admin portal.</b> System users, roles and onboarding status.</td>
  </tr>
  <tr>
    <td><img src="docs/images/screens/admin-monitoring.png" alt="Monitoring page with embedded Grafana dashboard" /></td>
    <td><img src="docs/images/screens/swagger.png" alt="Swagger API documentation" /></td>
  </tr>
  <tr>
    <td align="center"><b>Monitoring.</b> Grafana dashboard embedded in the admin portal: microservice health, event-loop lag, CPU and heap.</td>
    <td align="center"><b>API docs.</b> The gateway publishes an OpenAPI/Swagger spec at <code>/api/docs</code>.</td>
  </tr>
</table>

> The captures in these screenshots are synthetic (a QPSK signal with and without wideband barrage noise at -5 dB SINR), generated to demo the real pipeline end to end.

## Architecture

LucidRF is a polyglot **microservices** system in an **Nx monorepo**. The Angular client only talks to the API Gateway. The gateway authenticates requests and forwards them over TCP to internal NestJS services, each of which owns its own MongoDB database. Heavy binary traffic bypasses the backend entirely and flows between the browser, MinIO and the ML service through presigned URLs.

```mermaid
flowchart TB
    UI["<b>Angular 21 SPA</b><br/>NgRx · Tailwind"]
    GW["<b>API Gateway</b><br/>REST · JWT guards · Swagger · metrics"]

    subgraph Services["NestJS microservices (TCP)"]
        direction LR
        US["<b>Users Service</b><br/>identity · auth · tokens"]
        TS["<b>Teams Service</b><br/>teams · roles · RBAC"]
        FS["<b>Files Service</b><br/>metadata · ML orchestration"]
    end

    NS["<b>Notifications</b><br/>Spring Boot · Java 21"]
    ML["<b>ML Inference</b><br/>FastAPI · PyTorch"]

    subgraph Data["Storage"]
        direction LR
        UDB[(Users DB)]
        TDB[(Teams DB)]
        FDB[(Files DB)]
        S3[("MinIO<br/>raw I/Q files")]
    end

    subgraph Obs["Observability"]
        direction LR
        PR[Prometheus] --> GF[Grafana]
    end

    UI -- "HTTPS / REST" --> GW
    UI -. "presigned PUT / GET (Valet Key)" .-> S3
    GW --> US & TS & FS
    FS -- "membership checks" --> TS
    US -- "welcome email" --> NS
    FS -- "detect / denoise jobs" --> ML
    ML -. "presigned GET / PUT" .-> S3
    US --- UDB
    TS --- TDB
    FS --- FDB
    PR -- "scrape /api/metrics" --> GW
```

| Service | Tech | Responsibility |
| --- | --- | --- |
| **Frontend** | Angular 21, NgRx Store and Signals, Tailwind | SPA with lazy-loaded routes, route guards, an atomic-design UI library, file status polling and toasts |
| **API Gateway** (`:3000`) | NestJS | Single entry point: JWT/Passport guards, admin guard, DTO validation, Swagger, global error mapping, health checks and Prometheus metrics |
| **Users Service** (`:3001`) | NestJS, MongoDB, bcrypt | Users, login, temporary-password onboarding, access/refresh tokens with rotation and reuse detection, global logout |
| **Teams Service** (`:3002`) | NestJS, MongoDB | Teams, membership and the role-to-permission matrix (Owner / Manager / Member) |
| **Files Service** (`:3003`) | NestJS, MongoDB, MinIO | Folder tree and file metadata, presigned URLs, and orchestration of the ML pipeline after each upload |
| **ML Inference** (`:8000`) | Python, FastAPI, PyTorch, NumPy/SciPy | `/jobs/detect` and `/jobs/denoise`: feature extraction, logistic-regression scoring, U-Net denoising, metrics and spectrogram rendering |
| **Notifications** (`:8090`) | Java 21, Spring Boot | Sends the welcome email with a temporary password, protected by an internal API key (log mode or SMTP) |
| **Infrastructure** | Docker Compose | MongoDB, MinIO, Prometheus, Grafana |

### Upload and processing flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Angular
    participant GW as Gateway
    participant FS as Files Service
    participant S3 as MinIO
    participant ML as ML Inference

    User->>UI: Choose a .cf32 / .bin capture
    UI->>GW: POST /files/init-upload
    GW->>FS: TCP init upload (team access checked)
    FS-->>UI: presigned PUT URL (file status PENDING)
    UI->>S3: PUT raw bytes directly
    UI->>GW: POST /files/confirm-upload
    GW->>FS: confirm upload
    FS-)FS: emit file.uploaded (async), status PROCESSING
    FS->>ML: POST /jobs/detect {presigned GET}
    ML->>S3: download I/Q
    ML-->>FS: jamming probability per 10k-sample chunk
    alt average probability ≥ threshold (default 0.5)
        FS->>ML: POST /jobs/denoise {GET, PUT, PUT}
        ML->>S3: upload cleaned I/Q + spectrogram PNG
        ML-->>FS: attenuation, PAPR, flatness metrics
    end
    FS->>FS: save metadata, status AVAILABLE
    UI->>GW: poll file status
    UI-->>User: toast + ML analysis modal
```

## The ML pipeline

The research, training and evaluation live in [`ml/notebooks`](ml/notebooks) as a numbered sequence of notebooks (data conversion, verification, feature extraction, splits, augmentation, scaling, training, evaluation). The production inference code lives in [`apps/ml-inference`](apps/ml-inference).

### Stage 1: Jamming detector ("Machine A")

- **Data:** real hardware recordings from the **JamShield** dataset, trimmed to drop the jammer's warm-up transient and cut into 10,000-sample windows.
- **Features:** 5 physical and statistical features per window, chosen from an initial set of 8 to avoid multicollinearity: **Spectral Flatness**, **PAPR**, **Skewness**, **Mean Power** and **Kurtosis**.
- **Model:** logistic regression with L2 regularisation, tuned by grid search with F1 as the selection metric (the data is imbalanced, so a model that always predicts "jammed" would already get 67% accuracy). It was trained with scikit-learn and also **re-implemented from scratch** (sigmoid, weighted binary cross-entropy, gradient descent) in [`31_train_custom_logistic_regression.ipynb`](ml/notebooks/logistic_regression/31_train_custom_logistic_regression.ipynb). The exported model is plain JSON (scaler + coefficients), so inference needs no scikit-learn.

| Metric (test set) | Result |
| --- | --- |
| ROC AUC | **0.962** |
| Precision (jammed) | **96.4%** |
| Recall (jammed) | **87.2%** |
| Recall at relative jamming power ≥ 0.4 | **≥ 95%** |

The model is interpretable: spectral flatness dominates the decision, which matches the physics, since barrage jamming flattens the spectrum. Detection drops for very weak jamming (relative power 0.1 to 0.3), where the jammer is physically hard to tell apart from thermal noise.

<table>
  <tr>
    <td><img src="docs/images/ml/roc-curve.png" alt="ROC curve, AUC 0.962" /></td>
    <td><img src="docs/images/ml/detection-sensitivity.png" alt="Detection recall vs jamming power" /></td>
    <td><img src="docs/images/ml/feature-weights.png" alt="Feature weights" /></td>
  </tr>
</table>

### Stage 2: Denoiser ("Machine B")

- **Data:** the **MIT RF Challenge** dataset, mixed with synthetic barrage noise across a uniform -10 dB to +20 dB SINR range, with DC-offset removal, global max scaling and physics-aware augmentation (phase rotation, conjugate flipping). 70% of training samples are kept unaugmented, so the network also learns the identity mapping and leaves clean signals alone.
- **Model:** a **1D U-Net** in PyTorch (2-channel I/Q input, four down/up levels with skip connections) on 40,960-sample frames.
- **Loss:** a custom **phase-aware loss**, MSE plus a cosine-similarity term. Plain MSE was tried first and destroyed the signal's phase and constellation.
- **Tuning:** Bayesian hyperparameter search with **Optuna** (channel width, loss type, phase-loss weight, learning rate, batch size, gradient clipping, weight decay). The final model was trained on Kaggle GPUs with early stopping.
- **Inference:** full-length captures are processed with 50%-overlapping windows and merged with Hann-weighted overlap-add, so the output has the same length as the input with no seams.

| Metric (test set) | Result |
| --- | --- |
| Mean SINR improvement | **+8.26 dB** |
| SINR improvement at -10 to -5 dB input | **≈ +16.4 dB** |
| SINR improvement at 0 to 5 dB input | **≈ +10.9 dB** |
| Mean EVM after denoising | **22.0%** (a ~69% reduction) |

<table>
  <tr>
    <td><img src="docs/images/ml/sinr-gain-distribution.png" alt="Distribution of SINR improvement" /></td>
    <td><img src="docs/images/ml/sinr-gain-vs-input.png" alt="SINR gain vs input SINR" /></td>
  </tr>
</table>

The gain is largest where it matters most, in heavily jammed captures, and falls toward zero as the input gets cleaner. This is one reason the gatekeeper stage exists: clean captures skip the denoiser altogether.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Angular 21 (standalone components, lazy routes, guards), NgRx Store/Effects/Entity and NgRx Signals, Tailwind CSS, RxJS |
| Backend | NestJS 11 (TCP microservices), Passport JWT, class-validator, Mongoose, `@nestjs/terminus`, `@nestjs/schedule`, `@nestjs/event-emitter`, Swagger |
| ML service | Python 3.11, FastAPI, Uvicorn, PyTorch, NumPy, SciPy, Matplotlib, httpx, Poetry |
| ML research | Jupyter, scikit-learn, PyTorch, Optuna, pandas, seaborn, h5py, Kaggle |
| Notifications | Java 21, Spring Boot 3.4, Spring Mail |
| Data | MongoDB 8 (database per service), MinIO (S3-compatible object storage) |
| Observability | Prometheus, Grafana, `prom-client` |
| Tooling | Nx 22 monorepo, TypeScript 5.9, ESLint, Prettier, Jest, pytest, JUnit, Docker Compose |

## Engineering highlights

What this project shows, beyond the features:

- **System design for large binary data.** The Valet Key pattern keeps the control plane (auth, permissions, metadata) separate from the data plane (raw I/Q bytes). Neither the gateway nor the Node services ever buffer a capture; the ML service also pulls and pushes through presigned URLs.
- **Cost-aware ML architecture.** A cheap, interpretable classifier gates an expensive deep model, so compute is spent only on captures that actually need cleaning.
- **Clean architecture in every service.** Each NestJS service is split into `domain` (entities, repository interfaces, domain exceptions), `application` (use cases) and `infrastructure` (Mongo repositories, schemas, mappers). Storage, token and password services sit behind interfaces, so implementations can be swapped.
- **Typed contracts across the monorepo.** Shared Nx libraries (`libs/common`, `libs/backend/*-contracts`) define the DTOs, message patterns, enums and error codes used by both the Angular client and the services, so a contract change breaks the build instead of production.
- **Consistent error handling across transports.** Domain exceptions are serialised over TCP by an RPC exception filter and mapped back to typed HTTP errors with stable error codes by a global filter in the gateway.
- **Security in depth.** Short-lived access JWTs; refresh tokens in HttpOnly cookies, persisted per device and rotated on every use, with **reuse detection** that revokes every session for the user; a separate "pending" token type for the forced first-login password change; bcrypt hashing; admin guard; team-level RBAC; strict DTO whitelisting; and an internal API key between services.
- **Event-driven processing.** The upload confirmation returns immediately; ML processing runs asynchronously from a `file.uploaded` event and updates the file status, which the client polls.
- **Polyglot services.** TypeScript, Python and Java services, each chosen for its ecosystem (Node for I/O-bound APIs, Python for ML, Spring for mail), talking over TCP and HTTP.
- **Observability built in.** Prometheus metrics from the gateway, a cron-driven health monitor that pings every microservice, and a provisioned Grafana dashboard embedded in the admin UI.
- **ML engineering rigour.** A reproducible, numbered notebook pipeline with dedicated verification notebooks after each major data transformation, a from-scratch logistic regression, a physics-motivated custom loss, Bayesian tuning, evaluation sliced by difficulty, and a production inference package with pytest coverage that is kept separate from the HTTP layer.
- **Frontend architecture.** An atomic-design component library (`atoms → molecules → organisms → templates`), NgRx facades for global state and Signal Stores for page state, typed enums for navigation and UI state, plus lazy loading and route guards.

## Getting started

### Prerequisites

- Node.js 22+ and npm
- Docker and Docker Compose
- Python 3.11+ and [Poetry](https://python-poetry.org/) (only to run the ML service outside Docker)
- Java 21 and Maven (only to run the notifications service outside Docker)

### 1. Install dependencies

```bash
git clone https://github.com/Itapit/LucidRF.git
cd LucidRF
npm install
```

### 2. Configure environment

Nx loads a `.env` file from each project folder. Create one per backend service:

<details>
<summary><code>apps/backend/gateway/.env</code></summary>

```env
JWT_SECRET=change-me
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
JWT_PENDING_EXPIRES_IN=15m
CORS_ORIGINS=http://localhost:4200
```

</details>

<details>
<summary><code>apps/backend/users-service/.env</code></summary>

```env
MONGODB_URI=mongodb://admin:admin@localhost:27017/lucidrf_users?authSource=admin
JWT_SECRET=change-me
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
JWT_PENDING_EXPIRES_IN=15m
NOTIFICATIONS_SERVICE_BASE_URL=http://localhost:8090
NOTIFICATIONS_INTERNAL_API_KEY=dev-notifications-key
```

</details>

<details>
<summary><code>apps/backend/teams-service/.env</code></summary>

```env
MONGODB_URI=mongodb://admin:admin@localhost:27017/lucidrf_teams?authSource=admin
```

</details>

<details>
<summary><code>apps/backend/files-service/.env</code></summary>

```env
MONGODB_URI=mongodb://admin:admin@localhost:27017/lucidrf_files?authSource=admin
MINIO_ENDPOINT=localhost
INTERNAL_MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_USE_SSL=false
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET_NAME=lucidrf-files
ML_INFERENCE_URL=http://localhost:8000
ML_DENOISE_THRESHOLD=0.5
```

</details>

<details>
<summary><code>apps/backend/notifications-service/.env</code> (read by Docker Compose)</summary>

```env
NOTIFICATIONS_INTERNAL_API_KEY=dev-notifications-key
NOTIFICATIONS_MAIL_MODE=LOG
```

Set `NOTIFICATIONS_MAIL_MODE=SMTP` and the `SPRING_MAIL_*` variables to send real emails. See the [notifications service README](apps/backend/notifications-service/README.md).

</details>

### 3. Start the infrastructure and the ML service

```bash
docker compose up -d
```

This starts MongoDB (`27017`), MinIO (`9000`, console on `9001`), Prometheus (`9090`), Grafana (`3100`), the notifications service (`8090`) and the ML inference service (`8000`).

### 4. Start the backend and the frontend

```bash
npx nx run-many -t serve -p users-service teams-service files-service gateway
npx nx serve frontend
```

| URL | What |
| --- | --- |
| http://localhost:4200 | Web app |
| http://localhost:3000/api/docs | Swagger UI |
| http://localhost:9001 | MinIO console |
| http://localhost:3100 | Grafana |

### 5. Create the first admin

Users are invited by an admin, so the very first admin has to be created in the database:

```bash
HASH=$(node -e "console.log(require('bcrypt').hashSync('ChangeMe123!', 10))")
docker exec -it LucidRF-mongo mongosh -u admin -p admin --authenticationDatabase admin lucidrf_users --eval \
  "db.users.insertOne({ email: 'admin@example.com', username: 'admin', password: '$HASH', role: 'admin', status: 'active', createdAt: new Date(), updatedAt: new Date() })"
```

Sign in with `admin@example.com` / `ChangeMe123!`, then invite other users from **Admin → Users**. SDR files with a `.cf32` or `.bin` extension (complex float32, little-endian) go through the ML pipeline automatically; any other file type is stored as is.

### Running the tests

```bash
# ML inference package
cd apps/ml-inference && poetry install && poetry run pytest

# Notifications service
cd apps/backend/notifications-service && mvn test
```

## Repository layout

```
LucidRF/
├── apps/
│   ├── frontend/                 # Angular SPA (pages, NgRx stores, guards, services)
│   ├── backend/
│   │   ├── gateway/              # API Gateway: REST, auth guards, Swagger, metrics, health
│   │   ├── users-service/        # Identity, auth, refresh-token rotation
│   │   ├── teams-service/        # Teams, membership, RBAC
│   │   ├── files-service/        # Files/folders, MinIO, ML orchestration
│   │   └── notifications-service/# Spring Boot email service
│   └── ml-inference/             # FastAPI service + lucidrf_inference package + pytest
├── libs/
│   ├── common/                   # DTOs, enums, error codes shared by client and server
│   ├── backend/                  # Message contracts per service + shared filters/exceptions
│   └── frontend/ui/              # Atomic-design component library
├── ml/
│   ├── notebooks/                # Research, training and evaluation (detector + U-Net)
│   ├── src/                      # Shared training code (features, U-Net, datasets, plotting)
│   └── models/                   # Trained artifacts
├── grafana/                      # Provisioned datasource and dashboard
├── docker-compose.yml
└── prometheus.yml
```

---

<div align="center">
Built by <a href="https://github.com/Itapit">@Itapit</a> as a final project in 14th-grade Software Engineering.
</div>
