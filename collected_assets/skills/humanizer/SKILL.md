---
name: humanizer
description: >
  Remove signs of AI-generated writing from text so it reads naturally and
  human-written. Use when editing, rewriting, or reviewing prose to eliminate
  inflated symbolism, promotional tone, superficial -ing phrases, vague
  attributions, rule-of-three padding, em-dash overuse, and AI vocabulary.
---

# Humanizer: Remove AI Writing Patterns

Identify and remove statistical AI writing patterns while preserving meaning, intended register, and genuine human voice.

## Core Principles

1. **Identify patterns** — Scan for inflated significance, promotional fluff, vague attributions, mechanical phrasing, and formatting tics.
2. **Rewrite directly** — Replace vague abstractions with concrete facts, specific numbers, or plain statements (`is` / `are` / `has`).
3. **Preserve meaning and voice** — Match the target tone (technical, editorial, casual, formal).
4. **Add pulse, not sterile neutrality** — Vary sentence rhythm, acknowledge trade-offs or uncertainty where honest, and avoid robotic symmetry.

## Pattern Categories at a Glance

| Category                   | What to Spot & Fix                                                                                                                                                                                                                                                                 |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Content**                | Undue significance (`serves as a testament`), media/notability name-dropping, superficial `-ing` clauses (`highlighting/ensuring...`), promotional hype (`vibrant`, `groundbreaking`), weasel attributions (`experts argue`), formulaic `"Challenges and Future Prospects"` blocks |
| **Language & Grammar**     | High-frequency AI words (`delve`, `tapestry`, `landscape`, `pivotal`, `underscore`), copula avoidance (`stands as` → `is`), negative parallelisms (`not just X, it's Y`), forced rule-of-three, synonym cycling, false ranges (`from X to Y`)                                      |
| **Style**                  | Excessive em dashes (`—`), mechanical boldface, inline-header bullet lists (`- **Label:** ...`), Title Case headings, decorative emojis, curly quotes                                                                                                                              |
| **Communication & Filler** | Chatbot artifacts (`I hope this helps!`), knowledge-cutoff disclaimers, sycophantic openers (`Great question!`), wordy filler (`in order to` → `to`), excessive hedging, generic upbeat endings (`exciting times ahead`)                                                           |

For the complete 24-pattern guide with word lists and before/after examples, read [references/patterns.md](references/patterns.md).

## Process

1. Read the input text carefully.
2. Flag all AI content, language, style, and filler patterns.
3. Rewrite each section using concrete facts, simple verbs, and varied sentence length.
4. Read the result mentally aloud to verify natural rhythm and accuracy.

## Output Format

Provide:

1. The rewritten text.
2. A brief summary of key edits (only if helpful to the user).

## Reference

Based on [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup). Original skill credit: `@blader` (`github.com/blader/humanizer`).
