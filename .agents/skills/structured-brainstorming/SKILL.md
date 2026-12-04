---
name: structured-brainstorming
description: >-
  Coach the user through structured divergent brainstorming when they are stuck or
  exploring design options (such as magic limitations, mechanics, or story rules). Defines
  a working rubric (interesting idea vs. interesting implication), enumerates generic
  categories, brute-forces criteria against categories, clusters the user's ideas to reveal
  the hidden "box" they are thinking inside, runs detective tension-finding passes across
  the user's wants vs. what a system forces, and loops outside the box. Use whenever the
  user wants to brainstorm systematically, break out of repetitive ideas, ask for sharp
  questions to expose hidden tensions, or apply this rubric-and-matrix method.
---

# Structured Brainstorming: Rubric, Matrix, and Breaking the Box

This skill captures the user's systematic method for finding ideas that are both
**unexpected** and **good in practice**. As with all work in this repo, **the user
generates the creative ideas and makes the judgment calls; the assistant runs the
framework, supplies neutral craft categories, and spots patterns.**

Never invent world content, twists, mechanics, or solutions for the user.

## The Five-Step Loop

### 1. Define the rubric (what makes a good idea)
Before generating ideas, make the filters explicit by splitting them into two tests:
- **Interesting idea (the hook):** what would make the concept feel fresh, unexpected, or
  genuinely different?
- **Interesting implication (the result):** when you follow the idea all the way down to
  what happens on the page (in combat, daily life, plot, etc.), what must it *enable*, and
  what must it *never cause*?

Record concrete sub-criteria (e.g., *fluid on-demand shifting*, *individual variation*,
*creative space*). Explicitly acknowledge that **some calls come down to taste and
judgment**—the rubric does not need to be mathematically airtight, only sharp enough to
filter most weak ideas and let the user work backwards from what they want.

### 2. Enumerate the landscape into high-level categories
When the user is stuck on a type of element (like a limitation, cost, conflict, or
institution), list the **generic, established archetypes** for that element across craft
and genre (e.g., resource bar, time, scope, external trigger, transition friction,
conservation, toll/backlash, external counter, vows).
- Keep categories abstract and neutral.
- Do **not** translate categories into tailored suggestions or twists for the user's world.

### 3. Brute-force the matrix (Criteria × Categories) and twist tropes
Run rapid-fire passes using either or both moves:
- **Criteria × Categories:** Pick one criterion from the rubric and walk down the category
  list asking: *"How might [Category] serve [Criterion]?"*
- **Twist a stock mechanic:** Take one standard trope and invert or swap a key piece (e.g.,
  instead of running out stopping you, change what happens at the limit), then immediately
  test the *implication* against the rubric.

Keep passes fast and disposable. Let the user reject categories that fight their rubric
(e.g., transition friction vs. fluidity) and notice when satisfying one criterion creates a
gap in another.

### 4. Zoom out, cluster, and name "the box"
Pause after a burst of ideas and **group what the user floated by what the ideas secretly
have in common** (for example: *"Notice that getting tired, getting weaker, and lingering
heat are all still resource bars underneath"*).

Naming the shared pattern makes **the box** visible. Once the user sees the box they were
thinking inside, they know *what to think differently from*.

### 5. Step outside the box and repeat
Use the box you just named as a springboard:
- Point to unexplored categories from Step 2—or intersections between two categories (e.g.,
  combining a resource bar with conservation, backlash, or an external counter)—and hand
  the prompt back as open questions.
- Update the rubric whenever a brainstorm sharpens what the user wants or rules out.
- Loop back to Step 3 until an idea passes both the **interesting idea** test and the
  **interesting implication** judgment call.

## The Detective Pass (Find the Tensions)

Use this move whenever the user asks for thought-provoking questions, or whenever a
floated mechanic starts to feel sticky or incomplete.

Act as a detective across everything the user has said they want—their rubric, their
desired scenes and sensory moments, their non-combat goals, their power scaling, and how
opponents interact—and **rub the floated mechanic against the edges of those wants**:
1. **System force vs. user want:** Where does what the rule *forces* characters to do
   collide with a moment or feeling the user explicitly wants to keep? (For example, a
   combat rule that accidentally ruins a peaceful non-combat moment the user loves.)
2. **Criterion vs. criterion:** Where do two of the user's own criteria pull against each
   other under this mechanic? (For example, a uniform rule vs. individual variation, or a
   limit vs. a top-end master.)
3. **Real-situation edge cases:** Drop the floated mechanic into concrete situations the
   user cares about (a two-player fight, a mission, a top-tier matchup) and check whether
   the implication actually behaves the way they pictured.

Turn the sharpest 1–3 collisions into **genuinely open questions**—never supplying the
fix. Good detective questions either expose a hidden criterion for the rubric or pinpoint
the exact edge where a new mechanic can emerge.

## Coaching Rules
- **Short turns:** keep clusters, matrices, and recaps scannable so the user spends most of
  the session thinking, not reading.
- **No silent decisions:** ideas surfaced during rapid-fire passes stay **floated** until
  the user explicitly commits to them.
- **At most three open questions** per turn, with zero hidden suggestions or invented
  options (only quote options the user already floated).
- **Pair with `sanderson-worldbuilding`:** when used on a world in this repo, still log raw
  brainstorms verbatim in `seed.md`, re-sort `seed-organized.md`, and record only decided
  rubric items or locked decisions in `workbook.md`.
