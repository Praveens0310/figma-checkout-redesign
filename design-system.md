# Design System — Digital Marketplace Checkout Redesign

Mobile-first checkout for a digital-goods marketplace (selling code templates, e.g. "SaaS Starter Template", ₹1,199). Redesigned from the 6 grayscale HTML wireframes in [`digital-marketplace-product-kit/wireframes/`](https://praveens0310.github.io/digital-marketplace-product-kit/wireframes/).

Frame size: **390 × 844** (iPhone 14 width). All 5 screens are in `screens/` as HTML reference mockups with matching PNGs in `screenshots/`.

## Colour tokens

| Token | Hex | Used for |
|---|---|---|
| `brand/600` | `#1E40AF` | Primary buttons, links, current step |
| `brand/700` | `#1E3A8A` | Primary button pressed state |
| `brand/50` | `#EFF6FF` | Selected payment-method background |
| `success/600` | `#047857` | Success states, completed steps, offer text |
| `success/50` | `#ECFDF5` | Offer-chip background, success tint |
| `danger/600` | `#DC2626` | Error text and error field borders |
| `danger/50` | `#FEF2F2` | Error field background |
| `ink/900` | `#111827` | Primary text, headings |
| `ink/500` | `#6B7280` | Secondary text, captions |
| `ink/400` | `#9CA3AF` | Placeholder text, disabled text |
| `line` | `#E5E7EB` | Borders, dividers |
| `surface` | `#FFFFFF` | Cards, inputs, app bar |
| `bg` | `#F6F7F9` | Screen background |
| `star` | `#D97706` | Rating stars |

**Why this palette:** one brand blue for every action so the eye always knows what is tappable; green is reserved for success/completed/offer so it never competes with the CTA; red appears only for errors so an error can never be missed. Warm neutrals keep the marketplace feeling human rather than corporate.

## Typography (Inter; fallback system sans)

| Style | Size / Line-height / Weight | Used for |
|---|---|---|
| Display | 24 / 30 / Bold | Price, hero numbers |
| Title | 20 / 28 / Bold | Screen titles ("Payment", "Order confirmed") |
| Heading | 17 / 24 / Semibold | App bar title, card headings |
| Body | 15 / 22 / Regular | Main content, field values |
| Small | 14 / 20 / Regular | Explanations, meta rows |
| Caption | 13 / 18 / Regular | Secondary text, notes, labels |
| Button | 16 / 24 / Semibold | All buttons |
| Step label | 11 / 14 / Regular (Semibold when current) | Stepper labels |

## Spacing, radius, touch targets

- Base unit **4px**: 4 / 8 / 12 / 16 / 24 / 32.
- Screen side padding: **16px**. Card padding: **14–16px**.
- Radius: cards **12px**, buttons **10px**, inputs **8px**, chips **999px** (pill).
- Touch targets: primary button **52px** high, inputs **48px**, payment rows **56px** (all ≥ 48px minimum).

## Components

- **Button/Primary** — `brand/600`, white text, 52px, radius 10. One per screen; the label always repeats the amount (`Pay ₹1,199 Securely`).
- **Button/Secondary** — white, 1.5px `ink/900` border, 50px. Never competes with primary (guest checkout is primary, sign-in is secondary).
- **Input** — 48px, 1.5px `line` border, radius 8, label 13px semibold above. Focus: `brand/600` border + 3px `brand/600` 15% ring. Error: `danger/600` border, `danger/50` fill, 13px `danger/600` message directly below.
- **Payment radio card** — 56px row, 1.5px `line` border, radius 12. Selected: 2px `brand/600` border, `brand/50` fill, filled radio. Only the selected method's fields are shown.
- **Stepper** — 24px circles, 11px labels. Done = `success/600` fill with ✓; current = `brand/600` fill with ring; upcoming = white with `line` border. Connector line turns `success/600` behind completed steps.
- **Order summary card** — rows 14px space-between; discount row in `success/600`; total row 15–16px bold above a divider; the line "This is the final amount. Nothing is added later." always present.
- **Offer chip** — `success/50` fill, `success/600` text, 12px semibold, pill.
- **Success hero** — 64px `success/600` circle with white ✓, title 20 bold, order line 14 `ink/500`.

## Accessibility contrast (on white)

- `ink/900` on white ≈ **16:1** (AAA)
- `ink/500` on white ≈ **4.8:1** (AA)
- White on `brand/600` ≈ **8.7:1** (AAA)
- White on `success/600` ≈ **5.5:1** (AA)
- `danger/600` on white ≈ **5.0:1** (AA)

Error messages are never colour-only: they pair the red text with a plain-language message and an icon-free layout change (field fill + border).
