# VYTAL MSO

Proposed non-clinical management organization, administrative service boundaries and operating contracts.

**Umbrella:** [VYTAL Enterprise](https://github.com/ChaunDon5000/VYTALEnterprise)
**Stage:** Counsel review required
**Brand platform:** Change Your State.

## Immediate priority

Document non-clinical support while preserving clinician control over diagnosis, treatment, prescriptions, protocols, records and supervision.

## Start here

| Need | File |
| --- | --- |
| Repository scope | [docs/SCOPE.md](docs/SCOPE.md) |
| Implementation roadmap | [docs/ROADMAP.md](docs/ROADMAP.md) |
| Cross-repository contract | [docs/INTEGRATION_CONTRACT.md](docs/INTEGRATION_CONTRACT.md) |
| Decisions and conflicts | [docs/DECISIONS.md](docs/DECISIONS.md) |
| Media status | [assets/README.md](assets/README.md) |
| MSO control boundary | [docs/MSO_CONTROL_BOUNDARY.md](docs/MSO_CONTROL_BOUNDARY.md) |

## Full-stack structure

```text
apps/       Deployable applications or surfaces
packages/   Reusable domain packages
schemas/    Public-safe contracts and validation schemas
docs/       Scope, decisions, roadmaps and implementation notes
assets/     Approved or explicitly provisional media only
scripts/    Repository verification and automation
tests/      Contract, integration and quality tests
```

## Related repositories

- [VYTALEnterprise](https://github.com/ChaunDon5000/VYTALEnterprise)
- [VYTALPLLC](https://github.com/ChaunDon5000/VYTALPLLC)
- [VYTALHouse](https://github.com/ChaunDon5000/VYTALHouse)
- [FCGHoldings](https://github.com/ChaunDon5000/FCGHoldings)

## Public-repository guardrails

- Official spelling is **VYTAL**.
- Never commit secrets, credentials, PHI, PII, PFS/POF, bank statements,
  restricted contracts, clinical records or confidential formulas.
- Separate facts, assumptions, proposals and recommendations.
- Use Concept, R&D, Pre-development, Draft, Review, Approved, Issued,
  Superseded or Archive as explicit stage labels.
- Do not publish medical, product, regulatory, legal, financing or opening
  claims without the designated approval and source.
