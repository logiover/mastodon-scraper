# Mastodon Scraper — Python (apify-client) examples

Call the [Mastodon Scraper](https://apify.com/logiover/mastodon-scraper) from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). The actor runs on Apify; your code only starts runs and reads datasets.

## Install

```bash
pip install apify-client
```

## Run and fetch results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/mastodon-scraper").call(run_input={
    "mode": "hashtag",
    "hashtag": "technology",
    "instance": "mastodon.social",
    "maxResults": 500,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"Got {len(items)} posts")
for p in items[:10]:
    print(p["favouritesCount"], p["username"], p["content"][:60])
```

## Hashtag posts into a pandas DataFrame

```python
import pandas as pd

run = client.actor("logiover/mastodon-scraper").call(run_input={
    "mode": "hashtag",
    "hashtag": "ai",
    "maxResults": 1000,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)
# Top posts by engagement
df["engagement"] = df["favouritesCount"] + df["reblogsCount"] + df["repliesCount"]
print(df.sort_values("engagement", ascending=False)[["username", "engagement", "content"]].head())
```

## Scrape an account and analyze posting patterns

```python
run = client.actor("logiover/mastodon-scraper").call(run_input={
    "mode": "accountStatuses",
    "account": "Gargron",
    "instance": "mastodon.social",
    "maxResults": 500,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
```

## Iterate a large dataset

```python
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    # process each post
    ...
```

## Export the dataset to CSV

```python
with open("mastodon.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
```

See the [apify-client Python docs](https://docs.apify.com/api/client/python/) for more.
