**Kurzfassung:** Starte ResumeHaven als Laravel‑MVP mit Docker‑Compose + MinIO lokal und deploye auf AWS ECS Fargate (shared‑schema Multi‑Tenant) für den schnellen Start; plane Auth/SSO als eigene Domäne (User‑Domain) und baue Infrastruktur‑IaC/CI‑Pipelines von Anfang an ein. Für konkrete Fargate‑Deployments und Beispiele gibt es bewährte Referenzen und Repos, die als Vorlage dienen können.

## Architektur‑Übersicht (High level)

**Frontend:** Laravel Blade + später Vue für interaktive Komponenten.

**Backend:** Laravel (PHP), MySQL (RDS/Aurora später), REST/JSON API für SPA‑Parts.

**Storage:** S3 in Prod; MinIO lokal als S3‑kompatibler Ersatz für Entwicklung und Tests.

**Auth / User‑Domain:** eigene Domäne/Bounded Context „User & Auth“ (Identity service) mit klaren Schnittstellen; später SSO/OAuth als Erweiterung.

**Multi‑Tenant:** shared schema (TenantId auf relevanten Tabellen) für MVP; Tenant‑Isolation logisch, nicht physisch. Deployment auf AWS Fargate für containerisierte, serverless Container‑Betrieb beim Start.

***

## Vergleich: Lokale Entwicklung vs. AWS Fargate (Entscheidungstabelle)

Option

Vorteile

Nachteile

Wann wählen

Docker‑Compose + MinIO (lokal)

Schnelle Iteration; S3‑kompatibel; einfache Debugging

Nicht identisch zu Cloud‑Betrieb

Entwicklung & Tests

AWS ECS Fargate

Serverless Container, Skalierung, Integration mit RDS/S3/ALB

Kosten, IAM/Netzwerk Komplexität

MVP → Produktion

Azure Container Instances / AKS

Alternative Cloud; gute MS‑Integration

Unterschiedliche Betriebsmodelle

Wenn Azure‑First erforderlich

Sources: .

***

## Wichtige Design‑Entscheidungen & Empfehlungen

**User‑Domain als eigene Domäne:** kapsle Auth, Profile, Berechtigungen; JWT/OAuth2 Schnittstelle später für SSO. (Wichtig für SaaS‑Übergang). (9)

**Multi‑Tenant (shared schema):** einfache Migration, geringere Kosten; zwingend TenantId‑Prüfungen in Repositories und Policies.

**Dateien & Zeugnisse:** speichere Metadaten in DB, Objekte in S3/MinIO; nutze pre‑signed URLs für Upload/Download.

**Secrets & Config:** AWS Secrets Manager / Parameter Store; lokal .env für Dev.

**CI/CD & IaC:** CDK/Terraform + GitHub Actions; Repos mit Beispiel‑CDK/CD pipelines sind verfügbar und nützlich als Vorlage. (5)(6)

## Infrastruktur‑Blueprint (Start‑Implementierung)

**Docker Compose:** app, mysql, redis, minio, phpmyadmin.

**ECS Fargate:** Task für app, ALB, RDS (MySQL/Aurora), S3, CloudWatch Logs; IaC mit CDK/Terraform (Beispiele existieren). (5)(6)(7)

**Local S3 replacement:** MinIO Container, konfiguriere Laravel filesystem disk auf S3‑compat mode.n(2)(3)(4)

## Risiken & Trade‑offs

**Risiko:** shared schema kann bei späterer Mandanten‑Isolation aufwändiger migriert werden — dokumentiere Tenant‑Boundaries früh.

**Sicherheit:** harte Auth‑Validierung, RBAC, Verschlüsselung at‑rest/in‑transit.

## References (8)

1. [Scaling Laravel Applications with AWS Fargate and Infrastructure as Code.](https://blogs.businesscompassllc.com/2024/12/scaling-laravel-applications-with-aws.html)

1. [Laravel MinIO Integration: Step-by-Step S3 Alternative for Local Development.](https://oussama.ghaieb.com/posts/laravel-minio-integration-step-by-step-s3-alternative-for-local-development)

1. [Local S3 development using MinIO - Tim Van Dijck.](https://veedee.dev/blog/local-s3-development-using-minio)

1. [GitHub - nicolus/laravel-minio-example: Example local dev environment with Laravel and MinIO using Docker Compose.](https://github.com/nicolus/laravel-minio-example)

1. [GitHub - zabilal/laravel-ecs-fargate: Example Laravel App deployed on ECS Fargate with CDK.](https://github.com/zabilal/laravel-ecs-fargate)

1. [GitHub - mtimbs/laravel-ecs: Example Laravel App deployed on ECS Fargate with CDK.](https://github.com/mtimbs/laravel-ecs)

1. [laravel-on-fargate/README.md at master · s-larbi/laravel-on-fargate · GitHub.](https://github.com/s-larbi/laravel-on-fargate/blob/master/README.md)

1. [10 Laravel Architecture Best Practices for 2025.](https://dev.clickittech.com/cloud-services/laravel-aws-hosting/)

1. [Domain Model Overview](DomainModelOverview)