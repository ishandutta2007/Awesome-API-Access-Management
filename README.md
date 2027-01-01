# Awesome-API-Access-Management

## Top API Access Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on API Authentication & Authorization, OAuth 2.1 / OIDC Token Enforcement, Policy-as-Code (RBAC/ABAC/ReBAC) & Zero-Trust API Gateways*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **API Access Management**. These tools enforce OAuth 2.1, OpenID Connect (OIDC), mutual TLS (mTLS), and fine-grained authorization policies (RBAC, ABAC, and Zanzibar-style ReBAC) at the API gateway, service mesh, and microservice layers to protect REST, GraphQL, gRPC, and MCP endpoints.



**Examples** include Okta API Access Management, Auth0, Kong Konnect, Apigee, MuleSoft, Tyk, Gravitee, Permit.io, Cerbos, and AWS Cognito (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OAuth2/OIDC authorization servers, identity-aware reverse proxies, policy decision engines, and cloud-native API gateways — ideal for API security architects, IAM engineers, platform teams, and backend developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global API management and access security market is estimated at **$8B–$10B+**, driven by microservices adoption, zero-trust architectures, and AI agent/MCP API proliferation. The sector is **moderately fragmented**, balancing large cloud hyperscalers and enterprise IAM incumbents (AWS, Google Cloud, Salesforce/MuleSoft, Okta) with specialized, developer-first API gateways and fine-grained authorization vendors (Kong, Permit.io, Cerbos).

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Cognito](https://amazon.com)** | Managed customer and machine identity service on AWS providing OAuth 2.0/OIDC user pools, custom JWT scopes, and seamless authorization integration with Amazon API Gateway. | Starts at $0.0055/MAU (beyond free tier) | Up to 10,000 MAUs forever (Lite/Essentials tier) | $100B+ ARR (AWS) |
| **[Google Cloud Apigee](https://google.com)** | Enterprise API management suite featuring built-in OAuth 2.0 token issuance, API key validation, threat protection policies, quota enforcement, and analytics across hybrid environments. | Starts at ~$365/mo per environment + $20/1M calls | 60-day free evaluation sandbox (non-production) | $40B+ ARR (Google Cloud) |
| **[MuleSoft Anypoint Platform](https://mulesoft.com)** | Unified integration and API management platform providing automated OAuth2/OIDC policy enforcement, client ID enforcement, IP allowlisting, and Anypoint Flex Gateway security. | Starts at ~$2,000/mo (Mule Credits package) | 30-day free trial (full platform, no CC required) | $37B+ ARR (Salesforce) |
| **[Okta API Access Management](https://okta.com)** | Cloud identity and access management service providing centralized OAuth 2.0/OIDC authorization servers, custom scopes/claims, token lifecycle policies, and fine-grained API access governance. | Starts at $2/user/mo (add-on) | Free Developer/Integrator org (non-production testing only) | $2.6B+ ARR |
| **[Auth0 (Okta)](https://auth0.com)** | Developer-centric authentication and authorization platform offering machine-to-machine (M2M) tokens, Role-Based Access Control (RBAC), Fine-Grained Authorization (FGA), and extensible Actions. | Starts at $35/mo (Essentials, 500 MAUs) | Up to 25,000 MAUs forever (unlimited social logins) | $2.6B+ ARR (Okta) |
| **[Kong Konnect](https://konghq.com)** | Cloud-native API management and gateway platform delivering centralized OIDC/OAuth2 plugins, JWT validation, mTLS enforcement, rate limiting, and zero-trust service mesh security. | Starts at $25/mo (Konnect Plus serverless control plane) | 30-day free trial with free credits (no permanent free tier) | $2.0B valuation |
| **[Gravitee](https://gravitee.io)** | Event-native API management platform combining API gateway access control, OAuth2/OIDC access management (Gravitee AM), and real-time policy enforcement. | Starts at ~$2,500/mo (managed API Management) | Free forever AI Gateway Starter (100K requests/mo, 10 API keys) | $100M+ est. valuation |
| **[Permit.io](https://permit.io)** | Full-stack permissions-as-a-service platform built on OPA and Cedar enabling rapid RBAC, ABAC, and ReBAC policy modeling, approval flows, and low-latency API authorization checks. | Starts at $600/mo (Pro, 2,500 MAIs, billed annually) | Up to 1,000 Monthly Active Identities forever (20 tenants, 3 envs) | $30M+ est. valuation |
| **[Tyk Cloud](https://tyk.io)** | Cloud-native API gateway and management platform supporting multi-protocol (REST, GraphQL, gRPC) authentication, OAuth2, JWT, mTLS, and granular RBAC policies. | Starts at ~$500/mo (managed Core tier) | 48-hour free cloud trial (or free self-hosted OSS) | $20M+ est. rev |
| **[Cerbos Hub](https://cerbos.dev)** | Managed control plane for the open-source Cerbos policy engine offering centralized policy distribution, testing, audit logging, and fine-grained authorization across APIs and microservices. | Starts at $25/mo (Development, 100 MAPs) | Up to 100 Monthly Active Principals forever (1 workspace, 2 PDPs) | $15M+ est. valuation |



## Open-Source GitHub Projects



- **[Ory Hydra](https://github.com)**  

  OpenID Certified, cloud-native OAuth 2.1 and OpenID Connect server written in Go, engineered for high-throughput API token issuance and zero-trust microservice authentication.



- **[Ory Oathkeeper](https://github.com)**  

  Identity and Access Proxy (IAP) that authenticates, authorizes, and mutates incoming HTTP/API requests into verified JSON Web Tokens (JWTs) before forwarding to upstream services.



- **[Keycloak](https://github.com)**  

  CNCF open-source Identity and Access Management (IAM) server offering full OAuth 2.0, OIDC, UMA 2.0 fine-grained authorization services, token exchange, and centralized RBAC.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF graduated general-purpose policy-as-code engine (Rego) widely deployed as an API gateway/Envoy external authorizer for context-aware RBAC and ABAC decisions.



- **[Cerbos (Open-Source)](https://github.com)**  

  Stateless, self-hosted Policy Decision Point (PDP) enabling decoupled, human-readable YAML authorization policies (RBAC/ABAC) for REST, GraphQL, and gRPC APIs.



- **[OpenFGA](https://github.com)**  

  CNCF-incubating, Zanzibar-inspired fine-grained authorization engine combining Relationship-Based Access Control (ReBAC) and ABAC for low-latency API permission checks.



- **[SpiceDB](https://github.com)**  

  Open-source, horizontally scalable permissions database modeled on Google Zanzibar for computing real-time, relationship-driven API access decisions.



- **[Kong Gateway (Open-Source)](https://github.com)**  

  Cloud-native, high-performance open-source API gateway featuring extensible authentication, JWT, ACL, key-auth, rate-limiting, and mTLS security plugins.



- **[Tyk Gateway (Open-Source)](https://github.com)**  

  Lightweight, open-source Go-based API gateway supporting OAuth2, JWT, OpenID Connect, mutual TLS, and custom JavaScript/Python/gRPC middleware plugins.



- **[Apache APISIX](https://github.com)**  

  Dynamic, real-time, high-performance CNCF/Apache API gateway offering built-in OIDC, Keycloak, Casbin, OPA, JWT, and HMAC authentication/authorization plugins.



- **[Gravitee Access Management & Gateway](https://github.com)**  

  Open-source OAuth2/OIDC authorization server and API gateway providing centralized identity brokering, multi-factor authentication, and granular API security policies.



- **[Casbin](https://github.com)**  

  Versatile open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Java, Node.js, Python, Rust, and .NET API backends.



- **[Cedar Policy (AWS)](https://github.com)**  

  Open-source, formally verifiable authorization policy language and evaluation engine built for expressive, fast, and auditable API permission checks.



- **[Pomerium](https://github.com)**  

  Open-source identity-aware access proxy enforcing continuous OIDC authentication, device posture checks, and context-aware authorization for internal APIs and web services.



- **[Authelia](https://github.com)**  

  Lightweight, self-hosted authentication and authorization server providing OpenID Connect 1.0 provider capabilities, 2FA/WebAuthn, and granular access control rules for reverse proxies.



- **[Authentik](https://github.com)**  

  Open-source, self-hosted identity provider supporting OAuth2/OIDC, proxy forward-auth, dynamic policy bindings, and custom authentication flows for APIs and applications.



### Additional Strong Open-Source Options



- **[Envoy Proxy (ext_authz)](https://github.com)** for cloud-native L7 API edge/mesh proxying with native gRPC/HTTP external authorization filters (`ext_authz`).

- **[Permit.io OPAL](https://github.com)** for real-time policy and data administration synchronizing distributed OPA and Cedar instances across API gateways.

- **[ZITADEL](https://github.com)** for a turnkey, cloud-native open-source identity infrastructure with built-in OIDC/OAuth2, multi-tenancy, and audit trails.

- **[KrakenD](https://github.com)** for a stateless, ultra-fast open-source API gateway supporting JWT validation, JWK rotation, and claim-based routing.

- **[SPIFFE / SPIRE](https://github.com)** for cryptographic workload identity attestation enabling secretless mTLS service-to-service API authentication.



**Frameworks for building custom systems**: Combine **Keycloak** or **Ory Hydra** (OAuth 2.1 / OIDC token issuance) with **Apache APISIX** or **Kong Gateway** (API edge enforcement), **Open Policy Agent (OPA)** or **OpenFGA** (fine-grained RBAC/ReBAC authorization), and **SPIFFE/SPIRE** (workload mTLS) for end-to-end open-source API access management.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- API access management systems should enforce short-lived tokens, strict audience/scope validation, sender-constrained tokens (DPoP or mTLS), and continuous audit logging to prevent broken object-level authorization (OWASP API1:2023).

- Self-hosted open-source solutions require proper TLS termination, signing-key rotation, and high-availability deployment.



---



**Made for API security architects, IAM engineers, platform teams, and open-source builders.**  

Let's make API authentication and authorization more standardized, fine-grained, and zero-trust.
