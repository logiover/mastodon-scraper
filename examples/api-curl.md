# Mastodon Scraper — API & cURL examples

Call the [Mastodon Scraper](https://apify.com/logiover/mastodon-scraper) over the Apify REST API. Replace `YOUR_TOKEN` with your token from https://console.apify.com/account/integrations.

The actor ID in API paths is `logiover~mastodon-scraper` (the `/` becomes `~`).

## Run synchronously and get dataset items

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~mastodon-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "hashtag",
    "hashtag": "technology",
    "instance": "mastodon.social",
    "maxResults": 200
  }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~mastodon-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "hashtag", "hashtag": "ai", "maxResults": 500 }' \
  -o mastodon.csv
```

## Scrape an account's statuses

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~mastodon-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "accountStatuses", "account": "Gargron", "instance": "mastodon.social", "maxResults": 200 }'
```

## Start a run asynchronously (for large jobs)

```bash
# 1) Start the run
curl -X POST "https://api.apify.com/v2/acts/logiover~mastodon-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "hashtag", "hashtag": "opendata", "maxResults": 10000 }'
# → response contains "id" (runId) and "defaultDatasetId"

# 2) Poll run status
curl "https://api.apify.com/v2/actor-runs/<RUN_ID>?token=YOUR_TOKEN"

# 3) Fetch dataset items when SUCCEEDED
curl "https://api.apify.com/v2/datasets/<DATASET_ID>/items?token=YOUR_TOKEN&format=json"
```

See the [Apify API reference](https://docs.apify.com/api/v2) for pagination, fields and webhook options.
