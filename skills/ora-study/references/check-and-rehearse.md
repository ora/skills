# Checking and rehearsing a design

## Contents

- Preflight: what create would answer, for free
- A model's review of the texts
- Rehearsal: one real run per group
- Rehearsing every agent
- Reusing a rehearsal's runs in the study
- Proving a setup by hand

## Preflight: what create would answer, for free

`ora study preflight --file study.json --json` (or the same flags as create) answers exactly what create would,
refusals included, and creates nothing. Read, in order:

- `form` and `label`: the form you meant (a leaderboard, one comparison, planned contrasts).
- `arms`: each group's `key`, `role` and the setup it will really run (`payload`, and `cells`). Check every group
  carries what you meant: a skill list is stored sorted, and two groups that differ only in how a skill is delivered
  can collapse into one.
- `plannedRunCount` (tasks x variants x repeats x the agents of every group), `plannedJudgeComparisons` and
  `judgePerComparison`.
- `comparisons`: for each, `reference` and `subject`, whether it is `oriented`, its `basis` (`matched` or
  `whole_setup`) and the agents it leaves out (`excluded`).
- `boards` (benchmark studies), `issues` (findings that do not refuse the study), `quota` (`remaining`, `allowed`).
- `pacing`, when declared: how many runs start together, and the fewest minutes the starts take.

`issues` includes free design lints: a prompt, variant or follow-up that tells the agent it is being tested, or
repeats its own rubric. Fix those: they change what the agents do. Preflight is rate-limited per organization; it
checks the design only, never whether an add-on really attaches.

## A model's review of the texts

`ora study preflight --file study.json --depth full --review model --json` adds a model's opinion of the task texts
to `issues` (each starting "A model's opinion"). `review.status` says whether a model was asked: `reviewed`,
`nothing_to_review` or `unavailable`. It costs one model call and never refuses a study.

## Rehearsal: one real run per group

`ora study ci rehearse --file study.json` takes the body the study will be created from, runs its first task with one
agent per group and one repeat as a study of its own, and waits. Exit 0 ready, 1 not ready, 2 still pending, 3 could
not start. `--tasks 3` rehearses up to 3 tasks, and `--agents all` every agent of each group (below).

Each group's checks:

- `runs_finished`, `no_infra_failure`, `agent_finished`, `graded`;
- `setup_used`: did the group's own add-on or skill get used, read from the trace. A group whose run finished
  without using its setup is `not_ready`: that is the failure a rehearsal exists to catch. `unknown` means the trace
  cannot answer for that agent: prove that group by hand (below).
- `setup_used` for a group whose only add-on is web access left on (`web-access`, `open` or a host list): did the
  agent use its own web tools. A step counts when it carries a page's address or a search query and was made by the
  agent's web tools, its shell or its script tools. A call to an MCP server the group attached and a request to a
  loopback address do not count. A group that also has an MCP server or a pointer-delivered skill is answered for
  those. `unknown` here means this agent's trace is not proven to show every way it reaches the web.
- `setup_used` for a group that carries preinstalled packages (the `packages` add-on): did the agent run one of the
  packages' commands. A command run behind `sudo` or `timeout`, inside a loop, or inside the shell an agent wraps its
  commands in (`bash -lc "..."`) counts. A run that only looked for the tool (`which cld`), named it in a message or
  installed it again does not. When nothing ran, the answer is `fail` only if every package of the group names its
  `commands`; otherwise it is `unknown`, because a library provides no command at all. A group that also has an MCP
  server or a pointer-delivered skill is answered for those.
- `web_tools_off`, asked of a group that runs with web tools off (the `web-access` add-on, `"mode": "off"`): `fail`
  when a rehearsed run reached the web anyway (the detail names the run and the step), `pass` when none did and a
  rehearsed task needs the web (`"requiresWeb": true`), `unknown` otherwise. A task that needs no web cannot show the
  tools were off, so put a task that needs the web first. A `fail` is not a broken setup: the switch is on the
  agent's own tools, not on the network, and the agent reached the web another way. Such a group is not asked
  `setup_used`, unless it also carries another add-on.
- `setup_script`, asked of a group whose runs declare a setup script (the task's `setup`, or the group's
  `setup-script` add-on): `pass` when every script of every finished run exited 0, `fail` naming the script, the
  agent, what it said and the end of its output when one did not, or when a finished run has no record of a script it
  declares. A script gives the agent nothing to use, so a group whose only setup is one is not asked `setup_used`.
  `--mode setup` runs every script with no agent and no model call: the cheapest way to prove a script.

The runs are real and counted. A rehearsal cannot be published: delete it when done (`ora study delete <id>`).
`--mode setup` boots each group's environment without starting an agent, and `--mode mock` also grades a fixed
answer, where the deployment offers them. Neither can show that a setup was used; rehearse `live` before launching.
Tasks still to be generated cannot be rehearsed (`study_rehearsal_unsupported`).

## Rehearsing every agent

By default a rehearsal runs one agent per group: the first of the `matrix`, or the first of the group's own `cells`.
That proves the group's setup on that agent and on no other. A setup attaches per agent, so a group that works on one
harness can still be broken on another, and with one agent rehearsed that is found only after the full study.

`ora study ci rehearse --file study.json --agents all` runs every agent each group runs, on the rehearsed tasks, with
one variant and one repeat. Groups that share the `matrix` each run the whole matrix; groups that list their own
`cells` each run their own.

- Each agent is a real, counted run. The run count is the rehearsed tasks times the sum of the groups' agents: 2
  groups sharing 3 agents on 1 task are 6 runs, where the default is 2.
- `setup_used` is asked of each agent, and the group passes only when every rehearsed agent used the setup. When one
  did not, the check fails and its sentence names that agent, then the agents that passed. The group's answer is the
  weakest of its agents': `fail`, else `pending`, else `unknown`, else `pass`.
- The other checks hold every run to the same rule and do not name the agent: the rehearsal's own runs say which one
  it was (`ora study get <rehearsalId> --json`).
- `--agents` combines with `--tasks` and `--mode`. With `--mode setup` or `--mode mock` every agent's environment is
  booted, so an agent that has none of its own (a model API agent) is refused wherever it stands in the matrix
  (`study_rehearsal_unsupported`).
- The answer says what ran: `agents` is `first` or `all`. `ora study ci rehearse` stops with exit 3 when it asked for
  `all` and another selection was started. Delete that rehearsal: its "ready" speaks for one agent per group.
- `ora study rehearse`, which starts a rehearsal without waiting for it, takes the same flag; its answer names the
  `agents` it started, and `ora study rehearsal-report <id> --json` reads the report.
- `--agents` is newer than CLI 0.30.0. `ora study ci rehearse --help` lists `--agents` when your CLI has it. When the
  command answers that `--agents` is an unknown option, update the CLI (`npm install -g @ora-ai/cli`) and look again.
  Until your CLI has it, a rehearsal proves the first agent of each group only: prove the others by hand (below).

## Reusing a rehearsal's runs in the study

A live rehearsal's runs are real and graded the way the study grades them. Create the study with
`"carry": { "from": "rehearsals", "maxAgeDays": 2 }` (or set it before launch with `ora study set-carry <id>`) and
the launch takes each rehearsed job's run instead of running it again. No series is needed, and you never name the
rehearsal: the launch finds the design's launched live rehearsals (any age, archived ones included, run or not) and
decides run by run.

- A job carries when a rehearsal ran the same task content, group, group setup (add-ons, tools, brief, skill
  content), agent with its settings and backend, on the first variant and repeat. Everything else runs.
- Each run is judged on its own, never its group: a run carries when it ended with a result (it succeeded, failed
  or ran out of time). Nothing asks for a success. A run lost to ora's infrastructure does not carry: the job runs
  again in the study, never from a later rehearsal, and the group's other runs still carry.
- A rehearsal plans its jobs when it first launches and holds them from then on, run or not. Each job is decided on
  the earliest launched rehearsal that planned it (made within the age limit, graded by the same judges), never the
  one that finished first and never the one made first: a rehearsal made first but launched second does not displace
  the one launched first. Whatever happened to the job there decides it: if that rehearsal lost the run, or never
  created it, the job runs fresh (`not_measured`). A job goes to a later rehearsal only when no earlier one planned
  it. A rehearsal never launched holds nothing.
- Stopping a rehearsal, cancelling one of its runs or archiving it does not move its jobs to a later rehearsal: every
  job it planned runs fresh in the study (`set_aside`). It is still counted. Rehearsing again does not change that.
- If the rehearsal launched first that planned a job is still running or preparing its environment (even with no
  run yet), or its run is still being graded, the launch is refused with
  `study_carry_waiting_for_grading` (naming the rehearsals, with `waitingUntil`). Launch again once it settles. The
  wait is bounded: a rehearsal nothing has written for 6 hours is set aside and its jobs run fresh, and one older
  than `maxAgeDays` is left out, so a later rehearsal's run may carry instead. `waitingUntil` says when the wait ends
  at the latest. To launch at once, turn carrying off, or set the rehearsal aside so the jobs it planned run fresh:
  stop it while it runs, or archive it once it has finished. One still preparing its environment can be neither
  stopped nor archived: turn carrying off. Do not lower `maxAgeDays` to get past a wait: a later rehearsal's run
  could then stand in for its jobs. A rehearsal launched and sent back to `ready` holds its jobs too: its measured,
  settled runs carry and the rest run fresh.
- The study's lenses, counting policy (`runCounting`) and time limit per step must equal the rehearsal's for it to
  give runs. A rehearsal keeps the counting policy of the body it was made from. One you can't open holds its place
  whatever it grades, so editing your study never tells you anything about it.
- `maxAgeDays` is 2 by default (1 to 30): create the study right after the rehearsal.
- `ora study carry-plan <id>` says before launch how many jobs carry and why the others run (`not_measured`: the
  rehearsal launched first that planned it lost its run to ora's infrastructure or never created it; `set_aside`: that
  rehearsal was set aside; `no_run`: no rehearsal planned it), how many rehearsals of the design there were (`rehearsalsSeen`), which give nothing and why
  (`notCarriedFrom`), and which a launch waits on (`waitingOn`, until `waitingUntil` at the latest).
- Every study of a rehearsed design discloses its rehearsals, whether or not it carries their runs: at launch it
  records how many rehearsals of its design had launched before it (`designRehearsals`, every launched rehearsal
  that planned one of its jobs, run or not, however it was graded) and the age limit in force
  (`rehearsalAgeLimitDays`, the `maxAgeDays` its rehearsals policy used, carried or not). Choosing to carry, choosing
  `maxAgeDays`, and setting the study's lenses, counting policy or time limit per step so a rehearsal takes part or
  not are choices of whole rehearsals: they are disclosed this way, not closed. Its methodology section, member page
  and public page say how many there were, whether their runs were
  carried and how many, and that age limit; a study that did not carry says "N rehearsals of this design were launched
  before this study; their runs were not carried" (a rehearsal is counted from its first launch, run or not). Each carried run says it came from a rehearsal (`carriedFrom: "rehearsal"` on a published
  run). Rehearsing the same design again until it passes is visible to every reader, whatever you choose.
- What carrying cannot reflect is disclosed too: a change made outside the study's own design during the age
  window (a service an add-on calls, the site or docs an agent reads) is not reflected in runs carried from before
  it. After fixing such a change, turn carrying off, or set aside the rehearsal from before it so the jobs it planned
  run fresh (stop it while it runs, archive it once it has finished): a later rehearsal never stands in for an
  earlier one that grades and counts like the study.
- A rehearsal's counting policy cannot be changed after it is made: `PUT /studies/<id>/run-counting` on a rehearsal
  answers 422 `run_counting_rehearsal`. Change the study's own policy and rehearse again.
- A rehearsal is fixed once it has launched. Revising its checks answers 422 `grading_revision_rehearsal`, adding
  agents to it (`ora study add-agents`) answers 422 `study_extend_rehearsal`, re-running its runs by declaration
  answers 422 `study_rerun_declared_rehearsal`, and regrading it (`ora study regrade`) answers 422
  `study_regrade_rehearsal`. Even if it went back to ready or failed, editing its tasks answers 422
  `study_task_edit_rehearsal`, changing its lenses 422 `study_lenses_rehearsal`, and regenerating its tasks 422
  `study_regenerate_rehearsal`. `ora study rerun-infra-failures` with no declaration still re-runs the runs ora's
  own infrastructure lost: the rehearsal still holds those jobs, so the new run is just another unseen draw. To grade
  carried runs again, regrade the study that carried them. Change the study and rehearse it again.
- Keep the rehearsal until the study has launched: an archived rehearsal is counted, and the jobs it planned run
  fresh.
- Deciding to carry at all, or choosing `maxAgeDays`, after seeing how a rehearsal went is itself a choice on its
  outcomes, which no rule removes. It is disclosed, not closed: the count, whether runs were carried and the age
  limit are on every study of the design, so every reader sees the choice.
- If the rehearsals of a study's design cannot be counted at launch, nothing is launched: the study goes back to
  ready with the reason. Launch again.
- Runs are carried only from rehearsals the person launching can open. A teammate's private rehearsal still keeps
  its place and is counted: the jobs it holds run fresh at once, even while it is still running (a launch never
  waits on it), and the plan says only that a rehearsal you can't open holds them, never which one. It holds each
  job it planned by the task's prompt, the group and the agent's harness and model, whatever its age, setup, agent
  settings or grading, so changing your study (`maxAgeDays` included) shows no more of it than the count does.
  Archiving or deleting it (`ora study delete` archives) does not end that hold; its maker, or an owner or admin of
  the organization, sharing it with the organization does (`ora study set-visibility <id> --visibility org`, after
  `ora study restore <id>` if it is archived): you can then open it, and it is aged and matched like your own.

## Proving a setup by hand

When a check answers `unknown`, create the same body over one or two tasks, launch it, and for every group that
carries an add-on read a run's trace: `ora study run-trajectory <id> <runId> --json`. Its steps must show a real tool
call from that add-on (`steps[].mcp`), and the tool's answer must hold data, not an error or an empty list. A run that
succeeded with no call proves the add-on never attached. Runs carry their group's key in `runs[].arm`. A web access
group attaches no server: look for a step with `url_host` or `search_query` that is the agent's own (no `mcp` on it,
and not a loopback address).

`ora study delete <id>` archives a study: it leaves the default list and every public page, and is read-only until
`ora study restore <id>` brings it back.
