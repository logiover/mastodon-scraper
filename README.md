# Mastodon Scraper — Posts, Hashtags, Public Timeline & Account Data (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/mastodon-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/mastodon-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/mastodon-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/mastodon-scraper)

### ▶️ [Run Mastodon Scraper on Apify »](https://apify.com/logiover/mastodon-scraper)

Scrape any public **Mastodon** instance at scale — hashtag timelines, public/federated feeds and account statuses — with **no login, no OAuth and no API key**. This **Mastodon scraper** returns clean, structured posts ("statuses") with plain-text content, engagement metrics, author and instance data, ready to export to CSV, Excel or JSON. Point it at `mastodon.social`, `fosstodon.org`, `infosec.exchange` or any Mastodon-compatible server across the Fediverse, and pull thousands of posts per run.

Built for social-media researchers, data journalists, brand and sentiment analysts, and ML/AI engineers who need authentic decentralized-social content on demand. Three modes cover every public surface, pagination is automatic, and each post is enriched with the author's follower count — no separate lookup needed.

> This is a documentation and usage guide. The actor itself runs on the Apify platform — **[open it here](https://apify.com/logiover/mastodon-scraper)** and click **Try for free**.

---

## What you get

15 fields per post, cleaned and flattened:

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique post ID on the instance |
| `url` | string | Direct URL (permalink) to the post |
| `content` | string | Post text with HTML stripped to plain text |
| `createdAt` | string | ISO 8601 timestamp of when the post was published |
| `language` | string | Detected two-letter language code (e.g. `en`, `de`, `fr`) |
| `favouritesCount` | number | Number of times the post was favourited |
| `reblogsCount` | number | Number of reblogs (boosts) |
| `repliesCount` | number | Number of replies |
| `username` | string | Author handle / account (with instance domain if remote) |
| `displayName` | string | Author's human-readable display name |
| `followers` | number | Author's follower count |
| `accountUrl` | string | Direct URL to the author's profile |
| `tags` | string | Comma-separated list of hashtags used in the post |
| `mediaUrls` | string | Comma-separated URLs of attached images/videos |
| `instance` | string | The Mastodon instance the post was scraped from |

### Three modes

| Mode | What it returns |
|---|---|
| `hashtag` | Recent posts tagged with a hashtag on the chosen instance (highest volume, default) |
| `publicTimeline` | The instance's public / federated timeline |
| `accountStatuses` | All public posts from a specific account |

---

## Use cases

- **Social listening & trend analysis** — track a technology or event hashtag (`#technology`, `#ai`, `#opendata`) and collect thousands of posts in minutes.
- **Community monitoring** — pull an instance's public timeline to understand that community's interests, activity volume and content mix.
- **Account deep-dives** — pull all posts from a public account (journalist, researcher, developer) to analyze posting patterns, reach and engagement.
- **LLM & ML datasets** — build training/fine-tuning datasets of authentic social content, or embed posts for RAG.
- **Brand & sentiment analysis** — monitor what communities say about products, projects or public figures across the Fediverse.
- **Fediverse aggregation** — scrape multiple hashtag timelines across different instances and merge them into a federated news feed.

---

## Quick start

You can run the Mastodon Scraper four ways. All of them call the hosted actor on Apify.

### 1. Apify Console (no code)

1. Open the actor: **[apify.com/logiover/mastodon-scraper](https://apify.com/logiover/mastodon-scraper)**.
2. Click **Try for free**. An empty input returns recent `#technology` posts from `mastodon.social`.
3. Set the **Mode**, **Instance**, and **Hashtag** / **Account**, then click **Start**.
4. Download results from the **Output** tab as CSV, JSON or Excel.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/mastodon-scraper --input '{ "mode": "hashtag", "hashtag": "technology", "maxResults": 500 }'
```

### 3. API / cURL

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~mastodon-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "hashtag", "hashtag": "technology", "instance": "mastodon.social", "maxResults": 200 }'
```

### 4. Apify client (JavaScript & Python)

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('logiover/mastodon-scraper').call({
  mode: 'hashtag',
  hashtag: 'ai',
  instance: 'fosstodon.org',
  maxResults: 300,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("logiover/mastodon-scraper").call(run_input={
    "mode": "accountStatuses",
    "account": "Gargron",
    "instance": "mastodon.social",
    "maxResults": 200,
})
items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items)
```

More detailed snippets live in **[examples/](examples/)**.

---

## Input

All fields are optional. Run with empty input to get recent `#technology` posts from `mastodon.social`.

| Field | Type | Default | Description |
|---|---|---|---|
| `instance` | string | `mastodon.social` | Mastodon instance hostname (without `https://`). Any public instance works. |
| `mode` | string (dropdown) | `hashtag` | Scraping mode: `hashtag`, `publicTimeline`, or `accountStatuses`. |
| `hashtag` | string | `technology` | Hashtag to scrape (without `#`). Used when mode is `hashtag`. |
| `account` | string | — | Username to scrape (without `@`). Used when mode is `accountStatuses`. |
| `maxResults` | integer | `200` | Maximum posts to collect (1–10,000). Raise for deep archival. |
| `proxyConfiguration` | object | Apify Proxy on | Proxy settings. Public instances usually allow direct access; proxy helps if an instance blocks datacenter IPs. |

### Ready-to-run input examples

**Scrape a hashtag**

```json
{ "mode": "hashtag", "hashtag": "technology", "instance": "mastodon.social", "maxResults": 500 }
```

**Scrape the public timeline of an instance**

```json
{ "mode": "publicTimeline", "instance": "fosstodon.org", "maxResults": 300 }
```

**Scrape an account's statuses**

```json
{ "mode": "accountStatuses", "account": "Gargron", "instance": "mastodon.social", "maxResults": 200 }
```

---

## Output

Each post is saved as one flat row. Empty fields (e.g. `mediaUrls` for text-only posts, `tags` when none) are returned as empty strings, not errors.

### Sample output item

```json
{
  "id": "113820745678901234",
  "url": "https://mastodon.social/@researcher/113820745678901234",
  "content": "New paper on federated social networks and decentralization patterns. The #technology landscape is shifting — thread below.",
  "createdAt": "2026-07-06T09:15:44.000Z",
  "language": "en",
  "favouritesCount": 82,
  "reblogsCount": 31,
  "repliesCount": 14,
  "username": "researcher@mastodon.social",
  "displayName": "Dr. Alex Research",
  "followers": 4210,
  "accountUrl": "https://mastodon.social/@researcher",
  "tags": "technology, research, fediverse",
  "mediaUrls": "",
  "instance": "mastodon.social"
}
```

---

## Integrations & automation

- **Schedules** — run hourly, daily or weekly from the Apify **Schedules** tab to collect new posts over time for trend tracking.
- **Webhooks** — configure a `POST` webhook to your server to receive dataset URLs when a run completes.
- **Google Sheets / Airtable** — push new posts automatically via Apify's native integrations.
- **Slack** — notify a channel with the item count when a run finishes.
- **Zapier / Make / n8n / Pipedream** — trigger downstream workflows whenever new posts are collected.
- **API** — query the dataset with `GET /v2/datasets/{datasetId}/items`, or use `run-sync-get-dataset-items`.
- **AI agents (MCP)** — available as an MCP tool via the Apify MCP server, so Claude, GPT or any MCP-compatible agent can pull live Mastodon data on demand.

---

## Export formats

Every run's dataset can be downloaded or fetched as **CSV, JSON, JSONL (JSON Lines), Excel (XLSX) and XML**, plus HTML and RSS.

---

## FAQ

### Does this require an API key or Mastodon account?

No. This actor reads public timelines and hashtag feeds with no authentication token, no account and no OAuth. You only need an Apify account to run it.

### Which Mastodon instances does this work with?

Any public Mastodon-compatible instance across the Fediverse — `mastodon.social`, `fosstodon.org`, `infosec.exchange`, `hachyderm.io` and hundreds more. Just set the `instance` field to the hostname.

### How many posts can I collect per run?

Up to 10,000 per run with automatic pagination. For very active hashtags, you can collect thousands of posts in minutes.

### Why am I getting zero results?

Check that (1) the hashtag exists and has recent posts on that instance, (2) the instance is public and reachable, and (3) the instance name is correct (no `https://`). Try `mastodon.social` with hashtag `technology` as a sanity check.

### Some fields are empty — is that normal?

Yes. `language` may be empty if not detected, `mediaUrls` is empty for text-only posts, and `tags` is empty when a post has no hashtags. These are returned as empty strings.

### Can I export to CSV or Excel?

Yes. From the dataset view, click Export → CSV / Excel / JSON, or use the API with `format=csv`.

### Is scraping Mastodon legal?

This actor accesses only public data — the same posts visible to any visitor without logging in. No private, followers-only or direct messages are ever retrieved. You remain responsible for complying with each instance's terms and applicable privacy laws (GDPR, CCPA).

### Can I scrape private or followers-only posts?

No. This actor only accesses public content. Posts marked followers-only or direct are never returned.

### Can I search across multiple hashtags or instances at once?

Run the actor multiple times with different inputs, or trigger parallel runs via the Apify API, then merge the datasets. Running the same hashtag against multiple instances is a great way to compare community discussions.

### How fresh is the data?

Mastodon posts are real-time. Each run fetches the most recent posts as of that moment. For continuous monitoring, schedule the actor hourly.

### Does it capture media attachments?

Yes — image, video and GIF URLs are collected into the `mediaUrls` field as a comma-separated list. Downloading the files themselves is easy with those URLs.

---

## Related actors

- **[Reddit Subreddit Scraper](https://apify.com/logiover/reddit-subreddit-scraper)** — posts, comments and metrics from any subreddit.
- **[Threads Scraper](https://apify.com/logiover/threads-scraper)** — posts and profiles from Threads.
- **[Twitch Scraper](https://apify.com/logiover/twitch-scraper)** — streams, channels and category data.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains no source code. The Mastodon Scraper actor runs on the Apify platform. ▶️ **Run it:** https://apify.com/logiover/mastodon-scraper

Licensed under the [MIT License](LICENSE) · © 2026 logiover
