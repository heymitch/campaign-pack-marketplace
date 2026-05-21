---
name: fomo-sequence
description: Plans and writes a complete hard-sell FOMO email sequence for a product launch or promotion period.
user-invocable: false
---

# FOMO Sequence Planner

Writes a 7-10 email hard-sell sequence over 10-14 days that drives subscribers to either buy or unsubscribe.

## Flow

1. **Read** `cnc-config.md` for product name, price, key benefits, testimonials, bonuses, refund policy, voice, and newsletter name.
2. **Ask** the user:
   - Product name and price
   - Launch or promo dates (start and end)
   - Urgency element (cart close date, price increase, bonus expiring, enrollment cap)
   - Discount or special offer (if any)
   - Number of testimonials available (need at least 3)
3. **Generate** the full sequence. Each email gets a role in the arc:
   - **Email 1 (Day 1)**: Announcement — what's available, full value stack, CTA
   - **Email 2 (Day 2)**: Deep value — break down what's inside, module by module
   - **Email 3 (Day 4)**: Social proof roundup — 3-5 short testimonials
   - **Email 4 (Day 5)**: Case study — one detailed before/after transformation story
   - **Email 5 (Day 7)**: Objection handling — address top 3 reasons people don't buy
   - **Email 6 (Day 9)**: FAQ — answer the 5 most common questions
   - **Email 7 (Day 11)**: 72 hours left — urgency ramp begins
   - **Email 8 (Day 12)**: 48 hours left — "if not now, when?"
   - **Email 9 (Day 13)**: 24 hours left — final testimonial + last bonus reminder
   - **Email 10 (Day 14)**: LAST CALL — "[URGENT] Closing tonight" — final CTA
4. **Write** each email with: subject line, preview text, full body, PS section, and CTA button text.
5. **Save** all emails to `output/fomo-sequence/email-{01-10}-{slug}.md`.
6. **Write** `output/fomo-sequence/_sequence-index.md` with all subject lines, send dates, and the send schedule.

## Rules

- Never soften the urgency. This is a hard sell. Subscribers buy or unsubscribe — and unsubscribers were never going to buy.
- Subject lines for the last 4 emails MUST include urgency markers: [URGENT], [LAST CHANCE], [CLOSING TONIGHT], time remaining.
- Every email has exactly one CTA. Not two. One link, one action.
- If the user has fewer than 3 testimonials, write placeholder brackets and flag them in bold.
- Voice matches cnc-config.md but energy escalates across the sequence — email 1 is confident, email 10 is urgent.
- Never fabricate scarcity. The deadline must be real.
- PS section in every email reinforces a different benefit or handles a different objection.

## Output

- 7-10 complete email drafts in `output/fomo-sequence/`
- 1 sequence index file with subject lines, send dates, and scheduling notes

Source: profit-track.md § Module 4
