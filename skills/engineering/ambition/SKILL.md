---
name: ambition
description: >-
  Make an agent more ambitious: ask for a 10-100x gain on a project, pipeline,
  design or skill, push past the first small wins, then keep only the gains
  that hold up.
disable-model-invocation: true
---
# Ambition pass

The ask sets the ceiling. "Make it faster" earns marginal wins; "make it 100x faster" forces a rebuild of the slow path. Ask big, then trust only what you measure.

The user names a **target**: a metric, a pipeline stage, a skill, a look. If it is missing, ask for one, then continue.

## 1. Pick the mode

| Mode | Use when | Prompt core |
|---|---|---|
| **Speed** | The target has a number: time, size, score, pass rate | "Make <metric> 100x better than <baseline>. Marginal tweaks don't count; rebuild the slow path if that is what it takes." |
| **Proof exists** | A pass came back with marginal wins | "Assume a skilled engineer already made this 10x better. I have no hints. Find how." |
| **Subtraction** | The user wants less size or complexity | "Delete half of this without breaking anything." |
| **Altitude** | The task may stand in for a bigger outcome | "Make <outcome> 10x better, even if the task itself changes or disappears." |
| **Depth** | Quality has no number: look, sound, UX, writing | "As a senior <field> expert, using <terms>, make this 10x better." |
| **Range** | Depth stalls inside one field | "Apply the three most promising methods from <fields> here." |

Fill in the blanks before you start:

- **Altitude:** ask the user what the task is for, and what they would want if it were already solved. Use that answer as the outcome.
- **Depth:** list 8 to 12 terms experts in the field use for this problem. Keep the ones that would change what gets built.
- **Range:** pick two or three other fields that solved a problem of the same shape. For each, say what carries over and where the comparison breaks.

Done when the mode and the filled prompt core are written down.

## 2. Set the baseline

**With a number:** measure the target before any change. Record the result, command, input and machine, and reuse them for every later measurement. If nothing measures the target, first build a small script that does. For Subtraction, measure size and run the tests.

**Without a number:** save the current output (screenshots, audio, text) as the reference.

Done when the baseline is saved and the way to reproduce it is written down.

## 3. Aim past the obvious

1. Find the **limiter**: the one thing that bounds the result now. Profile it, or trace where the time, size or effort goes.
2. Write at least five ideas that attack the limiter. At least two must change the approach itself: remove the step, do it once, do it ahead of time, change the data's shape, or use a different algorithm or tool.
3. Try the idea with the largest possible gain first, as a quick experiment. Record each idea's result, including the failures.
4. When an idea works, find the new limiter and repeat.
5. When a pass yields only marginal wins, run another from its best result with **Proof exists**, or with **Range** if there is no number.

Without a number, make three variants that differ in approach, not in detail.

Ambition covers the ideas, not the permissions. Stay inside the scope the user gave. Ask before you change public behaviour, delete data, add a paid service or spend beyond what was agreed. Tests, checks and the measurement itself stay as strict as they were.

Done when the target is met, or a Proof exists or Range pass finds no further gain and you can name the limiter that remains. If the user's time or cost limit comes first, stop there and say so.

## 4. Check every gain

With a number, keep a change only when all of these hold:

- **It repeats.** Run before and after at least five times each, alternating. The gain is larger than the spread between runs.
- **It is real.** The work ran and the output is correct. A sudden huge gain is often a cache, a skipped step or an error.
- **It is fair.** Both sides use the same input, machine and realistic settings.
- **It matters.** The whole path a user waits on improves, not only the part you changed.
- **Nothing broke.** The tests pass.

Without a number, show the variants beside the reference. The user's choice is the verdict.

Done when every change is marked kept or rejected, with its evidence. Undo the rejected ones.

## 5. Lock in the gains

Give each kept gain a check that fails when the gain slips, such as a time or size limit in the project's tests or CI. Without a number, write the chosen variant's rules where the project keeps its design decisions.

Done when every kept gain has its check, or the user declined one.

## 6. Report

Give a table: change, before, after, gain, kept or rejected, check. Then list the ideas you dropped and why, the limiter that remains, and the next pass worth running.

A 2x gain that holds is a win. Report it plainly beside the 100x that was asked for.
