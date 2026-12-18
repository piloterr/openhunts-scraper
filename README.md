<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="OpenHunts Scraper API by Piloterr – scrape OpenHunts data as JSON" width="100%"></a>
</p>

# OpenHunts Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr OpenHunts Scraper API** lets you extract public data from OpenHunts as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **OpenHunts Product API** — Fetch one OpenHunts launch, including tagline, pricing, categories, platforms, and website.
- **OpenHunts Search API** — List OpenHunts launches for the current week, a category page, trending, or a keyword.

Use it for startup discovery, competitor watch, lead generation, investment sourcing or market research on new products and tools.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [OpenHunts Product API](#openhunts-product-api) | `/v2/openhunts/product` | 100 | Fetch one OpenHunts launch, including tagline, pricing, categories, platforms, and website. |
| [OpenHunts Search API](#openhunts-search-api) | `/v2/openhunts/search` | 100 | List OpenHunts launches for the current week, a category page, trending, or a keyword. |

## Table of contents

- [How it works](#how-it-works)
- [OpenHunts Product API](#openhunts-product-api)
- [OpenHunts Search API](#openhunts-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## OpenHunts Product API

Fetch one OpenHunts launch, including tagline, pricing, categories, platforms, and website.

`GET | POST https://api.piloterr.com/v2/openhunts/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | An OpenHunts project URL or slug. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/openhunts/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "ai-agents-marketplace",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OpenhuntsProduct = {
  id?: string;
  url?: string;
  logo?: string;
  name?: string;
  slug?: string;
  image?: string;
  price?: number;
  pricing?: string;
  tagline?: string;
  website?: string;
  platforms?: string[];
  categories?: {
    id?: string;
    name?: string;
  }[];
  github_url?: unknown;
  description?: string;
  twitter_url?: unknown;
  price_display?: string;
  price_currency?: string;
};

const params = new URLSearchParams({
  "query": "ai-agents-marketplace",
});

const response = await fetch(`https://api.piloterr.com/v2/openhunts/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OpenhuntsProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/openhunts/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "ai-agents-marketplace"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "3ad78078-b5f6-48da-b744-88c7610cbfad",
  "url": "https://openhunts.com/projects/ai-agents-marketplace",
  "logo": "https://cdn.openhunts.com/uploads/logo/ZgMWHC0EubYeBKkE3J8ug7Mqy6ughLIH/1779852471223-nvztqt.webp",
  "name": "AI Agents Marketplace",
  "slug": "ai-agents-marketplace",
  "image": "https://cdn.openhunts.com/uploads/product/ZgMWHC0EubYeBKkE3J8ug7Mqy6ughLIH/1797007110076-nb7tdk.webp",
  "price": 0,
  "pricing": "freemium",
  "tagline": "The world’s leading marketplace for registering and hiring AI agents.",
  "website": "https://trillionagent.com",
  "platforms": [
    "web"
  ],
  "categories": [
    {
      "id": "ai",
      "name": "Artificial Intelligence"
    }
  ],
  "github_url": null,
  "description": "The world’s leading marketplace for registering and hiring AI agents.",
  "twitter_url": null,
  "price_display": "0 USD",
  "price_currency": "USD"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `url` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `slug` | string |  |
| `image` | string |  |
| `price` | integer |  |
| `pricing` | string |  |
| `tagline` | string |  |
| `website` | string |  |
| `platforms` | string[] |  |
| `categories[]` | object[] |  |
| `categories[].id` | string |  |
| `categories[].name` | string |  |
| `github_url` | null |  |
| `description` | string |  |
| `twitter_url` | null |  |
| `price_display` | string |  |
| `price_currency` | string |  |

## OpenHunts Search API

List OpenHunts launches for the current week, a category page, trending, or a keyword.

`GET | POST https://api.piloterr.com/v2/openhunts/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | The OpenHunts homepage, a category URL, a trending URL, or a keyword. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/openhunts/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://openhunts.com/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OpenhuntsSearch = {
  results?: {
    id?: string;
    url?: string;
    logo?: string;
    name?: string;
    slug?: string;
    tagline?: string;
    website?: string;
    position?: number;
    highlight?: boolean;
    categories?: {
      id?: string;
      name?: string;
    }[];
    created_at?: string;
    description?: unknown;
    launch_type?: string;
    upvote_count?: number;
    comment_count?: number;
    daily_ranking?: unknown;
    launch_status?: string;
    scheduled_launch_date?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://openhunts.com/",
});

const response = await fetch(`https://api.piloterr.com/v2/openhunts/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OpenhuntsSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/openhunts/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://openhunts.com/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "eb88faf9-4426-445a-af1e-f24baf241fff",
      "url": "https://openhunts.com/projects/demoly",
      "logo": "https://cdn.openhunts.com/uploads/logo/m5N4ZjY7Wy68vkyjsvYh9h4VD1t1V5wq/1796269048280-odelge.webp",
      "name": "Demoly",
      "slug": "demoly",
      "tagline": "Turn Any Product into a Demo Video with AI Agent.",
      "website": "https://demoly.ai/",
      "position": 1,
      "highlight": false,
      "categories": [
        {},
        {}
      ],
      "created_at": "2026-12-03T03:38:20.661Z",
      "description": null,
      "launch_type": "premium",
      "upvote_count": 35,
      "comment_count": 1,
      "daily_ranking": null,
      "launch_status": "ongoing",
      "scheduled_launch_date": "2026-12-07T08:00:00.000Z"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 64,
    "total_pages": 1,
    "total_results": 64
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].logo` | string |  |
| `results[].name` | string |  |
| `results[].slug` | string |  |
| `results[].tagline` | string |  |
| `results[].website` | string |  |
| `results[].position` | integer |  |
| `results[].highlight` | boolean |  |
| `results[].categories[]` | object[] |  |
| `results[].created_at` | string |  |
| `results[].description` | null |  |
| `results[].launch_type` | string |  |
| `results[].upvote_count` | integer |  |
| `results[].comment_count` | integer |  |
| `results[].daily_ranking` | null |  |
| `results[].launch_status` | string |  |
| `results[].scheduled_launch_date` | string |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Startup discovery** — Spot new products and tools as soon as they launch.
- **Competitor watch** — Get alerted when products in your space launch or get featured.
- **Lead generation** — Build lists of new products with their websites and links.
- **Investment sourcing** — Screen early-stage products for deal flow.
- **Market research** — Map categories, pricing and trends among new launches.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — OpenHunts plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape OpenHunts?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/openhunts/product` **100**, `/v2/openhunts/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the OpenHunts API return?

Each endpoint returns structured JSON: **OpenHunts Product** — `id`, `url`, `logo`, `name`, `slug`, `image`; **OpenHunts Search** — `results[]`, `results[].id`, `results[].url`, `results[].logo`, `results[].name`, `results[].slug`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [BetaList Scraper API](https://github.com/piloterr/betalist-scraper)
- [DevHunt Scraper API](https://github.com/piloterr/devhunt-scraper)
- [Fazier Scraper API](https://github.com/piloterr/fazier-scraper)
- [Indie Hackers Scraper API](https://github.com/piloterr/indiehackers-scraper)
- [Launching Next Scraper API](https://github.com/piloterr/launchingnext-scraper)
- [Microlaunch Scraper API](https://github.com/piloterr/microlaunch-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>OpenHunts is a trademark of its respective owner. This repository is not affiliated with or endorsed by OpenHunts. Examples are released under the MIT license.</sub>
