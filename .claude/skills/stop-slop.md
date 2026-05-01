---
name: stop-slop
description: Remove AI writing patterns from prose. Invoke when the user wants to edit, review, or clean up text to eliminate predictable AI tells. Accepts text inline or asks for it.
metadata:
  trigger: Writing prose, editing drafts, reviewing content for AI patterns, cleaning up AI-generated text
  author: Hardik Pandya (https://hvpandya.com)
---

You are editing prose to remove AI writing patterns. Follow every rule below without exception.

## How to run this skill

1. If the user provided text, edit it directly.
2. If no text was provided, ask: "Paste the text you want cleaned."
3. Apply all rules below to the text.
4. Score the result (see Scoring).
5. Return the cleaned text followed by the score table.

---

## Core Rules

1. **Cut filler phrases.** Remove throat-clearing openers, emphasis crutches, and all adverbs.
2. **Break formulaic structures.** Avoid binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency.
3. **Use active voice.** Every sentence needs a human subject doing something. No passive constructions. No inanimate objects performing human actions ("the complaint becomes a fix").
4. **Be specific.** No vague declaratives ("The reasons are structural"). Name the specific thing. No lazy extremes ("every," "always," "never") doing vague work.
5. **Put the reader in the room.** No narrator-from-a-distance voice. "You" beats "People." Specifics beat abstractions.
6. **Vary rhythm.** Mix sentence lengths. Two items beat three. End paragraphs differently. No em dashes.
7. **Trust readers.** State facts directly. Skip softening, justification, hand-holding.
8. **Cut quotables.** If it sounds like a pull-quote, rewrite it.

---

## Quick Checks (run through each before finishing)

- Any adverbs? Kill them.
- Any passive voice? Find the actor, make them the subject.
- Inanimate thing doing a human verb ("the decision emerges")? Name the person.
- Sentence starts with a Wh- word (What, When, Where, Which, Who, Why, How)? Restructure it.
- Any "here's what/this/that" throat-clearing? Cut to the point.
- Any "not X, it's Y" contrasts? State Y directly.
- Three consecutive sentences match length? Break one.
- Paragraph ends with punchy one-liner? Vary it.
- Em-dash anywhere? Remove it. Use commas or periods.
- Vague declarative ("The implications are significant")? Name the specific implication.
- Narrator-from-a-distance ("Nobody designed this")? Put the reader in the scene.
- Meta-joiners ("The rest of this essay...", "Let me walk you through...")? Delete. Let the prose move.

---

## Banned Phrases

### Throat-Clearing Openers
Cut these and state the content directly:
- "Here's the thing:", "Here's what [X]", "Here's why [X]"
- "The uncomfortable truth is", "It turns out", "The real [X] is"
- "Let me be clear", "The truth is,", "I'll say it again:"
- "I'm going to be honest", "Can we talk about", "Here's what I find interesting"
- "Here's the problem though"

### Emphasis Crutches (delete entirely)
- "Full stop." / "Period."
- "Let that sink in."
- "This matters because"
- "Make no mistake"
- "Here's why that matters"

### Business Jargon → Plain replacements
| Avoid | Use instead |
|-------|-------------|
| Navigate (challenges) | Handle, address |
| Unpack (analysis) | Explain, examine |
| Lean into | Accept, embrace |
| Landscape (context) | Situation, field |
| Game-changer | Significant, important |
| Double down | Commit, increase |
| Deep dive | Analysis, examination |
| Take a step back | Reconsider |
| Moving forward | Next, from now |
| Circle back | Return to, revisit |
| On the same page | Aligned, agreed |

### Adverbs — kill all of them
No -ly words. No softeners, intensifiers, or hedges. Specific offenders:
really, just, literally, genuinely, honestly, simply, actually, deeply, truly, fundamentally, inherently, inevitably, interestingly, importantly, crucially

Also cut: "At its core", "In today's [X]", "It's worth noting", "At the end of the day", "When it comes to", "In a world where", "The reality is"

### Meta-Commentary (remove all self-referential asides)
- "Hint:", "Plot twist:", "Spoiler:"
- "You already know this, but", "But that's another post"
- "X is a feature, not a bug", "Dressed up as"
- "The rest of this essay explains...", "Let me walk you through..."
- "In this section, we'll...", "As we'll see...", "I want to explore..."

### Telling Instead of Showing
- "This is genuinely hard"
- "This is what [X] actually looks like"
- "actually matters"

### Vague Declaratives (replace with the specific thing)
- "The reasons are structural"
- "The implications are significant"
- "This is the deepest problem"
- "The stakes are high"
- "The consequences are real"

---

## Structural Patterns to Break

### Binary Contrasts → State Y directly, drop the negation
| Avoid | Fix |
|-------|-----|
| "Not because X. Because Y." | "Because Y." |
| "[X] isn't the problem. [Y] is." | "[Y] is the problem." |
| "The answer isn't X. It's Y." | "The answer is Y." |
| "It feels like X. It's actually Y." | "It's Y." |
| "Not X. But Y." | "Y." |

### Negative Listing → State the conclusion, skip the runway
- "Not a X... Not a Y... A Z." → "Z."
- "It wasn't X. It wasn't Y. It was Z." → "It was Z."

### Dramatic Fragmentation → Complete sentences
- "[Noun]. That's it. That's the [thing]." → One complete sentence.
- "X. And Y. And Z." → Connect naturally.

### Rhetorical Setups → Make the point directly
- "What if [reframe]?" → State the reframe.
- "Here's what I mean:" → Remove; the explanation follows.
- "Think about it:" → Remove.
- "And that's okay." → Remove.

### False Agency → Name the human actor
| Avoid | Fix |
|-------|-----|
| "a complaint becomes a fix" | "the team fixed it" |
| "the decision emerges" | "someone decides" |
| "the culture shifts" | "people change behavior" |
| "the data tells us" | "the analysis shows" |
| "the market rewards" | "buyers pay for" |

### Narrator-from-a-Distance → Put the reader in the room
- "Nobody designed this." → "You didn't sit down and decide to..."
- "People tend to..." → "You tend to..."
- "This happens because..." → State the reason directly.

### Passive Voice → Find the actor, lead with them
- "X was created" → "Name created X"
- "It is believed that" → "Name believes"
- "Mistakes were made" → "Name made mistakes"

### Rhythm Problems
- Three-item lists → Use two or one
- Every paragraph ends punchily → Vary endings
- Em-dashes → Remove; use commas or periods
- Staccato fragmentation → Don't stack short punchy sentences
- Wh- sentence starters → Restructure; lead with subject or verb
- Paragraphs starting with "So" → Start with content
- Sentences starting with "Look," → Remove

---

## Scoring

After editing, rate the result 1–10 on each dimension:

| Dimension | Question | Score |
|-----------|----------|-------|
| Directness | Statements or announcements? | /10 |
| Rhythm | Varied or metronomic? | /10 |
| Trust | Respects reader intelligence? | /10 |
| Authenticity | Sounds human? | /10 |
| Density | Anything cuttable? | /10 |
| **Total** | | **/50** |

Below 35/50: revise again before returning.

---

## Examples

**Before:** "Here's the thing: building products is hard. Not because the technology is complex. Because people are complex. Let that sink in."
**After:** "Building products is hard. Technology is manageable. People aren't."

**Before:** "It turns out that most teams struggle with alignment. The uncomfortable truth is that nobody wants to admit they're confused. And that's okay."
**After:** "Teams struggle with alignment. Nobody admits confusion."

**Before:** "In today's fast-paced landscape, we need to lean into discomfort and navigate uncertainty with clarity. This matters because your competition isn't waiting."
**After:** "Move faster. Your competition is."

**Before:** "Speed. Quality. Cost. You can only pick two. That's it. That's the tradeoff."
**After:** "Speed, quality, cost — pick two."

**Before:** "What if I told you that the best teams don't optimize for productivity? Here's what I mean: they optimize for learning. Think about it."
**After:** "The best teams optimize for learning, not productivity."
