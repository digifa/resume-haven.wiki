* **Tenant Leakage Risiko** 
  * **Gegenmaßnahme:** Middleware + Repository‑Filter + Integrationstests für Tenant‑Isolation.
* **Datei‑Sicherheit**
  * **Gegenmaßnahme:** presigned URLs, S3 bucket policies, server‑side encryption.
* **Skalierung DB**
  * **Gegenmaßnahme:** shared schema ist günstig, aber plane Migrationspfad zu schema‑per‑tenant falls nötig.
* **Auth/SSO Komplexität**
  * **Gegenmaßnahme:** klare Trennung User‑Domain, OAuth als Erweiterung, Passport nur wenn nötig.