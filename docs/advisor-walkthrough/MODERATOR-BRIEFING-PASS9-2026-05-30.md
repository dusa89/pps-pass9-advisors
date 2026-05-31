# Prompt for the Moderator — PPS Pass 9 Rescore & Final Polish Deliberation

**Copy everything below the horizontal rule into your chat with the Moderator (Perplexity).**

**Do not paste this file into the PDF.** Advisors use **GitHub MCP** on the private repo—not PDFs or web links—for screenshots.

---

## Your role as Moderator

You are the **Moderator** for **Professional Panic Suite (PPS)**. Shawn (founder, non-technical) will paste this briefing to you. Your job is **not** to implement code. Your job is to:

1. **Connect GitHub MCP** to repo **`dusa89/professional-panic-suite`** and read **`ADVISOR-PASS9-START-HERE.md`** at the repo root, then **`docs/advisor-walkthrough/PASS9-REPORT-FOR-ADVISORS.md`**, and **fetch all 17 JPEGs** listed in START HERE.
2. **Produce a second, paste-ready prompt** for **all advisors** (Kimi 2.6, ChatGPT, Gemini, Grok, design/product/copy reviewers) that **requires GitHub MCP** the same way.
3. Run a structured **Pass 9 rescore** session: every surface graded harshly toward **≥9.5 composite (target 10)**, including **ICP willingness to pay**.
4. Synthesize advisor replies into a **Final Polish Spec** for Cursor—specific surfaces, specific changes, sized S/M/L—so the product survives **award-site / top-human UI** scrutiny, not “AI slop.”

---

## GitHub is the only reliable way for AI advisors to see screenshots

| What failed | Why |
|-------------|-----|
| PDF in chat | AI gets text only—no images |
| Public web report | Inconsistent across platforms / tools |
| **GitHub MCP + repo files** | **Works** — advisors fetch each `.jpg` by path |

**Private repo:** `https://github.com/dusa89/professional-panic-suite`  
Shawn must add each advisor’s GitHub account as a **collaborator** (read access) if they cannot see the repo.

---

## Moderator: what you must do on GitHub (before writing the panel prompt)

1. Enable **GitHub MCP** in Perplexity (or your tool) and authorize access to **`dusa89/professional-panic-suite`**.
2. Read file: **`ADVISOR-PASS9-START-HERE.md`** (repo root).
3. Read file: **`docs/advisor-walkthrough/PASS9-REPORT-FOR-ADVISORS.md`**.
4. **Fetch all 17 files** under `docs/advisor-walkthrough/screenshots-comprehensive/` (see list in START HERE). Use MCP file read / download so your vision model sees each UI.
5. Confirm to yourself: you saw all 17 screenshots—not just Markdown text.

---

## Copy-paste block — put at the TOP of the advisor panel prompt

```text
PPS PASS 9 — GITHUB MCP REQUIRED (read this first)

You cannot grade UI from a PDF in chat. Use GitHub.

REPOSITORY (private): dusa89/professional-panic-suite
https://github.com/dusa89/professional-panic-suite

STEPS — every advisor (ChatGPT, Gemini, Grok, Kimi, etc.):
1. Connect GitHub MCP to the repo above (you need GitHub access — ask Shawn for collaborator invite if blocked).
2. Read: ADVISOR-PASS9-START-HERE.md (repo root)
3. Read: docs/advisor-walkthrough/PASS9-REPORT-FOR-ADVISORS.md
4. FETCH ALL 17 JPEG FILES via GitHub MCP (required for vision):
   docs/advisor-walkthrough/screenshots-comprehensive/01-home-hero.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/02-home-hero-mobile.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/03-scope-demo.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/04-scope-confirm.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/05-scope-paywall.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/06-scope-paywall-mobile.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/07-boundary-form.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/08-boundary-reveal.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/09-boundary-health.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/10-rate-form.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/11-rate-reveal.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/12-rate-check-entrance.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/13-rate-check-entrance-mobile.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/14-rate-check-reveal.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/15-privacy.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/16-terms.jpg
   docs/advisor-walkthrough/screenshots-comprehensive/17-not-found.jpg
5. Reply with this line before grading: "I loaded all 17 screenshots from GitHub."
6. Optional live product: https://professionalpanicsuite.com

Do not score visual quality without loading the JPEGs.
```

---

## Artifacts in the repo

| File | Who |
|------|-----|
| `ADVISOR-PASS9-START-HERE.md` | Everyone — read first |
| `docs/advisor-walkthrough/PASS9-REPORT-FOR-ADVISORS.md` | Everyone — full report |
| `docs/advisor-walkthrough/screenshots-comprehensive/*.jpg` | Everyone — **fetch all 17** |
| `docs/advisor-walkthrough/MODERATOR-BRIEFING-PASS9-2026-05-30.md` | Moderator only |
| `docs/advisor-walkthrough/PPS-Advisor-Comprehensive-Report.pdf` | Humans printing only |

---

## Product (one paragraph)

**Professional Panic Suite** helps freelancers turn client chaos into professional documents: three calculators (scope creep / Camp A change orders, boundary violation annual cost, rate vs. BLS market). Free client-side math; **paywalled** three-tone client emails + five-page PDF. **Locked pricing:** $19/month, $179/year, $7 Panic Pass (72h). Client messages are not stored; calculations run client-side where possible.

---

## Where we are now (factual — May 30, 2026)

### Completed (Passes 1–7)

- **P0 gate:** public sample PDF, stable-total paywall gating, extraction failure UI, tab reset, Clerk fail-open, footer year.
- **Visual re-architecture:** dark shell `#0C0C0E`, cream document surfaces only, Geist + Geist Mono, DM Serif verdicts, amber `#D4850A`, shell grain, laid-paper texture, amber-only errors, legal pages rebuilt.
- **Hero live demo:** Northline Studio pre-fill, once per session, “Use my own message.”
- **Rate-check funnel:** full-bleed entrance, 2.1s carve-in, BLS pre-fill.
- **Vault-settle sound** at reveal completion (gesture-gated, reduced-motion safe).
- **Shareable verdict card** (three export sizes + on-screen preview).
- **Mobile 390px:** documented PASS on major surfaces.

### In progress / blocked by sequencing

- **Pass 9 (NOW):** enterprise rescore + advisor deliberation → Final Polish Spec.
- **Pass 8 (LATER):** live PPS Stripe on Vercel, production checkout branded “Professional Panic Suite,” full pay → webhook → brief → PDF → receipt. **Shawn verified the PPS Stripe business; engineering has not swapped production keys yet** — intentional until Pass 9 is green.

### Not built (council spec — advisors must flag priority)

- **Post-pay “3 voices” envelope reveal** — only Download PDF + shareable card today.
- **Mobile vault-door paywall** — inline ghost PDF paywall, not full-screen dimmed bottom sheet.

### Stripe note for advisors

- **DECYD** and **Professional Panic Suite** are **separate Stripe accounts**. Live site may still show DECYD at checkout until Pass 8. Do not confuse that with UI quality scores.

---

## Shawn’s quality bar (encode in downstream prompt)

- **Not** “nice for a solo founder.” **Yes** “could sit on Awwwards / Godly / best editorial product sites.”
- **Human-crafted UI** vs **AI slop:** generic gradients, interchangeable heroes, timid paywall, template typography, filler copy = fail.
- **Willingness to pay:** target ICP = independent freelancers losing money to scope creep / boundaries / undercharging. If they would not pay $19/mo after this screen, advisors must say **why** and **what one change fixes it**.
- **Rose-colored glasses off:** praise progress briefly; **be harsh** on anything that fails scrutiny.

---

## Pass 9 scoring rubric (Moderator: require this from each advisor)

Score **each surface** (home, scope demo→confirm→paywall, boundary, boundary health, rate, rate-check, legal, sample PDF narrative):

| # | Dimension | Advisor fills __/10 |
|---|-----------|----------------------|
| 1 | First impression & trust | |
| 2 | Clarity | |
| 3 | Emotional payoff (reveals) | |
| 4 | Interaction quality (motion, mobile, sound) | |
| 5 | Deliverable quality (PDF/email credibility) | |
| 6 | Conversion architecture | |
| 7 | **ICP willingness to pay** | |

**Composite** = average or your defined weighting. **Pass bar:** ≥9.5; **founder target:** 10. Surface fails if **any** dimension &lt;9 or WTP &lt;9 on money-path screens.

---

## What your downstream advisor prompt must contain

Generate a **single fenced `text` block** titled: **“PPS Advisor Panel — Pass 9 Rescore & Final Polish (paste to all advisors)”**

### A. Context
- Product, ICP, pricing, privacy.
- Passes 1–7 summary; Pass 8 deferred; Pass 9 is this round.
- **Include the full GitHub MCP block** from this briefing at the top.

### B. Instructions
- Advisors must reply **“I loaded all 17 screenshots from GitHub.”** before grading.
- **Do not** use PDF for visuals in AI chat.
- Optional: https://professionalpanicsuite.com
- Score every surface with the 7-dimension rubric.
- Separate **bugs** vs **wow/polish** vs **missing features** (envelopes, mobile paywall sheet).

### C. Required questions
1. Where does it feel like **AI slop** (be specific: which screenshot #)?
2. Where did you almost feel **wow**?
3. One **reference** (site/brand energy to steal, not copy)?
4. Top **5 changes** to reach **10/10** on home + scope + paywall (money path).
5. Top **3 changes** per secondary surface (boundary, rate, rate-check, legal).
6. What to **remove**?
7. **WTP:** Would you pay? If no, what flips you?
8. **Missing features:** envelopes, paywall sheet — rank vs visual polish.
9. Motion/sound: keep, reduce, or redesign?

### D. Output format per advisor
- Grades table (surfaces × dimensions)
- Lowest dimension per surface + fix
- Must-fix bugs (if any)
- Wow uplift backlog (S/M/L)
- One **direction sentence** (e.g. “Luxury forensic invoice, not Notion template”)

### E. Handoff to Composer
- Moderator synthesizes → **Final Polish Spec** (ordered, surface-specific).
- **No** production Stripe swap until Shawn approves after Pass 9.
- P0 bugs only if advisors unanimously block trust.

### F. Tone
- Direct, plain English, harsh where needed.
- “Looks fine” is not helpful.

---

## Moderator deliverable checklist

When you finish, reply to Shawn with:

1. One-paragraph summary of how you interpreted the brief.
2. **Full downstream advisor prompt** in a copy-paste `text` block (GitHub MCP block at top).
3. Suggested **synthesis template** for combining advisor grades.
4. **Order of operations:** (1) advisors load GitHub screenshots → score, (2) Moderator synthesizes Final Polish Spec, (3) Composer implements, (4) re-score, (5) Pass 8 Stripe when Shawn says go.
5. Short message Shawn can send to advisors: repo link + “invite pending” if they need collaborator access.
6. Confirm you loaded all **17** JPEGs via GitHub MCP yourself.

---

## Shawn’s message to you (Moderator)

We finished a major Visual Wow build (Passes 1–7). I verified the new Stripe business account, but we are **not** switching live payments until advisors say the product is ready to charge—**9.5+ everywhere, preferably 10**, including whether freelancers will actually pay. The Pass 9 packet is on **GitHub** (`dusa89/professional-panic-suite`)—use **GitHub MCP**, read **ADVISOR-PASS9-START-HERE.md**, and **fetch all 17 screenshots**. I need the next round to decide **exactly** what polish gets us to **AAA, human-best-in-world UI**—nothing AI-generated-looking. Then we implement, re-score, and only then turn on live PPS checkout.

---

*End of Moderator briefing — copy from “Your role as Moderator” through this line.*
