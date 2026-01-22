# LLM

## Planning Architecture

Ich möchte ein Online-Portal (ResumeHaven) entwicklen, bei dem man auf der einen Seite seine Berufserfahrung erfassen, Zeugnisse und Zertifikate hinterlegen, sowie Lebensläufe erstellen und verwalten kann.  Auf der anderen Seite kann man seine Bewerbungen pflegen. 

Das Projekt soll erstmal mit wenigen Benutzern starten, Authentifizierung ist allerdings ein Muss. Später soll es evt. zu einem kostenpflichtigen Dienst werden, mit vielen Nutzern und SSO (OAuth). Es soll kein Multi-Tenant-System werden. Auth z.B. per Jetstream.

Dies soll auf der Basis von PHP 8.5 unter Verwendung von Laravel, MysSQL und Docker entwickelt werden. Für Javascript-Komponenten soll später vue verwendet werden.

Die Konfiguration für Docker soll lokale Entwicklung und den Betrieb auf AWS oder Azure vorsehen, dabei ist für den Start AWS zu bevorzugen.

Als lokales Replacement für S3 kann MinIO dienen. Lokal sollte mailhog zur Verfügung stehen, phpmyadmin wird nicht benötigt.

Sessions & Caching: App stateless halten; Sessions in Redis (ElastiCache) für Fargate.

File Uploads:  File‑type checks, Direktes Upload‑to‑S3 (presigned URLs) für große Dateien; Virus‑Scan Pipeline (z. B. ClamAV Lambda/sidecar) vor Freigabe.

DB Migrations & Seeds: Migrations in CI; Feature‑flags für experimentelle Felder.

Secrets & Config: AWS Secrets Manager / Parameter Store für Prod; .env für lokal.
Zum Start kann Fargate verwendet werden.

Scaling: Fargate Service Auto‑Scaling (CPU/Memory + custom metrics). RDS Read‑Replica bei Bedarf.

Security: TLS everywhere, IAM least privilege, KMS for encryption, CSP and rate limiting, OWASP checks, 2FA. OAuth-Provider: Google, Microsoft.

Compliance (DSGVO): Lösch‑Workflows, Data Processing Agreement, Datenlokation dokumentieren, Audit‑Logs.

Nutze Laravel Pulse und in der lokalen Umgebung Laravel Telescope.

Die Benutzerdaten sollen dazu als eigene Domäne betrachtet werden.

Dazu möchte ich mit der Architekturplanung starten.