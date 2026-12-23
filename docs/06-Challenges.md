# Challenges

[← Web Search and Web Crawlers](../README.md) | [← Previous: Who Uses What](05-Who-Uses-What.md)

The basic crawl and search loops are well understood. These are the problems that make them hard in practice.

## Summary

| Challenge | Why it is hard | Common responses |
| --- | --- | --- |
| [Scale and cost](#scale-and-cost) | The web is effectively endless | Crawl selectively and prioritize |
| [Being blocked](#being-blocked) | Sites cannot easily tell good bots from bad | Identify yourself, slow down, seek permission |
| [Spam and quality](#spam-and-quality) | Publishers adapt to whatever ranking rewards | Many signals, constant updates |
| [Who pays for content](#who-pays-for-content) | AI answers can replace the visit | Licensing, pay-per-use, blocking |
| [Legal questions](#legal-questions) | Courts are still deciding | Official access, legal review |

Freshness, duplicates, and JavaScript are covered in [How Crawlers Work](01-How-Crawlers-Work.md), and prompt injection in [How AI Search Works](03-How-AI-Search-Works.md#what-can-go-wrong).

## Scale and cost

The raw numbers add up quickly. Common Crawl's November 2026 archive is about 2.2 billion pages and 382 TiB uncompressed, close to 190 KB per page, and it is only a sample of the web.

Collecting more is not automatically better. Perplexity says it [knows of about 1.3 trillion URLs but serves an index of roughly 100 billion documents](https://unite.ai/perplexity-rebuilds-search-api-around-a-100b-document-live-index), after removing duplicates and low-quality pages. **Deciding what to leave out is one of a search engine's most important jobs.**

## Being blocked

Automated traffic is a real burden for websites, so they defend themselves.

| Defense | How it works |
| --- | --- |
| **Rate limiting** | Slows or refuses clients that send too many requests, often with status `429 Too Many Requests` |
| **IP reputation** | Distrusts addresses from data centers or with a history of abuse |
| **Browser checks** | Tests whether the client behaves like a real browser |
| **CAPTCHA** | Presents a puzzle meant to be easy for people and hard for programs |
| **Login or paywall** | Actually restricts access, unlike `robots.txt` |

### How well-behaved crawlers respond

They work on being *recognized* rather than on being *hidden*:

1. Use an honest name and publish IP addresses, or sign requests.
2. Follow `robots.txt` and slow down on `429` or `503` responses.
3. Cache pages and avoid re-downloading unchanged ones.
4. Use an official API or a license where one exists.
5. Accept a refusal and use another source.

### How others respond

Some scraping services rotate through many IP addresses, imitate real browsers, and solve CAPTCHAs automatically. This can work for a while, but it is an arms race: it is fragile, it often breaks a site's terms, and it is at the center of the [lawsuits below](#legal-questions).

It is also disputed who does it. In August 2025 Cloudflare [accused Perplexity of using disguised crawlers](https://blog.cloudflare.com/perplexity-is-using-stealth-undeclared-crawlers-to-evade-website-no-crawl-directives/) on sites that had blocked it. [Perplexity denied it](https://www.itpro.com/security/privacy/perplexity-hits-back-at-cloudflare-amid-claims-of-website-stealth-crawling-to-dodge-ai-blocks).

### A side effect: the advantage of being established

Sites usually welcome Googlebot because it sends visitors. An unknown crawler offers nothing yet, so it is blocked more often. This makes new search engines harder to start, whatever their quality.

## Spam and quality

Ranking high is worth money, so people try to game it. Examples include **link farms** (networks of sites linking to each other to fake authority), copied articles, and large volumes of machine-written text. Any signal a search engine relies on becomes a target, so ranking needs constant change.

AI search adds a new version: pages written to be quoted by a model instead of read by a person.

## Who pays for content

Classic search ran on an informal bargain: sites let crawlers in, and search engines sent visitors back. AI answers weaken it, because a reader may get what they need without visiting the source.

```mermaid
flowchart TB
    subgraph classic["Classic search"]
        direction LR
        s1["Site"] -- content --> e1["Search engine"] -- visitors --> s1
    end
    subgraph ai["AI answers"]
        direction LR
        s2["Site"] -- content --> e2["AI assistant"] -. "fewer visitors" .-> s2
    end
    classic ~~~ ai
```

Responses so far:

- **Separate choices for separate uses.** Sites can allow search bots but refuse training bots.
- **Blocking by default.** Since September 15, 2026, [new sites on Cloudflare allow search crawlers but block AI training and agent bots on pages with ads](https://www.theregister.com/a/5264727), unless the owner changes it.
- **Payment.** Some publishers sign licenses with AI companies. Cloudflare is also testing [payment when content is used in an answer](https://thenextweb.com/news/cloudflare-block-ai-crawlers-pay-publishers), not only when it is fetched.

## Legal questions

> This is general background on US cases as of December 2026, not legal advice.

"Is scraping legal?" has no single answer. It depends on what is collected, how, where, and what is done with it. Relevant areas include copyright, contract (a site's terms), privacy law for personal data, and rules against bypassing technical protections.

The current fight is about that last area. US law under the **DMCA** (Digital Millennium Copyright Act) prohibits **circumvention**: getting around a technical measure that controls access to copyrighted work. The question is whether evading Google's anti-bot system, **SearchGuard**, counts.

| Case | Status in December 2026 |
| --- | --- |
| **Google v. SerpApi** (California) | The court dismissed Google's complaint twice. Google [dropped the case on December 17](https://ppc.land/google-drops-its-serpapi-lawsuit-after-363-days-and-two-dismissals/) without prejudice, meaning it could file again |
| **Reddit v. SerpApi, Oxylabs, and Perplexity** (New York) | Still active. The court [allowed the main circumvention claims to continue](https://law.justia.com/cases/federal/district-courts/new-york/nysdce/1:2025cv08736/651592/204/). This is an early stage and does not decide who is right |

Two lessons follow:

- **Similar conduct has met different results** in two courts, partly because the claims were pleaded differently. Treat the question as open.
- **A customer can be sued too.** Perplexity is a defendant in the Reddit case because, Reddit alleges, [it paid for the scraped results](https://redditwatch.org/lawsuits/reddit-v-perplexity-serpapi-data-laundering). Buying from a scraping service does not necessarily leave all the risk with the seller.

For a commercial product, prefer sources with clear permission, read the terms on storing and displaying results, and get legal advice if the business depends on it.
