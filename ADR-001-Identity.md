## ADR-001: Identity and Authentication Approach

### Context

Thought Mapper needs secure, standards-based, multi-user authentication and API authorization. We want:
- OIDC/OAuth2 support for Svelte SPA and backend
- Robust user management (registration, login, password reset)
- Secure API token flows for frontend and orchestrator

### Decision

We use **Duende IdentityServer** with:
- **EF Core persistent stores** for all config, clients, grants, tokens
- **ASP.NET Core Identity** for user accounts (username/password, extensibility)
- SQLite for dev, upgradeable to Postgres/SQL Server for prod

### Consequences

- No in-memory/test users in prod
- Migrations required for config changes
- Disaster recovery is DB backup/restore
- Easily supports social logins and SSO later
