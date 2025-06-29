## Overview

This document describes the formal model for authentication and authorization in the ThoughtMapper platform. It covers the division between scopes, claims, actors, facilitators, and how actions are authorized through the BFF API and backend services.

## 1. Definitions

- **Actor**: The user or entity whose identity is asserted (typically, the end-user authenticated via an external IdP such as Google).
- **Facilitator**: The client application (e.g. SPA, BFF) that acts on behalf of the actor, presenting their token to the API.
- **Scope**: An OAuth concept describing what operations a facilitator (client) can request or perform against the API. Scopes represent the outer contract of API access.
- **Claim**: Attributes about the actor, such as user ID, email, roles, or custom permissions, as asserted by the authentication and/or domain systems.

## 2. Flow

1. **Authentication**

   - User (actor) authenticates via an external IdP (e.g. Google).
   - IdentityServer (Duende) maps the external user to a local domain user.

2. **Token Issuance**

   - IdentityServer issues a JWT to the facilitator (SPA/BFF) containing:
     - `sub`, `email` (identity claims)
     - `role`/custom claims (e.g., administrator)
     - Scopes reflecting what the facilitator can access (e.g., `projects:read`, `nodes:create`)

3. **Frontend Authorization**

   - SPA/BFF uses `role`/flags from the token for coarse UI logic (e.g., show/hide admin pages).
   - All critical authorization is enforced server-side.

4. **API Request**

   - Facilitator (SPA/BFF) calls the API with the JWT as a Bearer token.
   - API validates the JWT and extracts the actor (user info), facilitator (client/app info), scopes, and claims.

5. **Backend Authorization**

   - API checks:
     - Is the facilitator (client) permitted to perform this action, per requested scope?
     - Does the actor (user) possess the necessary claims/permissions (via claims, DB lookup, or policy engine)?
   - If both pass, the action is allowed; else, access is denied.

## 3. Example

**User**: Alice (`alice@domain.com`), authenticated via Google

**Facilitator**: ThoughtMapper SPA (BFF)

**Scopes in Token**: `projects:read`, `projects:create`, `nodes:read`, `nodes:create`

**Claims in Token**:

- `sub`: "user-guid"
- `email`: "[alice@domain.com](mailto\:alice@domain.com)"
- `role`: `administrator`
- `urn:api:projects:manage` (custom claim, if included)

**API Request**: Create new project

**API checks:**

- Does the token have `projects:create` in scopes? (facilitator contract)
- Does the actor (`sub`) have the necessary claim/role/permission to create projects? (actor authority)
- If yes, action is authorized and executed.

## 4. Design Principles

- **Scopes are defined by the API contract**—not invented on the fly.
- **Claims define the actor's identity and capabilities**, and can be enriched by backend DB/policy checks.
- **Authorization always enforced in the backend**—frontend (SPA/BFF) gates are for UX only.
- **APIs act on behalf of the user** but only as permitted by both the facilitator’s scopes and actor's claims.
- **Never pack the JWT with every possible permission**—keep it lean for performance and maintainability.

## 5. Sequence Diagram

```plantuml
@startuml
actor User
participant "External IdP" as IdP
participant "IdentityServer" as IS
participant "SPA/BFF" as SPA
participant "API Backend" as API
participant "Permissions DB" as DB

User -> SPA : Login
SPA -> IdP : OIDC login
IdP --> SPA : Auth result (user info)
SPA -> IS : Request token (PKCE)
IS -> DB : Lookup user roles/claims
DB --> IS : Roles, custom claims
IS --> SPA : JWT (sub, scopes, roles)
SPA -> API : Bearer token
API -> IS : Validate token (signature, scopes, audience)
API -> DB : Fine-grained permission check (user, action, resource)
DB --> API : Allow/deny
API --> SPA : Response (success/forbidden)
@enduml
```

## 6. Summary Table

| Concern                 | Expressed As        | Where?            |
| ----------------------- | ------------------- | ----------------- |
| What can the client do? | Scopes              | API contract, JWT |
| Who is the actor?       | Claims (sub, email) | JWT, API          |
| What can the user do?   | Claims, permissions | API, DB           |
| What action is allowed? | Scopes ∩ Claims     | API backend       |


## 7. Best Practices

- Design and document scopes as part of your API spec.
- Store and manage claims/roles/permissions in a domain DB, not only in the IdentityServer or external IdP.
- APIs are the enforcement point for all business logic and resource-specific authorization.
- Use custom claims (URNs) for granular permissions, and scopes for overall client/API contract.
- Keep tokens as lean as possible; rely on backend checks for dynamic or large permission sets.

## 8. References

- [OAuth 2.0 (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749)
- [OIDC Core Spec](https://openid.net/specs/openid-connect-core-1_0.html)
- [OAuth2 Scopes & Resource Access](https://auth0.com/docs/secure/tokens/access-tokens/permissions-scopes)
- [Duende IdentityServer Docs](https://docs.duendesoftware.com/identityserver/)
- [Microsoft: API Authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/introduction)

