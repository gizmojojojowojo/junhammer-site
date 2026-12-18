---
title: "LLM SEO: How Large Language Models Choose Sources"
seoTitle: "LLM SEO: How Large Language Models Choose Sources"
description: "LLM SEO explained through the five steps from question to citation, with what 2026 studies measured at each step and what to fix on your site first."
slug: "llm-seo"
date: "2026-12-16"
topic: "AEO"
pillar: false
draft: false
image: "/images/posts/llm-seo.webp"
faqs:
  - q: "What is LLM SEO?"
    a: "LLM SEO is the work of making your pages easy for AI assistants such as ChatGPT, Claude, Gemini and Perplexity to find, read and cite when they answer a question. It overlaps heavily with AEO and GEO."
  - q: "How do large language models choose sources?"
    a: "The model decides whether to search, rewrites the question into search queries, gets back a set of candidate pages, reads the parts that look relevant, and cites a few of them. Studies of ChatGPT find that pages ranked higher in its results and worded closer to the question are cited more often."
  - q: "Is LLM SEO different from regular SEO?"
    a: "The foundation is the same: crawlable, indexed, useful pages. Two things are added. You check which rewritten queries an assistant runs, and you measure citations inside answers as well as rankings and clicks."
  - q: "Do I need an llms.txt file for LLM SEO?"
    a: "Google says Google Search ignores llms.txt files, so adding one neither helps nor hurts there. Other systems may use them. Treat it as optional and put crawler access, indexing and page content first."
  - q: "Can I control what an LLM says about my business from memory?"
    a: "You cannot edit a trained model. You can choose whether training crawlers such as GPTBot may read your site, keep your facts consistent across the web, and publish clear pages that assistants can find when they search."
  - q: "How do I measure LLM SEO?"
    a: "Run a fixed set of buyer questions through each assistant several times and record whether you are cited, mentioned or absent. For Google, use the generative AI performance report in Search Console, which shows clicks and impressions from AI Overviews and AI Mode."
---
**Key takeaways**

- LLM SEO is the work of getting your pages found, read and cited by AI assistants. It runs on five steps: the model decides to search, rewrites the question, retrieves pages, picks passages, and cites a few.
- Your page competes for queries you never see. In a [2026 study of ChatGPT](https://arxiv.org/abs/2610.15382), none of the observed GPT-5.5 Instant runs searched the user's exact words.
- Retrieval and citation are separate wins. [AirOps](https://www.airops.com/research/influence-of-retrieval-fanout-and-google-serps-in-chatgpt) found that ChatGPT cited 15% of the 548,534 pages it retrieved.
- Position still counts. In the same AirOps data, 43.2% of pages ranking first in Google were cited, 3.5 times the rate of pages outside the top 20.
- Titles that match the question help. Pages with at least 50% title overlap were cited 20.1% of the time, versus 9.3% for pages under 10%.
- Google says you can [skip llms.txt, content chunking and AI-only rewrites](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) for Google Search.

Many LLM SEO guides are lists of tips. A tip is hard to judge until you know which part of the process it is supposed to change. This guide walks through the five steps between a question and a citation, what researchers measured at each step in 2026, and what you can do about it on your own site.

I also built a small version of this pipeline. The [AI search on this site](/work/site-ai-search/) retrieves passages from my own pages and cites them, so I will point out where that work taught me something.

## What is LLM SEO?

LLM SEO is the practice of making your pages easy for large language models to find, read and cite when they answer a question. The models sit behind assistants such as ChatGPT, Claude, Gemini and Perplexity, and behind Google's AI Overviews and AI Mode.

You will see the same work sold as AEO, GEO or LLMO. I cover the naming in [AEO vs GEO](/blog/what-is-aeo-and-geo-business-owners-guide-ai-search/). Google's view is that optimizing for generative AI search is ["still SEO"](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).

## How do large language models choose sources?

An assistant chooses sources in five steps: it decides whether to search, rewrites the question, retrieves candidate pages, selects the useful passages, and cites some of them. You can lose at any step, and each one has its own fix.

| Step | What the model does | What you can influence |
| --- | --- | --- |
| 1. Decide | Answers from memory or runs a search | Which questions you target |
| 2. Rewrite | Turns the question into one or more queries | The subtopics your page covers |
| 3. Retrieve | Gets a list of candidate pages | Crawler access, indexing, rankings |
| 4. Select | Reads titles, snippets and passages | Titles, headings, direct answers |
| 5. Cite | Links a few pages in the answer | Specific facts worth attributing |

[Anthropic's documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) describes the same loop for Claude. Claude decides when to search based on the prompt, the search can repeat several times in one request, and the final response comes with cited sources.

## Step 1: When does an LLM search instead of answering from memory?

An assistant searches when it judges that the question needs information it does not already hold. OpenAI says ChatGPT [may search automatically](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) when a question would benefit from current information.

This splits your questions into two groups:

- **Memory questions.** "What is a heat pump?" can be answered from training data. There may be no citation to win.
- **Search questions.** "Heat pump rebates in Colorado this year" needs a live source. Prices, rules, local options, comparisons and recent changes all lean this way.

**What to do:** spend your effort on the second group. Ask each of your target questions in ChatGPT and note whether the answer shows sources. If it never does, pick a more specific version of the question.

Memory and search also use different crawlers. [OpenAI's crawler page](https://developers.openai.com/api/docs/bots) says GPTBot collects content that may be used for training, and OAI-SearchBot surfaces sites in ChatGPT search. Each setting is independent, so you can allow one and block the other.

## Step 2: What does the model actually search for?

The model writes its own search queries, and they rarely match what the person typed. OpenAI says ChatGPT search [typically rewrites your query](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) into one or more targeted queries, and may send more specific ones after it reviews the first results.

Researchers at Xi'an Jiaotong University and the National University of Singapore recorded this in [a study of four ChatGPT settings](https://arxiv.org/html/2610.15382v2), revised in December 2026:

| ChatGPT setting | Queries per answer | Exact match to the user's question |
| --- | --- | --- |
| GPT-5.2 Instant | 2.36 | 5.5% |
| GPT-5.3 Instant | 1.06 | 0% |
| GPT-5.4 Thinking | 11.82 | 0% |
| GPT-5.5 Instant | 1.45 | 0% |

The Thinking setting behaved like a researcher. It ran 3.2 rounds of searching on average and narrowed its target each time. The share of its queries limited to a specific site rose from 25.1% in the first round to 54.7% in later rounds. The GPT-5.2 and Thinking settings were tested on smaller question sets than the other two, so compare the rows loosely.

Google does something similar, which it calls [query fan-out](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide). Its example starts with a lawn full of weeds and branches into herbicides, chemical-free removal and prevention.

**What to do:** cover the follow-up questions on the page that already answers the main one. AirOps found that ChatGPT split comparison questions into [separate searches for pricing, features or reviews](https://www.airops.com/research/influence-of-retrieval-fanout-and-google-serps-in-chatgpt) 38.4% of the time. A comparison page should include those sections. Keep it to one strong page. Google says creating separate pages for every query variation, when the main aim is to manipulate rankings or AI responses, [violates its spam policy](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).

## Step 3: How does a page get into the candidate set?

A page becomes a candidate when a search system can crawl it, index it and rank it for one of the rewritten queries. This is where classic SEO does its work.

Google says its AI features rely on its [core Search ranking systems](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) to retrieve pages. A page must be indexed and eligible to show a snippet. Your site must also be included in "Search generative AI features" in Search Console, so check that setting.

For ChatGPT, rankings in Google track with citations. AirOps compared cited pages with Google's results across 43,233 queries. It found that [55.8% of cited pages](https://www.airops.com/research/influence-of-retrieval-fanout-and-google-serps-in-chatgpt) ranked in the top 20 for at least one of them. Among the cited pages that ranked in a top 20, 32.9% ranked only for a follow-up query and not for the original question.

**What to do:** confirm three things before you rewrite anything.

1. OAI-SearchBot is allowed in robots.txt and at your firewall or CDN. OpenAI says sites that opt out [will not be shown in ChatGPT search answers](https://developers.openai.com/api/docs/bots).
2. The page is indexed in Google and Bing.
3. The page ranks for the specific question, or for a close follow-up to it.

My [10-point ChatGPT diagnosis](/blog/why-your-content-isnt-showing-up-in-chatgpt-answers/) gives a test for each of these.

## Step 4: What makes a model pick one page over another?

Higher position, closer wording and repeat appearances of the same site are the signals that held up across every ChatGPT setting in the 2026 study. Each one is modest by itself.

The [researchers](https://arxiv.org/html/2610.15382v2) scored each signal by how well it predicts a citation. On their scale, 0.5 is a coin flip and 1.0 is a perfect prediction.

| Signal | Score across four settings | Read it as |
| --- | --- | --- |
| Same site retrieved across repeated runs | 0.65 to 0.79 | Strongest signal measured |
| Position in the retrieved results | 0.61 to 0.70 | Helps every time |
| Word overlap between question and title or snippet | 0.55 to 0.58 | Small, and consistent |
| Snippet length | 0.54 to 0.58 | Varies by setting |
| How recently the page was published | 0.50 to 0.59 | Varies by setting |

Video pages and forum or social pages were cited less often than other candidates in all four settings.

Two larger datasets point the same way on wording. AirOps reported a [20.1% citation rate](https://www.airops.com/research/influence-of-retrieval-fanout-and-google-serps-in-chatgpt) for pages with at least 50% title overlap and 9.3% for pages under 10%. Ahrefs analyzed [1.4 million ChatGPT prompts](https://ahrefs.com/blog/why-chatgpt-cites-pages/) and found that cited pages had titles closer in meaning to the prompt than uncited pages did (0.602 versus 0.484 on a similarity score).

I saw this from the inside. In [my own site search](/work/site-ai-search/), headings and titles carry extra weight, and only eight passages reach the model. Adding page-title matching moved one right answer from fifth place to first. Tables of contents caused the opposite problem. They repeat every heading, so they outranked the sections that held the answers until I removed them from the index. ChatGPT's system is far larger and its rules are private, so take this as an illustration of how retrieval works.

**What to do:**

- Write the title as the plain answer to a question. "Heat Pump Costs in Denver: 2026 Ranges" gives a model more to match than "Our Guide to Comfort."
- Give each section a heading that names its subject, then answer in the first sentence. My [40-word rule](/blog/the-40-word-rule-how-to-structure-paragraphs-for-ai-citations-in-2026/) is a way to practice this.
- Build more than one useful page on your core subject. The study found that repeated runs often return different pages from the same site.

## Step 5: Why do retrieved pages go uncited?

An assistant retrieves many more pages than it needs, so a page can be found and still get no link. How many depends on who is counting.

| Study | What it counted | Result |
| --- | --- | --- |
| [AirOps, March 2026](https://www.airops.com/research/influence-of-retrieval-fanout-and-google-serps-in-chatgpt) | 548,534 retrieved pages | 15% cited |
| [Ahrefs, April 2026](https://ahrefs.com/blog/why-chatgpt-cites-pages/) | 1.4 million prompts | About 50% of URLs cited |
| [Jiang et al., December 2026](https://arxiv.org/html/2610.15382v2) | GPT-5.5 Instant, 80 questions run 20 times each | About 23 candidates and 6.5 cited pages per answer |

Ahrefs shows why the totals differ. Its data includes several types of source. URLs from the general search index were cited 88% of the time, and Reddit URLs were cited 1.93% of the time. Reddit made up 67.8% of everything left uncited. Any single "citation rate" you see quoted depends on that mix.

**What to do:** give the model something it has to attribute. Google recommends [non-commodity content](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide): first-hand experience and expert detail that goes beyond common knowledge. For a small business, that can mean your own project data, real photos with context, local rules you work with, or a process you can explain step by step. For the wider set of signals, see [how AI search engines decide what to cite](/blog/how-ai-search-engines-decide-what-to-cite-and-how-to-get-on-the-list/).

## What can you skip?

Google's guide names [several tactics you can ignore](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) for Google Search:

- **llms.txt files.** Google Search ignores them. They do no harm, and other services may use them.
- **Breaking content into tiny pieces.** There is no requirement to do this and no ideal page length.
- **Rewriting only for AI.** Google says its systems understand synonyms and general meaning.
- **Chasing inauthentic mentions.** Google says this is less helpful than it might seem.
- **Special schema.** Structured data is not required for AI features. Google still recommends it as part of regular SEO.

## What should you fix first?

Work through the steps in order, because a failure early on hides everything after it.

1. **Pick 10 to 20 buyer questions.** Keep the ones that make an assistant search.
2. **Check access.** Review robots.txt, firewall rules, indexing and the Search Console setting.
3. **Find the matching page.** Assign one page to each question. Build it if it is missing.
4. **Fix titles and section openings.** Match the question's wording and answer it first.
5. **Add the follow-ups.** Cover cost, comparison, timing and limits where buyers ask about them.
6. **Add one thing only you can say.** Use your own data, example or method.
7. **Measure, then repeat.**

## How do you measure LLM SEO?

Measure LLM SEO by running the same questions several times and tracking how often you are cited. One run is a weak test. In the 2026 study, [44.5% of the URLs](https://arxiv.org/html/2610.15382v2) that GPT-5.5 Instant retrieved for a question appeared in only one of 20 runs.

Track your whole site as well as single pages, because sites were more stable than exact URLs from run to run. My guide to [checking AI citations](/blog/how-to-check-ai-citations/) covers the manual method, and the [AI visibility checker](/ai-visibility-checker/) gives you a quick first read. My [budget agent](/agent/) runs this kind of test in public and logs every check.

For Google, open the [generative AI performance report](https://support.google.com/webmasters/answer/16984139) in Search Console. Google rolled it out to all properties as of August 31, 2026. It shows clicks and impressions from AI Overviews and AI Mode by page, country, device and date.

Retest when the models change. Searches per answer went from 2.36 to 1.06 to 1.45 across the three Instant versions in that study. The study's authors recommend re-evaluating your strategy whenever the model changes.

## How I help

I run LLM SEO as part of my [answer engine optimization](/services/answer-engine-optimization/) work. It starts with an AI visibility audit that shows where you are cited today and where you are missing. From there I review crawler access, restructure the pages that should be quoted, fix schema and entity signals, and report citations next to your SEO numbers each month.

I have led AEO and technical SEO for enterprise hospital systems, and I build AI search tools myself. If you want to know which of the five steps is holding your site back, [get in touch](/contact/). For the research behind content changes, read my [generative engine optimization guide](/blog/generative-engine-optimization/).

## Frequently asked questions

**What is LLM SEO?**
LLM SEO is the work of making your pages easy for AI assistants such as ChatGPT, Claude, Gemini and Perplexity to find, read and cite when they answer a question. It overlaps heavily with AEO and GEO.

**How do large language models choose sources?**
The model decides whether to search, rewrites the question into search queries, gets back a set of candidate pages, reads the parts that look relevant, and cites a few of them. Studies of ChatGPT find that pages ranked higher in its results and worded closer to the question are cited more often.

**Is LLM SEO different from regular SEO?**
The foundation is the same: crawlable, indexed, useful pages. Two things are added. You check which rewritten queries an assistant runs, and you measure citations inside answers as well as rankings and clicks.

**Do I need an llms.txt file for LLM SEO?**
Google says Google Search ignores llms.txt files, so adding one neither helps nor hurts there. Other systems may use them. Treat it as optional and put crawler access, indexing and page content first.

**Can I control what an LLM says about my business from memory?**
You cannot edit a trained model. You can choose whether training crawlers such as GPTBot may read your site, keep your facts consistent across the web, and publish clear pages that assistants can find when they search.

**How do I measure LLM SEO?**
Run a fixed set of buyer questions through each assistant several times and record whether you are cited, mentioned or absent. For Google, use the generative AI performance report in Search Console, which shows clicks and impressions from AI Overviews and AI Mode.

## Sources

- Jiang, Y., Zhang, S., Xing, A., Chang, X., and Xiao, X. [Understanding ChatGPT Citations: Evidence from Production Web Search Across Model Generations](https://arxiv.org/abs/2610.15382). Submitted October 11, 2026, revised December 12, 2026.
- AirOps (Oshen Davidson). [The Influence of Retrieval, Fan-out, and Google SERPs on ChatGPT Citations](https://www.airops.com/research/influence-of-retrieval-fanout-and-google-serps-in-chatgpt). March 12, 2026.
- Ahrefs (Louise Linehan). [Why ChatGPT Cites One Page Over Another](https://ahrefs.com/blog/why-chatgpt-cites-pages/). April 15, 2026.
- Google Search Central. [Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide). Updated December 2, 2026.
- Google Search Console Help. [Generative AI performance report (Search)](https://support.google.com/webmasters/answer/16984139). Accessed December 16, 2026.
- OpenAI Help Center. [Searching the web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt). Accessed December 16, 2026.
- OpenAI. [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots). Accessed December 16, 2026.
- Anthropic. [Web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool). Accessed December 16, 2026.
