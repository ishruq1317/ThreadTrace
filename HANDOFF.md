# ThreadTrace (`d:\SWE_POROJECT`) — Engineering Handoff Document

> **Purpose**: Complete technical handoff for **CSE 444 Project 4 — ThreadTrace: Garment Supply-Chain Traceability and Digital Product Passports**. Everything below reflects verified repository state, test runs, and deployment checks as of commit `fdd6a05` (before adding this file).

---

## 1. Project Identity, Repository & Live Deployment

- **Course Spec**: [CSE444_Course_Projects.pdf](CSE444_Course_Projects.pdf) (Project 4 on pages 5–6; common requirements C1–C12 on page 8; ignored in `.gitignore` as a local reference PDF).
- **Workspace Path**: `d:\SWE_POROJECT`
- **GitHub Repository**: `https://github.com/ishruq1317/ThreadTrace` (`main` branch)
- **Live Render Deployment**: `https://threadtrace.onrender.com/`
  - **Interactive Web Portal**: `https://threadtrace.onrender.com/` (also `/login`, `/home`, `/passport-view`)
  - **Public Consumer Passport**: `https://threadtrace.onrender.com/p/{passportCode}`
  - **Public Passport JSON & QR**: `/api/v1/public/passports/{passportCode}` and `/api/v1/public/passports/{passportCode}/qr`
  - **Swagger UI / OpenAPI 3.1**: `https://threadtrace.onrender.com/swagger-ui.html`
  - **Actuator Health Probe**: `https://threadtrace.onrender.com/actuator/health` (verified returning `HTTP 200` `{"groups":["liveness","readiness"],"status":"UP"}`)

---

## 2. Local Environment & How to Build / Run

### Toolchain Installed on Host
- **Java**: Eclipse Temurin JDK 21 (`21.0.13+9-LTS`) at `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.9-hotspot\`
- **Build Tool**: Maven Wrapper (`./mvnw` / `.\mvnw.cmd`), Spring Boot `4.1.2`
- **Git**: `2.55.0`
- **Docker**: `29.7.2` (Docker Desktop installed, but **Docker daemon is not running by default**)
- **Python**: `Python 3.13` (for `scripts/qa/run_qa_checks.py`)
- **Missing locally**: `k6` is not installed on this Windows host.

### Commands (Windows PowerShell)
Always set `JAVA_HOME` in PowerShell subshells if not inherited:
```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-21.0.13.9-hotspot\"
$env:Path = "$env:JAVA_HOME\bin;" + $env:Path

# Run unit, slice, ArchUnit, and integration tests
.\mvnw.cmd -B test

# Package executable fat JAR (skipping tests)
.\mvnw.cmd -B package -DskipTests

# Run locally in dev profile (H2 PostgreSQL-mode)
java -Dspring.profiles.active=dev -Dserver.port=18080 -jar target\threadtrace-0.0.1-SNAPSHOT.jar

# Run QA script against running server
python scripts/qa/run_qa_checks.py --base-url http://localhost:18080
```

### Docker Compose (`C1` — 8 GB RAM Laptop Budget)
```powershell
cp .env.example .env
docker compose up --build
```
Services defined in `compose.yaml`:
- `postgres` (`postgres:17-alpine`, port `5432`, `mem_limit: 512m`)
- `minio` (`minio/minio:RELEASE.2025-02-28T09-55-16Z`, ports `9000`/`9001`, `mem_limit: 512m`)
- `threadtrace` (built from `Dockerfile`, port `8080`, `SPRING_PROFILES_ACTIVE: prod`, `mem_limit: 1024m`)

---

## 3. Architecture, Module Boundaries & Stack Details

### Tech Stack (`pom.xml`)
- **Java 21** + **Spring Boot `4.1.2`**
- Starters: `webmvc`, `thymeleaf`, `security`, `data-jpa`, `jdbc`, `flyway` (+ `flyway-database-postgresql`), `batch`, `validation`, `cache`, `actuator`, `micrometer-tracing-brave`
- Libraries: `springdoc-openapi-starter-webmvc-ui:3.0.3`, `caffeine`, `com.google.zxing` (`core` & `javase` `3.5.3`), `org.apache.poi:poi-ooxml:5.3.0`, `com.tngtech.archunit:archunit-junit5:1.4.2`, `testcontainers-postgresql`, `h2`, `postgresql`, `micrometer-registry-prometheus`

### Spring Boot 4 / Spring Batch 6 Compatibility Notes (Already Resolved)
1. **Jackson 3**: Uses `tools.jackson.databind.ObjectMapper` and `tools.jackson.databind.json.JsonMapper` (not `com.fasterxml.jackson`).
2. **RFC 9457 Problem Details**: Configured via `spring.mvc.problemdetails.enabled: true` and `ProblemDetailExceptionHandler` (using `HttpStatus.UNPROCESSABLE_CONTENT` for 422 domain rule violations).
3. **Spring Batch 6**: Item interfaces reside under `org.springframework.batch.infrastructure.item.*` (`ItemReader`, `ItemProcessor`, `ItemWriter`, `Chunk`) and `StepBuilder.chunk(int).transactionManager(...)`.
4. **Spring Batch DDL**: `spring.batch.jdbc.initialize-schema: never` in `application.yml`; all Spring Batch tables/sequences are created idempotently in `src/main/resources/db/migration/V2__spring_batch_schema.sql` so PostgreSQL restarts against persistent `pg_data` do not fail.
5. **Security `CredentialsContainer` Fix**: `SecurityConfig.userDetailsService(...)` returns a fresh defensive `new BrandScopedUserDetails(...)` on every lookup because `ProviderManager.eraseCredentials()` mutates the password to `null` after Request #1.

### Modular Monolith Packages (`src/main/java/com/threadtrace/`)
ArchUnit rules in `src/test/java/com/threadtrace/ArchitectureRulesTest.java` **strictly enforce**:
- All slices `com.threadtrace.(*)..` must be free of dependency cycles.
- `shared` and `config` must NOT depend on any domain module.
- `parties` may ONLY depend on `shared` and `config`.
- `lineage` must NOT depend on downstream modules (`evidence`, `compliance`, `footprint`, `passport`, `ingestion`).
- Every `@RestController` class name must end with `Controller`.

Package inventory:
- `shared/`: `Audience`, `AudienceAccessService`, `DomainExceptions`, `HashUtils`, `ProblemDetailExceptionHandler`
- `config/`: `BrandScopedUserDetails`, `CacheAndSchedulingConfig`, `OpenApiConfig`, `SecurityConfig`, `SecurityProperties`, `ThreadTraceProperties`, `WebConfig`
- `parties/`: `Party`, `PartyType`, `ProductionLine`, `PartyService`, `PartyController`, `PartyDtos`, repositories
- `lineage/`: `Lot`, `LotType`, `LotUnit`, `LotStatus`, `LotState` (State pattern), `LotEvent` (`@Immutable` SHA-256 hash-chained), `EventType`, `LotEdge`, `LineageNode`, `LotLeafNode`, `LotCompositeNode`, `LineageCompositeBuilder`, `LineageVisitor`, `LineageQueryRepository` (`WITH RECURSIVE` SQL CTEs), `EventIntegrityService`, `MassBalanceCheckPort`, `LineageService`, `LineageController`, `LotEventRecordedEvent`, repositories/DTOs
- `evidence/`: `Certificate`, `CertificateStatus`, `CertificateEvents`, `EvidenceStoragePort`, `LocalDiskEvidenceStorageAdapter`, `MinioS3EvidenceStorageAdapter` (AWS4-HMAC-SHA256 via `RestClient`, auto-creates bucket), `EvidenceExpiryScheduler`, `EvidenceService`, `EvidenceController`, `EvidenceDtos`, `CertificateRepository`
- `compliance/`: `MassBalanceService`, `ClaimRollupVisitor`, `ComplianceAlert`, `AlertType`, `AlertSeverity`, `ComplianceEventObserver`, `ComplianceController`, `ComplianceAlertRepository`
- `footprint/`: `AllocationStrategy`, `MassAllocationStrategy`, `PieceCountAllocationStrategy`, `FootprintRollupVisitor`, `FootprintService`, `FootprintController`
- `passport/`: `ProductPassport`, `PassportStatus`, `ProductPassportBuilder`, `AudiencePassportProxy`, `ResilientPassportCache`, `PassportExpiryListener` (`@TransactionalEventListener`), `QrCodeGenerator`, `PassportService`, `PassportController`, `PublicPassportController`, `PublicPassportWebController`, `PassportDtos`, `ProductPassportRepository`
- `ingestion/`: `ImportRowAdapter`, `CsvImportAdapter`, `ExcelImportAdapter`, `FactoryImportJobConfig`, `FactoryImportRow`, `ImportBatch`, `ImportBatchRepository`, `ImportBatchStagingStore`, `ImportFileFormat`, `ImportRejectedRow`, `ImportRejectedRowRepository`, `ImportService`, `ImportController`, `ImportType`

### Dev / Demo Security Principals (`application-dev.yml`)
| Username | Password | Roles | Scope |
|---|---|---|---|
| `admin` | `change_me_admin_pw` | `ADMIN` | All endpoints & brands |
| `operator` | `change_me_operator_pw` | `OPERATOR` | Parties, evidence, lot events, imports, passport generation |
| `auditor` | `change_me_auditor_pw` | `AUDITOR` | Full auditor views (confidential fields), integrity checks, alerts, corrections |
| `brand_a` | `change_me_branda_pw` | `BRAND` | `BRAND_A` scoped lots/passports/alerts |
| `brand_b` | `change_me_brandb_pw` | `BRAND` | `BRAND_B` scoped lots/passports/alerts |

---

## 4. What Is Implemented (FR1–FR10, QA1–QA5, C1–C11)

### Backend + APIs (`36` documented REST endpoints across `8` Swagger groups + Thymeleaf MVC)
- **FR1 (Parties & Facilities)**: Register/list/get suppliers (`SPINNING_MILL`, `FABRIC_MILL`, `DYE_HOUSE`, `WASH_PLANT`, `TRIMS_SUPPLIER`, `FACTORY`, `BRAND`) and factory `ProductionLine`s with confidential commercial fields (`exactAddress`, `workerCount`, `unitPriceUsd`).
- **FR2 (Immutable Lot Events)**: `RECEIVE`, `CUT`, `SEW`, `WASH_OR_DYE`, `FINISH`, `PACK`, `SHIP`, `SPLIT`, `MERGE`, `CORRECTION`. Events are `@Immutable`; `LotState` enforces quarantine/completion transitions.
- **FR3 (Traceability)**: Backward trace by lot code (`/api/v1/traces/backward/{lotCode}`), backward trace by style (`/api/v1/traces/backward/style/{styleCode}`), and forward trace (`/api/v1/traces/forward/{lotCode}`) using PostgreSQL/H2-compatible `WITH RECURSIVE` CTEs over indexed `lot_edges`, returning paths and `buyerBrandCode`.
- **FR4 (Mass Balance & Claims)**: Configurable loss limits per process (`ThreadTraceProperties.processes`) in `FLAG` or `BLOCK` mode. `ClaimRollupVisitor` traverses `LotCompositeNode`/`ParentEdge` DAGs without double-counting split-merge diamond graphs.
- **FR5 (Evidence & Expiry)**: JSON registration + multipart file upload (`/api/v1/evidence/certificates/upload`, attaches/updates binary files cleanly on existing certificate numbers via `EvidenceStoragePort`), file download, 30-day expiry warning (`ComplianceEventObserver`), and automatic claim downgrade (`PassportExpiryListener` creating `v2` `CLAIMS_DOWNGRADED`). `Certificate.isValidOn(asOfDate)` supports deterministic historical date evaluations.
- **FR6 (Footprint Roll-up)**: `FootprintRollupVisitor` + `AllocationStrategy` (`MassAllocationStrategy` vs `PieceCountAllocationStrategy`) computing total and per-piece water (L), energy (kWh), and CO₂e (kg).
- **FR7 (Digital Product Passports & Versioning)**: `ProductPassportBuilder` creates immutable versioned snapshots (`v1`, `v2`, ...) stored as JSON with SHA-256 `contentHash` and `ETag`; public HTML (`/p/{code}`), JSON (`/api/v1/public/passports/{code}`), and PNG QR (`/api/v1/public/passports/{code}/qr` with `threadtrace.passport.public-base-url` defaulting to `https://threadtrace.onrender.com` and proxy header handling).
- **FR8 (Audience Views & Isolation)**: `AudiencePassportProxy` + `AudienceAccessService` enforce separate `PublicPassportView`, `BrandPassportView`, and `AuditorPassportView` projections; cross-brand queries return RFC 9457 `403 Forbidden`.
- **FR9 (Bulk Import)**: Spring Batch `factoryImportJob` using `CsvImportAdapter` and Apache POI `ExcelImportAdapter` with per-row `PROPAGATION_REQUIRES_NEW` validation, paginated rejected row reporting, and `GET /api/v1/imports/sample-xlsx`.
- **FR10 (Hash-Chain Integrity)**: Every `LotEvent` hashes canonical fields (including `waterLiters`, `energyKwh`, `co2eKg`, `flagged`, `flagReason`) + `previousHash` with SHA-256. Verified via `/api/v1/integrity/lots/{code}/verify` and `/api/v1/integrity/passports/{code}/verify`.

### Interactive Web UI (`src/main/resources/templates/index.html` & `passport.html`)
- Fully responsive across mobile, tablet, laptop, and desktop.
- **Strict UI Design Constraints (explicitly requested by user — preserve these if editing UI)**:
  1. **100% English** UI text.
  2. **3-page client-routed flow**: Separate Login Page (`/login` / `/`) -> Home Workspace Page (`/home`) -> Dedicated Passport & QR Page (`/passport-view`).
  3. **Stepper visibility**: 6-step progress bar (`#workflowStepper`) is hidden on the Login Page and displayed only on `/home` and `/passport-view`.
  4. **Minimal header/hero**: No top-right `Authorize` button, no `Swagger UI` or `Step 6` nav buttons, no subtitle or auto-run/preset buttons in the green hero banner.
  5. **No JSON editors or raw JSON output dumps**: No `{ } View or Edit Request Body (JSON)` textareas; `.response-body-pre` stays hidden (`display: none`); all execution buttons use clean `▶ Execute` labels without bracketed endpoint paths.
  6. **Passport Page toolbar**: Contains `🔓 Log Out` (not `Back to Home Page`).
  7. **Compact professional footer**: `ThreadTrace • Garment Supply-Chain Traceability & Digital Product Passports | Engineered by Hasin Ishruq • GitHub @ishruq1317 • Source Repository` — **must NOT contain `"CSE 444"`** (enforced by `PublicPassportWebSliceTest`).
  8. **Live URLs only**: Zero `localhost` strings anywhere in `index.html` (enforced by `PublicPassportWebSliceTest`); Step 6 displays `https://threadtrace.onrender.com/p/{passportCode}` with an editable last segment and a single concise instruction.
  9. **All `FR1`–`FR10` sections are interactive in `index.html`**: Parties & Production Lines (`FR1`), Certificate CRUD + Multipart Upload/Download + Expiry/Alerts (`FR5`), Receive/Transform/Split/Merge/Correction + Event Log (`FR2`), Backward/Style/Forward Traceability (`FR3`), Claims & Violation Simulation + Per-Lot Footprint (`FR4`, `FR6`), Passport Gen + Version History + 4-Audience View Tester (`FR7`, `FR8`), CSV/Excel Bulk Import with 1-click sample workbooks & Rejected Rows (`FR9`), and Passport/Lot Hash-Chain Integrity Verification (`FR10`).

### Documentation & QA Artifacts Already Created
- `README.md` (badges, C4 Mermaid diagram, pattern table, benchmarks, quick start)
- `docs/architecture/ARCHITECTURE.md` (C4 context/container/component diagrams + mini-ATAM utility tree)
- `docs/architecture/PATTERNS.md` (`C8` Pattern justification table)
- `docs/architecture/adr/001..004` (4 ADRs with context, options, decision, consequences, measured evidence)
- `docs/evidence/EVIDENCE_REPORT.md` (`C9` evidence report — *note: written at earlier commit `04d9734`, see Pending Items below*)
- `docs/process/AI_USAGE_LOG.md` (`C11` AI-usage log — *also at `04d9734` snapshot*)
- `docs/checkpoint/CHECKPOINT_NOTES.md` (`C10` placeholder awaiting instructor checkpoint)
- `.github/workflows/ci.yml` (Maven tests + package + boots JAR + runs `run_qa_checks.py`)
- `scripts/qa/run_qa_checks.py`, `scripts/qa/seed_qa1_dataset.sql`, `scripts/qa/qa1_trace_load.js`, `scripts/qa/qa4_passport_load.js`

---

## 5. Current Verification Status (As of `2026-12-07` on `fdd6a05`)

- **`.\mvnw.cmd -B test`**: **PASSED** (`Tests run: 18, Failures: 0, Errors: 0, Skipped: 1`, total time `45.594 s`)
  - `ArchitectureRulesTest`: 5/5 passed
  - `FootprintAndClaimVisitorTest`: 3/3 passed
  - `HashChainIntegrityTest`: 1/1 passed
  - `LotStateMachineTest`: 3/3 passed
  - `MinioS3EvidenceStorageAdapterTest`: 1/1 passed (JDK `HttpServer` SigV4 round-trip)
  - `PublicPassportWebSliceTest`: 2/2 passed
  - `ThreadTraceEndToEndIntegrationTest`: 2/2 passed
  - `PostgresTestcontainersIntegrationTest`: 1 skipped (Docker daemon not running on host)
- **Live Render Health Check (`https://threadtrace.onrender.com/actuator/health`)**: `HTTP 200 OK` (`{"groups":["liveness","readiness"],"status":"UP"}`).
- **Previously verified (at earlier commits)**:
  - `python scripts/qa/run_qa_checks.py` passed all 6 steps against booted fat JAR (`04d9734`/`cf4b1c0`) and is wired into GitHub Actions CI.
  - Real Chromium/Edge Playwright browser runs verified the 3-page workflow and `passport.html` (`e20f130`, `9dd8b32`).

---

## 6. Pending Work & Open Gaps for the Next Agent

1. **Docker Compose + Real PostgreSQL 17 + MinIO Verification (`C1`, `C5`)**:
   - Start Docker Desktop, copy `.env.example` to `.env`, and run `.\mvnw.cmd test` so `PostgresTestcontainersIntegrationTest` executes against real PostgreSQL 17 (rather than skipping).
   - Run `docker compose up --build` (and also verify `THREADTRACE_STORAGE_TYPE=minio`) to verify full container startup within an 8 GB RAM budget.
2. **Full-Scale `QA1` (200k lots / 2M events) & `QA4` `k6` Load Benchmarks (`C5`, `C9`)**:
   - Seed PostgreSQL 17 with `scripts/qa/seed_qa1_dataset.sql`.
   - Install/run `k6` (or use `grafana/k6` Docker image) for `scripts/qa/qa1_trace_load.js` (`p95 < 2000 ms` across 6 levels) and `scripts/qa/qa4_passport_load.js` (plus throttled mobile + DB-down fallback cache test).
3. **Refresh `docs/evidence/EVIDENCE_REPORT.md` & `docs/process/AI_USAGE_LOG.md` (`C9`, `C11`)**:
   - Both docs currently reflect commit `04d9734` (16 tests). Update them to reflect the current 18-test suite, `FR1`–`FR10` Web UI completion, real PostgreSQL/MinIO/`k6` benchmark raw outputs & charts, and the additional AI bug catches from commits `e57e78f` (e.g., `CUSTOM_MILL_CERT` missing in `application.yml`, multipart cert upload `409`, `Certificate.isValidOn(asOfDate)` bug, `passport.html` footer miss).
4. **Mid-Project Checkpoint Change Request (`C10`)**:
   - Wait for the instructor's mid-project checkpoint change request, implement it without breaking ArchUnit rules, and document core files modified vs. new components in `docs/checkpoint/CHECKPOINT_NOTES.md`.
5. **Live Defence Readiness (`C12`)**:
   - Help the user prepare to walk through one ADR (`docs/architecture/adr/001..004`) and make a small instructor-requested change on the spot (15 minutes).

---

## 7. Known Minor Caveats & Git Discipline

- **Incremental Git History (`C11`)**: Repository currently has **20 clean incremental commits** (`1f0971f` through `fdd6a05`). Continue making focused, incremental commits — never squash or bulk-commit.
- **Render Free-Tier Ephemeral State**: `application.yml` defaults `SPRING_PROFILES_ACTIVE=dev` (in-memory H2). Render free-tier restarts clear in-memory data; `index.html` works around this on interactive clicks via silent operator prerequisite auto-seeding (`ensureCoreSupplyChainSeeded`, `ensureFactoryExists`, `ensurePassportGenerated`).
- **Cold Cache on DB Outage**: `ResilientPassportCache` uses in-process Caffeine (`maximumSize=10_000`, `24h` TTL). A cold JVM restart while PostgreSQL is already offline starts with an empty fallback cache.
- **Expiry Recalculation Query**: `PassportExpiryListener` scans `passportRepository.findByLatestVersionTrue()`; acceptable for project scale, but if scaling to tens of thousands of passports, add a lineage-lot-to-passport join/index table.
