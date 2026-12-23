# How Search Works

[← Web Search and Web Crawlers](../README.md) | [← Previous: How Crawlers Work](01-How-Crawlers-Work.md) | [Next: How AI Search Works →](03-How-AI-Search-Works.md)

Search has two jobs: **retrieval**, finding pages that might match, and **ranking**, putting the best ones first. This page follows one small example through both.

| Page | Text |
| --- | --- |
| P1 | Utah hiking trails |
| P2 | Utah ski resorts |
| P3 | Mountain walking routes in Utah |

## Keyword search: the inverted index

Reading every page for every query would be far too slow. An **inverted index** flips the data around: instead of listing the words on each page, it lists the pages for each word. It is the same idea as the index at the back of a book.

| Word | Pages |
| --- | --- |
| hiking | P1 |
| mountain | P3 |
| resorts | P2 |
| utah | P1, P2, P3 |
| walking | P3 |

(Some words are left out for space.) To answer `utah hiking`, the engine looks up two rows and combines them. It never opens the pages.

### Scoring matches

P1 contains both words, so it should come first. More generally, keyword engines use a formula called **BM25**, which rests on three ideas:

- **Rare words count for more.** "Utah" appears on all three pages, so it tells them apart hardly at all. "Hiking" appears on one, so it is a strong signal.
- **Repetition helps, with diminishing returns.** Five mentions beat one, but fifty are not ten times better than five.
- **Length is taken into account.** One mention in a short page means more than one mention in a very long one.

### The weakness

P3 is about walking in the mountains of Utah, which is just what a hiker wants. It scores poorly because it never uses the word "hiking". This is the **vocabulary mismatch** problem: people and pages use different words for the same thing.

## Semantic search: embeddings

**Semantic search** compares meaning instead of words. A machine learning model turns each text into an **embedding**, a long list of numbers positioned so that texts with similar meanings end up close together.

It works like a map on which cities with similar character are neighbors. A real map has two dimensions, while embeddings have hundreds or thousands, and the individual dimensions usually have no meaning a person could name.

```mermaid
flowchart TD
    subgraph ahead["Done ahead of time"]
        direction LR
        pages["Pages<br/>P1, P2, P3"] --> m1["Embedding<br/>model"] --> db[("Page<br/>vectors")]
    end
    subgraph live["Done for each query"]
        direction LR
        q["Query:<br/>utah hiking"] --> m2["Same<br/>model"] --> near["Find the nearest<br/>page vectors"]
    end
    ahead -- "search reads the vectors" --> live
    live --> r["P1 and P3 are close, P2 is farther away"]
```

Pages and queries must go through the same model. Vectors from different models are like coordinates from different maps, so they cannot be compared.

Comparing a query with billions of vectors one by one is too slow, so engines use **approximate nearest neighbor (ANN)** search. It checks only promising regions of the map, accepting that it will occasionally miss a good match in return for speed.

## Hybrid search

Each method fails where the other is strong.

| | Keyword | Semantic |
| --- | --- | --- |
| **Good at** | Exact names, part numbers, error codes, rare terms | Synonyms, questions, vague descriptions |
| **Weak at** | Different wording for the same idea | Exact strings. It may treat error `0x80070005` as close to `0x80070057` |
| **Cost** | Cheap and mature | Needs a model and more memory |
| **Explainable?** | Yes, you can see the matching words | Hard to say why two texts are close |

**Hybrid search** runs both and merges the lists. It is a common choice in modern search, and [Perplexity describes its search API this way](https://research.perplexity.ai/articles/architecting-and-evaluating-an-ai-first-search-api).

## Ranking

Matching the topic is not enough. Thousands of pages match "Utah hiking", and some are spam, outdated, or copied. Ranking adds other signals:

- **Authority:** do other respected pages link here? Google's original breakthrough, **PageRank**, treated a link as a vote, with votes from important pages counting for more.
- **Freshness:** vital for "election results", irrelevant for "boiling point of water".
- **Context:** the searcher's language and location.
- **Quality and spam checks:** is this page useful, or built only to rank?

The best ranking models are too slow to run on everything, so engines use a funnel. Each stage is more accurate and more expensive, and sees fewer pages. The counts here are only illustrative:

```mermaid
flowchart TD
    a["Index: billions of pages"] --> b["Retrieval: about 1,000 candidates<br/>fast and rough"]
    b --> c["First ranking: about 100<br/>more signals"]
    c --> d["Reranking: about 10<br/>slow and accurate"]
    d --> e["Results shown"]
```

A consequence worth remembering: **a page missed by retrieval can never be rescued by ranking.** Retrieval aims to miss nothing important (high **recall**), and ranking aims to show nothing irrelevant (high **precision**).

## Why it is fast

A web-scale index does not fit on one machine. It is split into pieces called **shards**, and each query goes to many shards at once. Every shard returns its own best matches, and a coordinator merges them. Copies of each shard, called **replicas**, absorb traffic and cover for failed machines, while results for popular queries are cached.
