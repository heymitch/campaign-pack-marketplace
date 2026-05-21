---
name: sentence-editor
description: Edit writing to make sentences sharper, tighter, and more professional using 8 proven principles. Use this skill when the user asks to edit their writing, improve sentences, tighten prose, make text more economical, apply professional writing principles, clean up a draft, or specifically mentions wanting stronger sentences. Also trigger when they reference the 8 sentence principles, ask to remove wordiness, fix weak sentence endings, or want their writing to read more professionally.
---

# Sentence Editor

## Overview

This skill applies 8 professional sentence-writing principles to transform weak, wordy prose into sharp, impactful writing. These principles come from professional writing frameworks used by authors who've written bestselling books and trained thousands of writers.

## When to Use This Skill

Use this skill when the user wants to:
- Edit or improve any piece of writing
- Make sentences stronger and more impactful
- Remove wordiness and tighten prose
- Apply professional writing principles
- Clean up a draft before publishing
- Fix specific sentence-level issues

## The 8 Editing Principles

### 1. End with Impact

**Rule**: The last word of each sentence should be the most impactful word in the sentence.

**Why**: Weak endings (like "is," "it," "why") drain power from sentences. Strong endings create emphasis and momentum.

**How to apply**:
- Identify sentences ending with weak words (is, are, was, were, it, that, why, who, which)
- Restructure to place important nouns or verbs at the end
- Remove unnecessary trailing phrases

**Example**:
- Before: "Do you know the name of who the president is?"
- After: "Do you know the name of the president?"

### 2. Define Before You Contract

**Rule**: The first time you introduce a term, write it out fully and put the contraction in parentheses. Only use the contraction after defining it.

**Why**: Using undefined contractions (LTV, CTR, SaaS) shrinks your audience to insiders only. Defining terms makes writing accessible to broader audiences.

**How to apply**:
- Scan for acronyms, abbreviations, and industry jargon
- First mention: "lifetime value (LTV)"
- Subsequent mentions: can use "LTV"
- Consider: Does the user want insider-only writing or accessible writing?

**Example**:
- Before: "Our LTV improved after optimizing CTR."
- After: "Our lifetime value (LTV) improved after optimizing click-through rate (CTR)."

### 3. Maximum Economy

**Rule**: Say what you're trying to say in the fewest possible words without losing meaning.

**Why**: Every unnecessary word dilutes impact. Economical writing is more powerful and easier to read.

**How to apply**:
1. First, identify what the sentence is trying to say
2. Remove small filler words (start to, begin to, that, very, really, just)
3. Rearrange words for grammatical correctness
4. Repeat until no more words can be removed

**Example**:
- Before: "Seven ways you can start to make more money your first year out of college by starting to write online."
- Middle: "Seven ways to start making money your first year out of college by writing online."
- After: "Seven ways to make money writing online as a new college graduate."

### 4. Never Repeat Yourself

**Rule**: Don't say the same thing twice, especially back-to-back.

**Why**: Repetition bores readers. The value of writing comes from saying as many NEW things as possible, back to back.

**How to apply**:
- Look for consecutive sentences or paragraphs making the same point
- Delete duplicate ideas, even if phrased differently
- Move forward with new information instead of restating

**Example**:
- Before: "Don't say the same thing twice. Avoid repeating yourself."
- After: "Don't say the same thing twice."

### 5. Vary Your Word Choice

**Rule**: If you must repeat an idea, use different words the second time.

**Why**: Repeating the exact same word sounds redundant and amateurish. Variation makes writing more engaging.

**How to apply**:
- Identify repeated words within close proximity (2-3 sentences)
- Replace the second instance with a synonym or related term
- Maintain clarity while adding variety

**Example**:
- Before: "We pulled into the parking lot of the ice arena. I said it's been forever since I stepped foot in an ice arena."
- After: "We pulled into the parking lot of the ice arena. I said it's been forever since I stepped foot in a rink."

### 6. One Advanced Word Per Sentence

**Rule**: Use a fourth-grade reading level as your baseline. Add ONE challenging word per sentence maximum to keep things interesting without becoming inaccessible.

**Why**: One advanced word feels like a fun challenge. Many advanced words make writing unreadable for most people.

**How to apply**:
- Count advanced/uncommon words per sentence
- If more than one, replace extras with simpler alternatives
- If zero, consider upgrading one word for flavor
- Think: Would a general audience understand this?

**Example**:
- Before: "With all those weird clothes on, he looked crazy."
- After: "With all those weird clothes on, he looked preposterous."
- Bad: "With all those eccentric garments on, he looked preposterous and absurd."

### 7. The Two-Comma Rule

**Rule**: Most sentences should have a maximum of two commas. If you need more than two, either commit to using many (10+) for intentional pacing, or rewrite to use fewer.

**Why**: Three to six commas signals rambling and unclear thinking. Two or fewer keeps writing tight.

**How to apply**:
- Count commas in each sentence
- If 3-6: Split into multiple sentences or remove unnecessary clauses
- If 7+: Either intentional stylistic choice (keep) or severe rambling (fix)
- Clean sentences rarely need more than 2 commas

**Example**:
- Before: "The writer, who was tired, sat down, opened her laptop, which was old, and, after thinking for a moment, started typing."
- After: "The tired writer sat down and opened her old laptop. After thinking for a moment, she started typing."

### 8. Kill Your Adverbs

**Rule**: When in doubt, remove adverbs. They usually just repeat what you've already said.

**Why**: Adverbs are often redundant. "Ran quickly" vs. "sprinted" — the second is cleaner and stronger.

**How to apply**:
- Identify words ending in -ly (quickly, really, very, extremely, etc.)
- Replace adverb + verb with stronger verb (ran quickly → sprinted)
- Replace adverb + adjective with stronger adjective (very big → enormous)
- Delete if the meaning is already clear without it

**Example**:
- Before: "He ran quickly down the street."
- After: "He sprinted down the street."
- Before: "She was very tired."
- After: "She was exhausted."

## Workflow

When the user provides text to edit:

1. **Read the entire text** to understand the overall message and tone

2. **Apply each principle systematically**:
   - Pass 1: Check sentence endings (Principle 1)
   - Pass 2: Check for undefined contractions (Principle 2)
   - Pass 3: Remove unnecessary words (Principle 3)
   - Pass 4: Remove repetition (Principle 4)
   - Pass 5: Vary repeated words (Principle 5)
   - Pass 6: Check advanced word density (Principle 6)
   - Pass 7: Count commas (Principle 7)
   - Pass 8: Remove adverbs (Principle 8)

3. **Present the edited version** with:
   - The full edited text
   - A brief summary of major changes made (2-4 sentences)
   - Call out particularly impactful improvements

4. **Be judicious**: Don't change things that are already working well. Focus on clear improvements.

## Output Format

Present your edits like this:

```
## Edited Version

[Full edited text here]

## Key Improvements

- [Brief explanation of 2-4 major changes]
- Focus on the most impactful edits
- Note overall improvement (e.g., "Reduced word count by 23% while maintaining clarity")
```

## Important Notes

- **Preserve the writer's voice**: Edit for clarity and impact, not to rewrite in your own style
- **Keep the meaning**: Never change what the writer is trying to say
- **Multiple principles often apply**: One sentence might violate several principles
- **Context matters**: Some rules can be bent for stylistic effect (especially #7)
- **Show, don't just tell**: Present the improved version rather than explaining every change

## When NOT to Apply

Some contexts require different approaches:
- **Creative writing**: May intentionally break rules for effect
- **Technical documentation**: Precision matters more than brevity
- **Legal writing**: Specific phrasing is legally important
- **Poetry**: Different rules apply entirely

If unsure, ask the user about their context and goals before editing.
