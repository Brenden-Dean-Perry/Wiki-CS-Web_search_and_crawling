# Web Search and Web Crawlers

How web crawlers and search engines work, how products get web search, which companies use what, and why it is hard.

## What are they?

Imagine a library where anyone can add a book at any time, nobody keeps a catalog, and books change or vanish without notice. That is the web.

- A **web crawler** (also called a spider or bot) is a program that walks the shelves. It downloads a page, finds the links on it, and follows them to more pages.
- A **search index** is the catalog built from what the crawler found. It is a data structure designed to answer "which pages match this?" quickly.
- A **search engine** takes a question, looks it up in the index, and puts the best matches first.

The key point is that **a search engine does not search the live web when you press Enter.** It searches an index prepared earlier. The library comparison breaks down on scale: a crawler never finishes, and no index holds the whole web.

## What problem do they solve?

The web has no central list of pages. You can only open a page if you already have its address.

| Without search | With search |
| --- | --- |
| You need the exact URL, or a chain of links leading to it | You describe what you want |
| Finding a phrase means downloading and reading every page | The index already records which pages contain it |

Early web users relied on hand-edited directories. The web outgrew them in the 1990s, so automatic crawlers and indexes took over. AI assistants have now added a second need: a language model only knows what was in its training data, so it needs search to answer questions about recent or specific facts.

## The whole system in one picture

```mermaid
flowchart TB
    subgraph before["Done ahead of time"]
        direction LR
        web[("The web")] --> crawl["Crawl<br/>download pages"] --> process["Process<br/>extract text and links"] --> index[("Index")]
        process -. "new links" .-> crawl
    end
    subgraph query["Done for each question"]
        direction LR
        q["Question"] --> retrieve["Retrieve<br/>find candidates"] --> rank["Rank<br/>best first"] --> out["Results, or an<br/>AI answer with sources"]
    end
    before -- "the index is ready to use" --> query
```

The top half is slow, continuous, and expensive. The bottom half has to finish in a fraction of a second. Most design decisions in search come from that split.

## Terms that are easy to mix up

| Term | Meaning | Example |
| --- | --- | --- |
| **Crawling** | Discovering and downloading many pages by following links | Googlebot exploring the web |
| **Fetching** | Downloading one known page | An AI assistant opening a link you gave it |
| **Scraping** | Extracting specific data from pages | Collecting prices from product pages |
| **Indexing** | Organizing downloaded content so it can be searched | Recording which pages contain "volcano" |
| **SERP** | Search engine results page, the page of results a search engine shows | What Google displays for "volcano" |

A crawler fetches, and a scraper may crawl, so the terms overlap. The difference is the goal: crawling is about *coverage*, and scraping is about *extraction*.

## Pages

**Start here: how it works**

1. [How Crawlers Work](docs/01-How-Crawlers-Work.md): the crawl loop, politeness, `robots.txt`, duplicates, JavaScript, and freshness
2. [How Search Works](docs/02-How-Search-Works.md): indexes, keyword and semantic matching, and ranking
3. [How AI Search Works](docs/03-How-AI-Search-Works.md): how assistants use search to write answers with sources

**The landscape**

4. [Approaches Compared](docs/04-Approaches-Compared.md): five ways to get web search, with pros and cons
5. [Who Uses What](docs/05-Who-Uses-What.md): search engines, AI companies, and API providers, as of December 2026
6. [Challenges](docs/06-Challenges.md): blocking, cost, quality, security, and legal questions

Short on time? Read [Approaches Compared](docs/04-Approaches-Compared.md), then [Who Uses What](docs/05-Who-Uses-What.md).
