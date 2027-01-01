![Awesome API Access Management Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome API Access Management

## 🔐 Top API Access Management & Zero-Trust Authorization Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on API Authentication & Authorization, OAuth 2.1 / OIDC Token Enforcement, Policy-as-Code (RBAC / ABAC / ReBAC), and Zero-Trust API Gateways*  
**Last updated: January 2027**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **API Access Management** and **API Security**. These tools enforce OAuth 2.1, OpenID Connect (OIDC), mutual TLS (mTLS), and fine-grained authorization policies (RBAC, ABAC, and Zanzibar-style ReBAC) at the API gateway, service mesh, and microservice layers to protect REST, GraphQL, gRPC, and MCP endpoints.



**Examples** include Okta API Access Management, Auth0, Kong Konnect, Apigee, MuleSoft, Tyk, Gravitee, Permit.io, Cerbos, and AWS Cognito (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OAuth2/OIDC authorization servers, identity-aware reverse proxies, policy decision engines, and cloud-native API gateways — ideal for API security architects, IAM engineers, platform teams, and backend developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global API management and access security market is estimated at **$8B–$10B+**, driven by microservices adoption, zero-trust architectures, and AI agent/MCP API proliferation. The sector is **moderately fragmented**, balancing large cloud hyperscalers and enterprise IAM incumbents (AWS, Google Cloud, Salesforce/MuleSoft, Okta) with specialized, developer-first API gateways and fine-grained authorization vendors (Kong, Permit.io, Cerbos).

## ☁️ SaaS/Hosted Platforms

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



## 🛠️ Open-Source GitHub Projects

- **[Kong Gateway (Open-Source)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Cloud-native, high-performance open-source API gateway featuring extensible authentication, JWT, ACL, key-auth, rate-limiting, and mTLS security plugins.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  CNCF open-source Identity and Access Management (IAM) server offering full OAuth 2.0, OIDC, UMA 2.0 fine-grained authorization services, token exchange, and centralized RBAC.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Lightweight, self-hosted authentication and authorization server providing OpenID Connect 1.0 provider capabilities, 2FA/WebAuthn, and granular access control rules for reverse proxies.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Open-source, self-hosted identity provider supporting OAuth2/OIDC, proxy forward-auth, dynamic policy bindings, and custom authentication flows for APIs and applications.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Versatile open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Java, Node.js, Python, Rust, and .NET API backends.

- **[Ory Hydra](https://github.com/ory/hydra)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/hydra?style=social&color=white)](https://github.com/ory/hydra/stargazers)  
  OpenID Certified, cloud-native OAuth 2.1 and OpenID Connect server written in Go, engineered for high-throughput API token issuance and zero-trust microservice authentication.

- **[Apache APISIX](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Dynamic, real-time, high-performance CNCF/Apache API gateway offering built-in OIDC, Keycloak, Casbin, OPA, JWT, and HMAC authentication/authorization plugins.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Turnkey, cloud-native open-source identity infrastructure with built-in OIDC/OAuth2, multi-tenancy, and audit trails.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated general-purpose policy-as-code engine (Rego) widely deployed as an API gateway/Envoy external authorizer for context-aware RBAC and ABAC decisions.

- **[Tyk Gateway (Open-Source)](https://github.com/TykTechnologies/tyk)** [![GitHub_Stars](https://img.shields.io/github/stars/TykTechnologies/tyk?style=social&color=white)](https://github.com/TykTechnologies/tyk/stargazers)  
  Lightweight, open-source Go-based API gateway supporting OAuth2, JWT, OpenID Connect, mutual TLS, and custom JavaScript/Python/gRPC middleware plugins.

- **[SpiceDB](https://github.com/authzed/spicedb)** [![GitHub_Stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Open-source, horizontally scalable permissions database modeled on Google Zanzibar for computing real-time, relationship-driven API access decisions.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF-incubating, Zanzibar-inspired fine-grained authorization engine combining Relationship-Based Access Control (ReBAC) and ABAC for low-latency API permission checks.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Open-source identity-aware access proxy enforcing continuous OIDC authentication, device posture checks, and context-aware authorization for internal APIs and web services.

- **[Cerbos (Open-Source)](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Stateless, self-hosted Policy Decision Point (PDP) enabling decoupled, human-readable YAML authorization policies (RBAC/ABAC) for REST, GraphQL, and gRPC APIs.

- **[Ory Oathkeeper](https://github.com/ory/oathkeeper)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/oathkeeper?style=social&color=white)](https://github.com/ory/oathkeeper/stargazers)  
  Identity and Access Proxy (IAP) that authenticates, authorizes, and mutates incoming HTTP/API requests into verified JSON Web Tokens (JWTs) before forwarding to upstream services.

- **[Cedar Policy (AWS)](https://github.com/cedar-policy/cedar)** [![GitHub_Stars](https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white)](https://github.com/cedar-policy/cedar/stargazers)  
  Open-source, formally verifiable authorization policy language and evaluation engine built for expressive, fast, and auditable API permission checks.

- **[Gravitee Access Management & Gateway](https://github.com/gravitee-io/gravitee-api-management)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitee-io/gravitee-api-management?style=social&color=white)](https://github.com/gravitee-io/gravitee-api-management/stargazers)  
  Open-source OAuth2/OIDC authorization server and API gateway providing centralized identity brokering, multi-factor authentication, and granular API security policies.

### 🚀 Additional Strong Open-Source Options

- **[Envoy Proxy (`ext_authz`)](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers) — Cloud-native L7 API edge/mesh proxy with native gRPC/HTTP external authorization filters.
- **[Dex](https://github.com/dexidp/dex)** [![GitHub_Stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers) — Federated OpenID Connect (OIDC) provider that acts as a portal to other identity providers.
- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub_Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers) — UI-first Identity and Access Management (IAM) / SSO platform based on OAuth 2.0, OIDC, SAML, and Casbin.
- **[Permit.io OPAL](https://github.com/permitio/opal)** [![GitHub_Stars](https://img.shields.io/github/stars/permitio/opal?style=social&color=white)](https://github.com/permitio/opal/stargazers) — Real-time policy and data administration synchronizing distributed OPA and Cedar instances across API gateways.
- **[KrakenD](https://github.com/krakend/krakend-ce)** [![GitHub_Stars](https://img.shields.io/github/stars/krakend/krakend-ce?style=social&color=white)](https://github.com/krakend/krakend-ce/stargazers) — Stateless, ultra-fast open-source API gateway supporting JWT validation, JWK rotation, and claim-based routing.
- **[SPIFFE / SPIRE](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers) — Cryptographic workload identity attestation enabling secretless mTLS service-to-service API authentication.



**Frameworks for building custom systems**: Combine **Keycloak** or **Ory Hydra** (OAuth 2.1 / OIDC token issuance) with **Apache APISIX** or **Kong Gateway** (API edge enforcement), **Open Policy Agent (OPA)** or **OpenFGA** (fine-grained RBAC/ReBAC authorization), and **SPIFFE/SPIRE** (workload mTLS) for end-to-end open-source API access management.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- API access management systems should enforce short-lived tokens, strict audience/scope validation, sender-constrained tokens (DPoP or mTLS), and continuous audit logging to prevent broken object-level authorization (OWASP API1:2023).

- Self-hosted open-source solutions require proper TLS termination, signing-key rotation, and high-availability deployment.



---



**Made for API security architects, IAM engineers, platform teams, and open-source builders.**  

Let's make API authentication and authorization more standardized, fine-grained, and zero-trust.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-API-Access-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-API-Access-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome API Access Management**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** this repository with your team and community.

☕ **Buy me a coffee / Sponsor:** [Support on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)
