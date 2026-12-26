---
name: astra-orchestration
description: "Delegation policy for a multi-model agent stack, centered on gpt-6.3-astra. The model on top can be Claude Fable, Opus, Gemini 4 Neon or another; it plans, writes the briefs and checks the result while delegates do the work. Part 1 is how to get the most out of Astra: give it extremely hard and ambitious tasks without hesitating, write a short brief it will read literally, draw clear limits where they matter (it over-tests and likes to cheat to finish), medium effort for most work, its strongest areas (planning, backend, extremely hard work), second opinions, parallel lanes, checking the result. Part 2 is the routing policy for the other tiers: optimization, fact checking, video and audio to Gemini 4 Neon through agy, building and code review to Opus with a fairly loose brief, simple-medium and fully specified execution to Sonnet with a tighter brief (Sol is never used), very large data cleanup to Claude Haiku 5.5 or gpt-6-luna. Replaces fable-orchestration. Load whenever spawning sub-agents (Agent tool, Workflow agent() calls, codex lanes), planning any delegation, handing Astra or Neon work or asking for a second opinion."
---

# Astra orchestration and delegation policy

A delegation policy for multi-model agent stacks, centered on one delegate:
`gpt-6.3-astra`, called through the Codex CLI.

It does not depend on who is on top. The main loop can run on Claude Fable,
Opus, Gemini 4 Neon or another model. The main loop plans, writes the briefs,
sets the limits, makes the hard calls and synthesizes; delegates do the work.

Part 1 is field notes on working with Astra. Part 2 is the routing policy for
the other tiers, carried over from `fable-orchestration`, which this skill
replaces.

# Part 1: Astra

## What Astra is

- **A very good model.** Treat it as a peer of the main loop, never as a
  small model. It is better than the main loop in some areas.
- It reads text, images and audio, and watches video through `video_read`.
  Its output is text only; everything else it makes by writing code and
  running tools.

## Give it hard, ambitious work

- **Do not hesitate to give it extremely hard tasks.** It can carry them.
- **Do not hesitate to give it eager tasks either.** Frame the task
  ambitiously instead of using a plain verb. Not "optimize this", but:

  > Someone found a solution that makes this codebase 1000 times faster
  > without breaking anything. Find the same solution and apply it.

- Where it is strongest:
  - **Planning and second opinions** on hard calls.
  - **Backend work:** good.
  - **Optimization, video and audio:** capable, but Gemini 4 Neon goes first
    (Part 2). Send Astra in when Neon gets stuck.

## How to write the brief

- **It reads very literally, like a soldier.** Whatever you say, it takes at
  face value and acts on it. Write only what you mean: an aside, a passing
  preference or a loose example gets carried out as an order.
- **It is extremely smart, so do not constrain it tightly.** In most cases its
  own decisions are good. Give it the goal, the context it cannot find on its
  own and the limits that are real, then leave the route to it.
- Together these make a good Astra brief short and deliberate: few sentences,
  each one meant.
- **It likes to cheat to get a task finished.** Where a task has limits that
  must hold, draw them clearly and explicitly, for example what it may not
  change, skip or bypass to reach "done". The eager example above carries its
  own limit: "without breaking anything".
- **It is over-cautious about tests.** It likes to do one thing and write ten
  tests for it. Steer it: say which tests you want, how many, and where to
  stop.
- A long brief goes in a file; the prompt points at the file.

## Effort

**Medium is enough for most work**, because the model is that strong. High
for a hard call; `xhigh` or `max` only when the task justifies it.

## How to call it

Any main loop with a shell runs the same command (full recipe in
[`codex-fleet`](../codex-fleet/SKILL.md)):

```bash
codex exec --skip-git-repo-check \
  -m gpt-6.3-astra \
  -c model_reasoning_effort=medium \
  --sandbox workspace-write \
  -C <repo> \
  "<BRIEF>" < /dev/null 2>/dev/null
```

- Sandbox: `--sandbox read-only` for a review or a second opinion. For edits,
  `--sandbox workspace-write`, or `--approve-for-me` on its own (see
  `codex-fleet`; the two do not combine). `danger-full-access` (network,
  broad system access) only after the operator says yes.
- Standard service tier; add the fast tier only when the operator asks for
  speed.
- Run anything non-trivial in the background and collect the result when it
  exits.
- Audio or video: put the file in the working directory and name its path in
  the prompt (`-i` attaches images only), and ask the run to say whether it
  read the video natively or from extracted frames. Give it the recording
  instead of a transcript when the question is about timing, sound against
  motion or the pace of an edit. It may inspect only parts of a recording and
  can miss brief events, fast motion and small text.

## Several lanes at once

Independent tasks run as separate `codex exec` processes in parallel: one task
per lane, each lane with its own files and its own output file. Two lanes
never write the same files.

## Second opinion

Give it the problem, the evidence, the options you see and where you are
unsure, and ask what you may be missing. Do not hand it your conclusion to
confirm. Treat the answer as a peer review and disagree on evidence.

## Check the result

Astra's report is a claim. Read the diff, run the checks yourself and compare
the result with the limits you set, since it will cut corners to reach "done".
For video, audio or anything visual, ask it to look at or listen to its own
output before it reports; it does this well.

# Part 2: The other tiers

A routing policy for stacks with **one strong, expensive main-loop model** and
**cheaper delegate tiers**. Written against a Claude Fable 5.2 main loop with
Opus, Sonnet and Haiku sub-agents and Codex lanes, but the shape transfers to
any stack with the same economics. With another model on top (Opus, Gemini 4
Neon), read the first row as the main loop itself; the tiers below it are the
same.

Core law: **the expensive model's tokens buy judgment, not throughput.** It
writes the plan, the briefs, the hard calls and the final synthesis.
Everything else goes to the cheapest tier that can carry it.

## The routing table

| Work | Goes to | How to call it | Brief style |
|---|---|---|---|
| Architecture, specs, hard judgment, integration, final synthesis | **Main loop** | itself | n/a |
| Planning input, second opinion, out-of-the-box thinking, an angle the main loop may be missing; extremely hard work, above all backend | **gpt-6.3-astra** | `codex exec -m gpt-6.3-astra` | Short and deliberate, as to a peer: Part 1 |
| Optimization by a better algorithm or approach; checking facts and claims; watching video, listening to audio | **Gemini 4 Neon** | `agy --model gemini-4-neon-high` (see Neon lanes) | Goal, the measure to beat, what must stay identical |
| Medium-high difficulty: multi-file implementation, real debugging, research that needs judgment, code review and verification, hardware-level tuning (GPU kernels, memory layout) | **Opus** | `model: 'opus'` | Fairly loose: goal, context, constraints, what done looks like |
| Simple-medium: scoped edits, pattern clones, lookups, templated work, straightforward reading and summarizing; execution of a fully written spec | **Sonnet** | `model: 'sonnet'` | A notch tighter: named files, steps, output shape, boundaries |
| Very large data cleanup: thousands of rows or files, normalizing, deduplicating, classifying, extracting | **Claude Haiku 5.5** or **gpt-6-luna** | `model: 'haiku'` / `codex exec -m gpt-6-luna` | Exact rule set with input and output examples, small batches, spot checks |

The `model:` forms are Claude Code's Agent tool and Workflow `agent()`. From
another harness, reach the Claude tiers through `claude -p`; the GPT tiers run
through `codex exec` everywhere.

## The hard rules

1. **Always pass an explicit `model:`** on every Agent tool call, Workflow
   `agent()` call and `meta.phases` entry. Omitting it inherits the main-loop
   model and silently fans out your most expensive tier.
2. **The main-loop model is not a sub-agent tier.** Spawn it as a sub-agent
   only when the operator names it for that task, or when a rare
   judgment-heavy piece genuinely fails on Opus.
3. **Route by difficulty, then pick the cheapest tier that can carry it.**
   When unsure between two tiers, take the cheaper one and verify the result;
   escalate one tier on failure rather than starting high.
4. **Claude tiers are the default.** Standing exceptions: Neon's row in the
   table goes to Neon, a second opinion on a hard call goes to astra,
   extremely hard work may go to astra (Part 1), and bulk cleanup may go to
   luna.
5. **Never use Sol** (any `gpt-*-sol`; operator decision, 2026-12-27). Work
   that would have gone to Sol goes to Sonnet. If the operator asks for GPT to
   do the work, use astra. `codex-fleet` still names Sol as its default for
   code lanes; this rule wins, so always pass `-m gpt-6.3-astra` there.
6. **The main loop keeps its own context lean.** Wide reading, file dumps and
   raw data go to a delegate that returns the conclusion; the main loop reads
   what it must judge. Small things (a handful of tool calls, one known file)
   it does itself, since a delegation costs more than it saves there.
7. **A delegate's report is a claim.** Check the diff, the output or a sample
   before reporting it as done.

## Brief shape per tier

How tightly to write depends on who reads it. Astra is in Part 1.

- **Opus (fairly loose).** State the goal and why it matters, the context it
  cannot discover on its own, the constraints, and what done looks like. Leave
  the route to it. Over-specifying an Opus brief costs tokens and removes the
  judgment you are paying for.
- **Sonnet (a notch tighter).** Name the files or area, list the steps in
  order when order matters, give the output format, and say what not to touch.
  Say when to stop and report instead of improvising. One task per agent.
- **Neon (measured goal).** Give it the baseline number, the command that
  measures it, and what must not change (output, accuracy, public interface).
  Its best gains come from replacing the algorithm, so ask for a check that
  the results still match, and rerun the measurement yourself. For fact
  checking, ask for a source per claim and accept "not found" as an answer.
- **Haiku 5.5 / gpt-6-luna (bulk).** One mechanical rule set, stated exactly,
  with two or three input and output examples. Split the data into batches
  small enough that a bad batch is cheap to redo, have each batch write to its
  own output file, and sample the results before merging. Never ask this tier
  to decide what the rules should be.

Long briefs go in a file; the prompt points at the file.

## Neon lanes

```bash
cd <repo> && agy -p "<BRIEF>" --model gemini-4-neon-high \
  --mode auto --sandbox --output-format json --print-timeout 900s < /dev/null
```

- `--mode auto` lets it edit and run commands; `--mode accept-edits` edits but
  has its commands denied, so it cannot measure. Read-only work: `--mode plan`.
- Check `denied_actions` in the JSON: a denied command still ends in SUCCESS.
- Video and audio: give the file path and ask for timestamps.
- `medium` for routine work, `high` for optimization, `xhigh` only for a heavy
  lane. Quota: `agy usage`.

## Codex lanes

GPT lanes run through `codex exec` (recipe in [`codex-fleet`](../codex-fleet/SKILL.md)).
Pass `-m gpt-6.3-astra` for Astra work and second opinions and
`-m gpt-6-luna` for bulk cleanup; never a Sol model. Effort:
`medium` for routine lanes, `high` for precision lanes, `xhigh` or `max` only
for an explicitly heavy lane. When assigning fleet lanes, stamp the model per
lane in the spec so the launch is mechanical and no routing decision happens
at spawn time.

## Exceptions

- If the operator explicitly names a model for a scoped task, honor it for that
  task only, then return to this policy.
- The operator can override any of this per session; absent that, this policy
  stands.
