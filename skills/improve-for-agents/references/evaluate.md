# Read, trace, find and compare

## Contents

- Reading the results
- Runs that never reached the site
- Tracing a failure to a page
- Check the claim before it goes in
- Findings
- Compare: before and after in the chat
- Noise
- Look for gaps again
- What next

## Reading the results

Everything comes from `improve-for-agents/<host>/results-<n>/`, where `<n>` is the measurement's place in
the loop (1 for the baseline):

1. `summary.json`: facts covered, contradicted and missing, gaps asserted and acknowledged, per prompt
   and agent, and the runs that never reached the site (`judge.md`, "The counts").
2. `verdicts.json`: every answer verbatim, the pages it fetched, and each fact's and gap's label with
   both judges' labels and the quote.
3. `runs/*.json`: each run's trajectory, for tracing (`measure.md`, "Saving each run").

## Runs that never reached the site

Set them apart before tracing anything (`measure.md`, "Runs that never reached the site"). They measure
an outage, not the Markdown: show them as their own finding, and leave them out of content findings.

## Tracing a failure to a page

For each fact that is `missing`, `partial` or `contradicted` in more than one run, and each gap
`asserted` in more than one:

1. Read its labels and quotes in `verdicts.json`.
2. Find the page that holds the fact: its `source_url` in `ground-truth.json`.
3. Did agents open it? Look at the run's `pages`, and at its fetch steps in the trajectory: what the
   agent looked for there (`input.prompt`), what came back (`output`), and whether the fetch failed.
4. Read what agents get there: `ora front pages get <site> <pageId>`, `agentVersion.content`.

With repeats, look at who failed as well as how often: an agent that fails in every repeat has a steady
problem, and one that fails in only some of them varies from run to run. Say which it is.

Then the cause is one of:

| What you see | Cause |
|---|---|
| The fetch failed (4xx or 5xx), or its output says the agent was blocked | The site refused or broke. Not Markdown |
| The fact is on the live page but not in `content`, or the fetch output says the page was empty or loading | The agent version misses the fact |
| The fetch output has the fact, but the answer left it out | The agent read it and dropped it: often the fact sits far down or under other text |
| The fact is in `content`, but far down, under slogans, or another page contradicts it | The agent version hides or confuses the fact |
| Agents never opened the page, and nothing they opened links to it | Agents cannot find the page |
| An answer gives a value the page no longer shows, taken from `/ask` or the MCP tools | Front's last read is older than the page (`front.readAt` in `ora front pages get`). Not the Markdown: a rebuild in Studio fixes it |
| The answer gives a value no page of the site shows, and the run fetched none of the site's pages for it | The agent answered from memory or another site. Say which, from the fetch steps |
| The fact is nowhere on the site | The site does not publish it: a `not_public` entry, and a question for the person |
| Agents read the fact and still chose another product | Positioning. Not Markdown |

## Check the claim before it goes in

A sentence about why agents fail needs the runs that show it. Count them: how many runs, agents and
pages. Repeats of a prompt by one agent are still one agent: "3 runs, all by Claude Haiku", never "3
agents". When the evidence is thin (one agent, two runs, one page), narrow the sentence to what was seen,
or leave it out. Mark your own conclusions as yours ("we think", "likely"), and the judge's as the
judge's.

## Findings

Show the person 3 to 5 findings, for their information, before any proposal. Each one:

- a title a reader understands alone, with the number: "7 of 12 answers gave no retention period for the
  Growth plan", not "Retention gap"
- the layer, when the evidence makes it clear: `discovery` (did the agent find the site), `access` (did
  it get a full answer from the site's own pages), `use` (MCP or API calls)
- one short agent quote, with the agent named, when it explains the finding
- the page or pages involved
- the denominator: "in 7 of 12 answers to the 3 pricing prompts". A fact belongs to one prompt, so it
  is counted over that prompt's answers only

Findings name problems. No fixes, advice or "should" in them: the cards come next. Save them as
`findings-<n>.md`.

Under the findings, tell the person they can see what an agent read in any run. When they ask, open the
run's trajectory (the saved file in `runs/`, or `ora studio runs trajectory <runId> --json`) and show each
page the agent opened with what its fetch returned (`output`), verbatim. Some agents record the page's
text, some only a summary of it, and some nothing: say which. Never show what Front serves today as what
the agent read.

### Observations from reading the site

What step 1 noted while reading the site, and no run has tested yet, is shown after the findings, under
its own heading. It can still be worth the person's time even when no run supports it: a stale date, a
question agents ask that no page answers, a fact that differs between two places. For each one, say
why it came up and what backs it: "seen on the home page: 'offer ends 1 December 2025'. No prompt asked
about offers, so no run tested it." Never count one as a finding, and when a run later confirms it,
move it up to the findings with its numbers.

## Compare: before and after in the chat

After every measurement past the baseline, show the comparison in the chat, as Markdown tables the
person can read in the terminal. The before is this loop's fresh baseline, never a result from before
the loop began. Take the totals from the two `summary.json` files and per-id counts from their
`verdicts.json`.

After a publish the two sides were judged against different versions of the ground truth
(`intents.md`, "Updating facts after a publish"), so their denominators can differ: give each side's
"of N". The totals cover every fact and gap of each side's version. Then show every changed id in its
own table (below), so the person sees which part of the change comes from facts the edits added.

First the totals, with the run counts:

| Measure | Before (12 runs) | After (12 runs) | Change |
|---|---|---|---|
| Facts covered | 31 of 60 | 44 of 60 | +13 |
| Facts contradicted, unchanged ids | 6 | 1 | -5 |
| Facts contradicted, changed ids | 0 | 2 | +2 |
| Gaps asserted (made up) | 4 of 12 | 1 of 12 | -3 |
| Runs that never reached the site | 0 | 0 | |

Count contradictions on changed ids (the `changed` list) apart: when a fact changed, its label can
change while the answer stays the same ("notes both prices" was the fact, now one price is, so an
answer giving the other price moves from missing to contradicted). When such an answer repeats an old value the site's own HTML still
shows, say so under the tables: "This repeats the old value still in the site's HTML. Fix it on the
site; the edit didn't make anything worse."

When prompts have `recommendation: true`, add a row: "Recommended", with `recommend` of those
answers.

Then each id the edits changed, with what it was before and what it is after:

| Id | Edit | Before | After |
|---|---|---|---|
| P7-g1 data region (gap) -> P7-f4 (fact) | C3 | made up in 2 of 3, said not published in 1 | covered in 3 of 3 |
| P4-f1 Growth price | C5 | $49 in 2 of 3 | $49 in 2 of 3 |

Then one row per unchanged fact a card targeted, and every fact that moved by more than noise
(below) either way:

| Fact | Edit | Before | After | |
|---|---|---|---|---|
| P1-f1 Growth keeps raw events 25 months | C2 | 3 of 6 covered | 6 of 6 covered | gain |
| P2-f3 Free plan has 50 jobs | none | 5 of 6 covered | 4 of 6 covered | within noise |

Under the tables:

- for each edit in `edits.json`: did the fact its card targeted move, with one answer quoted that
  changed (match the runs by prompt and agent; with repeats, compare how many of that agent's runs
  covered it, not one run with one run)
- what started failing, and on which page
- what is within noise (below)

Before you credit an edit, check that nothing else changed: the agents, the prompts and the repeats (frozen), the
ground truth (only the ids in `changed` differ between its versions), how many days passed since the
baseline, the runs that never reached the site, the judges' agreement, and the live page
(`generatedContent` against `.before.md`). Say so when something did.

List the journeys behind both sides: each prompt's `journeyId` and run ids, from both `journeys.json`
files. Anyone can then open the same runs in Ora Studio, or read them again with `ora journeys get`
and `ora studio runs trajectory`.

Save the same tables, notes and journey ids as `compare-<n>.md`.

## Noise

Agents answer differently from run to run, so a small move is noise. A fact's move is within noise when
it is one or two answers, or up to a quarter of that fact's answers when that is more: up to 2 of 9, up
to 3 of 12, up to 5 of 20. Say so plainly, and don't call it a gain or a loss. With repeats, also say
whether the move shows in more than one agent. When the person needs more confidence, offer one more measurement, read together with the last
one, and say what it costs. Never start it without a yes.

## Look for gaps again

After the comparison, go back to "Tracing a failure to a page" with the new results:

- what is fixed: say which edit it follows
- what still fails: trace it again, the cause may differ now
- what started failing (a fact covered before and not after, or a gap now asserted): when it is on a
  page you edited, the edit may have caused it. Propose reverting that edit, with the evidence

These become the next `findings-<n>.md`, and the loop goes on from the proposals, with the person's
yes at every checkpoint.

## What next

Recommend one option, with the numbers behind it. The person decides.

- **More changes**, when a failure that remains traces to the Markdown and a card for it can pass the
  validity checklist.
- **Revert**, when an edit is followed by a new failure on the page it changed, in more than one run.
  An edit whose fact did not move, or moved within noise, can stay while it is true: say that it
  showed no effect, and let the person choose.
- **Stop**, when the facts are covered, when what still fails is not in the Markdown (positioning, a
  refused page, information the site does not publish), or when the next measurement would cost more
  than the person wants to spend.
