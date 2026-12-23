# Who Uses What

[← Web Search and Web Crawlers](../README.md) | [← Previous: Approaches Compared](04-Approaches-Compared.md) | [Next: Challenges →](06-Challenges.md)

> **Snapshot from December 2026.** This page dates faster than the others. Companies rarely publish their full search setup, so each table separates what is confirmed from what is only reported.

The main pattern: **few organizations run a web-scale index, and many products are built on top of them.**

## Search engines

| Search engine | Where results come from |
| --- | --- |
| Google | Its own index |
| Bing | Its own index |
| Brave Search | Its own index |
| Mojeek | [Its own crawler and index](https://proton.me/learn/european-alternatives/european-search-engines) |
| DuckDuckGo | [Largely Bing](https://tuta.com/blog/alternative-search-engines-to-google), plus other sources |
| Startpage | [Google](https://tuta.com/blog/alternative-search-engines-to-google), with the user made anonymous |
| Ecosia and Qwant | Historically Bing (Ecosia also Google). They now serve part of their results from [a joint European index called Staan](https://blog.ecosia.org/eusp-germany-rollout/) |

So switching search engine does not always mean switching index.

## AI assistants

| Assistant | Confirmed by the company | Reported by others |
| --- | --- | --- |
| **ChatGPT** | Runs its own search crawler, [OAI-SearchBot](https://developers.openai.com/api/docs/bots), and works with outside search providers | [Its own index plus Google results bought from scraping services](https://writesonic.com/blog/ai-engine-indexes) |
| **Claude** | Runs its own search crawler, [Claude-SearchBot](https://support.claude.com/en/articles/8896518). Brave Search [was added to its list of data processors in March 2025](https://techcrunch.com/2025/03/21/anthropic-appears-to-be-using-brave-to-power-web-searches-for-its-claude-chatbot/) | [May have moved to its own index in October 2026](https://writesonic.com/blog/ai-engine-indexes) |
| **Gemini** | Offers [grounding with Google Search](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/grounding/ground-with-google-search) | |
| **Copilot** | Uses Bing | |
| **Perplexity** | [Its own crawler and index](https://research.perplexity.ai/articles/architecting-and-evaluating-an-ai-first-search-api), which it also sells as an API | Reddit alleges it also [bought scraped Google results](06-Challenges.md#legal-questions) |
| **Mistral** (Le Chat) | [Brave](https://techcrunch.com/2025/03/21/anthropic-appears-to-be-using-brave-to-power-web-searches-for-its-claude-chatbot/), announced in February 2025 | |
| **Grok** | Searches X posts and the open web | [The web provider is undisclosed](https://writesonic.com/blog/ai-engine-indexes) |

The common path is to **rent first and build later**. Perplexity, for example, [started on Bing and Google results](https://sacra.com/chat/h/24506df4-482b-4927-b0f7-c4e5fd9962f4/) before building its own index.

## Search API providers

Prices are approximate pay-as-you-go or entry rates per 1,000 basic searches. Check the provider before relying on them.

| Provider | Source of results | Price | Known or claimed users |
| --- | --- | --- | --- |
| **Brave** | Own index | [$5](https://www.edenai.co/post/best-web-search-apis-for-ai-agents) | [Snowflake, Cohere, and Mistral](https://www.mediapost.com/publications/article/414024), according to Brave |
| **Exa** | Own index, strong on semantic search | Varies by search type | [HubSpot, Cursor, and Cognition](https://www.opencurious.com/ai-search-companies), according to Exa |
| **Tavily** | Own crawler plus third-party sources | [$8](https://dupple.com/learn/best-search-apis-for-ai-agents) | [Cohere](https://sacra.com/chat/h/8f06be43-53db-4ba2-b321-e9f5062570de/), which had used Brave earlier |
| **Perplexity Search API** | Own index | [From $1](https://unite.ai/perplexity-rebuilds-search-api-around-a-100b-document-live-index) | Powers Perplexity itself |
| **Microsoft Web IQ** | Bing's index | [$7](https://parallel.ai/articles/bing-api-comparison) | [Nasdaq](https://webiq.microsoft.ai/), quoted by Microsoft |
| **SerpApi** | Google and other results pages | [$25 on the smallest plan](https://scrapegraphai.com/blog/serpapi-pricing), less at volume | [Nvidia, Shopify, and Airbnb](https://daringfireball.net/linked/2025/10/23/serpapi-customer-list), according to SerpApi |
| **Serper** | Google results pages | [About $1](https://www.edenai.co/post/best-web-search-apis-for-ai-agents) | Popular in developer tools. No verified list of large customers found |

Two older options are closed. Microsoft [retired the Bing Search APIs in August 2025](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement), with Web IQ as the newer offering. Google's [Custom Search JSON API](https://developers.google.com/custom-search/v1/overview) takes no new customers and ends on January 1, 2027.

## AI company bots

AI companies typically split their bots by purpose, so that a site can allow search but refuse training.

| Company | Training | Search index | User-triggered fetch |
| --- | --- | --- | --- |
| [OpenAI](https://developers.openai.com/api/docs/bots) | GPTBot | OAI-SearchBot | ChatGPT-User |
| [Anthropic](https://support.claude.com/en/articles/8896518) | ClaudeBot | Claude-SearchBot | Claude-User |
| [Perplexity](https://docs.perplexity.ai/guides/bots) | Says it does not crawl for training | PerplexityBot | Perplexity-User |

All three say their training and search bots follow `robots.txt`. They differ on **user-triggered fetches**:

- **Anthropic** says Claude-User honors it.
- **OpenAI** says the rules may not apply to ChatGPT-User.
- **Perplexity** says Perplexity-User generally ignores them.

The argument for ignoring the file is that a person asked for the page, so the bot acts more like a browser than a crawler. Many site owners disagree, because the page is still read by a machine that may never send them a visitor.
