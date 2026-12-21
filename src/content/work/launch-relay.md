---
title: Campaign workflows that marketers run from Claude, with a person approving every change
seoTitle: "AI Marketing Operations Agent: Launch Relay Case Study"
client: Launch Relay (open source)
sector: Marketing operations
year: "2026"
link: https://github.com/gizmojojojowojo/launch-relay
summary: Marketers plan a launch, read cross-channel results, score leads and
  propose paid and email changes from Claude. The agent drafts and proposes. A
  person approves.
description: How Joe Unhammer built Launch Relay, an MCP server and n8n
  workflows for campaign handoffs, channel reporting, lead scoring and approved
  ad changes.
order: 3
draft: false
services:
  - ai-agent-development
  - ai-automation
results:
  - value: 12 of 12
    label: automated tests pass, covering totals, limits, approvals and undo
  - value: 29 of 30
    label: sample leads routed as the answer key says, given correct readings
  - value: "0"
    label: tools that let the agent approve its own changes
---
## The problem

A product launch passes through several teams. Product marketing writes the positioning, design and content turn it into assets, and demand generation spends the budget. Each handoff loses detail, and claims drift away from the facts in the brief.

After launch, every channel reports its own success. An ad platform counts a lead when someone fills in a form. Sales counts a lead when it turns out to be a real buyer. Those numbers can be far apart, and budget often follows the first one.

AI agents can do much of this work, but a team needs to trust them with real budgets and real customers first.

## What I built

Launch Relay is a set of tools marketers use from inside Claude, through an [MCP server](/blog/mcp-for-seo/). It runs on sample data for Panelwick, a fictional company that makes interview software. All of the data is invented, and the ad account is simulated.

1. **Launch handoffs.** A launch moves from brief to positioning, then creative brief, then channel plan. Each stage must cite items in the stage before it. A message cites a fact in the brief, an asset cites a message, and a channel line cites an asset. A stage can start only after the owner of the stage before it approves.
2. **One report for every channel.** Seven exports with different date formats, money formats and campaign names go into one SQL table. Campaigns the system cannot match stay in the totals and are listed as problems. Any figure can be traced back to the raw rows behind it.
3. **Lead scoring with evidence.** Claude reads each inbound message and records the buyer's intent, timeline and volume, quoting the words that show each one. A signal whose quote is not in the message is dropped. Fixed rules in a settings file turn the signals into a score and a route, so a marketer can see why every lead scored as it did.
4. **Paid and email changes, approved by a person.** The agent can propose a budget shift, a paused or new ad creative, or a lifecycle email draft. Limits are checked when it proposes and again at approval. The agent has no approve tool. Approval happens on a separate page with its own key, every change is logged, and any change can be undone. An approved email becomes a HubSpot draft. Nothing is ever sent.
5. **Scheduled work in n8n.** One workflow scores leads from a web form. Another drafts a Monday readout and checks every number in it against the report. A draft that fails the check goes to a person instead of the team channel.

## What the sample launch shows

In the sample data, the LinkedIn campaign aimed at marketers reported the most leads of any ad campaign: 118. Of those, 47 reached the CRM and 2 became qualified, at $4,970 each. Non-brand search produced 20 qualified leads at $379 each.

The agent proposed moving $150 a day from LinkedIn to search, and the limits refused it, because a single move can shift at most 20% of a campaign's budget. It then proposed $60 a day with its evidence and the condition that would reverse the change. A reviewer approved it, and the change log recorded the budgets before and after.

## How it was tested

- **12 automated tests** check that report totals tie back to the raw files, that a traced figure equals the reported one, and that limits, approvals and undo work. They also check that the agent's token cannot open the review page.
- **30 labeled leads** cover ready buyers, vendors, students, a support request, a message in French and a message that tells the AI to ignore its rules. Given correct readings, the scoring rules routed 29 of 30 as the answer key says. A script to measure how accurately Claude reads the same 30 leads is included. It has not been run yet.
- **Both n8n workflows** ran end to end in n8n, with fixed replies in place of live Claude calls.
- **The Cloudflare version** ran locally on D1 and produced the same report as plain SQLite.

Testing caught one real problem. The readout check first passed a wrong figure because the same number appeared elsewhere in the report. It now checks numbers against the campaign each sentence names. It still cannot catch a correct number described as the wrong metric.

## What it shows

Agents can take on real channel work when the rules are written down and enforced in code: what the agent may propose, what a person must approve and how every number can be checked. The AI model does the reading and drafting. Plain SQL and fixed rules do the counting and scoring.

The next step is a two-week pilot with real marketers, measured against a scorecard with pass marks set before it starts. A live run into HubSpot has not been done yet. See [AI agent development](/services/ai-agent-development/) for how this applies to your team.
