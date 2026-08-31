# Task Factory — New SaaS Onboarding

## Input
Create `products/<product_id>/analytics-spec.md` with:
- product name and slug
- domain(s)
- business model
- authentication
- checkout/payment provider
- core user journey
- core business conversion
- retention signal
- paid channels
- privacy constraints
- product-specific events

## Generated task families
1. Architecture/spec review
2. Environment/config
3. Core identity + attribution
4. Product-specific events
5. GA4 mappings
6. PostHog mappings
7. Ad-network mappings (only if permitted)
8. Tests
9. Staging QA
10. Privacy QA
11. Dashboard
12. Production deploy
13. Post-deploy verification

## Rule
Reuse the canonical platform contract. New events must be additive unless an architecture task explicitly changes a core contract.
