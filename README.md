# Checkout Redesign — Digital Marketplace (Mobile-first)

A mobile-first redesign of the Digital Marketplace checkout flow, rebuilt from the 6 grayscale HTML wireframes in [`digital-marketplace-product-kit/wireframes/`](https://praveens0310.github.io/digital-marketplace-product-kit/wireframes/).

**Figma file:** *(pending — see `FIGMA-BUILD.md` for the exact browser steps to build it; the link goes here once it exists)*

## What this repo contains

| File | What it is |
|---|---|
| `screens/` | 5 polished mobile-first screens (390 × 844) as self-contained HTML — the exact reference for the Figma build |
| `screenshots/` | PNG renders of the 5 screens (780 × 1688, 2x) |
| `design-system.md` | Colour tokens, type scale, spacing, radius, components, and contrast ratios |
| `design-decisions.md` | Layout, typography, colour theory, composition, mobile-first choices, error states, and what to test next |
| `FIGMA-BUILD.md` | Step-by-step instructions to recreate these screens as native Figma frames (free tier) |

## The 5 screens

1. **Product** — hero preview, price ₹1,199 (₹1,499 struck, 20% launch offer), what's included, trust badges, Buy Now / Add to Cart.
2. **Cart** — item review, order summary (price, discount, ₹0 fees, final total), guest checkout primary.
3. **Details** — guest checkout, 2 fields only, inline email error state, order total repeated, stepper (step 3 of 5).
4. **Payment** — UPI first (selected, with UPI ID field), Card, NetBanking; total repeated; trust signals under the Pay button.
5. **Confirmation** — success hero, order #DM-2026-0142, Download Now, receipt/license/support info, optional account creation.

## Design approach (honest summary)

- **Figma (free tier) is the tool this redesign is built for.** The design system, the 5 screens, and the component specs in this repo are the complete build plan for the native Figma file — the file itself is created by following `FIGMA-BUILD.md` (that step needs a signed-in browser session, so it is the one part that could not be done from here). The HTML screens + screenshots are reference mockups of my own design work, built to the exact spec the Figma frames will follow — they are not screenshots of someone else's UI, and no Figma use is claimed until the file exists and is linked above.
- Every decision is grounded in the wireframes' research base (Baymard checkout benchmarks): full price up front, guest checkout as primary, 2-field details form, trust signals at the point of doubt, inline error states that explain the consequence.
- Colour: one blue for action (`#1E40AF`), green only for success/done, red only for errors. Contrast passes AA throughout (see `design-system.md`).

## Source wireframes

- Live: https://praveens0310.github.io/digital-marketplace-product-kit/wireframes/
- Repo: https://github.com/Praveens0310/digital-marketplace-product-kit
