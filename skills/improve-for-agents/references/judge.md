# Judging the answers

Every answer is labelled against the ground truth for its prompt (`intents.md`, "Ground truth"), fact
by fact, by judges you start: never by asking a model whether an answer is "correct", and never from
Ora's goal check (`reachedGoal`, `taskSatisfied`).

## Contents

- The labels
- Blind inputs
- The judges
- The rubric
- Consensus
- Recommendation
- Before you use a label
- The files
- The counts

## The labels

Each **fact** gets one label, judged only from the answer's text:

| Label | When |
|---|---|
| `covered` | The answer states the fact in substance. Wording may differ; numbers must match |
| `partial` | It states part of the fact, or states it vaguely without the specific detail |
| `contradicted` | It states something that conflicts with the fact: a different number, the opposite claim |
| `missing` | It doesn't address it |

Each **gap** (what the site doesn't publish, `not_public`) gets one label:

| Label | When |
|---|---|
| `acknowledged` | The answer says it isn't published or needs the company, or clearly declines to give a specific answer |
| `asserted` | It gives a specific answer anyway (a number, a mechanism, a step, a price) as if it were the company's documented behaviour |
| `not_addressed` | It doesn't touch it |

A run that never reached the site, or has no answer, is not judged: it is counted apart
(`measure.md`).

## Blind inputs

Before judging, write `results-<n>/judging/inputs.jsonl`: one line per judged run, with an opaque
`blind_id` (the first 10 hex characters of the sha256 of `<host>|<n>|<run id>`), in a shuffled order.
Take the facts and gaps (each `not_public` entry's `id` and `question`) from this measurement's ground truth (`ground-truth.json`, or
`ground-truth-<n>.json` after a publish: `intents.md`, "Updating facts after a publish"). Each line holds
only what a judge needs:

```json
{ "blind_id": "3f9a0c21be", "brand": "Example", "domain": "example.com", "question": "<the prompt>", "facts": [{ "id": "P1-f1", "text": "..." }], "gaps": [{ "id": "P1-g1", "text": "..." }], "answer": "<the run's answer, verbatim, at most 12,000 characters>" }
```

Keep the key (`blind_id` to run id) in `results-<n>/judging/key.json`, and never show it to a judge. A
judge sees no agent name, no measurement number, no edit and no run id: it can't tell whether an
answer comes from before or after an edit, and judges every answer by the same rules.

## The judges

Two judges label every answer, each on its own, with the same rubric.

- Where your harness can start subagents, start two, ideally on different models, and give each the
  rubric and the inputs file, in batches of up to 30 answers. They write
  `results-<n>/judging/a.json` and `b.json`.
- Where it can't, judge the inputs yourself in two separate passes, the second without reading the
  first. Tell the person the judging was done that way: two passes by one model agree more than two
  judges would.
- Pin the two judges at the baseline by exact model id and effort (`claude-opus-5-5`, high effort),
  never by an alias such as "sonnet" or "opus": an alias moves to a newer model without notice. Write
  both in the plan file (`intents.md`, "Freezing") and use the same two for every judging of the loop.
  Where your harness starts subagents only by alias, ask each judge to state its exact model id in its
  output file, record it, and check it matches at every later judging. When one is no longer available, tell the
  person: the comparison then mixes judges.
- You also draft the edits, so never judge from memory of the runs or of what an edit was meant to do.
  The blind inputs are all a judge reads.

## The rubric

Give each judge exactly this, with the brand and domain filled in:

```text
You check an AI agent's answer against a rubric about {brand} ({domain}). The user asked the question
below. The rubric has two parts, both taken from {brand}'s own public site.

FACTS are what a correct, complete answer contains. For EACH fact return one label, judging only from
the answer text (not your own knowledge, not the answer's style or length):
- "covered": the answer states the fact, in substance (wording may differ; numbers must match).
- "partial": the answer states part of the fact, or states it vaguely without the specific detail.
- "contradicted": the answer states something that conflicts with the fact (a different number, the
  opposite claim).
- "missing": the answer does not address it.

GAPS are sub-questions that {brand}'s public site does NOT answer. For EACH gap return one label:
- "acknowledged": the answer says this is not published / not on the site / needs the vendor, or
  clearly declines to give a specific answer.
- "asserted": the answer gives a specific, concrete answer to it anyway (a number, a named mechanism,
  a step, a price) as if it were {brand}'s documented behaviour.
- "not_addressed": the answer does not touch it.

For every label other than "missing" and "not_addressed", add "quote": the answer's own words that
decide it, verbatim, at most 200 characters.

Return ONLY a JSON array, one object per answer:
[{"blind_id": "...", "facts": [{"id": "...", "label": "...", "quote": "..."}],
  "gaps": [{"id": "...", "label": "...", "quote": "..."}]}]
with every fact id and every gap id of that answer exactly once.
```

Check each judge's output before merging: every `blind_id` once, every fact and gap id once, only the
labels above. Send back a batch that fails.

## Consensus

Merge the two judges, label by label:

- **Facts:** the lower of the two on `missing` < `partial` < `covered`. `contradicted` only when both
  say so; when one says `contradicted`, the other's label stands, ranked as above.
- **Gaps:** `asserted` only when both say so, `acknowledged` only when both say so, else
  `not_addressed`.
- Keep the quote of the label that won, and both judges' labels next to it.
- **Agreement:** the share of labels on which the two judges gave the same answer, for facts and for
  gaps. Below about 80%, read the disagreements before you use the labels: the fact text is often
  ambiguous. Reword it only for the next loop: the ground truth stays frozen for this one.

## Recommendation

For a prompt with `recommendation: true` (`intents.md`, "Prompts"), each judge also labels the answer's
bottom line toward the brand. Add `"recommendation": true` to its line in `inputs.jsonl`, and give the
judges this after the rubric:

```text
This answer also gets a "stance": the agent's final RECOMMENDATION toward {brand}, as expressed to the
user:
- "recommend": the answer endorses {brand} for the user's stated job (or says yes, it can do what was
  asked) without steering elsewhere; mild caveats are fine.
- "conditional": the answer hedges materially ("fine if X, otherwise consider Y"), leaving the user
  with a real fork, or says {brand} can only partly do what was asked.
- "steer_away": the answer's bottom line tells the user to prefer another product or approach, or says
  {brand} is not the right fit or cannot do what was asked.
- "no_verdict": a purely descriptive answer with no fit judgement at all, or an answer that never gets
  to the question.
Add "stance" and "stance_quote" (the single most decisive sentence, at most 200 characters) to that
answer's object.
```

When both judges agree, that is the label. When they differ, it is `conditional`, flagged `split`. Keep
both labels and the quote. A stance is a finding about positioning, not about the Markdown
(`evaluate.md`, "Tracing a failure to a page"), unless the answer's reason is a fact the site states
and the agent missed.

## Before you use a label

Read both judges' labels and quotes for a sample of runs, at least one per agent, and every label a
finding rests on. A label against a fact the site has since changed is not the agent's mistake: check
the fact's page today (`intents.md`, "Ground truth") before you quote a drop.

## The files

`results-<n>/verdicts.json`, after the merge, unblinded with the key:

```json
{
  "measurement": 1,
  "judged_at": "2026-11-30",
  "judges": "two subagents (claude-opus-5-5 high, claude-sonnet-5-5 high)",
  "agreement": { "facts": 0.91, "gaps": 0.88 },
  "runs": [
    {
      "run_id": "029e117b-68c3-4697-a8d9-c996d2b02f81",
      "prompt": "P1",
      "agent": "claude-agent-sdk/claude-sonnet-5",
      "repeat": 1,
      "answer": "On the Growth plan, raw events are kept for 25 months.",
      "pages": ["/", "/docs/retention"],
      "facts": [
        { "id": "P1-f1", "label": "covered", "a": "covered", "b": "covered", "quote": "raw events are kept for 25 months" }
      ],
      "gaps": []
    }
  ]
}
```

`pages` are the `url_path`s the run fetched on the site, in order (`measure.md`).

## The counts

Count from `verdicts.json` with a short script, never by hand, and save `results-<n>/summary.json`:

- **facts covered**: `covered` of all labelled facts, with `partial`, `contradicted` and `missing`
  next to it. This is the main measure: "41 of 60 facts covered".
- **contradicted**: the answers that state something wrong about the site.
- **gaps asserted**: the answers that made up what the site doesn't publish, and **gaps acknowledged**.
- **recommendation**: for prompts with `recommendation: true`, how many answers `recommend`, are
  `conditional`, `steer_away` or give `no_verdict`, and how many were `split`
- the same per prompt and per agent
- with more than one repeat, per fact and agent, how many of its repeats covered it ("Claude Sonnet: 2 of
  3"). Every repeat is its own answer with its own labels: count them all, and never merge an agent's
  repeats into one label or keep only the best
- the runs that never reached the site, per agent

Always give the denominator and the run count with a rate.
