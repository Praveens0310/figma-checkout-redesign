# Design Decisions — Checkout Redesign

## What this is

A polished, mobile-first redesign of the Digital Marketplace checkout, rebuilt from the 6 grayscale HTML wireframes in [`digital-marketplace-product-kit/wireframes/`](https://praveens0310.github.io/digital-marketplace-product-kit/wireframes/). The wireframes proved the flow; this redesign proves the visual system: colour, type, spacing, components, and states — ready to be rebuilt as native Figma frames (see `FIGMA-BUILD.md`).

The 5 screens: **1 Product → 2 Cart → 3 Details → 4 Payment → 5 Confirmation**.

## Layout

- **One column, one job per screen.** Each screen answers a single question (what am I buying? / what do I pay? / where does it go? / how do I pay? / did it work?). Nothing else competes for attention.
- **Sticky hierarchy:** app bar (56px) → title → content cards → primary CTA → reassurance note. The CTA is always the last full-width element before the note, so the thumb never hunts for it.
- **Cards, not lists.** Order summaries, product rows, and info blocks sit in white 12px-radius cards on a `#F6F7F9` background. The card edge is the grouping cue — no extra dividers inside a card except the total row.
- **The total is repeated on screens 2, 3, and 4.** The buyer never has to go back to check the price — the #1 abandonment driver in Baymard's 2026 checkout survey is unexpected extra costs (40%), so the price, discount, and ₹0 fees are shown up front and never change.

## Typography

- **Inter throughout**, one family, weight doing the work: Bold for prices and titles, Semibold for buttons and card headings, Regular for everything else. No second display face — a checkout is not the place for typographic theatre.
- **Scale is deliberately tight** (13 → 24px). On a 390px screen, a 24px price reads as "the number that matters" without pushing the CTA below the fold.
- **Secondary text is `#6B7280` at 13–14px** — large enough to pass AA contrast (4.8:1) and small enough to stay visually subordinate to prices and buttons.

## Colour theory

- **One blue for action.** `#1E40AF` is used for every primary button, link, and the current step. After one screen the buyer has learned: blue = the thing to tap.
- **Green means done/safe.** `#047857` marks completed steps, success, trust checkmarks, and the offer chip. It never appears on a button, so it never competes with blue.
- **Red means only error.** `#DC2626` appears exactly once per error state (border + fill + message). Because red is never used decoratively, an error is unmissable.
- **Warm neutrals, not pure greys.** `#F6F7F9` background and `#111827` ink keep the marketplace feeling human and match the warm, hand-made direction of my portfolio site, rather than a cold corporate grey.

## Composition

- **Price is the loudest element on screens 1–4** (24px bold, first thing under the title). Everything else — seller, reviews, included items — is smaller and quieter.
- **Trust is placed next to the risk, not in a footer.** Trust badges sit directly under the price on the product screen and directly under the Pay button on the payment screen, where doubt actually happens.
- **The stepper earns its space** on screens 3–4 only (where the buyer is mid-flow and needs orientation). Screens 1–2 don't need it — the buyer hasn't committed yet.
- **Guest checkout is primary, sign-in is secondary.** Forcing account creation is the second-biggest abandonment driver (18% in Baymard 2026); the visual hierarchy says so without a word of copy.

## Error states (designed, not improvised)

- **Screen 3 (Details):** an invalid email shows the field with a red border and `#FEF2F2` fill plus the inline message "Enter a valid email — your download link goes here." The message explains the *consequence*, not just the rule. Progress is blocked inline — no page reload, no lost input.
- **Screen 4 (Payment):** a failed payment keeps the buyer on the same screen with the reason in plain words ("Payment failed — no money was taken. Try another method.") and the order intact. The Pay button never becomes a dead end.
- **Error copy rule:** every error message says what happened, what it means, and what to do next.

## Mobile-first choices

- 390px frames; nothing is designed desktop-first and shrunk. Touch targets are 48–56px; the smallest tap target on any screen is the "Remove" text link.
- Thumb-reach: primary CTAs sit in the lower half of each screen; destructive/secondary actions (Remove, Back) sit higher and are visually quieter.
- No hover states anywhere — every interactive element communicates state through fill, border, and label, which works identically for touch and mouse.

## What I would test with users next

1. **Does the offer chip get noticed?** 5-second test on screen 1: can a first-time buyer state the final price and the discount?
2. **UPI vs Card default.** The redesign puts UPI first (the default way India pays online), but card-first buyers may hesitate — test method selection order with 5 buyers.
3. **Error recovery.** Give buyers a deliberately invalid email and a failing payment, and time how long recovery takes vs. the wireframe version.
4. **Confirmation clarity.** Can buyers find the download link and the license key within 5 seconds of landing on screen 5?
5. **Stepper: help or noise?** A/B the stepper on screen 3 — does it reduce drop-off, or do buyers ignore it?
