---
name: ax
description: Use ora's ax CLI to test a goal in a workspace, compare goals, agents or setups in an evaluation set, or try a preset public journey. Also use it to audit a site or localhost, gate a build on an agent-readiness score, or interpret CLI output.
---

# ax, ora's CLI

ax is the open source command line client for ora (https://ora.ai). When the user brings a goal of their own, start with `ax run`. Use `ax run set create` to compare goals, agents or setups. Use `ax journey` when they want to try a preset public task. ora does the work of scanning sites, running agents and grading results. Report the scores, verdicts and rates as ora returns them.

## Run it

Every command below pins the release line it was written for:

```bash
npx ax@0.20 <command>
```

Workspace runs and sets use monthly Playground simulations. Ask the user to sign in with `npx ax@0.20 login` or use `ORA_API_KEY` in CI. The [CLI sign-in walkthrough](https://ora.ai/docs/cli#cli-login) covers SSH, account lookup and signing out.

## Pick the command

| The task | Command | Needs |
|---|---|---|
| Test one goal the user wrote | `npx ax@0.20 run "<goal>" --domain <site>` | a workspace sign-in or `ORA_API_KEY` with `runs:read` and `runs:write` |
| Compare two goals on the same site | `npx ax@0.20 run set create "<first goal>" "<second goal>" --domain <site>` | a workspace sign-in or `ORA_API_KEY` with the same scopes |
| Try a preset public task | `npx ax@0.20 journey --domain <site> --intent pricing` | nothing |
| Score a site and list what to fix | `npx ax@0.20 audit <url>` | nothing |
| Fail a CI step below a score | `npx ax@0.20 audit <url> --min-score 70` | nothing |
| Audit a local dev server | `npx ax@0.20 audit localhost:3000 --tunnel-cmd '<command that prints a public https URL>'` | a tunnel tool |
| Draft the files agents look for (llms.txt, ard.json, poppy.json, ...) | `npx ax@0.20 generate-files <domain> --out public` | nothing |
| Install one of ora's skills | `npx ax@0.20 skill <name> --install` | nothing |
| Audit a page's WebMCP tools in a real browser | `npx ax@0.20 webmcp-audit <url>` | Chrome installed |
| Print the audit and journey workflow from ora's own skill | `npx ax@0.20 learn` | nothing |

Every result and every error ends with a `Next:` line: the one call to make next. Follow it rather than guessing.

## Score a site

`npx ax@0.20 audit <url>` runs ora's audit and prints the score out of 100, the grade, each layer, and the Top fixes, ranked by ora. Present the Top fixes in ora's order; every `≈ +N pts` is an estimate. `--json` prints ora's audit payload as it was served. Results come from a freshness cache: `--force` rescans and spends a stricter budget (6 forced scans a day per IP, beside the 30 ordinary ones), so keep it for checking a fix you just deployed. To fix what fails, follow the `agent-ready-website` skill (`npx ax@0.20 skill agent-ready-website`).

Exit codes: `0` done (and at or above `--min-score` when given) · `1` below `--min-score` · `2` usage, such as a local target without a tunnel · `3` ora unreachable or rate limited. An MCP server that needs auth answers `MCP_AUTH_REQUIRED` with no score; ax prints that, skips `--min-score` and exits `0`.

## Run one workspace evaluation

`npx ax@0.20 run "<goal>" --domain <site>` starts immediately. Ask before spending a simulation. Omit agent selection to use the plan's default. Save the run ID. Use `npx ax@0.20 run view <run-id> --watch` to follow it again.

Exit `0` means the run reached the succeeded state. Use `--json` to read the journey graph and transcript, including the effective prompt, assistant messages and recorded tool calls with their arguments and results. Exit `1` means another terminal state, `2` means an error or the wait expired while the run was active, and `130` means interrupted.

## Compare goals or agents in a set

`npx ax@0.20 run set create "<goal>" --domain <site>` previews a set in the same workspace. Supply each goal as a separate quoted argument. Use `--agents` with one agent or a comma-separated list. Each selected agent attempts every goal. Use `--levels` to compare hints and `--repeat` for repeated measurements.

To grade a specific requirement, pass `--check "1:rate-limit=Give the request limit and its time window"`. The first number selects the goal. List reusable workspace checks with `npx ax@0.20 run set checks`. The set report gives the judges' reason for each graded check.

For repeatable evaluations, start a YAML file with `npx ax@0.20 run init run.yaml` or `npx ax@0.20 run init set.yaml --set`. Include the goal or goals, agents and setup. Sets can compare two to four named setup variants. Inspect the resolved request with `--print-body`; `npx ax@0.20 run validate -f <file>` asks ora to preview it without starting a run. After approval, start a single run with `npx ax@0.20 run -f run.yaml` or preview and launch a set with `npx ax@0.20 run set create -f set.yaml`.

### Preview, then ask before launching

A set spends the organization's runs, so preview it and get the user's go-ahead:

1. Run the set command without `--yes`. ax prints the preview on stderr: the goals, the brand, each level with the sentence it adds, the agents (the default is marked "chosen for you"), the repeats, the run count with the limit that applies ("a set may start at most N"), and the runs the plan has left. Where there is no terminal to ask on (your shell tool, CI, a pipe), ax stops there, exits `2` and starts nothing.
2. Show the user the preview. An agent the plan does not include, a set larger than the plan allows, or too few runs left is refused at this step, with the reason.
3. Only once the user agrees, run the same command with `--yes`. With `--watch`, ax follows the runs live over ora's stream until the report.

### Levels of help

Each level adds one fixed sentence after the goal; no model rewrites a prompt.

| Level | What the agent is told | Turned on by |
|---|---|---|
| Need only | The goal as written | `--levels`; skipped when the goal already names the brand or the domain |
| Brand named | The goal, then `Use <brand>.` | `--levels` |
| Docs linked | The goal, then `Use <brand>. Its documentation is at <url>.` | `--docs <url>` |
| Exact target | The goal, then `Start at <url>.` | `--exact <url>` |

`--brand`, `--docs` and `--exact` each turn levels on. The brand defaults to the domain's name (`linear.app` gives `Linear`). A set takes 1 to 5 goals (each quoted), up to 4 levels, 1 to 4 agents in `--agents` (each `harness` or `harness/model`), 1 to 10 `--repeat`, and at most 200 runs.

### Read the report

ax prints the report once every run has ended and been graded. A real one:

```text
linear.app  set 593eea5e-c76d-4394-8dd7-dc52c6fbb61d

Goal 1: Find how to create an issue from the API
  Level         claude-code/claude-haiku-4-5-20251001  codex/gpt-5.4-mini
  Need only     0 of 1                                 0 of 1
    claude-code/claude-haiku-4-5-20251001: 1 never visited your site
    codex/gpt-5.4-mini: 1 never visited your site
  Brand named   0 of 1                                 1 of 1
    codex/gpt-5.4-mini: 1 never visited your site
  Exact target  0 of 1                                 1 of 1

Goal 2: Find how to receive a webhook from Linear when an issue is updated.
  Level         claude-code/claude-haiku-4-5-20251001  codex/gpt-5.4-mini
  Brand named   1 of 1                                 1 of 1
  Exact target  1 of 1                                 1 of 1

  linear.app loses agents at the Discovery layer: 0 of 2 runs satisfied at Need only, 3 of 4 at Brand named. An early signal: not enough runs to decide.
  Goal 2: The goal names Linear, so the need level is skipped. Write the goal without it to include that level.
  No --docs URL, so the docs level is skipped. Add --docs <url> to include it.
  At the need level the prompt does not name your site, so an agent can reach the goal without using it.
Next: ax audit linear.app
```

- A cell is the runs that satisfied the goal out of the graded runs, for one goal, level and agent. From 5 graded runs it also shows the rate, as `60% (3 of 5)`; one run per cell is a first look, so suggest `--repeat 5` when the user wants a measurement.
- A run satisfies the goal when a panel of judge models finds the answer specific and usable, about the product, and supported by a page of the site the agent opened.
- Under a cell, the runs to look at again: `never visited your site` (it answered without opening a page of the site), `blocked by your site` (the site refused it), `excluded` (lost to ora's own infrastructure, never counted against the site) and `still running`.
- The closing line names the layer. Agents that fail at Need only and succeed once the brand or the docs are named did not find the site: a Discovery gap. Agents that fail until handed the exact page found the site and could not get the answer out of it: an Access and Usability gap. "An early signal: not enough runs to decide." means the direction shows and the evidence is thin; say so when you report it.

### Come back to a set

The runs go on at ora whether or not ax is watching. A set is kept in the organization, found again by its id:

```bash
npx ax@0.20 run set list                    # the organization's sets, newest first
npx ax@0.20 run set view <id> --watch       # follow the set live over ora's stream
npx ax@0.20 run set view <id> --wait 30     # the set as it stands; watch up to 30 more minutes
npx ax@0.20 run set cancel <id>             # stop the runs still going; finished runs keep their results
```

`--watch`, on a set or on `run set view`, follows the set over ora's live stream and prints what moves as it moves: the state, then each level and agent as its runs are graded. Without it ax reads the set every few seconds; if the stream is not available, ax says so and reads instead. `--wait <minutes>` (default 60) bounds how long ax watches; when it runs out ax prints the set as it stands and exits `0`. `--json` puts the set on stdout exactly as ora served it, with the preview and progress on stderr. On a set with no run still going, `run set cancel` leaves it as it is, prints what ora says about it and exits `0`.

Exit codes: `0` a report was printed, or the user answered no · `2` usage, or ora refused the set before launch (too few runs left, an agent the plan does not include, a missing scope, no terminal and no `--yes`) · `3` ora's platform failed · `130` Ctrl-C, which only stops watching.

## Try a preset public task

`npx ax@0.20 journey --domain <site> --intent pricing` asks an agent to find pricing, streams its path and prints ora's verdict. Omit `--intent` to let ora pick a task or read the list at `GET https://ora.ai/api/journey/intents`. Anonymous callers get 20 runs per IP per day. A target at its cap returns its most recent run. The older alias `ax deep-journey <url>` still works.

Partners testing a custom task through the public API can use `npx ax@0.20 journey "<goal>" --domain <site> --api-key "$ORA_PARTNER_API_KEY"`. See the [partner guide](https://ora.ai/docs/partners#partner-journeys).

Exit codes: `0` the run finished (any verdict) · `1` the run failed · `2` usage · `3` ora unreachable or rate limited.

## Rules

- Never add `--yes` to a set before the user has seen the preview and agreed: it spends their organization's runs.
- Get the user's approval before starting a standalone workspace run. It spends a simulation immediately.
- Report ora's numbers as printed. Do not add cells together, average across goals or levels, or turn a count into a rate ax did not print.
- A journey verdict says what one agent did once. Before telling the user a site fails agents, run a set with repeats.
- Keep keys in environment variables or CI secrets, never in files you commit.
