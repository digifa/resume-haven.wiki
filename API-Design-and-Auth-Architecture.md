**Ziel:** sichere, modulare Auth als eigene Domäne; später SSO/OAuth möglich.

## Auth und Sessions
* **Start:** Laravel Auth (Breeze oder Jetstream) mit session cookies für Web und JWT für API‑Clients.
* **User‑Domain:** eigene Service‑Schicht (UserRepository, UserService, AuthService). Alle Auth‑Operationen durch diese Domäne.
* **SSO Roadmap:** OAuth2 Authorization Server (Laravel Passport oder externe IdP) später als Erweiterung; implementiere Token endpoints sauber.

## Beispiel API Endpoints (REST)
* `POST /api/auth/login — returns session cookie / JWT`
* `POST /api/auth/register`
* `GET /api/users/me`
* `GET /api/resumes POST /api/resumes PUT /api/resumes/{id} DELETE /api/resumes/{id}`
* `POST /api/documents` — returns pre‑signed upload URL; 
* `GET /api/documents/{id}/download` — pre‑signed download URL
* `GET /api/applications`
* `POST /api/applications`
* `PUT /api/applications/{id}`

## Tenant Handling
* **Middleware** prüft `X-Tenant-Id` Header oder Subdomain (z.B. tenant.resumehaven.com) und setzt `tenant_id` in Request Context.
* **Repository Layer** fügt automatisch `where tenant_id = current_tenant` zu Abfragen hinzu.
* **Policy Layer** validiert Zugriff auf Ressourcen.