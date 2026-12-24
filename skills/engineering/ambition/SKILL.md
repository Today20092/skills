---
name: ambition
description: >-
  Ambitious prompting: ask for a 10-100x gain on a project, pipeline or skill,
  run it as a long job, then keep and lock in only the gains a benchmark proves.
disable-model-invocation: true
---
# Ambition pass

The ask sets the ceiling. "Make it faster" earns marginal wins; "make it 100x faster" forces a rebuild of the slow path. Ask big, then trust only what you measure.

The user names a **target** (a metric, a pipeline stage, a skill, a look). Missing target: ask for one, then continue. This skill sequences other skills; load each where a step names it. If one is not installed, do its step yourself from the description here and say so in the report.

## 1. Pick the mode

| Mode | Use when | Prompt core |
|---|---|---|
| **Speed** | The target has a number: time, size, score, pass rate | "Make <metric> 100x better than <baseline>. Marginal tweaks don't count; rebuild the slow path if that is what it takes." |
| **Proof exists** | A Speed pass came back with marginal wins | "A skilled engineer already made this 10x faster. I have no hints, but it exists. Find it." |
| **Subtraction** | The target is size or complexity | "Delete half of this without breaking anything." Candidates from `ponytail-audit`; the test suite is the measure. |
| **Altitude** | The task may be a proxy for a bigger outcome | Ask what the task is for (`grilling`; `ux-intent` or `workflow-review` for a user flow), then: "Make <outcome> 10x better, even if the task itself changes or disappears." |
| **Depth** | Quality target with no number (look, sound, UX, writing) | Run `reframe` for the field's expert terms, then: "As a senior <field> expert, using <terms>, make this 10x better." |
| **Range** | Depth stalls inside one field | Use `reframe`'s neighbouring fields: "Apply the three most promising methods from <fields> here." |

Numbered target: Speed, then Proof exists. Fuzzy target: Altitude or Depth, then Range. Pick Subtraction when the user asks for less.

Done when the mode and the filled prompt core are written down.

## 2. Baseline

Numbered target: measure it on the current commit, with the command, input and machine you will reuse afterwards. Record the command and the number. No measure exists: build one with `diagnosing-bugs` phase 1 (a tight feedback loop), aimed at the metric instead of a bug.

Fuzzy target: save the current output (frames, audio, screenshots) as the reference.

Done when the baseline number or reference output is saved and the command to reproduce it is known.

## 3. Run long

Run the pass off the main thread (`hydra` routing and the host's delegation rules). Brief it with: the filled prompt core, the baseline, the measure command, the repo's test command, and "report each change with its measured gain; list every idea tried and dropped." Fuzzy target: ask for three throwaway variants (`prototype`), not one answer. Each later pass starts from the previous pass's result and gets the Proof exists or Range prompt.

Competing attempts: only when the user asks, run the same brief on two or three providers at once (`council`'s provider spread) and keep the best gain that holds. It costs a multiple of one run.

Done when each pass returns a change list with a measured gain per change, or the variants.

## 4. Verify

Run `benchmark-checklist` on every claimed gain. Keep a change only when its gain reproduces against the baseline and tests and output stay correct. Fuzzy target: show the variants beside the reference; the user's pick is the verdict.

Done when every change is marked kept or rejected, each with its evidence.

## 5. Lock in

For each kept gain, add the guardrail `trust-ladder` names for it: usually a performance budget or size check in CI that goes red when the gain slips. Fuzzy target: record the chosen variant's rules where the project keeps design decisions.

Done when every kept gain has a check that would catch its regression, or the user declined one.

## 6. Report

A table: change, before, after, x factor, kept or rejected, guardrail. Then the ideas dropped, and the next pass worth running with its mode. A held 2x is a win; report it plainly beside the 100x that was asked for. End with one line on which mode earned the gains, so `retro` can tune this skill.
