# Case study: Sheikhi Jewelry platform

| Field | Value |
|:------|:------|
| Product | Luxury jewelry storefront + VIP club |
| Domain | Ecommerce / gold retail (Dehdasht) |
| Role | Full-stack PHP engineer |
| Stack | PHP MVC · PWA · RTL · gold price surfaces · admin |
| Source | Private (`sheikhi-jewelry`) |
| Public UI | https://askarniroomand.github.io/sheikhi-jewelry-showcase/ |

## Problem

Local gold retail needs a premium mobile-first storefront, transparent pricing communication, collections browsing, and a customer club — with an admin backoffice.

## Goals

- Luxury visual design with RTL excellence
- Product catalog + collections
- Gold price information surfaces
- VIP / customer portal UX
- PWA installability

## Architecture

```text
PWA Storefront  →  PHP MVC  →  MySQL
Admin panel     →     │
                      ├─ Catalog
                      ├─ Pricing feeds/surfaces
                      └─ VIP club
```

## Engineering highlights

1. **Design system for luxury retail** — trust and aspiration in UI.
2. **PWA** — home-screen presence for returning customers.
3. **Price communication UX** — critical in gold markets; accuracy depends on private backend feeds.
4. **Public showcase isolation** — no inventory or customer secrets published.

## Security & privacy

- Private production source
- No real customer PII in demo
- Admin endpoints must be hardened in production (authn/z, CSRF, rate limits)

## Public proof

- https://github.com/askarniroomand/sheikhi-jewelry-showcase

## Next improvements

- Performance budget for image-heavy catalog
- Structured logging for admin actions
- Automated visual regression on key pages
