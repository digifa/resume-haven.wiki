## Summary
Launch **ResumeHaven** as a **monolithic Laravel application (PHP 8.5)** with **Jetstream** Auth (email/password + 2FA) and later expand to include **OAuth (Google, Microsoft)**. Local development with **Docker Compose** (MinIO, MailHog, Redis, MySQL, Telescope), production on **AWS Fargate** (ECR → ECS Fargate) with **RDS, S3 (SSE/KMS)**, and **ElastiCache (Redis)**. 
Files via **presigned S3 uploads**, asynchronous **virus scan (ClamAV sidecar/Lambda)**, sessions in **Redis**, observability with **Laravel Pulse** (Prod) and **Telescope** (local).
****
## 1. System architecture (component-oriented)
### 1.1 Architectural principles

* **Monolith for MVP:** rapid iteration, easy deployments.

* **Stateless app:** no local session state; sessions/cache in Redis.

* **Security first:** TLS, KMS, IAM least privilege, 2FA, OWASP checks.

* **Extensible auth layer:** Jetstream now, Socialite/OAuth later.

### 1.2 Core components

* **Laravel app** (API + Blade for MVP; Vue frontend later)

* **MySQL** (RDS/Aurora) — persistent data

* **S3 / MinIO** — documents, certificates, presigned uploads

* **Redis** (ElastiCache) — sessions, cache, rate limiting, queues

* **ECS Fargate** — container runtime, ALB before tasks

* **CI/CD** — GitHub Actions → ECR → ECS deploy

* **Observability** — Laravel Pulse (Prod), Telescope (local), CloudWatch, optional OpenTelemetry

### 1.3 Data flow (high level)

* User authenticates via Jetstream/Socialite.

* Client requests presigned URL → uploads file directly to S3/MinIO.

* S3 event → scan job (Lambda/ECS sidecar) checks file → marks documents.status.

* App reads/throws presigned GET for downloads; audit log records access.

***
## 2. Data model (core ERD, entities & relationships)

### 2.1 Design principle: 

* User-centered, no multi-tenant complexity.

### 2.2 Core entities (short)

* **users** — Account, authentication data, 2FA, roles.

* **profiles** — 1:1 to user, personal data.

* **cvs** — CV versions, JSON payload or structured fields.

* **experiences** — Professional experience, belongsTo cv or profile.

* documents — References/certificates; `s3_key, mime_type, size, status` (quarantine/ok).

* **applications** — Applications; status, attachments (json).

* **audit_logs** — `actor_user_id, target_type, action, ip, payload`.

* **feature_flags** — `key, enabled, rollout_percentage`.

### 2.3 Index/performance notes

* Index on `user_id` in all relevant tables.

* Full-text index on CV text for search (if needed).

* `documents.s3_key unique; documents.status` for scan workflow.

### 2.4 Migration stubs (Laravel)

* Create migrations for the above tables; seeds for `roles, admin account; migrations` run in CI/CD.

***
1. [Domain Model Overview](DomainModelOverview)

***

## 3. Local development — Docker Compose & Dev Tooling
### 3.1 Services (recommended)

* `app` — php-fpm (PHP 8.5), composer, artisan.

* `nginx` — reverse proxy.

* `mysql` — dev DB.

* `minio` — S3 replacement.

* `mailhog` — SMTP capture.

* `redis` — sessions/cache/queues.

* `queue-worker` — `php artisan queue:work`.

* `telescope` only activated in local env.

### 3.2 Important .env variables (examples)

* `APP_ENV=local, APP_DEBUG=true`

* `DB_HOST=mysql, DB_DATABASE=resumehaven, DB_USERNAME=root, DB_PASSWORD=secret`

* `FILESYSTEM_DRIVER=s3, AWS_ENDPOINT=http://minio:9000, AWS_ACCESS_KEY_ID=minio, AWS_SECRET_ACCESS_KEY=miniosecret`

* `MAIL_MAILER=smtp, MAIL_HOST=mailhog, MAIL_PORT=1025`

* `REDIS_HOST=redis`

### 3.3 Dev additions

* Activate **Telescope** locally only; **Pulse** in prod.

* `artisan schedule:run` via cron container; `php artisan storage:link` at startup.

* Local ClamAV container for PoC scans possible.

## 4. Production on AWS — Infrastructure Mapping & CI/CD
### 4.1 AWS Mapping (recommended)

***
Function    AWS Service
Container runtime    ECS Fargate (ECR images)
DB    RDS MySQL / Aurora
Object Storage    S3 (SSE‑KMS)
Sessions/Cache    ElastiCache Redis
Secrets    Secrets Manager / Parameter Store
Email    SES
Logs & Metrics    CloudWatch
Async Jobs    SQS + Lambda / ECS workers
***

### 4.2 CI/CD (GitHub Actions — Sketch)

* **PR Checks:** composer install, phpstan, phpunit, security scan.

* **Build Image:** docker build, run containerized tests.

* **Push:** tag → push to ECR.

* **Deploy Staging:** update ECS task definition, run migrations (locked), smoke tests.

* **Promote Prod:** manual approval → deploy to prod cluster; post-deploy health checks.

* **Rollback:** previous image tag restore.

### 4.3 Deployment Notes

* **Migrations:** run with lock and health checks; zero-downtime strategy via ALB target group draining.

* **Auto-Scaling:** Fargate scale on CPU/Memory + CloudWatch custom metric (queue depth).

* **RDS:** enable automated snapshots + PITR; add read-replica when read load grows.

## 5. File Uploads, Virus Scan & Security
### 5.1 Upload Flow (specific)

1. Backend validates metadata and returns presigned PUT URL (short TTL).

1. Client uploads directly to S3/MinIO.

1. S3 Event triggers scan job (Lambda or ECS sidecar with ClamAV).

1. If clean → move/mark `documents.status = ok`; if infected → `status = quarantine`, notify user/admin, optionally delete after policy window.

### 5.2 Security Controls

* TLS everywhere, HSTS, CSP headers.

* IAM least privilege for ECS tasks and Lambdas.

* KMS for S3 and RDS encryption.

* Rate limiting on auth endpoints; account lockouts; password policy.

* 2FA via Jetstream.

* Dependency scanning (composer audit) in CI.

* WAF in front of ALB optional.

### 5.3 Compliance (GDPR)

* Deletion workflow: soft delete → retention window → permanent delete; user data export endpoint.

* Audit logs for downloads/deletions/consent.

* Data location: deploy primary resources in eu-central-1 (Frankfurt).

* DPA/AVV with AWS; document subprocessors.

## 6. Operation, Observability, Risks & Next Steps
### 6.1 Observability

* Laravel Pulse in Prod for app-level metrics; Telescope locally.

* CloudWatch for logs/metrics; alerts to Slack/Teams.

* Health checks: ALB health, DB connectivity, queue depth.

### 6.2 Main Risks & Countermeasures

* Malware in uploads: presigned uploads + quarantine + ClamAV.

* Data breach: KMS, IAM, rotate keys, WAF.

* Cost overrun: conservative Fargate sizing, budgets & alerts.

* SSO complexity later: keep auth modular (Laravel Guards, provider-agnostic services).

### 6.3 Concrete next steps (prioritized & actionable)

1. Repo scaffolding: Laravel 10+ project, Jetstream (teams disabled), initial models + migrations.

1. Docker Compose: complete docker-compose.yml with MinIO, MailHog, Redis, MySQL, nginx, php-fpm, queue worker, Telescope config.

1. Presigned upload PoC: Endpoint + MinIO integration + document record + quarantine flag.

1. Virus scan PoC: ClamAV sidecar or Lambda scan for uploaded files.

1. CI/CD template: GitHub Actions workflow (PR checks, build, push to ECR, deploy staging).

1. Security baseline: enable 2FA, CSP, rate limiting, Secrets Manager integration.
***

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)