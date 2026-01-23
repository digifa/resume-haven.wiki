### Architecture Overview

**Goal:** A robust, security- and privacy-focused MVP for ResumeHaven as a modular monolithic Laravel application (PHP 8.5) following Domain-Driven Design (DDD) principles and developed according to SOLID and CQRS principles. The architecture is designed for clear domain boundaries, maintainability, and future extensibility with OAuth (Google, Microsoft) and billing features. Local development uses Docker Compose (MinIO, MailHog, Valkey, MariaDB LTS, Telescope), production runs on AWS Fargate (ECR → ECS), RDS (MariaDB LTS/Aurora), S3 (SSE-KMS), and ElastiCache (Valkey). The app remains stateless; sessions/cache in Valkey.

---

## 1. Core components & responsibilities

* **Laravel app (Modular Monolith with DDD)**
  * **PHP version:** 8.5 (officially supported in Laravel 12.x)
* **Auth:** Fortify (email/password, email verification, 2FA). Social/OAuth via Socialite (Google, Microsoft) later.
  * **Domain Modules:** Each domain encapsulates its own models, services, repositories, and logic.
    * **User Domain:** Users, Profiles
    * **CV Domain:** CVs, Experiences, Templates
    * **Document Domain:** Documents, ScanStatus
    * **Application Domain**: Applications, Status.
  * **APIs:** REST/JSON API for Vue frontend; server-side Blade views for MVP optional.
  * **Background jobs:** Queue (Valkey + workers) for scan jobs, notifications, mail retries.
  * **Observability:** Laravel Pulse (prod), Telescope (local).
* **Storage & Files**
  * **Local:** MinIO (S3 API) for Dev.
  * **Prod:** AWS S3 with SSE-KMS; presigned URLs for direct uploads.
  * **Scan Pipeline:** S3 event → quarantine prefix → ClamAV scan (ECS sidecar or Lambda) → mark document status.
* **Persistence & Cache**
  * **DB:** MariaDB LTS on RDS/Aurora; migrations in CI.
  * **Cache/Sessions/Queues:** Valkey (ElastiCache) for Fargate.
* **Infrastructure & Runtime**
  * **Local:** Docker Compose (app, nginx, mysql, valkey, minio, mailhog, clamav, queue-worker) Composer available in app container.
  * **Prod:** ECR images → ECS Fargate tasks behind ALB; RDS, S3, ElastiCache, Secrets Manager, CloudWatch, SQS for async orchestration.
* **CI/CD & Quality**
  * **PR Checks:** Pint, Rector (dry‑run), Pest, PHPStan (optional), composer audit.
  * **Pipeline:** GitHub Actions → build/test → push to ECR → deploy to staging → manual promote to prod. Migrations executed with locking and health checks.

***

## 2. Data Model & Domain Structure

**Design Principle:** User-centric, modular domains with clear boundaries following DDD.

* **Users Domain** — `id, email, password, two_factor_secret, role, created_at`

* **Profiles Domain** — `id, user_id, first_name, last_name, headline, location, summary`

* **CV Domain** — `id, user_id, title, template, json_payload, visibility, published_at`

* **Experiences Domain** — `id, cv_id, company, title, start_date, end_date, description, order_index`

* **Documents Domain** — `id, user_id, cv_id (nullable), filename, s3_key, mime_type, size, status (quarantine|ok), scanned_at`

* **Applications Domain** — `id, user_id, company, position, status, applied_at, source_url, notes, attachments_json`

* **Audit Logs (Cross-Domain)** — `id, actor_user_id, target_type, target_id, action, ip, user_agent, payload, created_at`

* **Feature Flags (Cross-Domain)** — `key, enabled, rollout_percentage`

**Index Notes:** Indexes on `user_id, unique s3_key, fulltext` on CV `text` for search if needed.

Each domain encapsulates its own business logic, repositories abstract persistence, and domain services handle complex operations.

***

## 3. Upload & scan workflow (specific)

1. **Client** requests presigned PUT URL from backend (backend validates MIME, size, user rights).
2. **Client** uploads file directly to S3/MinIO (presigned URL). Object initially lands in `quarantine/` prefix.
3. **S3 Event** (SNS/SQS) triggers scan job: ECS sidecar or Lambda calls ClamAV/scanner; scanner writes result back (S3 tag or DB [`documents.status`](https://documents.status)).
4. **If clean:** Object is moved to `documents/` or status is set to `ok`; user receives confirmation.
5. **If malware:** `status=quarantine`, admin/user notification, optional auto-delete according to policy.
6. **Downloads:** Backend generates presigned GET URLs with short TTL; audit log for download events.

**Policy Defaults:** Max upload 25 MB (configurable), allowed MIME types: PDF, DOC, DOCX, JPG, PNG.

***

## 4. Deployment, CI/CD & Dev Workflow

* **Local Dev:** Docker Compose (see provided template). Telescope active in `local`. `php artisan migrate --seed` locally. `storage:link` during setup.
* **CI (GitHub Actions):**
  * **PR Workflow:** Checkout → Setup PHP 8.5 → composer install → Pint (`--test`) → Rector (`--dry-run`) → Pest → composer audit → report artifacts.
  * **Main Pipeline:** Build Docker image → run integration smoke tests → push to ECR → update ECS task definition (staging) → run migrations (with lock) → smoke tests → manual approval → deploy prod.
* **Infra as Code:** Terraform/CloudFormation for ECS, RDS, S3, ElastiCache, IAM, Secrets Manager.
* **Migrations:** Run in deploy job with migration lock and health checks; seeds only in staging or manual.

***

## 5. Security, Operations & Compliance (GDPR)

* **Security Controls:** TLS everywhere (ALB), HSTS, CSP, rate limiting, OWASP checks, password policy, 2FA via Fortify. IAM least privilege for ECS tasks and Lambdas. KMS for S3 and RDS encryption. Secrets in AWS Secrets Manager. WAF optional.
* **Audit & Logging:** CloudWatch logs + structured application audit_logs table for sensitive actions (downloads, deletes, consent). Retention policy documented.
* **GDPR:** Deletion workflow (soft delete → retention → permanent delete), data export endpoint, DPA with AWS, data location in `eu-central-1`. Documentation of processing purposes and sub-processor list.
* **Incident Response:** Playbook for data breaches, key rotation, revoke credentials, restore from backups.
* **Penetration & Dependency Scans:** Regular SCA (composer audit), periodic pentests before major releases.

***

## 6. Roadmap, Milestones & Specific Tasks (Prioritized)

**Phase 0 — Setup & Scaffold (1–2 weeks)**

* Repo scaffold: Laravel 10+, Fortify (teams disabled), Pest, Pint, Rector config.
* Docker Compose + `.`[`env.example`](https://env.example) (provided).
* Basic models & migrations: users, profiles, cvs, documents, applications, audit_logs.
* Local dev docs + setup script ([`setup.sh`](https://setup.sh)): `composer install`, `php artisan key:generate`, `migrate`, `storage:link`.

**Phase 1 — Core MVP (2–4 weeks)**

* Auth flows (registration, email verification, 2FA).
* CV CRUD, Experience CRUD, Profile edit.
* Document upload PoC: presigned URL + DB record + quarantine flag.
* Queue worker + ClamAV PoC (local sidecar).
* Basic UI (Blade) or minimal Vue components.

**Phase 2 — Prod Readiness & Infra (2–3 weeks)**

* CI/CD pipeline (GitHub Actions → ECR → ECS Fargate).
* RDS provisioning, ElastiCache, S3 bucket + KMS.
* Secrets Manager integration.
* Observability: Pulse in prod, CloudWatch alarms, error reporting.

**Phase 3 — Hardening & Features (2–4 weeks)**

* OAuth (Google, Microsoft) via Socialite.
* Presigned upload scan pipeline in Prod (Lambda/ECS).
* Billing stub (plans, Stripe integration) — optional.
* GDPR endpoints (export, delete), audit log retention.

**Effort estimate (rough guidelines)**

* Phase 0: 3–7 PT (person days)
* Phase 1: 10–20 PT
* Phase 2: 8–15 PT
* Phase 3: 10–25 PT (depending on billing/SSO complexity)

***

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)