# Mastodon Scraper — JavaScript (apify-client) examples

Call the [Mastodon Scraper](https://apify.com/logiover/mastodon-scraper) from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). The actor runs on Apify; your code only starts runs and reads datasets.

## Install

```bash
npm install apify-client
```

## Run and fetch results

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/mastodon-scraper').call({
  mode: 'hashtag',
  hashtag: 'technology',
  instance: 'mastodon.social',
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} posts`);
console.table(items.slice(0, 10).map((p) => ({
  user: p.username,
  faves: p.favouritesCount,
  content: p.content.slice(0, 60),
})));
```

## Rank posts by author influence

```js
const run = await client.actor('logiover/mastodon-scraper').call({
  mode: 'hashtag',
  hashtag: 'ai',
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const topByReach = [...items].sort((a, b) => b.followers - a.followers).slice(0, 20);
```

## Compare a hashtag across instances

```js
const instances = ['mastodon.social', 'fosstodon.org', 'infosec.exchange'];

const results = {};
for (const instance of instances) {
  const run = await client.actor('logiover/mastodon-scraper').call({
    mode: 'hashtag',
    hashtag: 'opensource',
    instance,
    maxResults: 300,
  });
  const { items } = await client.dataset(run.defaultDatasetId).listItems();
  results[instance] = items;
}
```

## Export as CSV

```js
import { writeFileSync } from 'node:fs';
const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('mastodon.csv', csv);
```

See the [apify-client JS docs](https://docs.apify.com/api/client/js/) for more.
