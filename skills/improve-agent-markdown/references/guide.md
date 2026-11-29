# The guide

Show this to the person before any command, in your own words and their language, as one message. Keep
it short: the steps, what they decide, and what to know before the first run. Don't suggest any fix
here, and don't guess at what agents get wrong: nothing has been measured yet.

## What to say

**What this does.** We test how AI agents answer questions about your site, find where the Markdown
they read is the reason they get it wrong, suggest changes to that Markdown, publish the ones you
approve, and test again to see whether they helped.

**What you need.**

- The ora CLI, 0.32.0 or newer, signed in. If you're not, you run `ora login` yourself: never paste a
  key into the chat.
- Your site connected to Ora Front. Edits reach agents only when Front's serving mode is `autopilot`.
- Runs left in your Ora plan. Each measurement is one run per prompt per agent.

**The steps, and where you decide.**

| Step | What I do | What you do |
|---|---|---|
| 1. Read the site | Read every page as agents get it, and the questions agents asked | Nothing |
| 2. Intents | Ask for the intents you already track, suggest new ones from agents' questions, draft prompts and what a right answer must say | Pick what matters, approve the prompts and criteria, choose agents and runs |
| 3. Baseline | Measure with real agents before anything changes | Approve the runs it spends |
| 4. Findings | Show 3 to 5 problems the runs prove, each with its page and an agent quote | Read them. No fixes yet |
| 5. Proposals | Ask for any missing facts in one message, then show one card per change | Answer, then approve, change or reject each card |
| 6. Publish | Publish only the cards you approved, check agents get them, give you the undo command | Nothing more |
| 7. Measure again | Measure the same way and compare before and after | Approve the runs, then choose: more changes, revert, schedule, or stop |
| 8. Report | Write a report for your team as a draft | Review it, then approve it |

**Good to know.**

- A measurement uses real agents, takes minutes, and spends runs. I tell you the count and ask before
  each one.
- Agents vary from run to run, so a move of one or two runs is noise, not a result.
- A published edit is live at once: every agent that asks for that page's Markdown gets the new text.
  Visitors see the same page. One command undoes it.
- An edit doesn't follow the live page. If you change the page later, agents keep the edit until it is
  updated or removed.
- I work only from your public site, the ora CLI and your answers. Every sentence I add comes from your
  site or from you.
- The plan, results and edit log are saved in `ora-markdown/<host>/` in this folder.

**To start**, tell me the site's address, and ask anything about the steps.

## A later visit

When `ora-markdown/<host>/plan.md` already exists, don't repeat the whole guide. Say in two or three
lines where the last visit stopped (its date and step, from the plan file), that a new loop starts with
a fresh baseline, and ask whether to go on.
