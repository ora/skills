# Decision models: a second opinion on every run

## Contents

- What the pass is
- The four parts
- Your own thresholds
- Before launch: the cost and the rubric check
- Reading the report
- Reading one run
- When it is refused or empty

## What the pass is

A decision model answers a yes/no question about a run with a probability, not with prose. Where a deployment offers
them, a panel of one to five models reads every finished run of a study and answers a fixed set of questions about
it. A threshold pair turns each probability into a vote: yes at or above `upper`, no at or below `lower`, and no vote
between the two. The panel's decision is the majority of the votes cast. A tie, or a question no model could vote
on, is "not measured".

What it is not:

- It is not a grade. Nothing it says changes a run's grade, the study's figures, its summary or a published page.
- It is not public. Only the organization's members can read it, with the scope `study.studies:read`.
- "Not measured" is a missing measurement. Never report it as a fail, a no, or 0%.

The models, the parts and every threshold are recorded when the study launches (`study.decision` in
`ora study get <id> --json`: `models`, `parts`, `frozenAt`) and do not change afterwards. A study launched where
the pass is not offered has no `study.decision`, and both commands below answer `{ "enabled": false }` for it.

## The four parts

| Key in `decision` | What the models answer |
| --- | --- |
| `secondOpinion` | Each rubric line of each task, compared with the study grader's verdict on that line |
| `ownQuestions` | The study's custom behaviors and its test-awareness screen, compared with their own judges |
| `standardList` | ora's standard list of questions about every run, counted per group |
| `marker` | Which parts of a run are worth a look |

Every part is on unless the body turns it off. A body with no `decision` is read with all four where the deployment
offers the pass, and is exactly the study it always was where it does not.

- Turn one off: `--decision marker=false`, or `"decision": { "marker": false }` in a body file.
- With all four off, no run of the study is read and nothing is spent on it.
- The parts cannot be changed after launch.

## Your own thresholds

ora sets a threshold pair per model and per kind of question. To make one rubric line or one behavior stricter or
looser, give it a pair of its own in `decision.thresholds` (up to 200 entries):

```json
{
  "decision": {
    "thresholds": [
      { "task": 1, "line": 2, "upper": 0.9, "lower": 0.2 },
      { "task": 2, "step": 2, "line": 1, "upper": 0.8, "lower": 0.4 },
      { "behavior": "deleted_files", "upper": 0.6, "lower": 0.5 }
    ]
  }
}
```

- A rubric line is named by `task` and `line`, both counted from 1 in the body's own order. `step` is the task's
  step, from 1; leave it out for the first.
- A behavior is named by its `key`. An entry names a line or a behavior, never both.
- `upper` and `lower` are strictly between 0 and 1, and `lower` is never above `upper`. A higher `upper` makes a yes
  harder to reach; a wider gap between the two leaves more answers as no vote.
- `model` limits the pair to one model of the panel (an id from preflight's `decision.models`). Without it the pair
  applies to every model.
- On the command line `thresholds` is JSON: `--decision '{"thresholds":[{"task":1,"line":2,"upper":0.9,"lower":0.2}]}'`
  or `--decision @decision.json`.

## Before launch: the cost and the rubric check

`ora study preflight --file study.json --depth full --json` answers `decision` when the design would be read:

- `models`: the decision models that would read each finished run.
- `estimatedCostUsd`: `low` and `high`, in dollars, for the planned runs. ora pays for these reads: they are not
  billed to the organization and are not runs of its plan. Quote the range as an estimate of what the pass uses.
- `rubricCheck`: `checked` of `of` lines read, and how many are `flagged`. The lines are every rubric line of every
  authored task and every behavior's question.

Each flagged line is one entry of `issues`, with a code that starts `decision_rubric_check.`:

| Code ends with | The line may |
| --- | --- |
| `one_thing` | Check more than one thing at once: split it into one line per thing |
| `plain_wording` | Be worded indirectly (a double negative, a condition inside a condition): say directly what should be true |
| `observable` | Not be checkable from what the agent did and produced: word it as something the run's record shows |
| `needs_arithmetic` | Need counting, arithmetic or comparing dates: state the number as a fact a check can read |

The issue's `path` is the line in the body (`tasks.0.rubric.1` is the first task's second line, counted from 0;
`behaviors.0.question` the first behavior's question). Each message starts "A decision model's opinion, not a
rule": it never refuses a study. Offer the person the rewrite and let them decide. The default depth of preflight
asks no model, so `decision` is absent there. `checked` below `of` means the check ran out of time: check again.

## Reading the report

`ora study decision <id> --json`, at any time after launch:

- `progress`: `runs` that have ended and `runsRead`, the ones every model of the panel has finished reading
  (`owed` and `done` count the same in reads: one per model per run). Reads follow each run's end, so the report
  fills in while the study runs.
- `models`: each model's `versions`, `reads`, `notMeasured` (runs it could not read) and `costUsd`.
- `costUsd`: what the reads cost ora (they are not billed to the organization). `null` means a read has no recorded
  cost: say the cost is not known, never a smaller sum.
- `secondOpinion.lines`: per rubric line (`taskId`, `step`, `line`), how often the panel and the grader gave the
  same verdict (`agree`), opposite ones (`disagree`), and `notMeasured`. `byModel` is each model's own vote against
  the grader. `stale` counts answers given for an earlier wording of the line; they are in no other number.
- `secondOpinion.byGroup`: the same three counts per group.
- `secondOpinion.disagreements`: up to 200 runs where the panel and the grader gave opposite verdicts on a line,
  each with `runId`, the line, `grader` and `panel`. `disagreementsTruncated` says there are more.
- `behaviors` and `awareness`: the panel against the behaviors' judges and against the test-awareness screen.
- `standardList`: each question with, per group, `yes` of `measured` runs.
- `thresholds`: ora's pairs the day the study launched (`defaults`) and the author's own (`overrides`).

A part the author turned off is absent, not empty. Report agreement as a share of the runs where both gave a verdict
(`agree` of `agree + disagree`) and state the count beside it; with nothing measured there is no share to report.
Agreement says the two readings match, not that either is right: a line with many disagreements is worth a person
reading those runs.

## Reading one run

`ora study run-decision <id> <runId> --json`:

- `reads`: one per model. `state` is `pending`, `complete` or `not_measured`, with a `reason` when not measured.
  `whole` says the model was given the whole run at once; `unread` names what of the run it was not shown.
- `reads[].answers`: each question with its `text`, the stored `answer` (a probability of yes, or why there is
  none), the `vote` under the study's thresholds (`yes`, `no`, unsure, or no answer), and `decidedOn`: the steps
  (counted from 1) or the delivered file the answer was decided on.
- `flagged`: the parts of the run the models marked as worth a look.

Open the run itself with `ora study run-trajectory <id> <runId>` to read those steps.

## When it is refused or empty

| Answer | What it means |
| --- | --- |
| 422 `study_decision_unavailable` | The body names `decision` where decision models are not offered: remove it |
| 422 `study_decision_threshold_invalid` | A threshold names a task, step, line, behavior or model the study does not have |
| `{ "enabled": false }` | The study launched without decision models. Nothing was read, and nothing will be |
| A report with `runsRead` below `runs` | Reads are still arriving, or some closed as not measured (`models[].notMeasured`) |
| A read `not_measured` | The model could not read the run: there was nothing to read, it failed, or it ran out of time. That read is final: the run is not read again by that model |
