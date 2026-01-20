## Zentrale Designprinzipien
* **Multi‑Tenant (shared schema)** → jede relevante Tabelle enthält `tenant_id`.

* **User‑Domain getrennt** → Auth, Rollen, Profile klar isoliert.

* **CV‑Daten strukturiert** → Resume + Experience + Education.

* **Dokumente S3/MinIO‑basiert** → Metadaten in DB, Dateien im Object Storage.

* **Bewerbungen** als eigene Domäne → Application + Status.

## ERD - Textuelle Darstellung

`Tenant (1) ────< User (N)`

   `│               │`

   `│               └────< Profile (1:1)`

   `│`

   `└────< Document (N)`

   `└────< Application (N)`


`User (1) ────< Resume (N)`

`Resume (1) ────< Experience (N)`

`Resume (1) ────< Education (N)`

`Resume (1) ────< Document (N)`


`User (1) ────< Application (N)`

`Resume (1) ────< Application (N)`


`User (1) ────< AuditLog (N)`

## Tabellen & Attribute (Detail)
### Tenant
`id (PK)`

`name`

`plan`

`settings_json`

`created_at, updated_at`

### User
`id (PK)`

`tenant_id (FK → Tenant)`

`email (unique per tenant)`

`password_hash`

`name`

`role (admin, user)`

`status (active, disabled)`

`last_login_at`

`created_at, updated_at`

### Profile
`id (PK)`

`user_id (FK → User)`

`headline`

`summary`

`location`

`phone`

`linkedin_url`

`website`

`created_at, updated_at`

### Resume
`id (PK)`

`user_id (FK → User)`

`title`

`visibility (private/shared/public)`

`version`

`content_json (strukturierte CV‑Daten)`

`created_at, updated_at`

### Experience
`id (PK)`

`resume_id (FK → Resume)`

`company`

`title`

`start_date, end_date`

`description`

`location`

`order_index`

### Education
`id (PK)`

`resume_id (FK → Resume)`

`institution`

`degree`

`start_date, end_date`

`description`

`order_index`

### Document
`id (PK)`

`tenant_id (FK → Tenant)`

`user_id (FK → User)`

`resume_id (nullable, FK → Resume)`

`filename`

`storage_key (S3/MinIO key)`

`mime_type`

`size`

`verified (bool)`

`uploaded_at`

### Application
`id (PK)`

`tenant_id (FK → Tenant)`

`user_id (FK → User)`

`resume_id (FK → Resume)`

`company`

`position`

`status (draft, sent, interview, rejected, hired)`

`applied_at`

`source`

`notes`

`created_at, updated_at`

### AuditLog
`id (PK)`

`actor_user_id (FK → User)`

`action`

`target_type`

`target_id`

`payload_json`

`created_at`