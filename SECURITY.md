# Security

- Store credentials only in n8n Credentials or environment variables.
- Do not commit the local `.n8n` directory or its SQLite database.
- Validate and rate-limit the production webhook before exposing it publicly.
- Review generated content before using it for high-stakes decisions.
