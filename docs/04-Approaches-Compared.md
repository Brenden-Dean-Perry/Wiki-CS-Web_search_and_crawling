# Approaches Compared

[← Web Search and Web Crawlers](../README.md) | [← Previous: How AI Search Works](03-How-AI-Search-Works.md) | [Next: Who Uses What →](05-Who-Uses-What.md)

There are five main ways to add web search to a product. They differ mostly in one thing: **who owns the index.**

| Approach | Who owns the index | Effort | Best for |
| --- | --- | --- | --- |
| [1. Independent search API](#1-independent-search-api) | The provider | Low | Most products |
| [2. SERP API](#2-serp-api) | Google or Bing, collected by a third party | Low | Rank tracking and SEO |
| [3. Built-in AI search](#3-built-in-ai-search) | The AI company or its supplier | Lowest | Assistants already using that model |
| [4. Your own crawler and index](#4-your-own-crawler-and-index) | You | Very high at web scale, moderate for a few sites | Search companies, or a narrow topic |
| [5. Open data and self-hosting](#5-open-data-and-self-hosting) | Shared or mixed | Medium to high | Research, privacy, low budgets |

Whichever API you call, the result looks roughly like this. Field names vary by provider:

```json
{
  "results": [
    {
      "title": "Utah Hiking Trails",
      "url": "https://example.com/utah-trails",
      "snippet": "A guide to day hikes near Salt Lake City..."
    }
  ]
}
```

## 1. Independent search API

The provider crawls the web, runs its own index, and sells access. Brave and Exa work this way, and Microsoft sells access to Bing's index through Web IQ. Some providers, such as Tavily, combine their own crawling with third-party sources.

| Pros | Cons |
| --- | --- |
| Working in an afternoon | You pay per search |
| Does not depend on scraping another search engine | Coverage may be thinner than Google's, especially for local or rare queries |
| Many are designed to feed AI models | You inherit the provider's ranking and gaps |
| Terms are written for this use | Terms may restrict storing or displaying results |

## 2. SERP API

A **SERP API** runs your query on Google or another engine, reads the results page, and returns it as structured data. SerpApi and Serper are examples. They are not Google products.

| Pros | Cons |
| --- | --- |
| Shows what Google actually displays, including rankings and maps | Can break whenever the search engine changes its site |
| Broad coverage at low cost | The search engine has not approved it, and may work to stop it |
| The practical option for tracking search rankings | [Unsettled legal position](06-Challenges.md#legal-questions), which may reach customers too |

## 3. Built-in AI search

Major AI APIs offer search as a switch. You send a question, the model searches, and you get an answer with sources.

| Pros | Cons |
| --- | --- |
| Almost no work: no separate search, cleaning, or citation code | You often get a finished answer, with limited control over the raw results |
| Query writing and follow-up searches are handled for you | Ties your search to one AI vendor |
| Official access to an index, such as Google's through Gemini | Display and storage rules can be strict, and fan-out can raise costs |

## 4. Your own crawler and index

This is really two different projects:

- **A few sites or one topic** is realistic for a small team. Crawl a known list, then load it into an open-source engine such as Elasticsearch, OpenSearch, or Vespa.
- **The whole web** is a business in itself. Crawling one billion pages in 30 days means sustaining about 386 pages every second, before any indexing, spam filtering, or ranking. Then it has to be done again to stay fresh.

| Pros | Cons |
| --- | --- |
| Full control over coverage, freshness, and ranking | High cost in engineering, storage, and bandwidth |
| No per-search fee, and queries stay private | Many sites block unfamiliar crawlers |
| Can become a competitive advantage | Ranking quality takes years and a lot of usage data |

## 5. Open data and self-hosting

- **Common Crawl** publishes free crawl archives, roughly monthly. Its [November 2026 archive](https://commoncrawl.org/blog) holds about 2.2 billion pages. It is raw data rather than a search engine, so you must build the index, and it is too old for news.
- **SearXNG** is a **metasearch** engine you host yourself: it forwards your query to other engines and merges their results.

| Pros | Cons |
| --- | --- |
| No license fee | You run the servers |
| Common Crawl spares you the crawling | Common Crawl is a sample, weeks old, with some large files cut short |
| SearXNG hides individual users from the engines it queries | SearXNG can be throttled by those engines, and shares the weaknesses of SERP scraping |

## Choosing

```mermaid
flowchart TD
    a{"Do you need Google's<br/>exact rankings?"} -- yes --> serp["SERP API<br/>review the legal risk"]
    a -- no --> b{"Only a known set<br/>of sites?"}
    b -- yes --> own["Your own focused<br/>crawler and index"]
    b -- no --> o{"Studying past web data,<br/>or must you self-host?"}
    o -- yes --> open["Open data or<br/>self-hosting"]
    o -- no --> c{"Just want an AI answer<br/>with sources?"}
    c -- yes --> built["Built-in AI search"]
    c -- no --> d{"Is search itself<br/>your product?"}
    d -- no --> api["Independent search API"]
    d -- yes --> mix["Start on an API, then build<br/>your own index over time"]
```

Two habits help with any choice:

- **Keep the search call behind one small interface in your code.** This market changes quickly, and providers do shut down services.
- **Test with your own questions.** Take 30 to 50 real queries, run them through two or three providers, and judge the results yourself. Published benchmarks usually come from a vendor.
