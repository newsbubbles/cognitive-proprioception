# cognitive-proprioception

A skill that helps an AI agent know where it is inside a problem, not only what is in front of it.

Proprioception is the sense that tells you where your body is without looking. This skill gives an agent the same
sense for its work: how far it is from what you asked for, how it got here, how deep in a sub-task it is, and whether
what it is doing still helps.

## The problem it is for

If you work with coding agents or other long-running agents, you have seen this:

- The agent fixes the same error five ways in a row and never asks whether the approach is wrong.
- It goes three sub-tasks deep and polishes something that does not matter to your goal.
- It stacks guesses on guesses, and one wrong guess at the bottom spoils everything above it.
- It slowly drifts until it is solving a different problem than the one you gave it.
- It keeps working from facts it read an hour ago that are no longer true.
- It keeps going long after more effort stopped paying off.

Each step looks reasonable on its own. What is missing is the step back: "where am I, and is this still the right
thing to do?" People do this without thinking. Agents mostly do not, unless someone tells them to.

## What the skill does

It gives the agent a short routine:

1. **Orient.** Where am I relative to the original intent? How did I get here? How deep am I?
2. **Detect.** Look for warning signs: going too deep, going in circles, unchecked assumptions piling up, drifting
   from the intent, local wins that do not move the real goal, diminishing returns, stale knowledge, too much
   coordination overhead, evidence that contradicts the plan.
3. **Diagnose.** Pause the stuck path, find the main cause, and find which level holds that cause.
4. **Intervene.** Pick a fix that fits the cause: verify the base assumptions, change approach, split the work across
   helpers (or merge helpers back into one agent), refresh what it knows, or stop.
5. **Re-enter.** Resume with a stated diagnosis, a revised plan, and the evidence that will show it worked. Keep the
   useful work and drop the conclusions that no longer hold.

The levels, from widest to narrowest, are: original intent, objective, strategy, task, sub-problem, implementation.
The key rule is to **step back only as far as the cause**, not to the top every time. A bad sub-problem may only need
a new strategy. A wrong objective needs more.

The skill also says when *not* to act: complexity alone is not a problem, a checkpoint should not interrupt work that
is going well, and reflection that changes nothing is a waste.

## When it runs (be honest with yourself about this part)

An agent does not watch itself. In Claude Code and in most agents that read skills, the agent sees each skill's name
and description, and loads the full skill only when it decides the situation fits. Nothing matches keywords for it.

That gives two cases:

- **You ask for it.** Say "step back", "zoom out", "reframe", "are we still on track?" or "you're going in circles".
  The description names these phrases, so the agent will very likely load the skill. In Claude Code you can also type
  `/cognitive-proprioception`.
- **The agent notices by itself.** This works when something is clearly wrong, like repeated failures. It works less
  well for quiet drift, because an agent that has drifted is not looking for a reason to step back. That is the exact
  failure this skill is about.

For the second case, a signal from outside the agent works best. Some ways to get one:

- A Claude Code hook that counts tool calls or repeated failures and adds a short "checkpoint: orient" note.
- An agent harness that watches behavior (the same error again, no progress for a while) and prompts the reframe.
- A line in your project instructions: "at each milestone, orient against the original request."

## Install

**Claude Code:** copy `skills/cognitive-proprioception` into `~/.claude/skills/` (for all projects) or
`.claude/skills/` (for one project). Start a new session and the skill shows in the list.

```bash
git clone https://github.com/newsbubbles/cognitive-proprioception
cp -r cognitive-proprioception/skills/cognitive-proprioception ~/.claude/skills/
```

**Other agents that read SKILL.md files:** copy the same folder into that agent's skills folder.

**Any other agent:** tell it "Read cognitive-proprioception/skills/cognitive-proprioception/SKILL.md and use it
whenever a long task stalls or drifts", or paste the skill into its instructions.

## What is in here

- `skills/cognitive-proprioception/SKILL.md`: the skill.
- `skills/cognitive-proprioception/references/notes.md`: the design notes. These cover the table of each warning sign
  and its fix, how far to step back, how stepping back can change the shape of an agent team, and how to measure
  whether the skill helps.

## Measuring whether it helps

The notes suggest logging each step back as a small record:

```json
{
  "signal": "assumption_accumulation",
  "from_frame": "subproblem",
  "to_frame": "strategy",
  "intervention": "independent_verification",
  "outcome": "found_invalid_foundational_assumption"
}
```

With enough of these you can ask: does the agent notice by itself, does it pick the right depth, does the fix work,
and does the reflection cost more than it saves? Different model families may fail in different ways.

## Status

This is a first draft. It has not been tested on many tasks yet, and the thresholds for "too deep" or "too long" are
left to judgment on purpose, so real use can tune them. If you try it, open an issue and say what happened: when it
fired, when it should have and did not, and what it changed.

## Credits

The idea and the first draft came from Nate Codes, worked out in a conversation with ChatGPT, and packaged here by
him and his agent team.

## License

MIT. Made by [Measured Instruments](https://github.com/measuredinstruments).
