# Measuring with journeys

## Contents

- What one measurement is
- Before every measurement
- Launching the journeys
- Waiting for the runs
- Saving each run
- Runs that never reached the site
- The files

## What one measurement is

One journey per prompt and repeat, each with every agent of the loop. A journey sends one prompt to
each agent once, and each agent's answer is one run. So a measurement is prompts x agents x repeats
runs: 3 prompts, 3 agents and 1 repeat is 9 runs, and 3 repeats is 27. Every measurement of the loop
sends the same prompts, word for word, to the same agents, the same number of times (`intents.json`,
frozen in step 2). Otherwise the before and after measure different things.

This skill doesn't create intents in Ora Studio and never calls `ora intents` or `ora goals`. The
prompts, the ground truth and the results all live in `improve-for-agents/<host>/`, and judges you start
label the answers (`judge.md`).

## Before every measurement

1. Check that the site answers at its public address: fetch the home page and each page the facts come
   from. (A plain fetch of a `.md` can 404 while agents get it: Front may serve Markdown only to
   agents.) If one fails, stop and tell the person: a measurement now would measure the outage, not
   the content.
2. `ora usage`: tell the person the runs this measurement takes and what is left, and ask. For the
   baseline, the step 2 checkpoint is that ask when its yes approved the run count (`SKILL.md`, step 2).
   Measure only on a yes.
3. Check the hashes of `intents.json` and of this measurement's ground truth (`ground-truth.json`, or
   `ground-truth-<n>.json` after a publish) against the plan file (`intents.md`, "Freezing"). When one
   differs, stop.
4. When an earlier measurement had runs that never reached the site, offer one journey with one prompt
   first, with its cost, and measure once each agent gets through.

## Launching the journeys

For each prompt, write its body and launch it, once per repeat. A journey has no repeat setting: launch
the same body again, as a new journey. Launch every prompt for repeat 1, then every prompt for repeat
2, and so on: if the launches stop halfway, the repeats before that are complete.

```json
{
  "goal": "<the prompt, exactly as frozen in intents.json>",
  "agents": [
    { "harness": "claude-agent-sdk", "model": "claude-sonnet-5" }
  ],
  "targetDomain": "<host>"
}
```

```bash
ora journeys create --file journey-P1.json --json
```

It answers `journeyId` and one `runIds[]` entry per agent, in the order of `agents`. Save each one in
`results-<n>/journeys.json` with its prompt id and repeat number at once: the run ids are the only way back to the
answers. Launch every journey before you wait. A 402 means that journey's runs would exceed the plan's
quota: it didn't start, but the ones launched before it did. Stop launching and tell the person which
repeats are complete. A measurement with fewer repeats than the other side is not like for like.

`agents` are harness and model pairs from `ora agents` with `available: true`. Keep the same list, in
the same order, for every measurement of the loop.

## Waiting for the runs

Every run is a real agent, so it takes from seconds to minutes. Check each journey every 30 seconds or
so with `ora journeys get <journeyId> --json`, and read nothing until its `status` is `completed` and
every `agents[]` entry has a `finishedAt`. Each entry also has the agent's `status`, and Ora's own goal
check: `reachedGoal`, `taskSatisfied` and `verdict`. It says whether Ora thinks the agent got
somewhere, not whether the answer holds the facts, so it is never a label.

## Saving each run

`ora journeys get` holds no answer text. The answer is in the run's trajectory, its full record of
steps. For each run id:

```bash
ora studio runs trajectory <runId> --json > results-<n>/runs/<promptId>-<agent>-r<repeat>.json
```

A 403 with `INSUFFICIENT_SCOPE` and `runs:read` means the sign-in can't read runs: stop and go back to
"Before you start" in `SKILL.md`. Never judge from `ora journeys get` alone.

What the trajectory holds:

- `steps[]`, in order. The **answer** is the last step with `"type": "text"` that is not reasoning:
  its `kind` is `"text"` or `"output"`, depending on the harness. Steps with `"kind": "reasoning"` are
  the agent thinking aloud, not its answer.
- The **pages it read**: steps with `"type": "tool_call"` and `"action": "fetch"`. Each has the `url`
  and `url_path`, `input.prompt` (what the agent looked for there) and `output` (what its fetch tool
  returned to it: the page's text, a summary of it, or nothing recorded, depending on the agent).
- `status_profile` (`count_4xx`, `count_5xx`) and `friction_proxies.error_responses`: fetches that
  failed.
- `finalized`: `false` means the trajectory is not complete yet. Fetch it again later.

## Runs that never reached the site

Before judging, set apart the runs whose agent never got the site's pages: no fetch step on the site's
host, every fetch on it failed (4xx or 5xx), or the answer says the site timed out or could not be
reached. These runs measure an outage, not the Markdown.

- Leave them out of the judging, and list them in `summary.json` with the reason.
- Count them per agent and measurement, and show them as their own finding: "4 of 6 runs by Claude
  Haiku could not reach the site".
- Leave them out of content findings, and never credit or blame an edit for them. When their number
  differs between two measurements, say the comparison is not like for like, and offer to measure again
  once the site answers.

## The files

Everything for measurement `<n>` (1 for the baseline) goes in `improve-for-agents/<host>/results-<n>/`:

- `journeys.json`: each prompt id and repeat with its `journeyId`, its run ids by agent, and when it was
  launched
- `runs/`: each run's trajectory, one file per prompt, agent and repeat
- `judging/`, `verdicts.json` and `summary.json`: the judging (`judge.md`)

A later measurement reads them there for the comparison, and a later visit for the next loop.
