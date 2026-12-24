<!-- Generated from janus-iam/.github profile/README.md. Do not edit here. -->

# About Janus ✨

*Janus* aims to be a vendor-neutral, centralized identity platform that can serve as a single source of truth for user identities and access policies across multiple applications.

## Etymology 📚

In ancient Roman religion and myth, **Janus** ( `Iānus` in Latin) is the god of beginnings, gates, transitions, time, duality, doorways, passages, frames, and endings. 

## Key features 🔐

- **Account portal**: manage your profile, credentials, active sessions and sign-in events from [Domus](https://domus.getjanus.eu).
- **Multi-factor authentication (MFA)**: authenticator apps (TOTP), security keys, passkeys and recovery codes.
- **Single sign-on (SSO)**: OpenID Connect clients with PKCE and user consent. Apps must request the real email address, phone number or postal address explicitly.
- **Security signature**: a personal visual, stable for your account, that [helps you spot phishing pages](https://getjanus.eu/blog/security-signature-and-passkeys).
- **Open governance**: [realms, disabled Keycloak features and data location](https://getjanus.eu/governance) are documented publicly.

## Architecture 🏗️

Janus is built on [Keycloak](https://www.keycloak.org), deployed on Kubernetes with PostgreSQL (backup and replication) and monitored with [OpenTelemetry](https://opentelemetry.io).

```mermaid
flowchart LR
  App[Your app] -->|OIDC| KC[Keycloak]
  Domus -->|OIDC + Admin API| KC
  KaC[KaC / OpenTofu] -->|realms, clients| KC
  Theme[Janus theme] --> Image[Container image] --> KC
  KC -->|Kete| NATS[NATS JetStream]
  NATS -->|archive| CH[ClickHouse]
  NATS -->|alerts| Worker[Domus workers]
  CH -->|user events| Domus
```

The event pipeline is described in the [events documentation](https://getjanus.eu/docs/events).

## Repositories 📦

| Repository | Description | Stack |
| --- | --- | --- |
| [domus](https://github.com/janus-iam/domus) | Account portal and event workers. Also hosts the shared `@janus-iam/ui` and `@janus-iam/config` packages. | Go, Inertia, React |
| [docs](https://github.com/janus-iam/docs) | [getjanus.eu](https://getjanus.eu): landing page, documentation, governance and blog. | Next.js, Fumadocs |
| [container](https://github.com/janus-iam/container) | The Keycloak image we run, with the Kete event listener, the Janus theme and a reduced feature set. | Keycloak |
| [keycloak-theme](https://github.com/janus-iam/keycloak-theme) | Janus theme for the login, account, admin, email and welcome pages. | FreeMarker, CSS |
| [kac](https://github.com/janus-iam/kac) | Keycloak as Code: realms, a read-only viewer account and OIDC clients. | OpenTofu |
| [identicons](https://github.com/janus-iam/identicons) | Deterministic SVG identicons, as a Rust library, a WebAssembly package and an HTTP API. | Rust |
| [janus-iam-skill](https://github.com/janus-iam/janus-iam-skill) | Agent skill that answers questions about Janus. | Markdown |
| [media-kit](https://github.com/janus-iam/media-kit) | Logo, mascots and the prompts used to create them. | Images |

Archived: [keycloak-totp-admin-api](https://github.com/janus-iam/keycloak-totp-admin-api), a Keycloak extension exposing TOTP management in the Admin REST API. Our image no longer includes it.

## What we hope to achieve 🚀

- Use your FranceConnect account as a gateway for other apps.
- Become a recognized identity provider like GitHub, Google, and Facebook on the web.
- Enforce user security with MFA 🔒
- Support external identity providers for sign-in.
- Offer role-based access control (RBAC) with fine-grained permissions for applications.
- Mask your real email with a [separate address for each connection](https://getjanus.eu/docs/mail-proxy).
- Achieve robust multi-region, multi-cloud replication, backup, and disaster recovery with appropriate RPO and RTO targets 🌍
- Provide disk encryption for databases 🔑
- Allow developers to create new apps with public credentials to use **Janus** through OIDC.
- Get funded through user generosity and donations ❤️
- Offer a portal for users to see where their identity is being used and which app uses which data.
- Send emails when new connections are created
- Apply GeoIp to detect abnormal new connection
- Offer a subscription package and make it purchasable through works council benefits.
- Package the subscription with out-of-the-box applications to replace GAFAM tools (for example, a Drive alternative, Google Photos).
- Get audited for GDPR, SOC 2 Type II, ISO 27001, NIS 2, HDS, and SecNumCloud 3.2 🛡️
- Offer address, identity and student status verification 🪪
