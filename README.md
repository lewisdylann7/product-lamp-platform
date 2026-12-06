# product_lamp — Cloud Platform

Secure, multi-region Azure platform for product_lamp (approximately 1,000 employees across the United Kingdom and Canada).

## Repository Contents

| Path | Purpose |
|---|---|
| `bootstrap/` | One-time setup: Terraform state backend and GitHub OIDC identities. Applied manually, exactly once. |
| `environments/dev/` | Non-production root module. Has its own isolated Terraform state. |
| `environments/prod/` | Production root module. Has its own isolated Terraform state. |
| `modules/` | Reusable, tested Terraform modules shared across environments. |
| `policies/` | Azure Policy definitions in JSON. |
| `.github/workflows/` | CI/CD pipeline definitions. |
| `docs/` | Architecture, decision records, and operational runbooks. |

## Environments

| Environment | Region | Purpose | Approval required |
|---|---|---|---|
| nonprod | UK South | Development and integration testing | No — deploys automatically on merge to `main` |
| prod | UK South + Canada Central | Live customer-facing workloads | Yes — manual trigger plus required reviewer |


## Architecture

See [`docs/architecture.md`](docs/architecture.md).

## Decision records

Architectural decisions, with their reasoning and rejected alternatives, live in [`docs/decisions/`](docs/decisions/).

## Operational procedures

See [`docs/runbooks/`](docs/runbooks/).

## Getting started

See [`docs/runbooks/onboarding.md`](docs/runbooks/onboarding.md).
