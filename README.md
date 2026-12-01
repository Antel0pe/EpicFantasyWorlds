# Epic Fantasy Worlds

My own fantasy worlds and magic systems, in the tradition of *The Wheel of Time* and the
Cosmere. I come up with the ideas and do the building. An AI assistant (Gemini /
Antigravity or Claude Code) acts as a knowledgeable sparring partner, coaching me through
Brandon Sanderson's worldbuilding process.

## Layout

```
<world-name>/
  seed.md             my original idea and later brainstorms, verbatim
  seed-organized.md   the same brainstorms sorted by topic, nothing added
  workbook.md         the living record of my decisions, open questions, and parked ideas
  final.md            the finished write-up, ~8-12 minutes (~1,800-2,700 words)
wheel-of-time/        worked example of the files, using an existing world
AGENTS.md             shared coaching rules (symlinked as GEMINI.md and CLAUDE.md)
.agents/skills/sanderson-worldbuilding/   the coaching skill (symlinked in .gemini/skills/ and .claude/skills/)
```

## The final write-up

Each world ends in `final.md` with four sections:

1. **The World**: the land and setting, and what's different about this world.
2. **The Magic**: how it works, who wields it, and its limits and costs.
3. **The History**: what happened, what the world looks like today, and who matters.
4. **How It All Fits Together**: how the land, the magic and the history explain each other.

## Working with Gemini or Claude

Start a session in this folder with Antigravity, Gemini CLI, or Claude Code (all discover
`AGENTS.md` / `GEMINI.md` / `CLAUDE.md` and the `sanderson-worldbuilding` skill
automatically), or paste in a new idea. The assistant will:

- ask open questions that push the idea deeper (without answering them or sneaking in suggestions)
- teach and apply Sanderson's principles: the three pillars, the physical/cultural/magic
  setting, the Laws of Magic, depth over breadth, the iceberg
- compare ideas I'm torn between and lay out the strengths and weaknesses of each, while
  I make the call
- keep `workbook.md` up to date with what I decided (leaving floated ideas open)
- review my draft of `final.md` for length, clarity and consistency

It never generates the world for me.
