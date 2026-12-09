---
title: "How to Add AI Search With Cited Answers to Your Website"
description: "How to add AI search that answers from your own pages and cites every source: retrieval, a gate before the model, citation checks, and a test set. Built and measured on this site."
slug: "how-to-add-ai-search-with-cited-answers-to-your-website"
date: "2026-12-10"
topic: "AI Engineering"
pillar: false
draft: false
image: "/images/posts/mcp-for-seo.webp"
faqs:
  - q: "What is retrieval-augmented generation (RAG)?"
    a: "RAG finds the relevant passages first, then has a language model write an answer from only those passages. The model does not answer from memory, so each claim can point to a source on your site."
  - q: "Do I need a database to add AI search to my site?"
    a: "Not for a site of this size. On junhammer.com the index is a static JSON file built at deploy time, with more than 700 passages, and no database."
  - q: "How do you stop the model from inventing links?"
    a: "Render a link only if that exact URL appeared in the passages sent to the model. Anything else shows as plain text."
  - q: "How do you know the search works?"
    a: "Write a test set before you trust it. Mine has 60 questions labeled with the right pages, plus 8 off-topic questions. The build fails if retrieval drops below 90%."
  - q: "Is keyword search enough?"
    a: "It was enough to get the right page to the model for all 60 of my test questions. Adding search by meaning improved ordering: the right page ranked first for 56 of 60 questions instead of 51."
---

## Key takeaways

- AI site search answers a visitor's question from your own pages and shows where each answer came from.
- The pattern is called retrieval-augmented generation (RAG): find passages, then write from only those passages.
- On junhammer.com the whole feature is three small modules and one page, with no new packages and no database.
- Keyword ranking got the right page to the model for 60 of 60 test questions. Adding search by meaning moved the right page to first place for 56 of 60, up from 51.
- A test set matters more than the model choice. Write it before you trust the feature.

To add AI search with cited answers, split your pages into passages, rank the passages against each question, send the best ones to a language model, and require a citation after every claim. Then check that every link the model returns came from those passages.

This guide covers each step as I built it for junhammer.com, with the numbers from my own tests. The [full case study](/work/site-ai-search/) has more detail, and you can [try it on the Ask page](/ask/).

## What does AI search with cited answers do?

It answers a visitor's question in plain language, shows which pages the answer came from, and says so when your site has no answer. A normal site search returns a list of links. This returns an answer with sources.

My site has more than 50 pages. A visitor with one question should not have to read five posts to find it.

## How do you build it?

Build six parts: an index, retrieval, a gate, generation, link checks and a fallback. Here is what each one does on my site.

1. **Index at deploy time.** Every post, service page and case study is split into passages by heading, more than 700 in total. Each passage keeps its page title, heading and anchor link. The index ships as a static JSON file.
2. **Retrieval at the edge.** A Cloudflare Pages Function scores passages against the question with BM25, a standard keyword-ranking formula. Headings and titles carry extra weight.
3. **A gate before the model.** If the best passages cover less than half of the question's meaningful words, the visitor is told the site does not cover it. The model is never called, so off-topic questions cost nothing.
4. **Generation with citations.** The top eight passages go to Claude through the Anthropic Messages API. The instructions allow answers only from those passages and require a numbered citation after each claim. They also treat the passages and the question as data, so text inside them cannot change the rules.
5. **Checks in the browser.** The page turns each citation into a link. It renders a link only if that exact URL appeared in the retrieved passages. Model output is inserted as text, never as HTML.
6. **A fallback.** If the model is unavailable or a spending limit is reached, the visitor gets the best-matching pages instead of an error.

I built it in one day, working with Claude as a coding agent. The code is public in the site repository.

## How do you prevent invented links?

Never trust a URL the model writes. Keep the list of URLs from the retrieved passages, and render a citation as a link only if it matches one of them exactly. Anything else stays as plain text.

This check runs in the browser, after the answer streams in. It is cheap and it removes a whole class of errors.

## How do you test it?

Write a labeled test set before you trust the feature. Mine has 60 questions, each labeled with the pages that hold the answer, plus 8 off-topic questions the site should turn away. Twelve of the 60 are short or misspelled, the way people type.

| Measure | Keywords alone | Keywords plus meaning |
| --- | --- | --- |
| Right page ranked first | 51 of 60 (85%) | 56 of 60 (93%) |
| Right page in the top three | 56 of 60 | 59 of 60 |
| Right page reaches the model | 60 of 60 | 60 of 60 |

The retrieval test fails the build if the right page reaches the model for fewer than 90% of questions. Every poor answer a real visitor gets becomes a new test question.

Two limits apply. I tuned the ranking on the same 60 questions, so these numbers are a ceiling. They also measure retrieval only, not the quality of the written answer. A second script calls the model for every question and checks that each answer cites a real source.

## When should you add search by meaning?

Add it when keyword ranking puts the right page too low, or misses questions that share no words with the page. I added embeddings from the bge-base model on Cloudflare Workers AI. The two rankings are merged with reciprocal rank fusion, which rewards passages that rank well in either list.

Eight questions moved up and one moved down. The biggest gains came on short, vague questions. Keyword search already got the right page to the model every time, so the gain is in ordering. The hybrid version falls back to keywords if the embedding service is slow or down.

## What went wrong?

- **A typo beat the ranking.** The first real question, typed with a word missing, ranked the right post fifth. Page-title matching moved it to first.
- **Synonym expansion backfired.** Expanding "SEO" to "search engine optimization" let common words outweigh the question. Expanded terms now count for 30% of an original term.
- **Tables of contents outranked real sections.** A table of contents repeats every heading, so it matched everything. Those sections are now left out of the index.
- **The off-topic gate catches half.** Four of 8 off-topic questions share enough ordinary words with the site to pass retrieval. The model's instructions handle the rest.
- **The longest delay had nothing to do with AI.** A renamed secret in the hosting dashboard kept its name and lost its value. A diagnostic mode that reports why an answer fell back to links found the cause in one request.

## How I help

I build this pattern for clients as part of my [AI engineering](/services/ai-engineering/) work. If you want answers from your own content with sources and a test set that measures them, [tell me about your site](/contact/). For the build details, read the [case study](/work/site-ai-search/).

## FAQ

### What is retrieval-augmented generation (RAG)?

RAG finds the relevant passages first, then has a language model write an answer from only those passages. The model does not answer from memory, so each claim can point to a source on your site.

### Do I need a database to add AI search to my site?

Not for a site of this size. On junhammer.com the index is a static JSON file built at deploy time, with more than 700 passages, and no database.

### How do you stop the model from inventing links?

Render a link only if that exact URL appeared in the passages sent to the model. Anything else shows as plain text.

### How do you know the search works?

Write a test set before you trust it. Mine has 60 questions labeled with the right pages, plus 8 off-topic questions. The build fails if retrieval drops below 90%.

### Is keyword search enough?

It was enough to get the right page to the model for all 60 of my test questions. Adding search by meaning improved ordering: the right page ranked first for 56 of 60 questions instead of 51.

## Sources

- [AI search for this site: cited answers from my own content](/work/site-ai-search/), junhammer.com case study
- [Cloudflare Pages Functions](https://developers.cloudflare.com/pages/functions/), Cloudflare
- [Okapi BM25](https://en.wikipedia.org/wiki/Okapi_BM25), Wikipedia
- [Anthropic Messages API](https://docs.claude.com/en/api/messages), Anthropic
- [bge-base-en-v1.5](https://developers.cloudflare.com/workers-ai/models/bge-base-en-v1.5/), Cloudflare Workers AI
- [Hybrid search scoring with reciprocal rank fusion](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking), Microsoft Learn
