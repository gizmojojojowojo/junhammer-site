---
title: "AI Agents for Small Business: Where They Pay Off First"
seoTitle: "AI Agents for Small Business: Where They Pay Off First"
description: "Where AI agents pay off first for a small business: a four-question test, six common jobs ranked, and which ones to keep a person on."
date: "2026-12-23"
topic: "AI"
pillar: false
draft: false
image: "/images/posts/ai-agents-for-small-business.webp"
faqs:
  - q: "What is an AI agent for a small business?"
    a: "An AI agent is software in which a language model decides its own next steps and which tools to use to finish a task, such as reading an email, looking up a customer and drafting a reply. A workflow follows fixed steps you define. Many small business jobs need only a workflow."
  - q: "How many small businesses use AI agents?"
    a: "Gusto's 2026 survey of 1,731 owners of businesses with 25 or fewer employees found 28% of small businesses that use AI also use AI agents, up from 17% in July 2025. The figure is a share of AI users, not of all small businesses."
  - q: "What should a small business automate first with AI?"
    a: "Start with a job that repeats every week, has a result you can check, makes mistakes that are cheap to catch, and uses data the software can already read. Lead intake, drafting routine replies and research summaries usually pass all four tests."
  - q: "Which jobs should a small business not give to an AI agent?"
    a: "Keep a person on anything that moves money, makes a promise to a customer, or decides who gets hired, approved or served. A Canadian tribunal held Air Canada responsible for wrong information its website chatbot gave a customer."
  - q: "Do I need an AI agent or a simpler workflow?"
    a: "If the steps are the same every time, a workflow is cheaper to build, run and test. Gartner analyst Anushree Verma said many use cases positioned as agentic do not require agentic implementations. Use an agent when the steps depend on what the request needs."
  - q: "How much does an AI agent cost for a small business?"
    a: "It depends on scope, integrations and how much testing the job needs. A workflow with one AI step usually costs less than an agent. My AI agent cost guide collects published 2026 build and running cost ranges, each linked to its source."
---

## Key takeaways

- AI agents pay off first on jobs that repeat every week, produce a result you can check, fail cheaply and use data the software can already read.
- In Gusto's 2026 survey of owners of businesses with 25 or fewer employees, 28% of small businesses using AI also use AI agents, up from 17% in July 2025 ([Gusto, 2026](https://gusto.com/resources/gusto-insights/smb-ai-use-2026)).
- The same survey found 60% of AI adopters use it to draft marketing content and 49% to write routine customer emails ([Gusto](https://gusto.com/resources/gusto-insights/smb-ai-use-2026)).
- Only 14% of small business owners in a Goldman Sachs survey said AI is fully embedded in their core operations, while 76% reported using AI ([Goldman Sachs, 2026](https://www.goldmansachs.com/pressroom/press-releases/2026/small-businesses-embrace-ai-but-need-training-and-support-to-fully-harness-it)).
- Gartner predicts over 40% of agentic AI projects will be canceled by the end of 2027, and estimates only about 130 of the thousands of agentic AI vendors are real ([Gartner, 2025](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)).
- A Canadian tribunal held Air Canada responsible for wrong information its chatbot gave a customer ([Moffatt v. Air Canada, 2024](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)). Keep a person on anything that makes a promise.

AI agents for small business are easy to buy and hard to place. Vendor guides list a dozen jobs an agent could do. Few say which job to start with, or what happens when the agent gets it wrong.

This guide gives you a four-question test for picking the first job, ranks six common small business jobs against it, and names the ones to keep a person on. I build AI agents and automations in the Denver metro, and the examples come from builds on this site.

## What is an AI agent for a small business?

An AI agent is software in which a language model decides its own next steps and which tools to use to finish a task. A workflow runs the model through fixed steps you define. Both can read an email, look up a customer and draft a reply.

The difference matters for cost and testing. A workflow does the same thing every time, so it is cheaper to run and easier to check. An agent can handle requests that need one lookup or five, but it makes more model calls and needs tighter limits. My guide to [AI agents vs AI workflows](/blog/ai-agent-vs-ai-workflow/) covers the trade-off in detail.

Vendors blur the line. Gartner calls it "agent washing": rebranding existing products such as AI assistants, robotic process automation and chatbots "without substantial agentic capabilities" ([Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)). Ask any vendor which decisions the software makes on its own.

## How many small businesses use AI agents?

About 28% of small businesses that use AI also use AI agents, according to Gusto's survey of 1,731 owners of businesses with 25 or fewer employees, fielded August 17 to September 7, 2026 ([Gusto](https://gusto.com/resources/gusto-insights/smb-ai-use-2026)). That is up from 17% in July 2025.

Two cautions apply. The 28% is a share of AI users, not of all small businesses. Gusto also defines agents as systems that act "without human oversight," which is broader than what many owners would call an agent.

Overall AI use figures vary with who gets asked:

| Source | Who was asked | AI use |
| --- | --- | --- |
| [Gusto, December 2026](https://gusto.com/resources/gusto-insights/smb-ai-use-2026) | 1,731 owners, 25 or fewer employees | 67% use AI tools |
| [Goldman Sachs, March 2026](https://www.goldmansachs.com/pressroom/press-releases/2026/small-businesses-embrace-ai-but-need-training-and-support-to-fully-harness-it) | 1,256 participants in its 10,000 Small Businesses program | 76% use AI |
| [Intuit QuickBooks, May 2026](https://www.intuit.com/blog/global-stories/ai-impact-report/) | More than 34,000 small and midsize business owners in four countries | 77% of US businesses use AI regularly |
| [US Census Bureau, May 2026](https://census.gov/library/stories/2026/05/ai-use-businesses.html) | Nationally representative survey of US firms, December 2025 to May 2026 | 17% to 20% of all firms; under 20% of firms with four or fewer employees |

The owner surveys reach business owners who already engage with a program or a software vendor. The Census Business Trends and Outlook Survey samples firms across the economy. The honest read: AI use is common among owners who are paying attention, and full integration is rare. Goldman Sachs found only 14% of owners said AI is fully embedded in their core operations.

## Where do AI agents pay off first?

AI agents pay off first on jobs that pass four tests. A job that fails one of them is a later project, or a job for a simpler workflow.

1. **It repeats every week.** Volume is where time savings come from. A task you do twice a year is cheaper to keep doing by hand.
2. **You can check the result.** You need a clear definition of a good result, so you can test the software before it runs and spot-check it after.
3. **A mistake is cheap to catch.** A wrong draft that a person reads before sending costs a minute. A wrong refund promise sent to a customer can cost much more.
4. **The data is already readable.** The job uses an inbox, a form, a CRM or documents the software can read. If the information lives in someone's head, write it down first.

Goldman Sachs found the top barriers for small businesses were "lack of technical expertise, difficulty choosing tools, and data privacy concerns" ([Goldman Sachs](https://www.goldmansachs.com/pressroom/press-releases/2026/small-businesses-embrace-ai-but-need-training-and-support-to-fully-harness-it)). The four tests answer the second barrier. Pick the job first, then the tool.

## Six small business jobs, ranked

Here is how six jobs that vendor guides often recommend score against the four tests. Intuit reports AI adoption is highest in marketing, admin and customer service ([Intuit](https://www.intuit.com/blog/global-stories/ai-impact-report/)), so most of these sit in those areas.

| Job | Repeats weekly | Result you can check | Mistake cheap to catch | Data readable | Start here? |
| --- | --- | --- | --- | --- | --- |
| Lead intake and triage | Yes | Yes | Yes, with a person on replies | Yes | First |
| Drafting routine customer replies | Yes | Yes | Yes, if a person sends | Yes | First |
| Research and summaries | Yes | Yes | Yes | Usually | First |
| Expense categorizing and bookkeeping prep | Yes | Yes | Yes, with review | Yes | Second |
| Answering customers live on your website | Yes | Hard | No | Depends | Later |
| Refunds, payments, hiring or approvals | Varies | Hard | No | Varies | Keep a person |

### 1. Lead intake and triage

Leads arrive by web form, email and voicemail. Software reads each one, sorts out spam, pulls out the contact details and urgency, files it in your CRM and drafts a reply for a person to approve. The job repeats daily, and you can score it field by field.

My [roofing lead intake build](/work/roofing-lead-intake/) does this for a fictional roofer in Parker, Colorado. On 40 test messages it sorted all 40 into the right category and flagged all 8 emergencies. It is a workflow with one AI step, which is often enough for intake.

### 2. Drafting routine customer replies

Gusto found 49% of small businesses using AI already use it to write routine customer emails ([Gusto](https://gusto.com/resources/gusto-insights/smb-ai-use-2026)). The step up is a system that reads the incoming message, pulls the order or appointment details and drafts the reply in your voice. A person reads and sends. Errors stay inside your team.

### 3. Research and summaries

Competitor checks, supplier comparisons and meeting prep repeat often, and the output is a document a person reads anyway. This is a good fit for an agent, because the number of searches depends on the question.

### 4. Expense categorizing and bookkeeping prep

Categorizing transactions repeats weekly and is easy to check against last month. Keep it to preparation. A person or your accountant approves before anything posts.

### 5. Answering customers live on your website

This one fails the third test. A live answer reaches the customer before anyone reads it. In Moffatt v. Air Canada, the airline's chatbot told a grieving traveler he could claim a bereavement fare within 90 days after booking, which conflicted with the airline's own policy page. The tribunal wrote: "It should be obvious to Air Canada that it is responsible for all the information on its website," and ordered it to pay $812.02 ([Civil Resolution Tribunal, February 14, 2024](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)).

The amount was small, and the rule applies to any business: whatever your chatbot says, your business said. Build live chat only after you have a tested answer set, answers limited to your own pages, and a clear handoff to a person.

### 6. Refunds, payments, hiring or approvals

Anything that moves money, makes a binding promise, or decides who gets hired, approved or served stays with a person. Colorado businesses have one more reason: the state's AI law covers automated decision-making in consequential decisions and is set to take effect January 1, 2027. My [Colorado AI law guide for small businesses](/blog/colorado-ai-law-small-business/) explains what it covers.

## How do you start an AI agent project without wasting money?

Start with one job from the top of the table, a written test, and read-only access. Gartner expects over 40% of agentic AI projects to be canceled by the end of 2027 "due to escalating costs, unclear business value or inadequate risk controls" ([Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)). A narrow first build avoids all three.

1. **Pick one job.** Use the four tests. Write down how long the job takes your team each week now.
2. **Write the test set.** Collect 30 to 50 real examples with the answers you expect, including messages the software should refuse or pass to a person.
3. **Choose workflow or agent.** If the steps never change, build a workflow. Gartner analyst Anushree Verma put it plainly: "Many use cases positioned as agentic today don't require agentic implementations."
4. **Start read-only.** The software reads and drafts. A person approves anything that changes data or reaches a customer.
5. **Measure, then widen.** Run the test set after every change. Add each real-world failure as a new test.

For budget, my [AI agent cost guide](/blog/ai-agent-cost/) lists published 2026 build and running cost ranges.

## How I help small businesses with AI agents

I am an AI engineer in the Denver metro. I build [AI agents](/services/ai-agent-development/) scoped to one job and tested before they ship, and [AI automation](/services/ai-automation/) when a fixed workflow will do the job for less. If you are still deciding where AI fits, start with [AI consulting](/services/ai-consulting/).

What I have built:

- [Roofing lead intake](/work/roofing-lead-intake/) that sorted 40 of 40 test messages correctly and filed leads in HubSpot and Asana, with every reply waiting for a person
- A [map agent](/work/map-agent/) that passed all 65 test questions across three trials each
- [Launch Relay](/work/launch-relay/), marketing tools where the agent proposes changes and has no tool to approve its own

Tell me the job you want to hand off, and I will tell you whether it needs an agent, a workflow or neither. [Get in touch](/contact/).

## FAQ

### What is an AI agent for a small business?

An AI agent is software in which a language model decides its own next steps and which tools to use to finish a task, such as reading an email, looking up a customer and drafting a reply. A workflow follows fixed steps you define. Many small business jobs need only a workflow.

### How many small businesses use AI agents?

Gusto's 2026 survey of 1,731 owners of businesses with 25 or fewer employees found 28% of small businesses that use AI also use AI agents, up from 17% in July 2025. The figure is a share of AI users, not of all small businesses.

### What should a small business automate first with AI?

Start with a job that repeats every week, has a result you can check, makes mistakes that are cheap to catch, and uses data the software can already read. Lead intake, drafting routine replies and research summaries usually pass all four tests.

### Which jobs should a small business not give to an AI agent?

Keep a person on anything that moves money, makes a promise to a customer, or decides who gets hired, approved or served. A Canadian tribunal held Air Canada responsible for wrong information its website chatbot gave a customer.

### Do I need an AI agent or a simpler workflow?

If the steps are the same every time, a workflow is cheaper to build, run and test. Gartner analyst Anushree Verma said many use cases positioned as agentic do not require agentic implementations. Use an agent when the steps depend on what the request needs.

### How much does an AI agent cost for a small business?

It depends on scope, integrations and how much testing the job needs. A workflow with one AI step usually costs less than an agent. My AI agent cost guide collects published 2026 build and running cost ranges, each linked to its source.

## Sources

- [From Experiment to Habit: Small Businesses Are Deepening AI Use and Extending their Competitive Advantage](https://gusto.com/resources/gusto-insights/smb-ai-use-2026), Gusto Insights, December 15, 2026
- [Small Businesses Embrace AI but Need Training and Support to Fully Harness It](https://www.goldmansachs.com/pressroom/press-releases/2026/small-businesses-embrace-ai-but-need-training-and-support-to-fully-harness-it), Goldman Sachs, March 17, 2026
- [2026 AI Impact Report](https://www.intuit.com/blog/global-stories/ai-impact-report/), Intuit, May 12, 2026
- [Large Firms With at Least 20 Employees Biggest AI Users](https://census.gov/library/stories/2026/05/ai-use-businesses.html), US Census Bureau, May 2026
- [Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), Gartner, June 25, 2025
- [Moffatt v. Air Canada, 2024 BCCRT 149](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do), Civil Resolution Tribunal of British Columbia, February 14, 2024
