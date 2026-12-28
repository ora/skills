# The guide

Show this to the person before any command, in your own words and their language, as one message. Keep
it short: the steps, what they decide, and what to know before the first run. Don't suggest any fix
here, and don't guess at what agents get wrong: nothing has been measured yet. Give no number you
don't have yet, not even as an example: no run count, cost or score. The run count comes at step 2,
from the prompts and agents the person approves.

## What to say

**What this does.** We test how AI agents do on your site: whether they find it, get the right answers
and finish the job. Then we find why they fail, suggest changes to the Markdown Ora Front serves them,
publish the ones you approve, recommend the fixes only your team can make on the site, and test again
to see whether they helped.

**What you need.**

- The ora CLI, 0.32.0 or newer, signed in with the `runs:read` scope, so I can read each agent's answer.
  I check it with `ora whoami`. If a scope is missing, you sign in again yourself, in your own terminal
  outside this chat (`ora login`). Never paste a key into the chat.
- Your site connected to Ora Front. Edits reach agents only when Front's serving mode is `autopilot`.
- Runs left in your Ora plan. Each measurement is one run per prompt per agent, times
  the repeats you choose (1 unless you ask for more).

**The steps, and where you decide.**

| Step | What I do | What you do |
|---|---|---|
| 1. Read the site | Read every page as agents get it, and the questions agents asked. Note what to check, and show no conclusion until runs test it | Nothing |
| 2. Intents | Suggest the jobs agents bring to your site from their questions, draft prompts and what a right answer must say | Pick what matters, approve the prompts and the facts a right answer holds, choose agents and repeats |
| 3. Baseline | Send each prompt to real agents as journeys before anything changes, and have two blind judges check every answer against your site's facts | Approve the runs it spends |
| 4. Findings | Show 3 to 5 problems the runs prove, each with its page and an agent quote | Read them. No fixes yet |
| 5. Proposals | Ask for any missing facts in one message, then show one card per change, and recommendations for the fixes only your team can make on the site | Answer, then approve, change or reject each card |
| 6. Publish | Publish only the cards you approved, check agents get them, give you the undo command | Nothing more |
| 7. Measure again | Measure and judge the same way, and show before and after here, in tables | Approve the runs, then choose: more changes, revert, or stop |
| 8. Hand over | List every live edit, the before and after, and how to undo each | Nothing more |

**Good to know.** Say every line below. You may reword them, but drop none.

- Until the first measurement, I only take notes. What I notice while reading your site is something
  to check, not a finding, and I suggest no fix until runs show it.
- A measurement uses real agents, takes minutes, and spends runs. Once you approve the prompts and
  agents, I tell you the exact count and ask before each one.
- Agents vary from run to run, so a small move, such as one or two runs, is noise, not a result. You can
  have each prompt sent to each agent more than once: it costs more runs and makes a real change easier
  to see.
- A published edit is live at once: every agent that asks for that page's Markdown gets the new text.
  The HTML page doesn't change: people in a browser, and agents that read the HTML, still get the old text. One command undoes it.
- An edit doesn't follow the live page. If you change the page later, agents keep the edit until it is
  updated or removed.
- Two blind judges check each answer against facts quoted from your site, and every label comes with
  the answer's own words, so you can check it. Every sentence I add comes from your site or from you:
  I work only from your public site, the ora CLI and your answers.
- The plan, results and edit log are saved in `improve-for-agents/<host>/` in this folder.

**To start**, tell me the site's address, and ask anything about the steps.

## A later visit

When `improve-for-agents/<host>/plan.md` already exists, don't repeat the whole guide. Say in two or three
lines where the last visit stopped (its date and step, from the plan file), that a new loop starts with
a fresh baseline, and ask whether to go on. Quote the old plan only as history ("the last visit
found..."): run "Before you start" and step 1's reads again before you say where things stand today.
