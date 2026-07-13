# Mastodon Scraper — Apify CLI examples

Run the hosted [Mastodon Scraper](https://apify.com/logiover/mastodon-scraper) from your terminal with the Apify CLI. These commands call the actor on the Apify platform; nothing runs locally.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Default run (recent #technology posts)

```bash
apify call logiover/mastodon-scraper
```

## Scrape a hashtag on a specific instance

```bash
apify call logiover/mastodon-scraper --input '{
  "mode": "hashtag",
  "hashtag": "ai",
  "instance": "fosstodon.org",
  "maxResults": 500
}'
```

## Scrape the public timeline of an instance

```bash
apify call logiover/mastodon-scraper --input '{
  "mode": "publicTimeline",
  "instance": "infosec.exchange",
  "maxResults": 300
}'
```

## Scrape an account's statuses

```bash
apify call logiover/mastodon-scraper --input '{
  "mode": "accountStatuses",
  "account": "Gargron",
  "instance": "mastodon.social",
  "maxResults": 200
}'
```

## Deep archival run (10k posts)

```bash
apify call logiover/mastodon-scraper --input '{
  "mode": "hashtag",
  "hashtag": "opendata",
  "maxResults": 10000
}'
```

## Get the dataset after a run

```bash
apify runs:ls
apify datasets:get-items <DATASET_ID> --format csv > mastodon.csv
```

> Tip: `mastodon.social` has the highest post volume; niche instances (`infosec.exchange`, `fosstodon.org`) give topic-focused results.
