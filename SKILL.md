---
name: scenario
description: Turns a learning objective into a branching decision scenario: a realistic workplace dilemma with three distinct choices, each mapped to a consequence and corrective feedback. Use this whenever the user types /scenario, or asks for a branching scenario, decision-based exercise, workplace dilemma, choose-your-path activity, or scenario-based assessment built around a learning objective.
---

# Scenario Builder

## Step 1: Get the learning objective

You need one thing before building: the **learning objective**. This is the specific skill or behavior the scenario should test (e.g. "De-escalate an upset customer without escalating to a manager").

If it's missing, ask for it. If the objective is vague (e.g. "communication"), ask one clarifying question to sharpen it into something observable and testable before proceeding. Don't invent the objective.

## Step 2: Analyze the objective

Before writing, identify silently:
- The core competency being tested
- What a correct application looks like in practice
- The most common ways people get it wrong (these become your distractor choices)

This analysis drives the quality of the choices. The wrong answers should be plausible mistakes a real person would make, not obviously bad options.

## Step 3: Write the dilemma

Write a short, realistic workplace dilemma (3-5 sentences) that forces the learner to apply the objective. It should:
- Drop the learner into a specific situation with a clear decision point
- Match the context the objective implies (role, setting, stakes)
- End at the moment a choice must be made
- Avoid telegraphing the "right" answer

## Step 4: Build three distinct choices

Create exactly three choices. Make them genuinely distinct, not three shades of the same action. Typically:
- One choice that correctly applies the objective
- Two that represent different, realistic failure modes

Don't label which is correct in the choice text. The feedback reveals it.

For each choice, map out two things:
- **Consequence**: what realistically happens next if the learner picks this. Concrete and specific to the situation, not a generic "this was wrong."
- **Corrective Feedback**: what the learner should take away. For the correct choice, reinforce why it worked. For the others, name the misstep and point toward the better approach without shaming.

## Step 5: Output

Produce the output in this order: first a Markdown table, then a JSON block.

### Table

| # | Choice | Consequence | Corrective Feedback |
|---|--------|-------------|---------------------|
| 1 | ... | ... | ... |
| 2 | ... | ... | ... |
| 3 | ... | ... | ... |

### JSON

```json
{
  "learning_objective": "...",
  "dilemma": "...",
  "choices": [
    {
      "id": 1,
      "choice": "...",
      "consequence": "...",
      "corrective_feedback": "...",
      "is_correct": true
    }
  ]
}
```

Output the dilemma text above the table. Include the `is_correct` flag in JSON only, not in the table, so the table stays usable as a learner-facing artifact.
