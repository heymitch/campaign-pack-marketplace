---
name: post-purchase-sequence
description: "Write a complete 6-email post-purchase onboarding sequence that welcomes customers, ensures value, gathers feedback, and sets up upsells. Say 'Write my onboarding emails', 'Build a post-purchase sequence', or 'Create customer welcome emails'."
user-invocable: false
---

# Post-Purchase Onboarding Sequence

Orchestrates a 6-email post-purchase sequence that turns new buyers into successful users who buy again.

## Flow

1. Read `cnc-config.md` for creator name, product name, niche, voice, onboarding steps, key features, survey link, and upsell product.
2. Ask for anything missing (one prompt, skip what config provides):
   - Product name and what it contains
   - 3 onboarding steps a new buyer should take first
   - The biggest challenge buyers face in week 1
   - One underrated feature most buyers miss
   - Survey link (or "I'll add later")
   - Next product or upsell (or "none yet")
3. Confirm inputs, then generate all 6 emails by invoking each sub-skill in order:
   - **Email 1:** `onboarding-welcome-delivery` -- The Warm Welcome (immediate)
   - **Email 2:** `onboarding-quick-win` -- The Quick Follow-Up (24 hours)
   - **Email 3:** `onboarding-implementation-help` -- The Biggest Challenge (2-4 days)
   - **Email 4:** `onboarding-feature-highlight` -- The Underrated Feature (2-4 days)
   - **Email 5:** `onboarding-feedback-survey` -- The Check-In Survey (2-4 days)
   - **Email 6:** `onboarding-upsell-bridge` -- The Bridge (5-7 days)
4. Present each email draft with a revision checkpoint before moving to the next.
5. Write all final emails to `output/post-purchase-sequence/` as `01-welcome.md` through `06-bridge.md`.
6. Write `output/post-purchase-sequence/_sequence-index.md` with subject lines and send timing.

## Rules

- Goal is VALUE DELIVERY first, selling second. Emails 1-5 ensure the buyer succeeds. Only Email 6 sells.
- Every email includes: subject line, preview text, full body copy, and CTA.
- Common mistakes to avoid: not enough logistics in Email 1, only nudges without value, never asking for feedback.
- Voice and personalization come from cnc-config.md throughout.
- If user says "all at once", generate all 6 without pausing.

## Output

6 complete email drafts in `output/post-purchase-sequence/` plus a sequence index with subject lines and send schedule.

---
*Source: automate-track.md Module 5 -- Post-Purchase Onboarding Sequence*
