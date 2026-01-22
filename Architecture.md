## Summary
Launch **ResumeHaven** as a **monolithic Laravel application (PHP 8.5)** with **Jetstream** Auth (email/password + 2FA) and later expand to include **OAuth (Google, Microsoft)**. Local development with **Docker Compose** (MinIO, MailHog, Redis, MySQL, Telescope), production on **AWS Fargate** (ECR → ECS Fargate) with **RDS, S3 (SSE/KMS)**, and **ElastiCache (Redis)**. 
Files via **presigned S3 uploads**, asynchronous **virus scan (ClamAV sidecar/Lambda)**, sessions in **Redis**, observability with **Laravel Pulse** (Prod) and **Telescope** (local).
****
## System architecture (component-oriented)
### Architectural principles

* **Monolith for MVP:** rapid iteration, easy deployments.

* **Stateless app:** no local session state; sessions/cache in Redis.

* **Security first:** TLS, KMS, IAM least privilege, 2FA, OWASP checks.

* **Extensible auth layer:** Jetstream now, Socialite/OAuth later.

### Core components

* **Laravel app** (API + Blade for MVP; Vue frontend later)

* **MySQL** (RDS/Aurora) — persistent data

* **S3 / MinIO** — documents, certificates, presigned uploads

* **Redis** (ElastiCache) — sessions, cache, rate limiting, queues

* **ECS Fargate** — container runtime, ALB before tasks

* **CI/CD** — GitHub Actions → ECR → ECS deploy

* **Observability** — Laravel Pulse (Prod), Telescope (local), CloudWatch, optional OpenTelemetry

### Data flow (high level)

* User authenticates via Jetstream/Socialite.

* Client requests presigned URL → uploads file directly to S3/MinIO.

* S3 event → scan job (Lambda/ECS sidecar) checks file → marks documents.status.

* App reads/throws presigned GET for downloads; audit log records access.

***

1. [Domain Model Overview](DomainModelOverview)

***

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)