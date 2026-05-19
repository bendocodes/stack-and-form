# Workflow — 3D Print Order

End-to-end recipe for a single print order. Target: **3–7 business days**.

Agents involved: Intake → Print → QA → PM → Admin → Marketing.

---

## Stages

### Day 0 — Inquiry
- **Intake Agent**: acknowledge inquiry within 4h (draft, owner sends).
- Confirm: file source (STL provided or design needed), quantity, color, finish, deadline, shipping address.
- Quote drafted via `Stack&form OS/pricing-calculator.xlsx`.
- Owner reviews, owner sends.

### Day 0–1 — Kickoff
- Client pays 50% deposit (or 100% for orders under $100).
- **Admin Agent**: log deposit, mark "Deposit received" in pipeline.xlsx → Orders sheet.
- **PM Agent**: drafts kickoff email with print start estimate (owner sends).
- **Print Agent**: opens `orders/[order-id]/`, drops source files in.

### Day 1 — File prep + slice
- **Print Agent**: inspect/repair mesh, orient, assign colors (AMS), slice in Bambu Studio.
- Estimated time + filament verified against quote (within 10% = ok, outside = re-quote).
- If design needed, design first → preview to client for approval → then slice.

### Day 2–4 — Print
- First layer check after 5 min.
- Log start time, filament used, any pauses, in `print-log.md`.
- Multi-day jobs: pause between major jobs, don't run unattended past 8h.

### Day 4–5 — Post-process
- **Owner** removes supports, sands/finishes as scoped. (Physical work — Claude doesn't do this.)
- Quality eyeball before QA: visible surfaces clean, no scarring.

### Day 5–6 — QA + pack
- **QA Agent**: runs the print QA checklist. Any fail → Print Agent reworks or reprints.
- Photograph in 3+ angles, neutral background, for portfolio.
- Pack: bubble-wrap, rigid box, taped all seams, thank-you card + care card.

### Day 6–7 — Ship
- Canada Post Expedited default (UPS for oversized/fragile).
- Tracking number captured → **Admin Agent** drafts shipping notice (owner sends, owner attaches balance invoice if applicable).
- Pipeline.xlsx → status "Shipped".

### Post-delivery
- 3 days after expected delivery: **PM Agent** drafts a "did it arrive ok?" check-in (owner sends).
- 7 days: **Marketing Agent** drafts review request (owner sends — owner chooses whether to actually send).
- Photos go into the marketing backlog.

---

## Definition of done

- Part(s) printed to spec, passing QA
- Packed, shipped, tracking confirmed
- Both invoices paid (if split)
- Photos + print log archived in `orders/[order-id]/`
- Pipeline row closed

---

## Failures + how to handle

- **Print fails mid-run** → restart, eat the filament cost (don't bill client), update timeline.
- **Wrong color shipped** → owner approves: free replacement + return label, or refund partial.
- **Client unhappy with finish** → review against scope. In-scope rework free. Out-of-scope = change order.
- **Lost in transit** → file Canada Post claim, send a replacement once confirmed lost (don't wait for claim payout — reputation > paperwork).
