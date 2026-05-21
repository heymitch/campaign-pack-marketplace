---
name: welcome-sequence
description: Build your complete 4-email welcome sequence that turns new subscribers into engaged readers and buyers. Say "Build my welcome sequence", "Create my welcome emails", or "Write my welcome sequence".
user-invocable: false
---

# Welcome Sequence Builder

Write a complete 4-email welcome sequence personalized to the user's newsletter, niche, and products.

## What It Does

Orchestrates all 4 welcome emails as a complete set -- value prop, greatest hits, counterintuitive insight, and origin story -- producing copy-paste-ready drafts for any ESP.

## Flow

1. **Read** `cnc-config.md` for newsletter name, niche, audience, products, and voice.
2. **Ask** for anything missing: newsletter name, niche/audience, send day, 1 product or offer (can be "none yet"), and a bonus resource for Email 1.
3. **Confirm** the inputs back to the user before generating.
4. **Generate Email 1** by invoking `welcome-email-value-prop`.
5. **Present** Email 1 draft. Ask: "Ready for the next one, or want to revise this first?"
6. **Generate Email 2** by invoking `welcome-email-greatest-hits`.
7. **Present** Email 2 draft. Same revision checkpoint.
8. **Generate Email 3** by invoking `welcome-email-counterintuitive`.
9. **Present** Email 3 draft. Same revision checkpoint.
10. **Generate Email 4** by invoking `welcome-email-origin-story`.
11. **Present** Email 4 draft. Final revision checkpoint.
12. **Write** all 4 final emails to a single file `welcome-sequence-draft.md` in the user's workspace.

## Rules

- Each email is a separate sub-skill invocation -- do not combine or skip any.
- Always pause between emails so the user can revise before moving on.
- Use the user's actual niche, newsletter name, and voice in every email -- zero generic placeholders in final output.
- If `cnc-config.md` does not exist, ask the minimum inputs directly (name, niche, audience, product) instead of failing.
- Output is the ACTUAL email copy (subject, preview text, body, CTA) -- not a description of what the email should say.
- If user says "all at once", generate all 4 without pausing, then present together.

## Output

A file `welcome-sequence-draft.md` containing 4 complete emails, each with: subject line, preview text, full body copy, and CTA. Ready to paste into ConvertKit, Beehiiv, Substack, or any ESP.

## Source

automate-track.md, Module 1: Your Newsletter Welcome Sequence
