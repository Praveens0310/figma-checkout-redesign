# Figma Build — Browser Task Instructions

> **Status: NOT DONE YET.** This file is the exact brief for the browser step that finishes this project. A generic subagent cannot open Figma, sign in, or draw frames — that needs a live browser. Run the task below, then update this repo's README with the Figma file link.

## Goal

Recreate the 5 reference screens in `screens/` (with PNGs in `screenshots/`) as native Figma frames, using the tokens in `design-system.md`, and publish a public view link.

## Account (free tier only)

1. Go to https://www.figma.com and sign up for a **free Starter account**.
2. Sign in with Google using **praveensaxena.work@gmail.com** (his work Gmail — the account his other sign-ins use). Do NOT create a paid plan, do NOT enter card details, do NOT pay for anything.
3. If Figma asks for a team name, use `Praveen Saxena` (personal, not a company).

## The file

1. Create a new Figma design file named **"Digital Marketplace — Checkout Redesign"**.
2. Set up the design system first, exactly as specified in `design-system.md`:
   - **Local Styles → Colour:** create styles for every token (`brand/600 #1E40AF`, `brand/700 #1E3A8A`, `brand/50 #EFF6FF`, `success/600 #047857`, `success/50 #ECFDF5`, `danger/600 #DC2626`, `danger/50 #FEF2F2`, `ink/900 #111827`, `ink/500 #6B7280`, `ink/400 #9CA3AF`, `line #E5E7EB`, `surface #FFFFFF`, `bg #F6F7F9`, `star #D97706`).
   - **Local Styles → Text:** create text styles for Display 24/30 Bold, Title 20/28 Bold, Heading 17/24 Semibold, Body 15/22 Regular, Small 14/20 Regular, Caption 13/18 Regular, Button 16/24 Semibold. Font: **Inter** (free on Google Fonts; Figma ships it).
   - **Components:** build each component from `design-system.md` with variants where stated — Button/Primary, Button/Secondary, Input (default / focus / error), Payment radio card (selected / unselected), Stepper (done / current / upcoming), Order summary card, Offer chip, Success hero. Use Auto Layout throughout; use the components (instances) on every screen, not one-off rectangles.
3. Build **5 frames, each 390 × 844**, named exactly:
   - `01 — Product`
   - `02 — Cart`
   - `03 — Details`
   - `04 — Payment`
   - `05 — Confirmation`
   Copy the layout, copy, and states from `screens/screen-N-*.html` and `screenshots/screen-N-*.png` pixel-for-pixel in structure: same prices (₹1,199 / ₹1,499 struck / −₹300 / ₹0 fees), same copy, same stepper states, same error state on screen 3 (invalid email `praveen@gmail` with the red field + message), same selected UPI card + UPI ID field on screen 4, same success hero on screen 5.
4. **Error-state variant:** on screen 3, the invalid-email state is part of the design — keep it visible on the frame (it is the designed state, not a mistake). Optionally add a second small frame `03b — Details (error)` if the builder prefers the clean state on the main frame; either is fine, but one frame MUST show the error state.
5. Check: every text layer uses a text style (no unstyled text), every colour uses a colour style, all 5 frames use the components. Run a quick contrast sanity check on the CTA and the secondary text (they pass AA per `design-system.md`).

## Publish

1. Click **Share → Copy link** with link access set to **"Anyone with the link can view"**.
2. Paste the link into `README.md` (replace the placeholder) and into the resume update step below.
3. Export PNGs of the 5 frames from Figma at 2x and replace `screenshots/` if they differ from the reference renders (keep the reference renders in `screenshots/reference/` if replaced).

## After the Figma link exists — resume update (small, exact)

1. In `Praveen_Saxena_Resume_UI_UX_Intern.docx` / `.pdf` (in `~/workspace/goals/fresher-job-applications-all-shortlisted-roles/files/master-resumes/tailored/`), change the first project title to **"Checkout UX Redesign — Figma"** and hyperlink it to the Figma file link; add the bullet: "Recreated the 5-screen checkout as native Figma frames with a documented design system — colour/text styles, components with variants, and Auto Layout (free tier)".
2. In Skills, add **Figma** to the Design line.
3. Re-convert to PDF, verify exactly 1 page, and re-run the strict ATS check — the Figma requirement flips from Miss to Met and the score becomes **6/6 = 100%**.
