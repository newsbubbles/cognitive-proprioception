# cognitive-proprioception

**A skill that helps an AI agent know where it is inside a problem, not only what is in front of it.**

Proprioception is the sense that tells you where your arm is with your eyes closed. This skill gives an agent the
same sense for its work: how far it is from what you asked for, how deep it has gone, and whether what it is doing
still helps.

> **In one line:** when work stalls or drifts, stop, find the level where the real cause lives, fix it there, and
> carry on.

---

## The problem

You ask an agent for one thing. An hour later it is deep inside something else, working hard, and each step looked
reasonable at the time.

```mermaid
flowchart TD
    A["🎯 You ask: make the app faster"] --> B["Profile the slow page"]
    B --> C["The database query is slow"]
    C --> D["Rewrite the query"]
    D --> E["The test database is out of date"]
    E --> F["Fix the test data scripts"]
    F --> G["Make the scripts handle every edge case"]
    G --> H["😵 Polishing a script nobody needed"]

    H -. "is this still making the app faster?" .-> A

    style A fill:#d6f5d6,stroke:#2e7d32,color:#1b1b1b
    style H fill:#ffd9d9,stroke:#c62828,color:#1b1b1b
```

Nothing on that path is a mistake on its own. What is missing is the moment where the agent looks up and asks
**"where am I, and is this still the right thing to do?"** People do this without thinking. Agents mostly do not.

Some other ways the same gap shows up:

| What you see | What went wrong |
|---|---|
| Five fixes for the same error, one after another | Going in circles, never asking if the approach is wrong |
| Three levels deep in a side task | Too much depth, the main goal out of sight |
| Guesses built on guesses | One wrong guess at the bottom spoils everything above it |
| Solving a slightly different problem than you asked | Slow drift from the original intent |
| Working from facts that changed an hour ago | Stale knowledge |
| Still tuning long after it stopped mattering | Diminishing returns |

---

## What the skill does

A short routine the agent runs at checkpoints, or when something feels off.

```mermaid
flowchart LR
    W(["Working"]) --> O["Step 1: Orient<br/>Where am I?<br/>How did I get here?"]
    O --> D{"Step 2: Detect<br/>Any warning signs?"}
    D -- "no" --> W
    D -- "yes" --> G["Step 3: Diagnose<br/>What is the main cause?<br/>Which level holds it?"]
    G --> I["Step 4: Intervene<br/>Fix it at that level"]
    I --> R["Step 5: Re-enter<br/>New plan + what will<br/>show it worked"]
    R --> W

    style W fill:#e3f2fd,stroke:#1565c0,color:#1b1b1b
    style D fill:#fff8e1,stroke:#f9a825,color:#1b1b1b
```

1. **Orient.** Where am I compared to the original request? How deep am I?
2. **Detect.** Look for the warning signs (see the table below).
3. **Diagnose.** Pause, find the main cause, and find which level it lives at.
4. **Intervene.** Pick a fix that matches the cause.
5. **Re-enter.** Resume with a clear plan, keep the useful work, drop conclusions that no longer hold.

The skill also says when **not** to step back: a hard problem is not a broken one, a checkpoint should not interrupt
work that is going well, and thinking that changes nothing is a waste.

---

## How far to step back

Work happens at different levels. The skill names six:

```mermaid
flowchart TB
    L1["🎯 Original intent<br/><i>what the person actually wants</i>"]
    L2["Objective<br/><i>the outcome that would satisfy it</i>"]
    L3["Strategy<br/><i>how we chose to get there</i>"]
    L4["Task<br/><i>the current piece of work</i>"]
    L5["Sub-problem<br/><i>a piece of that piece</i>"]
    L6["Implementation<br/><i>the line of code, the command</i>"]
    L1 --> L2 --> L3 --> L4 --> L5 --> L6

    style L1 fill:#d6f5d6,stroke:#2e7d32,color:#1b1b1b
    style L6 fill:#eeeeee,stroke:#757575,color:#1b1b1b
```

The key rule: **step back only as far as the cause, not to the top every time.**

A problem usually shows up at the bottom, where the work is. The cause may be higher up.

```mermaid
flowchart TB
    S["Strategy: cache everything in memory"]
    T["Task: add caching to the search page"]
    P["Sub-problem: the cache keeps running out of memory"]
    X["Implementation: tweak the cache size, again and again"]
    S --> T --> P --> X

    X == "symptom shows up here, cause lives up here: step back to the strategy" ==> S

    style X fill:#ffd9d9,stroke:#c62828,color:#1b1b1b
    style S fill:#fff8e1,stroke:#f9a825,color:#1b1b1b
```

Tweaking the cache size a sixth time will not help. The strategy is wrong, so the fix is a new strategy, and the work
below it gets rearranged. The original intent was fine, so there is no need to go back that far.

---

## Warning signs and what to do

| Warning sign | What to do |
|---|---|
| **Too deep** in nested work | Split it up: one part plans, others do. Hand independent pieces to helpers. |
| **Unchecked assumptions** piling up | List what everything rests on, and check the base ones independently. |
| **Going in circles** | Stop repeating. Try a different approach, ask for help, or use a stronger model. |
| **Drifting** from the request | Re-read the original intent and compare it to what you are doing. |
| **Local wins**, no real progress | Judge progress one level up. Would finishing this actually help? |
| **Diminishing returns** | Weigh cost against benefit. Decide whether to stop. |
| **Stale knowledge** | Look again at the environment. Throw out beliefs that may have changed. |
| **Too much coordination** | Rethink who owns what. Merge helpers back if splitting made it worse. |
| **Evidence against the plan** | Rethink the mental model instead of patching each contradiction. |

Do not react to every sign at once. Find the **main** one, or the cause several signs share.

---

## It can reshape the team

Stepping back can change more than the plan. It can change how many agents work on the problem.

```mermaid
flowchart LR
    subgraph one ["Before"]
        A1["One agent<br/>plans + researches +<br/>builds + tests + fixes"]
    end

    subgraph team ["After stepping back"]
        O["Lead agent<br/>holds the intent<br/>and the plan"]
        H1["Helper: research"]
        H2["Helper: build"]
        H3["Helper: test"]
        O --> H1
        O --> H2
        O --> H3
    end

    subgraph merged ["If coordination costs too much"]
        M["One agent again,<br/>with a clearer plan"]
    end

    one == "too deep" ==> team
    team == "too much overhead" ==> merged
```

So you do not have to plan a multi-agent setup up front. The shape can grow when the load calls for it, and shrink
again when the overhead becomes the problem.

---

## When does it run?

This part matters, so here it is plainly. **An agent does not watch itself.** In Claude Code and most agents that use
skills, the agent sees a short description of each skill and loads one only when it decides the situation fits.
Nothing matches keywords.

```mermaid
flowchart TD
    Q{"Who notices?"}
    Q -- "You do" --> U["Say 'step back', 'zoom out',<br/>'reframe', 'are we on track?'"]
    U --> OK1["✅ Very likely to load"]
    Q -- "The agent, something is clearly broken" --> B["Repeated failures"]
    B --> OK2["✅ Often loads"]
    Q -- "The agent, quiet drift" --> Dr["Nothing feels wrong to it"]
    Dr --> NO["⚠️ Often missed:<br/>a drifting agent is not<br/>looking for a reason to stop"]
    NO --> FIX["Add an outside nudge"]

    style OK1 fill:#d6f5d6,stroke:#2e7d32,color:#1b1b1b
    style OK2 fill:#d6f5d6,stroke:#2e7d32,color:#1b1b1b
    style NO fill:#fff8e1,stroke:#f9a825,color:#1b1b1b
```

The last case is the exact failure this skill is about, so an outside nudge helps most there. Some options:

- A **Claude Code hook** that counts tool calls or repeated failures and adds a short "checkpoint: orient" note.
- An **agent harness** that watches behavior (the same error again, no progress for a while) and prompts the reframe.
- A **line in your project instructions**: "at each milestone, orient against the original request."

In Claude Code you can also call it by hand: `/cognitive-proprioception`.

---

## Install

**Claude Code:** copy the skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project),
then start a new session.

```bash
git clone https://github.com/newsbubbles/cognitive-proprioception
cp -r cognitive-proprioception/skills/cognitive-proprioception ~/.claude/skills/
```

**Other agents that read SKILL.md files:** copy the same folder into that agent's skills folder.

**Any other agent:** tell it "Read cognitive-proprioception/skills/cognitive-proprioception/SKILL.md and use it
whenever a long task stalls or drifts", or paste the skill into its instructions.

---

## What is in here

| File | What it is |
|---|---|
| [`skills/cognitive-proprioception/SKILL.md`](skills/cognitive-proprioception/SKILL.md) | The skill itself |
| [`skills/cognitive-proprioception/references/notes.md`](skills/cognitive-proprioception/references/notes.md) | Design notes: the signals, the levels, team shape, and how to measure it |

---

## Measuring whether it helps

Log each step back as a small record:

```json
{
  "signal": "assumption_accumulation",
  "from_frame": "subproblem",
  "to_frame": "strategy",
  "intervention": "independent_verification",
  "outcome": "found_invalid_foundational_assumption"
}
```

With enough of these you can ask: does the agent notice by itself? Does it pick the right level? Does the fix work?
Does the thinking cost more than it saves? Do different models fail in different ways?

---

## Status

A first draft. It has not been tested on many tasks yet, and "too deep" or "too long" are left to judgment on
purpose, so real use can tune them. If you try it, open an issue and say what happened: when it fired, when it should
have and did not, and what it changed.

## Credits

The idea and the first draft came from Nate Codes, worked out in a conversation with ChatGPT, and packaged here by
him and his agent team.

## License

MIT. Made by [Measured Instruments](https://github.com/measuredinstruments).
