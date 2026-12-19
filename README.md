# Tiqets Reviews Scraper: Python & JavaScript examples

Download reviews of museums and attractions on Tiqets as JSON, CSV or Excel, with the rating, the reviewer's country and the ticket that was reviewed.

These examples use the [Tiqets Reviews Scraper](https://apify.com/knagymate/tiqets-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Tiqets.

## What you get

- Rating out of 5 and the date of the review
- Country of the reviewer, and the traveler type when it was given
- The product the review belongs to (`productTitle`), so you can compare the tickets of one attraction
- Text, language and number of helpful votes
- Works with product pages and with the page of a whole attraction
- Five sort orders, from newest to lowest rating

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 40 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Attractions and tour operators:** follow new visitor reviews of your own tickets and tours
- **Product managers at ticket sellers:** see what visitors complain about before you change a ticket, an entry slot or a meeting point
- **Competitor monitoring:** compare what visitors praise and criticise at similar attractions
- **Academic NLP and sentiment research:** collect review texts with ratings and dates as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrl": "https://www.tiqets.com/en/louvre-museum-tickets-l124297/",
    "sortBy": "most_recent_first",
    "maxReviews": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/tiqets-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("date"), item.get("rating"), item.get("productTitle"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrl: "https://www.tiqets.com/en/louvre-museum-tickets-l124297/",
  sortBy: "most_recent_first",
  maxReviews: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/tiqets-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.date, item.rating, item.productTitle);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $4.02 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.22 | $0.10 |
| 1,000 reviews | $4.02 | $2.00 |
| 10,000 reviews | $40.02 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/tiqets-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Reviews since a date. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/tiqets-reviews-scraper) |
| Find complaints | Lowest ratings first, to see what goes wrong most often. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/tiqets-reviews-scraper) |
| Compare the tickets of one attraction | Newest reviews of all Colosseum tickets. Group the ratings by `productTitle`. | [compare-tickets.json](examples/compare-tickets.json) | [Run it](https://apify.com/knagymate/tiqets-reviews-scraper) |
| Reviews on the German site | The reviews as the German version of Tiqets returns them. | [german-site.json](examples/german-site.json) | [Run it](https://apify.com/knagymate/tiqets-reviews-scraper) |

## FAQ

**What are the limits?** One Tiqets product or attraction page per run. Set `maxReviews` to the number of reviews you need.

**Why do many reviews have no text?** Many visitors leave only a rating. These rows have a `rating` and an empty `content`.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Tiqets and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [Headout Reviews Scraper](https://apify.com/knagymate/headout-reviews-scraper): customer reviews of tours, attractions and museum tickets on Headout.
- [Klook Reviews Scraper](https://apify.com/knagymate/klook-reviews-scraper): activity and hotel reviews from Klook, with original and translated text and photos.
- [Civitatis Reviews Scraper](https://apify.com/knagymate/civitatis-reviews-scraper): tour and activity reviews from Civitatis, with original and translated text.
- [Musement Reviews Scraper](https://apify.com/knagymate/musement-reviews-scraper): activity and attraction reviews from Musement and TUI Musement, with reviewer country and traveler type.
- [GuruWalk Reviews Scraper](https://apify.com/knagymate/guruwalk-reviews-scraper): walking tour reviews from GuruWalk, with guide responses and five category scores per tour.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
