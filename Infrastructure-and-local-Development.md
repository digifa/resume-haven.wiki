# Infrastruktur und lokale Entwicklung
**Ziel:** reproduzierbare Dev‑Umgebung mit Docker Compose; MinIO als S3 Ersatz.

## Lokale Docker Compose Komponenten
* **app:** PHP‑FPM + Laravel, mounted code, composer, artisan

* **nginx:** Reverse proxy für app

* **mysql:** MySQL 8 (volume)

* **redis:** Cache/Queue

* **minio:** S3‑kompatibler Storage (access/secret via env)

* **phpmyadmin:** optional

* **worker:** queue worker (horizon später)

* **Laravel config:** `FILESYSTEM_DRIVER=s3` mit S3‑compat settings für MinIO (endpoint, use_path_style_endpoint=true). Presigned URLs via Storage facade.

## Produktion auf AWS (Start)
* **ECS Fargate für app tasks behind ALB

* **RDS MySQL / Aurora Serverless für DB

* **S3** für Documents; CloudFront optional

* **Secrets Manager** für DB credentials, S3 keys

* **CloudWatch Logs** für Logs

* **Auto Scaling** basierend auf CPU/Request‑Metriken

* **Networking:** VPC, private subnets für RDS, public subnets für ALB

## CI/CD und IaC
* **IaC:** Terraform oder AWS CDK (empfehlung: CDK wenn Team mit TypeScript vertraut)

* **CI/CD:** GitHub Actions: build image, run tests, push to ECR, deploy to ECS via task definition update

* **Migrations:** DB migrations in CI/CD pipeline oder as part of deployment task with migration job