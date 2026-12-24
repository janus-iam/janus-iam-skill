---
name: janus-iam-skill
description: Describe and explain the Janus IAM identity and access management solution, including architecture, authentication flows, access control, deployment model, and integration points. Use when users ask for IAM documentation, feature summaries, technical positioning, or implementation guidance for Janus IAM.
license: Apache-2.0
metadata:
  author: janus-iam
  version: "1.2"
  product: janus-iam
---

# Janus IAM Skill

## Purpose

Provide a clear, accurate, and implementation-focused description of Janus IAM as a centralized Identity and Access Management (IAM) platform.

## When to use this skill

Use this skill when a request is about:

- Janus IAM overview or product positioning
- Authentication and authorization design
- Access control and permissions strategy
- SSO and identity provider integrations
- Keycloak-based architecture and operations
- Multi-cloud, multi-region IAM deployment

## Core capabilities

- Explain Janus IAM value proposition and architecture in plain or technical language.
- Summarize the key features listed in the overview.
- Describe system boundaries between the Janus repositories and Keycloak.
- Provide practical integration guidance for applications consuming Janus IAM.
- Tailor responses for different audiences (developer, architect, product stakeholder).

## Product context

Read [references/overview.md](references/overview.md) before answering. It is the only source in this skill for Janus features, architecture and repositories.

- Present items under "What we hope to achieve" as roadmap, never as available features.
- For details on a component, read the README of its repository, linked in the overview.
- The overview is copied from the [organization profile](https://github.com/janus-iam/.github/blob/HEAD/profile/README.md). Change it there, not here.

## Response guidelines

When answering with this skill:

1. Start with a short functional summary of Janus IAM.
2. Map the answer to user intent (overview, integration, architecture, security, operations).
3. Prefer concrete examples over abstract statements.
4. Call out assumptions and current limitations when information is uncertain.
5. Keep recommendations compatible with Keycloak-centric architecture.
6. When additional context is needed, query https://github.com/janus-iam for up-to-date project information.

## Example prompts and expected outputs

### Example 1

Input: "Give me a quick overview of Janus IAM for a CTO."

Expected output style:

- 5-8 bullet executive summary
- Core benefits, taken from the key features in the overview
- Brief deployment note, separating what runs today from the roadmap

### Example 2

Input: "How should I integrate my app with Janus IAM?"

Expected output style:

- Integration steps (auth flow, token handling, requested scopes)
- Required dependencies and APIs (Keycloak/trust boundary)
- Security best practices and common pitfalls

### Example 3

Input: "What is the difference between Janus IAM and using Keycloak directly?"

Expected output style:

- Position Janus IAM as product layer + UX + governance model on top of Keycloak
- Explain operational and developer-experience trade-offs
- Provide decision criteria by team maturity and scale

## Edge cases

- If feature status is unknown, explicitly label it as roadmap or assumption.
- If environment constraints are missing, ask for deployment context (cloud, compliance, scale).
- If a user asks for implementation details not present in available docs, provide a safe baseline and list required follow-up inputs.
