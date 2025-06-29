## Overview

- **Auth provider:** Duende IdentityServer (OIDC/OAuth2)
- **User management:** ASP.NET Core Identity, EF Core
- **SPA login:** OIDC (PKCE), JWT access tokens, secure session handling

Please read the [Authorization & delegation model](./ThoughtMapper-Authorization-&-Delegation-Model) docs a deeper understanding of the Authz 

## Setup

- See [Backend Guide](./Backend-Guide) for DB and migration details.
- All APIs require authentication (JWT, `thoughtmapper.api` scope).

## Future

- Social logins possible (Google, Microsoft)
- RBAC and claims-based permissions planned

**See [ADR-001-Identity.md](./ADR-001-Identity) for rationale.**
