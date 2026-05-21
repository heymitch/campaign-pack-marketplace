# Quick-Start Campaign Pack — Plugin Marketplace

The CCMB Quick-Start Campaign Pack as a gated bonus marketplace. One plugin, 14 skills, scoped to plug into the main `claude-code-marketing-bootcamp` plugin's `email-nurture` skill for full-funnel campaigns.

**This is a bonus marketplace.** Access is by URL only — distribute the install instructions to your 48-hour bonus cohort directly. Anyone without the URL won't find it.

## Install

In Claude Code (or the Code tab in Claude Desktop), run from your home directory (not inside a project) so the marketplace + plugin land at user scope:

```
/plugin marketplace add heymitch/campaign-pack-marketplace
/plugin install campaign-pack@campaign-pack-marketplace
```

Then just say what you want — Claude picks the right skill:

```
write my welcome sequence
write the downsell email
build the abandoned cart sequence
tighten this paragraph
```

> **Slash form (if you need it):** plugin skills are namespaced — `/campaign-pack:welcome-sequence`, `/campaign-pack:downsell-email`, etc. Natural language is the intended path; the slash is the explicit escape hatch.

## What's inside

### Daily writing utilities (4)

Always-on tools for sharpening every campaign you write.

| Skill | Just say… | Does |
|---|---|---|
| `ai-hunter-v2` | "hunt AI patterns", "make this sound human" | Detects and fixes AI-tell patterns in any draft |
| `sentence-editor` | "tighten this", "sharpen these sentences" | Applies 8 proven sentence-writing principles |
| `headline-writer` | "write headlines for X", "10 headline options" | Generates 10 headlines using the 6-component framework |
| `morning-kickstart` | "morning kickstart", "start my day" | 5-minute interactive morning journaling session |

### Sequence builders (4) — multi-email campaigns

Produces a complete sequence (typically 4-7 emails). Use when you need an entire arc.

| Skill | Just say… | Produces |
|---|---|---|
| `welcome-sequence` | "build my welcome sequence" | Complete 4-email welcome sequence |
| `abandoned-cart-sequence` | "write my abandoned cart emails" | Complete 5-email recovery sequence |
| `fomo-sequence` | "write the FOMO sequence" | FOMO-driven scarcity push sequence |
| `post-purchase-sequence` | "build my post-purchase emails" | Post-sale onboarding + LTV sequence |

### Atomic email skills (6) — one email at a time

Single drop-in emails for specific moments in a campaign.

| Skill | Just say… | Produces |
|---|---|---|
| `educational-email` | "write the educational email", "myth-busting email" | One value-first teaching email |
| `objection-crush-email` | "write the objection-crusher" | One email that preemptively frames objections away |
| `social-proof-email` | "write the social-proof email" | One testimonial-led conversion push |
| `last-call-email` | "write the last-call email" | One final-hours cart-close email |
| `downsell-email` | "write the downsell" | One smaller/cheaper alternative pitch after a "no" |
| `win-back-email` | "write the win-back" | One re-engagement email for cold subscribers |

## How it pairs with the main CCMB plugin

The Campaign Pack is designed to chain into `email-nurture` from the main `claude-code-marketing-bootcamp` plugin:

- **`email-nurture`** orchestrates full nurture/FOMO arcs (research-nurture for booked 1:1s, Ship 30 FOMO for product launches).
- The **Campaign Pack sequence-builders** (`welcome-sequence`, `abandoned-cart-sequence`, `fomo-sequence`, `post-purchase-sequence`) cover the other big arcs.
- The **atomic email skills** (`educational-email`, `objection-crush-email`, etc.) drop into any sequence as the right beat for the right moment.
- The **utilities** (`sentence-editor`, `ai-hunter-v2`, `headline-writer`) clean up the output of any of them.

Install both plugins and you have the full marketing-email operator stack.

## Requirements

- Claude Desktop (Code tab) or Claude Code CLI
- The main CCMB plugin installed (recommended — atomic skills assume some chaining context)
- A connected ESP (Kit/ConvertKit canonical; output is copy-paste-friendly for any provider)

## Updating

```
/plugin marketplace update campaign-pack-marketplace
```

## License

Personal / purchaser use only. Not for redistribution. Access is gated by URL distribution; do not share.
