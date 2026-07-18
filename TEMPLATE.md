# Case study: {{PRODUCT_NAME}}

> Public engineering narrative for a **private** codebase.  
> No secrets · no client-confidential data · no paste of proprietary source.

## Summary

| Field | Value |
|:------|:------|
| Product | {{PRODUCT_NAME}} |
| Domain | {{DOMAIN}} |
| Role | Sole full-stack engineer / lead implementer |
| Timeline | {{START}} → {{END}} |
| Status | Production |
| Public demo | {{DEMO_URL}} |
| Source | Private repository |

## Problem

{{What pain existed before the system?}}

## Goals

- {{Goal 1}}
- {{Goal 2}}
- {{Goal 3}}

## Constraints

- Offline / poor connectivity? RTL? regulatory?
- Budget / hosting limits
- Timeline

## Architecture

```text
[UI] → [API/Desktop core] → [DB]
         ↓
      [Auth / jobs / reports]
```

### Key modules

| Module | Responsibility |
|:-------|:---------------|
| Auth | Roles, sessions/JWT |
| Core domain | {{entities}} |
| Reporting | PDF/Excel |
| Ops | Backup, logs |

## Tech stack

{{list}}

## Engineering highlights

1. **Decision:** … **Why:** … **Trade-off:** …
2. **Decision:** … **Why:** … **Trade-off:** …
3. **Decision:** … **Why:** … **Trade-off:** …

## Security & privacy

- Auth model
- Secret handling
- Audit / backups
- What was intentionally NOT put on GitHub

## Outcomes (use real numbers when allowed)

| Metric | Before | After |
|:-------|:------:|:-----:|
| Manual process time | | |
| Error rate | | |
| Users / staff | | |
| Entities managed | | |

## What I would improve next

- Tests
- Observability
- Modular boundaries
- Performance hotspots

## Screenshots

Link to public showcase only.

## Contact

For a private walkthrough: https://t.me/MRROBOT_DT
