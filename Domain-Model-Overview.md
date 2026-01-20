# Domain Model Übersicht
**Ziel:** klare, erweiterbare Domänenstruktur mit eigener User‑/Auth‑Domäne und Tenant‑Markierung (shared schema).

## Hauptentitäten und Schlüsselattribute
### User

_id, email, password_hash, name, role, status, created_at, updated_at, last_login_at, tenant_id_

Bemerkung: Auth‑Domäne; Rollen für RBAC; später OAuth _client_id/secret_ Referenzen.

### Profile

_id, user_id, headline, summary, location, phone, linkedin_url, website, created_at, updated_at_

### Resume (CV)

_id, user_id, title, visibility_ (private/shared/public), _version, content_json _(strukturierte CV‑Daten), _created_at, updated_at_

### Experience

_id, resume_id, company, title, start_date, end_date, description, location, order_index_

### Education

_id, resume_id, institution, degree, start_date, end_date, description, order_index_

### Document

_id, user_id, resume_id (nullable), filename, storage_key, mime_type, size, uploaded_at, verified, tenant_id_

Bemerkung: Zeugnisse, Zertifikate; Objekte in S3/MinIO, Metadaten in DB.

### Application

_id, user_id, resume_id, company, position, status, applied_at, source, notes, tenant_id_

### Tenant

_id, name, plan, settings_json, created_at, updated_at_

Bemerkung: shared schema; TenantId referenziert in User, Document, Application.

### AuditLog

_id, actor_user_id, action, target_type, target_id, payload_json, created_at_

## Beziehungen (Kurz)
**User 1 — N Profile** (ein User hat ein Profil; Profile optional)

**User 1 — N Resume**

**Resume 1 — N Experience / Education**

**User 1 — N Document**; **Resume 1 — N Document** (CV‑bezogene Dateien)

**User 1 — N Application**; **Resume 1 — N Application**

**Tenant 1 — N User / Document / Application** (shared schema via _tenant_id_)