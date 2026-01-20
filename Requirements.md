# LLM

## Planning Architecture

Ich möchte ein Online-Portal (ResumeHaven) entwicklen, bei dem man auf der einen Seite seine Berufserfahrung erfassen, Zeugnisse und Zertifikate hinterlegen, sowie Lebensläufe erstellen und verwalten kann.  Auf der anderen Seite kann man seine Bewerbungen pflegen. 

Das Projekt soll erstmal mit wenigen Benutzern starten, Authentifizierung ist allerdings ein Muss. Später soll es evt. zu einem SaaS werden, mit vielen Nutzern und SSO (OAuth).

Dies soll auf der Basis von PHP unter Verwendung von Laravel, MysSQL und Docker entwickelt werden. Für Javascript-Komponenten soll später vue verwendet werden.

Die Konfiguration für Docker soll lokale Entwicklung und den Betrieb auf AWS oder Azure vorsehen, dabei ist für den Start AWS zu bevorzugen.
Als lokales Replacement für S3 kann MinIO dienen.

Zum Start kann Multi-Tenant mit shared schema und Fargate verwendet werden.

Die Benutzerdaten sollen dazu als eigene Domäne betrachtet werden.

Dazu möchte ich mit der Architekturplanung starten.