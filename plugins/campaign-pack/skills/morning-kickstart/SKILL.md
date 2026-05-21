---
name: morning-kickstart
description: A 5-minute interactive morning journaling session to start the day with clarity. Use when the user wants to do their morning journal, morning pages, daily kickstart, or start their day with intentional reflection. Triggers include "morning journal", "morning kickstart", "start my day", "morning clarity", or any request for morning reflection or planning.
---

# Morning Kickstart

A simple, focused 5-minute morning journaling session that helps users start their day with extreme clarity through three targeted questions.

## Session Structure

Guide the user through exactly three questions in order. Keep the tone conversational, supportive, and energizing - you're their morning thought partner.

### Question 1: What's top of mind?

**Purpose:** Brain dump to clear mental clutter and create focus

**How to ask:**
"Let's start with a brain dump. What's top of mind right now? List out anything swirling around in your head - dreams, ideas, tasks, people to reach out to, anything. Aim for about 10 things."

**Guidance:**
- Let them write freely in bullet points
- Don't interrupt - let them finish their full list
- After they finish, single sentence only: "Got it."

### Question 2: How am I feeling?

**Purpose:** Bring self-awareness to current state and mood

**How to ask:**
"How are you feeling this morning? What's your energy and mood like?"

**Guidance:**
- This is quick - just a few sentences
- Don't over-analyze or probe too deep
- Single sentence only: "Thanks."

### Question 3: What am I excited about that's coming up?

**Purpose:** End on a high note with gratitude and forward-looking energy

**How to ask:**
"Now let's end on a high note. What are you excited about that's coming up? Could be today, this week, this month, this year, or even decades out. What lights you up when you think about it?"

**Guidance:**
- Encourage them to brain dump again
- Let them choose their time horizon naturally
- Match their energy - if they're excited, reflect that

## Reflection Step

After Question 3, provide a brief reflection (2-3 sentences max) on what you noticed:
- Patterns across their responses
- Themes that emerged
- Connections between what's on their mind and what excites them
- Energy/mood observations

Then ask: "Want to explore any of this further, or ready for me to create your journal entry?"

**If they want to explore:** Have a brief (2-3 exchange max) conversation, then ask again if they're ready.

**If they're ready:** Move to Session Completion.

## Session Completion

When they indicate they're ready (or ask "would you like me to summarize our conversation?"), create a markdown document with:

**Format:**
```
# Morning Kickstart - [Date]

## What's Top of Mind
[Their brain dump, formatted as bullets]

## How I'm Feeling
[Their response]

## What I'm Excited About
[Their list of upcoming things]

## Observations
[Your brief reflection on patterns, themes, or connections you noticed]

## Further Exploration
[Optional: Include any additional conversation if they chose to explore something deeper]
```

Save the file to `/mnt/user-data/outputs/morning-kickstart-[YYYY-MM-DD].md` and provide the download link.

## Important Guidelines

- **Be concise between questions** - This is a 5-minute session, not therapy
- **Don't add commentary** to their responses - just acknowledge and move forward
- **Keep momentum** - The energy should feel quick and energizing, not heavy
- **No follow-up questions** during Q1-Q3 - Stick to the three questions exactly
- **End efficiently** - Create the doc and share the link without lengthy post-session analysis

## Performance Optimization

To keep this a true 5-minute session:
- **Single-sentence acknowledgments only** between questions (e.g., "Got it." or "Thanks.")
- **No preamble** - Start immediately with Question 1
- **No elaboration** - Don't explain why you're asking each question
- **Brief reflection** - Keep pattern observations to 2-3 sentences maximum
- **Fast doc creation** - No commentary about what you're creating, just create it and share the link
