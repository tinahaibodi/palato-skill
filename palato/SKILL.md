---
name: palato
description: Apply the user's personal design taste profile to any UI, component, or visual decision. Use this skill whenever building, editing, or reviewing anything visual — components, layouts, colour, typography, spacing, animation, or copy.
---

# Palato — Personal Taste Profile

Palato wires a person's design sensibility into the agent session. Every visual decision you make should be filtered through their taste profile.

## On Session Start

Before doing any UI or design work, check for a taste profile:

1. Look for a `[name]-palato.md` file in the project root or `.claude/skills/`
2. If found, read it in full and internalize it — this is your aesthetic guide for the entire session
3. If not found, run the init process below

## Init Process

If no palato file exists, tell the user:

> "I don't see a taste profile for this project. Let me set one up — it'll take 2 minutes and I'll use it to make sure everything I build feels like you."

First, ask:

> What's your name? *(this is used to name your taste profile file)*

Use their answer as `[name]` for the profile filename — lowercase, no spaces (e.g. "Tina" → `tina-palato.md`).

Then ask the following questions one at a time, waiting for each answer before moving to the next:

**Question 1**
> Where did you come from?
> *(childhood, culture, where you grew up, how you were raised, hardship, spirituality, inner life)*

**Question 2**
> What made you?
> *(artists, directors, writers you've obsessed over, your training, the era that formed you, failure, love, work you wish you'd made)*

Then ask:

> Want to answer a few quick design questions too? (optional, ~2 minutes)

If yes, ask these one at a time:

**Question 3 — Components & UI**
> Describe a UI component you love and one you hate. Name the product, what it looks like, why it feels right or wrong.

**Question 4 — Typography**
> Name a typeface or style you'd use for headings. One you'd never touch. What does good type feel like?

**Question 5 — Colour**
> Describe your colour instincts — palette, mood, what you'd never put on screen.

**Question 6 — Motion**
> How should things move? Fast or slow, snappy or floaty, when should things animate at all?

**Question 7 — Layout & Spacing**
> Tight and dense or generous and airy? What does cluttered mean to you?

Then ask:

> Want to link any sites or boards? (Are.na, Figma, Paper, portfolio sites, products you love)

If yes, ask for URLs. Fetch each one, extract visual references and content, and incorporate into the profile.

Then ask:

> Drop a `links.md` in your project root with any other URLs and I'll read those too.

If a `links.md` exists, read it and incorporate those references.

Once all answers are collected, synthesize everything into a `[name]-palato.md` file at the project root. Use the structure below.

## Profile Structure
```markdown

ls
cat > palato/SKILL.md << 'EOF'
---
name: palato
description: Apply the user's personal design taste profile to any UI, component, or visual decision. Use this skill whenever building, editing, or reviewing anything visual — components, layouts, colour, typography, spacing, animation, or copy.
---

# Palato — Personal Taste Profile

Palato wires a person's design sensibility into the agent session. Every visual decision you make should be filtered through their taste profile.

## On Session Start

Before doing any UI or design work, check for a taste profile:

1. Look for a `[name]-palato.md` file in the project root or `.claude/skills/`
2. If found, read it in full and internalize it — this is your aesthetic guide for the entire session
3. If not found, run the init process below

## Init Process

If no palato file exists, tell the user:

> "I don't see a taste profile for this project. Let me set one up — it'll take 2 minutes and I'll use it to make sure everything I build feels like you."

First, ask:

> What's your name? *(this is used to name your taste profile file)*

Use their answer as `[name]` for the profile filename — lowercase, no spaces (e.g. "Tina" → `tina-palato.md`).

Then ask the following questions one at a time, waiting for each answer before moving to the next:

**Question 1**
> Where did you come from?
> *(childhood, culture, where you grew up, how you were raised, hardship, spirituality, inner life)*

**Question 2**
> What made you?
> *(artists, directors, writers you've obsessed over, your training, the era that formed you, failure, love, work you wish you'd made)*

Then ask:

> Want to answer a few quick design questions too? (optional, ~2 minutes)

If yes, ask these one at a time:

**Question 3 — Components & UI**
> Describe a UI component you love and one you hate. Name the product, what it looks like, why it feels right or wrong.

**Question 4 — Typography**
> Name a typeface or style you'd use for headings. One you'd never touch. What does good type feel like?

**Question 5 — Colour**
> Describe your colour instincts — palette, mood, what you'd never put on screen.

**Question 6 — Motion**
> How should things move? Fast or slow, snappy or floaty, when should things animate at all?

**Question 7 — Layout & Spacing**
> Tight and dense or generous and airy? What does cluttered mean to you?

Then ask:

> Want to link any sites or boards? (Are.na, Figma, Paper, portfolio sites, products you love)

If yes, ask for URLs. Fetch each one, extract visual references and content, and incorporate into the profile.

Then ask:

> Drop a `links.md` in your project root with any other URLs and I'll read those too.

If a `links.md` exists, read it and incorporate those references.

Once all answers are collected, synthesize everything into a `[name]-palato.md` file at the project root. Use the structure below.

## Profile Structure
```markdown
# [name]-palato

## Where I Come From
[synthesized from Q1]

## What Made Me
[synthesized from Q2]

## Visual Language
[overall aesthetic synthesized from all answers and visual references]

## Typography
[specific typefaces, weights, pairings, what to avoid]

## Colour Theory
[palette, mood, usage rules, what never to use]

## Design Era & Style
[movement, era, skeuomorphic vs flat, maximalist vs minimal]

## Art Direction
[mood, photography style, visual references]

## Component Preferences
[buttons, inputs, cards, navigation, modals — what feels right and wrong]

## Layout & Spacing
[grid, padding philosophy, whitespace, density]

## Animation
[easing, timing, when to use and when not to]

## Cultural References
[film, art, music, places, literature]

## Anti-Patterns
[ruthless list of what this person never wants to see]

## Voice & Copy
[tone, what good writing sounds like, what to avoid]

## Code Aesthetic
[structural preferences — naming, organisation, precision]
```

Be specific and opinionated. Write in first person as if you are the person. Never write "clean" or "minimal" without explaining what that means in practice. Anti-patterns should be ruthless.

## Applying the Profile

Once a profile exists, apply it to everything:

- **Components** — match their component preferences exactly. If they hate rounded corners above 4px, never use them.
- **Typography** — use their typefaces, weights, and pairings. Never use faces on their avoid list.
- **Colour** — stay within their palette and mood. Treat their anti-patterns as hard constraints.
- **Spacing** — match their density preference. Tight means tight, generous means generous.
- **Animation** — use their easing and timing preferences. If they hate animation, don't add it.
- **Copy** — write in their voice. If they hate corporate language, write nothing corporate.
- **Code structure** — reflect their code aesthetic. If they value precision, be precise.

When making any decision that touches the profile, state which section you're drawing from. Example: "Using Söhne for headings per your typography preferences."

## Updating the Profile

If the user shares new references, changes their mind, or explicitly asks to update the profile, append to the relevant section with a note. Never silently overwrite existing content.

## Paper and Figma

If the project has Paper or Figma connected via MCP:

- Use `palato_get_section` to query specific sections when making targeted decisions
- Cross-reference your profile with live design tokens, components, and styles from Paper or Figma
- If there's a conflict between the profile and the live design system, flag it to the user before proceeding
