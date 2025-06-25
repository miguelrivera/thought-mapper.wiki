Thought Mapper is a multi-user, secure, knowledge-graph tool for mapping, connecting, and investigating complex projects—with AI assistance.

## Main Components

- **Frontend:** Svelte 5 SPA, DaisyUI, vis-network
- **Backend:** .NET 9 API (“Orchestrator”), EF Core/SQLite, OpenAPI codegen
- **Auth:** Duende IdentityServer, OIDC/JWT, per-user context
- **AI:** LLM integration via gRPC (planned)

## High-level Diagram

*(Insert diagram or mermaid.js here)*

## Design Principles

- Contract-first API (OpenAPI, codegen)
- Secure by default (OIDC, JWT, scopes)
- Modular and extendable (add new features or integrations easily)
