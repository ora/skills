# Intents, prompts and ground truth

## Contents

- Where intents come from
- Prompts
- Ground truth
- Checking the ground truth
- Saving the intents
- Freezing
- Updating facts after a publish

## Where intents come from

An intent is one job a real user brings to the site ("choose an analytics tool that keeps data for two
years"), with the prompts that ask for it and the ground truth a right answer must hold. Here it is a file
in `improve-for-agents/<host>/`, not an Ora Studio intent: never call `ora intents` or `ora goals`. Take
intents from, in this order:

1. What agents actually asked or failed at: `ora front questions list` with `--limit 100` and every
   result (without `--limit` it returns only 20), and
   `ora front feedback list`.
   - Group the questions that ask for the same job into one candidate intent ("compare plans by
     data retention"). Keep its total asks and a few questions verbatim.
   - The most asked questions are the common jobs, whatever their result. `notOnSite` counts only
     questions the search found nothing for, so a question no page answers can still count as
     answered.
   - Check each candidate against the agent versions yourself: does a page actually say it? A common
     question no page answers is a gap, and the strongest candidate for an **add**. `notOnSite` (the
     search found nothing) marks a sure gap.
2. The jobs the site sells: its home page, pricing and docs, in its own words.
3. What the person said they want agents to get right.

Suggest the candidates to the person in step 2, most asked first, each with its asks, two questions
verbatim, the pages it touches, and whether those pages answer it, from your own check. Recommend one to
three. When the window holds only a few questions, say so: they show what agents ask, not how often,
so lean on 2 and 3 as well.

### Reusing an intent

When `improve-for-agents/<host>/intents.json` exists from an earlier loop, offer its intents first. Their
earlier results are history, not the before: the loop's baseline is always a fresh measurement. Before
reusing one, check each fact of its ground truth against the pages today (as in "Checking the
ground truth"). A site changes: "no plan
under $50 a month" turns false the day the pricing page says $49. When one is false now, tell the person which
and why, and offer a new intent for the job instead: a changed fact can't be compared with the old
results.

One to three intents is enough for a loop. Each one should touch pages whose Markdown can change: an
intent about something the site never covers measures the gap, not the content.

## Prompts

- 3 to 6 prompts per intent, each a different way a real buyer or engineer would ask.
- Start from the questions agents asked for the intent: their wording is how real users ask. Turn each
  one into a full prompt with the rules below.
- Write them with concrete constraints ("a 12-person team, 3 million events a month, data kept in
  Canada"). Constraints make an answer checkable.
- Research posture: the prompt asks the agent to find out and explain. It never asks it to sign up,
  log in, buy or book. Those measure the wall, not the content.
- `branding`: `organic` prompts describe the need without the brand, `named` prompts name it. Keep them
  in separate intents: a named prompt hands the agent the brand and lifts the organic rates. An organic
  prompt measures whether agents find the site at all, so on a small or new site most of its runs may
  never reach it. When the job is about what the pages say, use named prompts that name the brand or
  the site's address.
- Tag each prompt in the plan file, before any run, by what a complete answer needs: **easy** (one or two
  product pages), **medium** (several pages, pricing or a judgement against the constraints), **hard**
  (docs-level detail: steps, limits, configuration). Weak answers on easy prompts point to the main
  pages; weak answers on hard prompts point to the docs.
- `recommendation: true` on a prompt that asks the agent to choose or judge fit ("which plan fits",
  "is it right for a team like ours"). The judges then also label whether the answer recommends the
  brand (`judge.md`, "Recommendation"). Use it when the person's win is that agents pick them.

## Ground truth

The prompt is all the agent sees. What a right answer holds lives in the ground truth, which only the
judges read (`judge.md`). Capture it live while you draft the prompts, check it ("Checking the ground
truth"), and show it at the step 2 checkpoint. Save it, for each prompt, in
`improve-for-agents/<host>/ground-truth.json`:

```json
{
  "domain": "example.com",
  "brand": "Example Analytics",
  "captured_at": "2026-11-25",
  "method": "fetched each page, verbatim quotes from its visible text",
  "source_urls": [
    "https://example.com/docs/retention",
    "https://example.com/pricing"
  ],
  "prompts": {
    "P1": {
      "facts": [
        {
          "id": "P1-f1",
          "text": "The Growth plan keeps raw events for 25 months.",
          "source_url": "https://example.com/docs/retention",
          "quote": "Growth: raw events are kept for 25 months"
        }
      ],
      "not_public": [
        { "id": "P1-g1", "question": "Price above 10 million events a month", "note": "Pricing stops at 10 million" }
      ]
    }
  }
}
```

- `method`: how you captured the facts, in one line. `source_urls`: every page you read for the ground
  truth, including pages that gave no fact. They are what backs a `not_public` entry: the pages you
  read and didn't find it on.
- `facts`: what a correct, complete answer to that prompt contains. Each `text` is one checkable claim,
  written for the judge. `source_url` is a page on the person's own site, and `quote` is verbatim text
  from it.
- `not_public`: what a complete answer would need that the site does not publish (a price above the
  largest tier, a limit the docs never state). Each has its own `id` (`P1-g1`, `P1-g2`), kept for the
  whole loop and never renumbered. The judges label them as gaps: did the agent say it isn't published,
  or make it up? They are also the questions for the
  person in step 5: "agents ask for X. Do you publish it, and where?"
- At least 3 facts per prompt, at the depth the prompt asks for. The one exception is a job the site
  doesn't answer at all (data residency on a site with no security page): its prompt is judged on its
  gaps alone, `not_public` entries such as "where data is stored" and "who can access it". That measures
  whether agents say it isn't published or make up a policy.
- Facts come from the person's own pages, never from memory or third-party sites, and never from the
  site's code or server. A fact from the person is never ground truth: don't ask them for a missing
  policy now. Their answer goes into an edit in step 5, after the baseline shows what agents do
  without it.
- A fact keeps its quote's dates and conditions: "holiday support until 2 January 2025" is not
  "holiday support until 2 January". A date that has passed is not a fact. It is stale text to note for
  step 4, and a gap ("this year's holiday hours").
- When two pages disagree, record both quotes and write the fact so a right answer notes both ("$49 on the
  pricing page; the plan comparison shows $59"). Don't pick one, and don't ask yet: ask which is current in
  step 5's one message, so the baseline measures the pages as they are.

## Checking the ground truth

Check every fact before the person sees it. For each fact, fetch its `source_url` with a plain HTTP client (no browser) and an honest user agent, and
check three things:

1. **Own site.** The URL's host is the site or one of its subdomains. A fact from another site fails.
2. **200.** The page answers HTTP 200. A redirect is fine when it ends on the site with a 200.
3. **The quote is there.** Normalize the quote and the page the same way: decode HTML entities, turn
   curly quotes into straight ones and en or em dashes into hyphens, turn non-breaking spaces into
   spaces, collapse runs of whitespace into one space, remove a space before `.,;:!?)`, and lowercase.
   Look for the quote first in the page's visible text: the HTML without `script`, `style`,
   `noscript` and `svg` elements, and with every other tag replaced by a space. When it is only in the
   raw HTML, the fact passes as `raw_only`: it needs JavaScript or lives in embedded data, so an agent
   that fetches plain HTML may not see it. Say so at the checkpoint: it is worth tracing in step 4.
4. **Text a script draws.** When the live page shows text that is in neither (a banner a script fills
   in after the page loads), find the script on the site's own host, fetch it, and look for the quote
   in it (decode it when the script holds it encoded, and say so). Set `source_url` to that script.
   The fact passes as `script`: people see it, agents that don't run scripts don't. Say so at the
   checkpoint: it is worth tracing in step 4.

A fact passes only when you fetched its source and found its quote. Never mark a fact `ok` without a
fetch. Also flag each prompt with fewer than 3 facts. Fix or drop each fact that fails, and check it again.
Save the result in `improve-for-agents/<host>/ground-truth-check.json`, with the date and, per fact: `id`,
`ok`, `found_in` (`visible`, `raw_only`, `script` or none), `status` and `url`. Write a small script for this
rather than checking by eye, and keep it with the results so a later loop can run it again.

Before a fact or a `not_public` entry that says something is **not** on a page, search for the exact
words with a plain fixed-string search, on the live page and on the agent version
(`curl -s <url> | grep -c -F '<exact words>'`, and the same for the `.md` fetched as an agent). A
search for other words, or a pattern that needs text around the match, can miss it. When you tell the
person something is not there, show the command and its count. Search the scripts the page loads from
the site's own host too: text a script draws is in neither the HTML nor the agent version. Fetch each one
and search it, decoding text it holds encoded. An empty element whose id or class names the topic
(`promo-banner`) is a sign of one. When a script holds it, it is a `script` fact, not a gap.

## Saving the intents

`ora agents` lists the agents the organization can run (harness and model, with `available`). Pick
them with the person in step 2 and keep the same set for the whole loop. Then write
`improve-for-agents/<host>/intents.json`, with the repeats the person chose:

```json
{
  "site": "example.com",
  "agents": [
    { "harness": "claude-agent-sdk", "model": "claude-sonnet-5" }
  ],
  "repeats": 1,
  "intents": [
    {
      "id": "I1",
      "title": "Choose a plan for long data retention",
      "persona": "Head of data at a 12-person company",
      "prompts": [
        { "id": "P1", "text": "We need two years of raw event history for 3 million events a month. Which Example Analytics plan fits, and what does it cost?", "branding": "named", "difficulty": "medium", "recommendation": true }
      ]
    }
  ]
}
```

Prompt ids are unique across intents, and match the keys of `ground-truth.json`. A measurement sends
every prompt in the file to every agent, `repeats` times (`measure.md`). A file from an earlier loop
without `repeats` means 1.

## Freezing

Once the person approves:

1. Set `"frozen": "<date>"` in `intents.json`, `ground-truth.json` and the plan file.
2. Write in the plan file the sha256 of both files (`shasum -a 256 intents.json ground-truth.json`)
   and the two judges' exact model ids and effort (`judge.md`, "The judges").
3. Before every measurement and every judging, compute both hashes again and compare them with the
   plan file. When one differs, stop and tell the person what changed: a changed prompt or fact means
   a new intent and a new baseline, never an edit in the middle of a loop.

From then on a changed prompt is a new intent, and the agents, the repeats and the ground truth stay as they
are until the loop ends, even when the site changes: note the change in the plan file instead, and read
the judges' quotes before you quote a drop. The one exception is "Updating facts after a publish".
Otherwise the before and after numbers measure different things.

## Updating facts after a publish

An edit you publish changes exactly the facts its card names, and you know which. After step 6, update
those facts only, in a new version of the ground truth, before the next measurement:

1. For each edit in `edits.json`, take the facts and gaps its card targeted. Only those ids may change:
   moving any other fact after the baseline moves the goalposts. A gap the edit answers
   becomes a fact with a new id (`P7-g1` becomes `P7-f4`, say), and `P7-g1` leaves `not_public`; the
   other gaps keep their ids. A fact the edit corrects keeps its id and gets the new quote.
   Write the corrected fact as the fact itself, as the page now states it ("Pro costs $49 a month"),
   never as the change you made ("the two pages now agree"). A gap the edit
   answers only in part splits: the answered part becomes a fact with a new id, and the rest stays a
   gap under the old id, its question narrowed to what is still unanswered. `changed` records both. A
   gap stays a gap when the edit only removes stale text about it.
2. Source each new or changed fact to the edited page's agent version: `source_url` is the page,
   `found_in` is `agent_version`, and the check fetches it as an agent (`Accept: text/markdown`) and
   finds the quote, the same way as "Checking the ground truth".
3. Save it as `ground-truth-<n>.json`, `<n>` the measurement it is for (the baseline's file stays
   `ground-truth.json`), with `"version"`, `"based_on"` and `"changed"`: each id with the edit that
   changed it. Every other fact and gap stays word for word.
4. Write its sha256 in the plan file, and check it before that measurement and its judging, as in
   "Freezing".

Judge each measurement against its own version: the baseline against `ground-truth.json`, the next
against `ground-truth-<n>.json`. Never judge the baseline again with a newer version. The comparison
keeps the two apart (`evaluate.md`, "Compare").
