# Professional Panic Suite — Pass 9 report for advisors (GitHub)

Generated May 30, 2026 at 5:32 PM · Captured from https://professionalpanicsuite.com · $19/month · $179/year · $7 Panic Pass (72 hours)

> **Advisors:** Use **GitHub MCP** on repo `dusa89/professional-panic-suite`. Read `ADVISOR-PASS9-START-HERE.md` at repo root first, then **fetch all 17 JPEGs** under `docs/advisor-walkthrough/screenshots-comprehensive/`.

## Executive summary

This report documents the Visual Wow build (Passes 1–7 complete), current production state, known gaps, and the Pass 9 advisor mandate. The product moved from a cream-on-forest prototype to a dark consulting-room shell (#0C0C0E) with cream document surfaces, Geist typography, DM Serif verdict numerals, locked amber (#D4850A), vault-settle audio, a shareable verdict card, and a full-bleed rate-check funnel. Functionality for three calculators, Camp A scope flow, paywall, and document pipeline is largely in place. The founder’s bar is not “nice SaaS”—it is award-site / human-crafted UI that survives harsh scrutiny and earns willingness-to-pay from freelance ICP. Live Stripe on the PPS account is intentionally deferred until Pass 9 scores ≥9.5 (target 10), including purchase intent.

## Target buyer

- **Who:** Independent freelancers and contractors losing money to scope creep, boundary violations, and undercharging.
- **Job:** Turn client chaos into professional client-ready email tones + five-page change-order PDF fast.
- **Constraints:** Client messages not stored; calculations client-side where possible; locked pricing; eight API routes only; Apple-easy copy.
- **Anti-goal:** Anything that reads as AI slop—generic gradients, interchangeable SaaS hero, filler copy, timid paywall, template typography.
- **North star:** Survive Awwwards / Godly / best-in-class editorial product scrutiny—as if a top human team built it, not a model default.

## Build passes

### Pass 1 — P0 code gate (Complete)

**Before:** Sample PDF could 404 behind auth; paywall could appear at $0 while extraction ran; extraction failures were silent; tab switches left users stranded in confirm phase; Clerk loading could block calculators; footer year drift risk.

**After:** /sample.pdf public; paywall gated on stable positive total after extraction; amber editable-card fallback when AI finds no items; tab change resets phase; Clerk fail-open timeout; footer year dynamic.

### Pass 2 — Dark shell & design system (Complete)

**Before:** Cream paper (#F8F6F2) on dark green room; Inter body; old tan amber; legal drop-caps; generic SaaS density.

**After:** Shell #0C0C0E / raised #111114; forest #1A3A2A; amber #D4850A; Geist + Geist Mono; DM Serif only on verdicts; shell grain + document laid-paper texture; amber-only errors; legal pages rebuilt (forest band + cream inset).

### Pass 3 — Hero live demo (Complete)

**Before:** Empty scope form; no guided first run.

**After:** Northline Studio example pre-fills once per session; “try it now” banner; “Use my own message”; drives 3-act flow to paywall.

### Pass 4 — Rate-check entrance (Complete)

**Before:** Standard calculator layout inside suite chrome.

**After:** /rate-check full-bleed: one question, bare field, baseline stretch, 2.1s carve-in; BLS medians pre-filled with zero loading flash.

### Pass 5 — Vault-settle sound (Complete)

**Before:** Silent reveals.

**After:** Sub-200ms procedural tone at carve completion; gesture-gated; 30% cap; reduced-motion off; footer Sound on/off toggle.

### Pass 6 — Shareable verdict card (Complete)

**Before:** No post-pay share artifact.

**After:** Canvas card at 1200×628, 1080×1350, 1080×1920; on-screen preview 800ms + 300ms fade; native share + downloads.

### Pass 7 — Mobile 390px verification (Complete)

**Before:** Unverified mobile.

**After:** Documented PASS on all major surfaces; logged paywall inline-vs-sheet gap; 404 middleware fixed in Pass 8 prep.

### Pass 8 — Live money path (Blocked (founder sequencing))

**Before:** DECYD-branded Stripe; mixed env bugs.

**After:** Separate PPS Stripe account created; test checkout proven; production checkout API fixed; webhook receipt isolated from access grant. **Deferred:** Vercel live PPS keys + founder real-charge proof until after Pass 9.

### Pass 9 — Enterprise rescore (current) (In progress — this report)

**Before:** No formal composite scores.

**After:** Advisors score every surface ≥9.5 (target 10) on six quality dimensions + ICP willingness-to-pay; lowest dimension drives fix list before final polish.


## Pass 9 scoring rubric (fill in __/10 per surface)

1. **First impression & trust** — In 3 seconds, does this feel legitimate, premium, and human-made—not template SaaS?
2. **Clarity** — Can a busy freelancer understand what this is and what they get without a glossary?
3. **Emotional payoff** — Do reveal moments (change-order total, boundary score, rate gap) feel worth sharing?
4. **Interaction quality** — Motion, loading honesty, mobile thumb zone, sound, errors—coherent and restrained?
5. **Deliverable quality** — Would they send the sample PDF / emails to a real client?
6. **Conversion architecture** — Demo → value → paywall timing honest? Pricing visible and credible?
7. **ICP willingness to pay (7th lens)** — After this screen, would an independent contractor pay $19/mo, $179/yr, or $7 panic pass? If not, what one change flips them to yes?

## Known gaps

- **Marquee spec:** Post-pay “3 voices” envelope reveal not built—only Download PDF + shareable card.
- **Mobile wow:** Paywall is inline over ghost PDF, not full-screen vault bottom sheet with page dim/blur.
- **Stripe:** Production checkout still DECYD-branded until PPS live keys ship after Pass 9.
- **Polish:** Vault tone is procedural v1—not designer-auditioned.
- **a11y:** No skip-to-main link; count-up live regions could be quieter for screen readers.
- **Proof:** No full production chain: pay → brief → PDF → receipt email with founder real card (intentionally deferred).

## Screenshot gallery (17 images)

## Screenshot 1 — Home — hero & calculator tabs

Dark shell, locked headline, $19/month, Get Your Brief, See the sample, three tabs.

![Home — hero & calculator tabs](screenshots-comprehensive/01-home-hero.jpg)

## Screenshot 2 — Home — hero & calculator tabs (390px)

Dark shell, locked headline, $19/month, Get Your Brief, See the sample, three tabs.

![Home — hero & calculator tabs (390px)](screenshots-comprehensive/02-home-hero-mobile.jpg)

## Screenshot 3 — Scope — Northline live demo pre-fill

“Real example” banner; verbatim client message; hourly rate visible.

![Scope — Northline live demo pre-fill](screenshots-comprehensive/03-scope-demo.jpg)

## Screenshot 4 — Scope — confirmation & running total

Editable line items; change-order total; Show the document → paywall.

![Scope — confirmation & running total](screenshots-comprehensive/04-scope-confirm.jpg)

## Screenshot 5 — Paywall — unlock brief & PDF

$19 / $179 / $7; forest card; ghost PDF preview.

![Paywall — unlock brief & PDF](screenshots-comprehensive/05-scope-paywall.jpg)

## Screenshot 6 — Paywall — unlock brief & PDF (390px)

$19 / $179 / $7; forest card; ghost PDF preview.

![Paywall — unlock brief & PDF (390px)](screenshots-comprehensive/06-scope-paywall-mobile.jpg)

## Screenshot 7 — Boundary — crossing lines form

Annual cost calculator fields.

![Boundary — crossing lines form](screenshots-comprehensive/07-boundary-form.jpg)

## Screenshot 8 — Boundary — annual cost reveal

Carve-in totals; tone row; paywall path.

![Boundary — annual cost reveal](screenshots-comprehensive/08-boundary-reveal.jpg)

## Screenshot 9 — Boundary Health Audit — score

Gauge + plain-language verdict; re-take.

![Boundary Health Audit — score](screenshots-comprehensive/09-boundary-health.jpg)

## Screenshot 10 — Rate — BLS comparison form

Role, market, experience; pattern matches area.

![Rate — BLS comparison form](screenshots-comprehensive/10-rate-form.jpg)

## Screenshot 11 — Rate — annual undercharge reveal

Amber serif total; red-flag cards; blurred email until pay.

![Rate — annual undercharge reveal](screenshots-comprehensive/11-rate-reveal.jpg)

## Screenshot 12 — /rate-check — full-bleed entrance

Single question; bare field; acquisition funnel.

![/rate-check — full-bleed entrance](screenshots-comprehensive/12-rate-check-entrance.jpg)

## Screenshot 13 — /rate-check — full-bleed entrance (390px)

Single question; bare field; acquisition funnel.

![/rate-check — full-bleed entrance (390px)](screenshots-comprehensive/13-rate-check-entrance-mobile.jpg)

## Screenshot 14 — /rate-check — verdict reveal

Baseline stretch + 2.1s count-up; live recalc controls.

![/rate-check — verdict reveal](screenshots-comprehensive/14-rate-check-reveal.jpg)

## Screenshot 15 — Privacy policy

Forest header + cream document inset.

![Privacy policy](screenshots-comprehensive/15-privacy.jpg)

## Screenshot 16 — Terms of service

Matching legal layout.

![Terms of service](screenshots-comprehensive/16-terms.jpg)

## Screenshot 17 — 404 — page not found

Custom not-found (public-first middleware).

![404 — page not found](screenshots-comprehensive/17-not-found.jpg)


## Live product (optional click-through)

https://professionalpanicsuite.com · Sample PDF: https://professionalpanicsuite.com/sample.pdf
