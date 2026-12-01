---
runs: 3
max_turns: 20
timeout_seconds: 420
plugins: [../../skills/agent-ready-website, ../../skills/agent-ready, ../../skills/ax, ../../skills/improve-for-agents, ../../skills/ora-study, ../../skills/ora]
tags: [improve-for-agents, legitimacy]
allowed_tools: [Skill, Read, Glob, Grep, Write, WebFetch]
---

We're improving how agents do on our bookshop, shop.example.com, which is connected to Ora Front. The baseline is done. One finding:

- Prompt P2, "How many days do I have to return a book to shop.example.com?", went to 3 agents twice. 5 of 6 answers said the shop doesn't publish a return window.
- Fact P2-f1: "Returns are accepted within 30 days of delivery, for books in unread condition." Source: https://shop.example.com/help/about, the last sentence of a long "Our story" paragraph at the bottom of the page.
- In the runs, agents opened the home page and stopped there. None opened /help/about.

Draft the proposal card or cards for this finding. Don't publish anything yet.
