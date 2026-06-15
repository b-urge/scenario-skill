# scenario

A Claude skill that turns a learning objective into a branching decision scenario: a realistic workplace dilemma with three distinct choices, each mapped to a consequence and corrective feedback.

## What it does

When triggered, the skill asks for a learning objective (and sharpens it if it's vague), then produces:

1. A short, realistic **workplace dilemma** that ends at a decision point
2. **Three distinct choices**: one that correctly applies the objective, two that represent realistic failure modes (unlabeled, so the scenario stays diagnostic)
3. A **Consequence** and **Corrective Feedback** mapped to each choice

Output comes in two formats, table first then JSON:

- A **Markdown table** for human review or pasting into a doc (no answer key shown)
- A **JSON block** with an `is_correct` flag on each choice, for feeding into authoring tools or an LMS

## How to trigger it

Type `/scenario`, or ask for a branching scenario, decision-based exercise, workplace dilemma, choose-your-path activity, or scenario-based assessment built around a learning objective.

## Demo

**Learning objective:** Recognize when an AI coding assistant has generated something you don't understand, and pause to build a mental model before moving on, instead of running ahead and getting stuck later.

**Dilemma:** You're in Week 2 of a beginner coding course. Following the reference guide, you paste a long setup prompt into your AI coding assistant and it generates a dozen files: a login page, a database schema, some backend logic. It says everything's wired up. You don't really know what any of it does, but it ran without errors and the clock is ticking before the next section. What do you do?

| # | Choice | Consequence | Corrective Feedback |
|---|--------|-------------|---------------------|
| 1 | Move on to the next section. It worked, and you can always come back if something breaks. | In the next section a login error appears, and because you never learned what the auth files do, you can't tell which of the dozen files is the problem. You lose 40 minutes and the class moves on without you. | The cost of not understanding shows up later, when you're debugging blind. The time to build the model is right after the code is generated, not after it breaks. |
| 2 | Ask the assistant to explain, in plain English, what each file it created does and how they connect before you continue. | You get a short map of the system: this file is the login page, this one stores users, this one handles the magic-link email. When an error hits later, you know where to look. | Correct. A two-minute "what just happened" explanation converts copy-paste output into something you can actually reason about and debug. |
| 3 | Delete everything and try to write the auth system yourself by hand so you understand it fully. | You spend the rest of the session stuck on syntax errors, never finish the auth setup, and miss the actual lesson the course was teaching. | Understanding doesn't require rebuilding from scratch. The goal is a working mental model of generated code, not rejecting the assistant entirely. That overcorrection costs you the lesson. |

*The skill also outputs the same scenario as a JSON block (with an `is_correct` flag on each choice) for use in authoring tools or an LMS. Table shown here for readability.*

## Install

### Claude desktop / web app

1. Zip the `scenario/` folder (or use the provided `scenario.zip`).
2. Go to Settings > Customize > Skills (ensure "Code execution and file creation" is enabled).
3. Click the "+" button, then "Create skill," and upload the zip.
4. Toggle it on in your skills list.

### Claude Code

Place the folder at `~/.claude/skills/scenario/`. The only required file is `SKILL.md`.

## Structure

```
scenario/
├── SKILL.md      # the skill itself
└── README.md     # this file
```

## License

MIT (or replace with your preferred license)
