---
name: abandoned-cart-sequence
description: "Write a complete 5-email abandoned cart sequence that re-engages warm leads and addresses their specific objections. Say 'Write my abandoned cart emails', 'Build a cart recovery sequence', or 'Follow up with people who didn't buy'."
user-invocable: false
---

# Abandoned Cart Sequence

Orchestrates a 5-email cart recovery sequence for leads who visited your product page 2+ times but didn't purchase, routing each prospect to personalized objection handling.

## Flow

1. Read `cnc-config.md` for creator name, product name, price, voice, and audience.
2. Confirm the user wants to generate all 5 emails. If they only need specific ones, note which to skip.
3. Run each sub-skill in order, passing cnc-config context to each:
   - **cart-followup** — Email #1: The Follow-Up (sent hours after trigger)
   - **cart-objection-survey** — Email #2: Why Didn't You Buy (survey with 3 clickable options)
   - **cart-price-handler** — Email #3: Price Objection Handler (triggered by survey click)
   - **cart-time-handler** — Email #4: Time Objection Handler (triggered by survey click)
   - **cart-readiness-handler** — Email #5: Readiness Objection Handler (triggered by survey click)
4. Write all completed emails to `output/abandoned-cart-sequence/` as individual files: `01-followup.md`, `02-objection-survey.md`, `03-price-handler.md`, `04-time-handler.md`, `05-readiness-handler.md`.
5. Write a `sequence-map.md` summary showing send timing, triggers, and branching logic.

## Rules

- Every email must include: subject line, preview text, full body copy, and CTA.
- Emails #3-#5 are branched — triggered by link clicks in Email #2, not sent to everyone.
- Never offer discounts in any email. Payment plans are the price objection tool.
- Match the creator's voice from cnc-config.md in every email.
- Each email stands alone — a reader should understand context without reading prior emails.

## Output

A complete 5-email abandoned cart sequence with branching logic, ready to load into any email platform. Each file contains subject, preview text, body, and CTA. The sequence-map.md shows automation flow and timing.

*Source: automate-track.md § Module 4*
