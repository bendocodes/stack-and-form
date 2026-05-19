# Workflow — Website Launch

End-to-end recipe for a new website project. Target: **5–8 business days** for tier 1–2.

Agents involved: Intake → Web → Content → QA → PM → Admin → Marketing.

---

## Stages

### Day 0 — Inquiry
- **Intake Agent**: acknowledge inquiry within 4h (draft, owner sends).
- Discovery doc filled out.
- Quote drafted, owner reviews, owner sends.

### Day 0–1 — Kickoff
- Client says yes, pays 50% deposit.
- **Admin Agent**: log deposit, mark "Deposit received" in pipeline.xlsx.
- **PM Agent**: drafts kickoff confirmation email (owner sends).
- **Web Agent**: opens `clients/[slug]/`, copies discovery doc in.

### Day 1–2 — Wireframe + visual
- **Web Agent**: structural wireframe (plain HTML, no styling).
- **Content Agent**: drafts hero + section copy if client didn't supply.
- Internal review with owner.
- **PM Agent**: drafts "design ready for review" email with the link (owner sends).
- Client has 48h to give feedback.

### Day 3–5 — Build
- **Web Agent**: full build, real copy, forms wired, assets optimised.
- **Content Agent**: SEO basics applied — titles, metas, alt text.
- Daily check-in: anything blocking? PM Agent surfaces it.

### Day 6 — Staging review
- **Web Agent**: deploy to staging URL.
- **QA Agent**: runs the website QA checklist. Any fail → back to Web Agent.
- Owner reviews on phone + laptop.
- **PM Agent**: drafts "staging live" email with the link (owner sends). 48h review window.

### Day 7 — Revisions
- Apply client feedback that's in-scope.
- Anything out-of-scope → log as a change order, quote separately (Intake Agent helps).
- QA Agent re-runs critical items.

### Day 8 — Launch
- Cut DNS to production.
- Verify SSL, forms, analytics, social previews.
- **PM Agent**: drafts launch email (owner sends).
- **Admin Agent**: drafts balance invoice (owner sends).

### Post-launch
- **Admin Agent**: balance invoice followed up day 7 if unpaid.
- **Marketing Agent**: schedule case study post + IG carousel.
- 30 days later: **PM Agent** drafts a check-in note (any tweaks, review request).

---

## Definition of done

- Site live on production domain
- Lighthouse scores meet bar (P≥90, A≥95, BP≥95, SEO≥95)
- Forms tested, owner receives test submission
- Deploy credentials handed off to client in writing
- Both invoices paid in full
- Files archived in `clients/[slug]/` with `post-launch.md`

---

## Common change orders (price up front, don't absorb)

- Extra page: tier-1 = $250, tier-2 = $400, tier-3 = quoted
- Logo design from scratch: $300+
- Custom illustration: $150+ per asset
- Multi-language: 50% per additional language
- Ongoing maintenance retainer: separate scope, not part of launch
