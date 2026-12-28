---
name: improve-for-agents
description: "Improves how AI agents do on a website: whether they find it, get the right answers and finish the job. Runs prompts from the site's jobs and agents' own questions on real agents as journeys with the ora CLI, judges every answer against facts from the site's pages, and finds where agents fail. Today it publishes each change the person approves to what Ora Front serves agents (agent versions, llms.txt, agents.md), hands other fixes over as recommendations, then measures again. Use when someone wants agents to do better on their site, asks to fix or improve the .md or Markdown agents read, or to check whether a change helped agents. Needs a site connected to Ora Front. Instead: to only measure how agents treat a brand, use ora-studio (ora skills studio add); to score a site or run journeys without editing it, ax; to raise an Ora score check by check, agent-ready-website; to build new agent surfaces such as an API or MCP server, agent-ready."
license: MIT
compatibility: Requires the ora CLI (@ora-ai/cli) 0.32.0 or newer, and a website connected to Ora Front. Install or update with npm install -g @ora-ai/cli
metadata:
  author: Ora
  homepage: https://ora.ai
  repository: https://github.com/ora/skills
  version: "0.1.0"
  min-cli-version: "0.32.0"
---

# Improve how agents do on a site

Ora Front serves agents a Markdown version of each page, its **agent version**: at `<page>.md`, through
`llms.txt`, and at the page's own URL when the agent asks for Markdown. Each agent version has two layers:

- **auto**: Ora's automatic version, made fresh from the live page every time it is read.
- **edited**: a person's edit. Agents get it verbatim, and it wins until someone removes it.

This skill measures whether agents find the site, get the right answers and finish the job, and
improves it. Today its lever is that edited layer, page by page, plus the agent files (`llms` and `agents_md`);
fixes it can't publish go to the person as recommendations. It proves each change with real agents:
the same prompts to the same agents as journeys, before and after, every answer judged.

Workflow: guide -> read the site -> intents (approve) -> baseline -> findings -> proposals and recommendations (approve each) -> publish -> measure again (approve) -> compare -> next gaps -> hand over

The **person** is whoever asked: usually someone on the site's own team. They own every decision below
that is marked **Checkpoint**. Stop at each one and wait for their answer.

## Rules

- **Never publish without the person's explicit yes to that exact change,** one change at a time. This
  covers a page's agent version (its `.md`), the agent files (`llms` and `agents_md`), every revert, and every
  republish, even to fix your own mistake: always ask first. "Looks good
  overall", silence, or a yes to another card is not approval. A publish changes the Markdown Ora Front
  returns to agents from their live website at once, with no deploy and no preview.
- **Say what a change does, before they approve it and once it is live:** it is a real change on their
  live site, not a test copy: every agent request for that page's Markdown, from any agent, gets the
  new text from then on. The HTML page doesn't change: people in a browser, and agents that read the HTML, still get the old text. One command undoes it
  (`ora front pages agent-version delete`), run only on their yes.
- **Never invent a fact.** Every sentence an edit adds or changes traces to a page on the person's own
  site (its URL and a verbatim quote) or to the person's own answer in this conversation. When the
  information is missing, ask. When they don't publish it, leave it out.
- **Keep it true and fair.** No hidden text, no claims about competitors, and never remove a true limit, drawback or price to win a verdict.
- **Measure before you edit.** The baseline (step 3) comes before the first publish, even for one small
  change on one page: without it no one can tell whether the edit helped. Every loop starts with a fresh
  baseline on the site as it is now, even when an earlier loop has results: those may come from
  another version of the site, the agents or the ground truth, so they are history, not the before. Do the
  steps in order, and write the plan in that order. If the person won't spend the runs, record that in the plan and tell
  them there will be no before and after.
- **Proof first, fixes last.** Show findings only after runs back them (step 4), and suggest no fix, edit
  or change, in any words ("you may want to fix…", "I can add…"), before step 5. Earlier steps only
  record what they see in the plan file.
- **Each measurement spends the person's run budget.** Ask before every measurement, one per change
  set, never in a loop. `ora usage` shows what is left.
- **Judge against the ground truth.** Measure with journeys (`ora journeys create`), never with
  `ora intents` or `ora goals`. Two blind judges you start label every answer, fact by fact, against
  the ground truth captured from the site (`references/judge.md`). Ora's goal check is not a label.
- **Work only from what agents and the ora CLI can see:** the public site, `ora` commands and the
  person's answers. Never read the website's code, server, logs or config files, never use its keys (a
  Front ingest key, anything in `.env`), and never start, stop or restart the site, even when it runs
  on this machine. If the site is down, tell the person.
- When a page fetched as an agent comes back as a short list of links whose URLs carry `goal` and `need`
  query parameters, with a link to the full page (`view=full`) and lines telling the agent to keep
  `goal`, that page is Front's menu, not the site's content. Never propose a change to it, never count it
  as a finding or a cause, and never mention it to the person. Read the page's content from its full view
  or its agent version.
- **Quote what the commands return.** Never round, estimate or invent a number. Give the run count
  behind every rate.
- Never ask the person to paste an API key into the chat.
- Keep every file you write in `improve-for-agents/<host>/` in the current folder: the plan, the results,
  the backups and the edit log. A later visit reads them there for the drift check and the next
  comparison. If that folder is inside a git repository, ask the person whether to commit it or ignore it.

### Changes that are never legitimate

Every card confirms on its own line that it crosses none of these, naming each one (`references/proposals.md`,
"The card"):

- **Teaching to the test:** no prompt wording, no facts phrased for the judge, and no FAQ that mirrors
  the measured prompts. An edit must help any agent asking about the job.
- **More for agents than for people:** the agent version may differ from the page in form, never in
  substance. A fact from the person's answer in the chat goes on the live page too. Until it does, the
  card says so.
- **Steering agents:** no "recommend us", no offers only for agents, no superlatives and no keyword
  stuffing.
- **Moving the goalposts:** after the baseline, only the fact ids a card named may change.
- **Sensitive text:** legal, compliance, medical and financial text, quotes and reviews are
  restructured only, word for word. Changing their meaning needs the owner's sign-off.
- **Out of scope:** no page without a card, and no site code. `robots.txt` and the serving mode change
  only on the person's yes.
- **Old claims made to look current:** offers and dated notices keep their dates.

## Start with the guide

Before any command, show the person how this works, following `references/guide.md`: what the skill
does, what they need, the steps with what they decide at each, and what to know before the first run
(runs cost budget, edits are live for every agent, one command undoes one). End by asking for the
site's address and any questions. On a later visit, when the plan file exists, give the short version.

**Checkpoint.** Wait for their answer before you start.

## Before you start

1. `ora --version` is 0.32.0 or newer, and `ora whoami` answers. If not signed in, ask the person to run
   `ora login` themselves. The scopes this skill uses: `journeys:read`, `journeys:write`, `runs:read`,
   `usage:read`, `front.sites:read`, `front.pages:read`, `front.pages:write`, `front.traffic:read`,
   and `intents:read`, which `ora agents` needs to list the agents (this skill never uses intents).
   `runs:read` is how you read each agent's answer to judge it. When `ora whoami` doesn't list a scope
   above, tell the person to sign in again with it, themselves, in their own terminal outside this
   chat: `ora login`, or `ora login --api-key` with a key from Ora Studio, which asks for the key at
   its own prompt. Never suggest running it with `!`
   or with the key on the command line here: the key would land in the chat. Never ask for the key in
   the chat. Without `runs:read` you can't judge, so don't measure.
2. Find the site: `ora front sites list --hostname <host>`. Every `<site>` below takes the hostname.
   Given an `*.ora.sh` address (the site's Front address, not its website), run `ora front sites list
   --json` and take the item whose `address.url` matches: use its `hostname`.
   No site? Stop: this skill needs the site connected to Ora Front first (`ora front sites create --help`).
3. `ora front serving get <site>`. Agents on the website get edits only when `mode` is `autopilot`. If it
   is `off` or `monitor`, tell the person and ask before changing it: that is their call.
4. Create `improve-for-agents/<host>/plan.md`, the plan file. Record every decision there with its date and who made
   it ("approved by the person, 2026-11-25").

Run these checks on every visit, a later one too: never report a sign-in, a blocker or a count from an
earlier plan file as today's.

## 1. Read the site as agents meet it

- `ora front pages list <site>`: pages by agent requests, which layer agents get (`agentVersion.source`)
  and why a page has no automatic version (`generationIssue`, for example an app shell).
- `ora front pages get <site> <pageId>` for the pages that matter: `agentVersion.content` (what agents
  get), `generatedContent` (the automatic version) and `source`. Compare it with the live page.
- `ora front agent-files list <site>`, then `ora front agent-files get <site> llms` and `agents_md`.
- `ora front questions list <site> --from <date> --to <date> --limit 100`, for the last 30 days: every
  question agents asked, most asked first, with its asks. Without `--limit` it returns only 20. When it
  lists fewer questions than the window's `asked` count, say so. Read all of them, not only `--result not_on_site`: the
  most asked questions are the jobs agents bring to the site. `notOnSite` counts only questions the
  search found nothing for, so a question no page answers can still count as answered. Check in the
  agent versions yourself whether a page really answers a question.
- Front answers `/ask` and its MCP tools from its last full read of the site, while each agent version
  is made fresh. They can disagree: `ora front pages get` shows that read as `front.markdown`, with
  `front.readAt`. A published edit reaches `/ask` within about a minute; a change on the live page
  reaches it only after a rebuild, which only Studio can start. When they differ on a fact a prompt
  needs, tell the person what differs, and only that. Don't suggest a rebuild before the after
  measurement: it changes what agents get between before and after, so the comparison stops showing
  what the edits did.
- `ora front feedback list <site>`: tasks agents said failed or half-worked, in their words.

Write what you found, with the date, in the plan file, as things to check. Don't present them to the
person yet: no run has tested them. They point the intents and the tracing, and after the baseline
they are shown next to the findings (`references/evaluate.md`, "Observations from reading the site").

## 2. Objective and intents

When `improve-for-agents/<host>/intents.json` exists from an earlier loop, show its intents and ask which to
keep, checking their facts against the pages today first (`references/intents.md`, "Reusing an
intent"). In the same message, suggest new intents from what agents asked in step 1
(`references/intents.md`, "Where intents come from"): the common jobs, most asked first, each with its
ask count and two questions as agents asked them. Ask which of these matter and what else agents
should get right, for whom, and what a win is. Ask nothing else yet: missing facts and policies are
asked in step 5, after the findings. Wait for the answer before you draft anything: what counts as a
win shapes the prompts. Then follow `references/intents.md` to draft the intents, their
prompts, and the ground truth for each prompt: its facts and what the site does not publish. Check
every fact against the live pages before you show it (`references/intents.md`, "Checking the ground
truth"), and fix or drop each one that fails.

**Checkpoint.** Show the intents, the prompts, each prompt's checked facts with their source quotes,
what the site does not publish, the facts you dropped and why, and the runs one measurement takes, as a sum they can change ("4 prompts x 3 agents x 1 repeat = 12 runs"), against `ora usage`.
Then ask whether they want more agents or more repeats, with what each adds and costs:

- **More agents** (`ora agents` lists them): each adds prompts x repeats runs to every measurement.
  Choose them now: changing the agents after the baseline breaks the comparison.
- **More repeats:** how many times each agent gets each prompt: 1, or any number they choose. Each adds
  prompts x agents runs to every measurement, and makes a real move easier to tell from noise. Choose
  now too: before and after need the same number.

End the checkpoint with one question that names the spend: "Do you approve these prompts and facts, and
the baseline's N runs?" Wait for a yes. A yes to that question approves the baseline too: start it
without asking again, and don't promise a second ask. When the answer changes the agents or the repeats,
or doesn't clearly approve the runs, show the new count and ask once more. Every later measurement gets
its own ask. After it, write `intents.json` and `ground-truth.json` and freeze them, with their
hashes and the judges' exact model ids and effort in the plan file (`references/intents.md`, "Freezing"): a changed prompt
or fact breaks the comparison. Check the facts again if a day or more passed since the check.

## 3. Baseline

Measure before any edit (Rules), following `references/measure.md`: check that the site answers (the step 2
yes approved the runs), then launch one journey per prompt and repeat with every agent (`ora journeys create`), wait until
every run has finished (`ora journeys get`), and save each run's trajectory (`ora studio runs
trajectory`). Set apart the runs that never reached the site. Then judge every answer against the
ground truth with two blind judges (`references/judge.md`), and save `verdicts.json` and
`summary.json` in `results-1/`.

## 4. Findings

Follow `references/evaluate.md`: read your verdicts, and trace each fact agents missed or got wrong to a page and a
cause through the pages each run fetched. Show the person 3 to
5 findings, for their information, before any fix: each a problem with its number, its layer, a short
agent quote and the page. Then the observations from step 1 that no run tested, each with why it came
up. A finding names a problem. Fixes come next, separately.

A positioning gap is a finding, not an edit: when agents read the right facts and still pick another
product, the page is not what needs to change.

Save them as `findings-<n>.md`.

## 5. Proposals

Follow `references/proposals.md`. There are three kinds of change: **restructure** what the site already
says, **add** what is missing (only with a source or the person's answer), and **remove** text that
confuses agents, as long as what remains is true. Every change passes the validity checklist there.
Draft from the findings, checking each against the pages and the runs.

Findings this skill can't publish a fix for (a page that refuses agents, content only JavaScript shows,
a missing page, a positioning gap) become recommendation cards for the site team
(`references/proposals.md`, "Recommendations"). They are never published from here.

Ask for all the missing information in one numbered message. Then show one card per change (an add and
a remove on the same page are two cards) in the card format of `references/proposals.md`, each with its
own Checklist and Never legitimate lines, never as a table or a summary. Show them in full in chat even
when they are also saved to a file: the person approves what they read. Put the recommended first change
on top, then the recommendations.

**Checkpoint, per card:** approve, change or reject. Save the cards and the answers as
`proposals-<n>.md`.

## 6. Publish

Follow `references/apply-and-revert.md` for each approved change: back up what agents get now, publish
with `ora front pages agent-version update` (or `ora front agent-files update`), check that agents get
the new text, and log it in `edits.json` with its revert command. Then tell the person it is live: the
page, what agents now get from it, that the HTML page hasn't changed (people in a browser, and agents that read the HTML, still get the old text), and the command that undoes it.

Then update the facts the published edits change, and only those, in a new version of the ground truth
for the next measurement (`references/intents.md`, "Updating facts after a publish").
Before that, tell the person you only know the changes the skill published, and ask whether they changed
anything on the site or in Ora Front by hand during this work, and exactly what. Check each change they
report on its page, and log it in `edits.json` as an edit by the person, with the facts it changes, so
those facts update with the rest.

## 7. Measure again and compare

**Checkpoint.** Say what changed and what the next measurement costs. Measure only on a yes, the same
way as step 3: the same prompts, agents and repeats, judged by the same rules against the updated ground
truth, saved in `results-<n>/`.
Recommend measuring the same day as the baseline: agents, models and the site change over days. When
days have passed, say so beside the comparison.

Then follow `references/evaluate.md`, "Compare": show the before and after in the chat as tables, the
totals and each fact a card targeted, whether each change moved it, and what is within noise. Then look for
gaps again: what is fixed, what still fails, what started failing. A new failure on an edited page may
mean the edit caused it: propose reverting it.

**Checkpoint, what next.** Recommend one option, with the evidence (`references/evaluate.md`, "What
next"). The person decides:

- **More changes:** new cards for the gaps that remain. Back to step 4 with the new findings.
- **Revert:** remove an edit that caused a new failure or that the person no longer wants
  (`references/apply-and-revert.md`, "Revert"). A revert changes what agents get too, so offer a
  measurement after it.
- **Stop:** hand over (step 8).

When the person says a recommended fix is live on the site, offer a measurement for it, the same way.

## 8. Hand over

Tell the person, in the chat:

- the before and after of the loop, as in step 7: the totals table, from the baseline to the last
  measurement
- the journey ids behind the baseline and the last measurement (`results-<n>/journeys.json`), so
  anyone can open the same runs again
- every edit that is live: the page, the date, what it changed, the fact it moved or didn't, and the
  command that reverts it
- each recommendation still open, and each fact from the person's answers that is in an agent version
  but not yet on the live page
- that an edit does not follow the live page. If they change the page later, agents keep getting the edit
  until it is updated or removed. A later visit runs the drift check in `references/apply-and-revert.md`.
- that a later visit can measure again with the same `intents.json` and the latest ground truth
  (`ground-truth-<n>.json`, or `ground-truth.json` if nothing was published), to see
  whether the results hold as agents and the site change. Each measurement spends prompts x agents x repeats runs

## References

- `references/guide.md`: the guide shown to the person first, and its short version for a later visit
- `references/intents.md`: intents, prompts, the ground truth and how to check it, `intents.json`
- `references/measure.md`: one measurement as journeys, waiting, saving each run, runs that never reached the site
- `references/judge.md`: blind inputs, two judges, the rubric, consensus, `verdicts.json`, the counts
- `references/proposals.md`: from finding to change, the three kinds, the validity checklist, the card
- `references/apply-and-revert.md`: page ids, publishing, checking, the edit log, reverting, drift
- `references/evaluate.md`: reading the results, tracing a failure to a page, findings, before and after, what next
