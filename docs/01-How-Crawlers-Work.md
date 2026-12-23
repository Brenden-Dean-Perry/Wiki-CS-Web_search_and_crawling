# How Crawlers Work

[← Web Search and Web Crawlers](../README.md) | [Next: How Search Works →](02-How-Search-Works.md)

A crawler repeats one simple loop. The difficulty comes from running it across billions of pages without overloading websites or wasting effort.

## The crawl loop

```mermaid
flowchart TD
    seeds["Seed URLs"] --> frontier[("URL frontier<br/>the to-do list")]
    frontier --> pick["Pick the next URL<br/>from a site that is<br/>ready for a visit"]
    pick --> robots{"Allowed by<br/>robots.txt?"}
    robots -- no --> skip["Skip it"]
    robots -- yes --> fetch["Download the page"]
    fetch --> parse["Extract text and links"]
    parse --> dup{"Content already<br/>stored?"}
    dup -- yes --> drop["Drop the copy"]
    dup -- no --> store[("Page store<br/>and index")]
    parse --> seen{"Link already<br/>seen?"}
    seen -- no --> frontier
    seen -- yes --> ignore["Ignore it"]
```

- **Seed URLs** are the starting points, such as well-known sites and submitted sitemaps.
- The **URL frontier** is the list of addresses waiting to be visited. It decides *what to crawl next*, which makes it the brain of the crawler.

### A short trace

Starting from one seed, `example.com/`:

| Step | Page fetched | Links found | Frontier afterwards |
| --- | --- | --- | --- |
| 1 | `/` | `/about`, `/blog` | `/about`, `/blog` |
| 2 | `/about` | `/`, `/team` | `/blog`, `/team` |
| 3 | `/blog` | `/blog/1`, `/about` | `/team`, `/blog/1` |

In step 2 the link back to `/` is ignored because it was already seen. Without that check, two pages linking to each other would trap the crawler forever.

## Choosing what to crawl

No crawler can visit everything, so the frontier is a priority queue rather than a simple list. Typical signals are how many good pages link to a URL, how often it changes, and how useful the site has been before.

Sites can create a practically endless supply of URLs. A calendar with a "next month" link never runs out. This is a **crawler trap**, and crawlers defend against it with limits on depth and on pages per site.

The share of attention a crawler gives one site is its **crawl budget**.

## Politeness

**Politeness** means limiting how fast you request pages *from any one site*. A crawler that sends thousands of requests per second to a small server is, from that server's side, indistinguishable from an attack.

This shapes the whole design. At one request per second:

| Job | Time |
| --- | --- |
| 1 million pages on **one** site | About 11.6 days |
| 1 million pages spread over **10,000** sites, crawled in parallel | About 100 seconds |

More machines do not speed up the first job, because the limit belongs to the site. Large crawlers therefore go *wide*, keeping a separate queue for each site and working on many sites at once.

## robots.txt

`robots.txt` is a file at the root of a site that tells crawlers which paths to avoid. The format is standardized as the **Robots Exclusion Protocol** in [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309).

```text
User-agent: *
Disallow: /private/
Allow: /private/press/

User-agent: ExampleBot
Disallow: /
```

- The first group applies to every crawler without a group of its own. `/private/` is off limits, but `/private/press/` is allowed because **the longest matching rule wins**.
- The second group blocks `ExampleBot` from the whole site. ExampleBot follows only its own group and ignores the `*` group.

What happens when the file cannot be read also matters:

| Response for `robots.txt` | Meaning under the standard |
| --- | --- |
| Not found (4xx) | No rules exist, so crawling is allowed |
| Server error (5xx) | The rules are unknown, so assume everything is disallowed |

**`robots.txt` is a request, not a lock.** The standard itself says the rules are not access authorization. A crawler can ignore them, and the file is public, so listing a secret path there advertises it. Content that must stay private needs a login.

## Identity

A crawler states its name in the **user agent**, a text header sent with each request. Anyone can type "Googlebot" there, so the name alone proves nothing. Operators commonly publish the IP addresses their crawlers use, so that sites can check. A stronger method, **Web Bot Auth**, has crawlers sign requests cryptographically. It is an [IETF draft](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/), not yet a finished standard.

## Duplicates

The same content often lives at many addresses. Crawlers handle this in two places:

1. **Before fetching: URL normalization.** Rewriting addresses to one standard form, so `HTTP://Example.com/a#top` and `http://example.com/a` count as the same page.
2. **After fetching: content fingerprints.** An ordinary hash detects exact copies. It fails on near copies, because changing one character changes the whole hash. **SimHash** and similar techniques give *similar* pages *similar* fingerprints, so two copies of an article with different ads can still be matched.

## Pages built with JavaScript

Many sites send a nearly empty HTML page and then build the content with JavaScript. A crawler that only downloads HTML sees the empty shell.

The fix is **rendering**: loading the page in a **headless browser**, which is a real browser running without a visible window. It works, but it costs far more processor time and memory than a plain download. Google handles this in stages: it [reads the raw HTML first, then queues the page for rendering](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) when resources allow.

```mermaid
flowchart TD
    html["Download HTML"] --> first["Read links and text<br/>(cheap)"]
    first --> queue[("Render queue")] --> render["Run JavaScript in a<br/>headless browser (costly)"] --> second["Read links and text again"]
```

## Freshness

A stored copy starts going stale the moment it is saved. Crawling everything constantly is wasteful: Cloudflare estimates that [over half of AI crawler traffic re-fetches pages that have not changed](https://www.cloudflare.com/press/press-releases/2026/cloudflare-allows-the-agentic-internet-to-flourish-with-a-simple-philosophy-your-content-your-rules/).

| Technique | How it helps |
| --- | --- |
| **Adaptive scheduling** | Visit a news homepage every few minutes and an old manual every few months |
| **Conditional requests** | Ask "has this changed since my last visit?" The server can reply `304 Not Modified` without resending the page |
| **Sitemaps** | The site publishes a list of its URLs, optionally with last-changed dates |
| **IndexNow** | The site notifies participating search engines when a page changes, instead of waiting to be visited |

## Types of crawlers

| Type | Goal | Example |
| --- | --- | --- |
| Broad search crawler | Cover as much useful web as possible | Googlebot, Bingbot |
| Focused crawler | Cover one topic or set of sites | A crawler for job listings |
| Archive crawler | Preserve or share copies of pages | CCBot, from Common Crawl |
| AI training crawler | Gather text for training models | GPTBot, ClaudeBot |
| User-triggered fetcher | Open a page because a person asked | ChatGPT-User, Claude-User |

The last one is not really a crawler, since it follows a person's request rather than a frontier. That distinction matters for [how `robots.txt` is applied](05-Who-Uses-What.md#ai-company-bots).
