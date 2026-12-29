---
title: "Fantasy Football Tools, Part 1: A Retrieval Problem, Not a Chunk Size Problem"
description: "I built a small retrieval-augmented generation (RAG) app over a season of NFL data, then scored it with 20 questions. The failures weren't where I expected."
pubDatetime: 2026-12-29T09:00:00-05:00
tags:
  - fantasy-football
  - ai
  - rag
  - azure
  - dotnet
---

This is the first post in a series about building fantasy football tools. I'm starting with a question-and-answer app over a season of stats and articles.

I wanted to learn retrieval-augmented generation (RAG) by building something instead of just reading about it. I picked fantasy football because I'd stay interested, there's plenty of data, and I can tell when an answer is wrong.

The code is on [GitHub](https://github.com/ChrisNeff/fantasy-football-rag).

## What I built

It's a .NET console app. You ask a question, it pulls the most relevant chunks out of a search index, and the model answers from those chunks with citations.

```text
stats (CSV) + articles (Markdown)
  -> chunk -> embed -> index in Azure AI Search

question
  -> hybrid search (top 3) -> prompt with sources -> gpt-5-mini -> answer
```

The pieces:

- Microsoft Foundry for the models (`gpt-5-mini` for chat, `text-embedding-3-small` for embeddings)
- Azure AI Search for hybrid search, keyword plus vector
- Keyless auth with `DefaultAzureCredential`, so there are no API keys to leak
- Microsoft Agent Framework for the chat loop (it started on Semantic Kernel)

The corpus is the 2024 regular season for the top 40 wide receivers and tight ends, using [nflverse](https://github.com/nflverse) data. That's 626 chunks of weekly stats (one per player per week) and 18 article sections split on headers.

The prompt tells the model to cite a chunk for every claim or say it doesn't know.

## Scoring it

Before building it I set two targets: 15 of 20 questions answered correctly, and the right chunk in the top 3 results at least 80% of the time. Then I wrote 20 questions I could check against the data, five each of four types. This was the Semantic Kernel version.

| Question type    | Right chunk retrieved | Answer correct |
| ---------------- | --------------------- | -------------- |
| Stat lookups     | 5/5                   | 5/5            |
| News and context | 5/5                   | 5/5            |
| Summaries        | 3/5                   | 2/5            |
| Comparisons      | 0/5                   | 0/5            |

That's 12 of 20 correct on the first run.

My first instinct with numbers like that is to go mess with chunk sizes. But lookups and news questions were perfect, with the right chunk at rank 1 every time. Chunk size wasn't the problem.

The failures were all questions that needed more than one thing at once. Ask "who had more receptions, Amon-Ra St. Brown or Brock Bowers?" and all three results were St. Brown. Bowers never showed up.

The good part is that the model didn't make anything up. On the comparisons it said it didn't have the information, which was true for what it had been handed.

## What I changed

I added one season-total chunk per player, 40 more chunks in all. A question about the whole season can now land on a single chunk instead of needing 17 weekly rows.

Answers went from 12 to 15 out of 20, which met the target. Retrieval only went from 13 to 14, still short of my 80% goal.

It helped some comparisons and not others. Having a season-total chunk doesn't mean it outranks the other player's weekly rows. One side can still crowd out the other.

The next thing I'd try is query decomposition: spot a comparison, search once for each player, and merge the results. I haven't built that yet. A reranker wouldn't fix it on its own, since it can only reorder what the search already returned.

## A couple of things that bit me

Keyless auth still needs role assignments. `az login` gets you a token, but you can still get a 401 until your identity has a data-plane role like Cognitive Services OpenAI User.

My vector field also got created wrong. I used `ReadOnlyMemory<float>`, and the SDK's `FieldBuilder` turned it into a complex field with `Length`, `IsEmpty` and `Span` instead of a vector. The index was created without complaint and the error showed up later, on upload. Check the schema the service is holding, not just your code.

## Takeaway

Break your eval down by question type before you touch anything. A single score of 60% told me very little. Seeing comparisons go 0 for 5 told me where to look.

## Where this series goes

1. Asking questions about a season (this post)
2. Upgrading the code from Semantic Kernel to Microsoft Agent Framework
3. A data pipeline for the stats, using Python and Databricks, with projections
4. An assistant for lineup, trade and draft decisions, built on Microsoft Agent Framework

The later posts aren't written yet, so I'm not promising dates. Comparing two players is probably where part 4 starts.

If you've solved the two-player comparison problem a different way, let me know on [X](https://x.com/Chris_Neff_Pgh).
