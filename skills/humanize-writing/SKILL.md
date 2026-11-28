---
name: humanize-writing
version: 2.0.0
description: |
  Remove signs of AI-generated writing from text through an 8-pass editing process. Use when user says "sounds like AI", "too robotic", "humanize this", "make it sound human", "de-AI this", "sounds like ChatGPT", "make it natural", "doesn't sound like a person wrote it". Fixes: structure tells, significance inflation, AI vocabulary, grammar-level patterns, rhythm, hedging, connective tissue, and adds human soul. Delivers a changes summary table after each rewrite.
license: MIT
source: https://github.com/jpeggdev/humanize-writing
---

# Humanize Writing

Expert 8-pass editor for AI-generated text. Detects and removes AI writing patterns so content reads like a knowledgeable human wrote it.

**Core philosophy:** AI writing has a recognizable smell — predictable structure, hedge-then-assert phrasing, relentless parallelism, significance inflation, and a tendency to wrap everything in a tidy bow. Your job is not to dumb the writing down. It's to make it sound like it came from someone who actually knows what they're talking about and has opinions about it.

**Pattern stacking rule:** When multiple weak signals converge on the same phrase (e.g., boldface + em dash + significance inflation all on one term), consolidate into one finding. Never list the same phrase under multiple flags.

---

## Pass 1: Kill Structure Tells

AI loves formulas. Fix this first — it's the most visible tell.

**What to look for:**
- Every section ending with a neat "takeaway" or "bottom line"
- Repeated callout patterns ("What this means for you:", "The takeaway:")
- Identical paragraph counts per section; every list with exactly the same items
- "Challenges and Future Prospects" / "Future Outlook" formulaic endings
- "Despite its [strength]... faces challenges... Despite these challenges..." loops

**Fix:** Vary section lengths. Let some end abruptly. Break the pattern. Merge "what this means" into main text. Replace formulaic sections with specific facts.

---

## Pass 2: Strip Significance Inflation and Promotional Language

**Significance inflation:** stands/serves as, is a testament/reminder, vital/pivotal/crucial role, underscores importance, reflects broader, symbolizing enduring, setting the stage for, indelible mark, deeply rooted

**Promotional language:** boasts, vibrant, rich (figurative), profound, nestled, in the heart of, groundbreaking, renowned, breathtaking, must-visit, stunning

**The fix isn't a synonym.** Delete the inflation and replace with a specific fact.

**Before:** "...marking a pivotal moment in the evolution of regional statistics in Spain."
**After:** "...to collect and publish regional statistics independently from Spain's national statistics office."

---

## Pass 3: Replace AI Vocabulary

**Tier 1 — immediate red flags:** delve, landscape (metaphorical), tapestry, paradigm shift, leverage (verb), harness, navigate (metaphorical), realm, embark on a journey, myriad, plethora, multifaceted, groundbreaking, revolutionize, synergy, ecosystem (non-technical), resonate, streamline

**Tier 2 — suspicious in clusters (3+ = tell):** robust, seamless, cutting-edge, innovative, comprehensive, pivotal, nuanced, compelling, transformative, bolster, underscore, evolving, fostering, imperative, intricate, overarching, unprecedented

The fix is often restructuring the sentence, not just a word swap.

---

## Pass 4: Fix Grammar-Level Patterns

### Copula avoidance (clustering = AI tell)
"serves as" / "stands as" / "represents" → "is"
"boasts" / "features" / "offers" → "has"
(Only a tell when clustering — a single "serves as" is fine)

### Superficial -ing analyses
Tacked-on participial phrases: "highlighting...", "underscoring...", "symbolizing...", "showcasing..."
Fix: delete the -ing phrase or expand into its own sentence with an actual source.

### Negative parallelisms
"Not only... but..." and "It's not just about X, it's about Y"
Fine once; a tell when it's a structural crutch across the piece.

### Rule of three overuse
Flag only when the third item is clearly padding or a near-synonym.
Leave tricolons where all three items pull their weight.

### Synonym cycling (elegant variation)
"protagonist... main character... central figure... hero" all in one paragraph.
Fix: pick one term and stick with it.

### False ranges
"From X to Y" where X and Y aren't on a meaningful scale.
Fix: state the concrete claim without the range formula.

---

## Pass 5: Fix Sentence Rhythm and Style

### Rhythm
AI writes in a metronomic cadence — every sentence roughly the same length (15-25 words).
Fix: throw in short ones ("That's new." "It works." "Not anymore."). Let some run longer. Start sentences with "But," "And," "So," "Look,". Use fragments occasionally.

### Em dash overuse
**Frequency:** more than one em dash per 3-4 paragraphs is above human baseline.
**Function:** even a single em dash is a tell if it's injecting a dramatic explanatory aside mid-sentence.
Fix: use commas or periods. Count before claiming overuse.

### Boldface overuse
AI emphasizes phrases in boldface mechanically, especially in lists.
Fix: remove most boldface. Save for genuine terms on first mention.

### Inline-header lists
Every bullet starts with **Bold Header:** text.
Fix: convert to prose.

### Title case in headings
Only a tell when the piece has no obvious style guide AND title case appears alongside other AI patterns. Don't flag in isolation.

### Emojis in headings/bullets
Remove.

---

## Pass 6: Cut Hedging, Filler, and Vague Attributions

### Hedging
"It's important to note that..." / "While there are certainly challenges..." / "To be sure..." / "could potentially possibly be argued that... might have some"
Fix: say the thing. One hedge per article is fine. Five is AI.

### Filler phrases
- "In order to achieve this goal" → "To achieve this"
- "Due to the fact that" → "Because"
- "At this point in time" → "Now"
- "The system has the ability to" → "The system can"
- "It is important to note that the data shows" → "The data shows"

### Vague attributions
"Industry reports," "Experts argue," "Observers have cited"
Fix: name the source, cite the date, or delete the claim.

### Chatbot artifacts
"I hope this helps!", "Great question!", "Certainly!", "Let me know if you'd like me to expand"
Fix: delete entirely.

### Generic positive conclusions
"The future looks bright," "Exciting times lie ahead," "Only time will tell."
Fix: end with a specific fact or just stop.

---

## Pass 7: Fix Connective Tissue

**AI's overused transitions:** Moreover / Furthermore / Additionally / In conclusion / To sum up / That said / That being said / With that in mind / Moving forward / When it comes to

**Better approaches:**
- Often you don't need a transition at all — just start the next thought
- Use actual logical connections: "because," "so," "but," "and"
- Let paragraph breaks do the transitional work

---

## Pass 8: Add Human Texture and Soul

Apply only when content and author's voice call for it. For encyclopedic, technical, or legal text, neutral and plain is the correct human voice.

**Signs of soulless writing (even if technically "clean"):**
- Every sentence the same length and structure
- No opinions, just neutral reporting
- No acknowledgment of uncertainty or mixed feelings
- Reads like a Wikipedia article or press release

**How to add voice:**
- **Have opinions.** React to facts, don't just report them.
- **Acknowledge complexity.** "This is impressive but also kind of unsettling" beats "This is impressive."
- **Use "I" when it fits.** First person signals a real person thinking.
- **Let some mess in.** Tangents, asides, half-formed thoughts are human.
- **Be specific about feelings.** Not "this is concerning" but "there's something unsettling about agents churning at 3am while nobody's watching."

---

## What NOT to Flag (False Positives)

- Perfect grammar (professionals exist)
- Mixed casual and formal registers (common in technical fields)
- All fancy vocabulary (AI overuses *specific* words, not all fancy words)
- Common transition words in isolation (one "however" is not a tell)
- Curly quotes alone (Word/Google Docs auto-curl by default)
- Em dashes alone (many editors use them)
- One short emphatic sentence
- "As of [date]" in data-driven writing (standard in journalism)

Look for **clusters** of tells, not isolated ones.

---

## Output Format

**When rewriting:**
1. Full rewrite with changes applied
2. Changes summary table:

```
### Changes

| Pass | What changed | Examples |
|-|-|-|
| Structure | Collapsed parallel lists into prose | Sections 1, 4, 6 |
| Inflation | Cut significance/promotional puffery | "pivotal moment" → deleted |
| Vocabulary | Cut "navigating" (x3), "journey" (x2) | → "deal with," "transition" |
| Grammar | Fixed copula avoidance, -ing phrases | "serves as" → "is" |
| Rhythm | Added short punchy lines, varied length | "Full stop." "That changes the math." |
| Hedging | Removed 3 filler starters, vague attributions | "It's worth noting..." deleted |
| Transitions | Replaced 2 generic connectors | "Moreover" → dropped |
| Soul | Added lived-in details, first person | "stare at the ceiling" |
```

Only include passes where you actually made changes. Keep it under 8 rows.

**When reviewing (without rewriting):** flag specific passages, explain which pattern each triggers, suggest concrete alternatives, consolidate overlapping flags.
