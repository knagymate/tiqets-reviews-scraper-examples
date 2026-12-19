# Output fields of the Tiqets Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `id` | integer | Review ID | **personal** |
| `date` | string | Review Date | `2026-11-23 00:00:00` |
| `rating` | integer | Rating | `5` |
| `reviewerName` | string | Reviewer Name | **personal** |
| `country` | string | Country | `Argentina` |
| `images` | array | Images | **personal** |
| `content` | string | Review Content | `A brilliant introduction to the Louvre. Skipping the…` |
| `language` | string | Language | `en` |
| `totalHelpfulReviews` | integer | Helpful Votes | `0` |
| `travelerType` | string | Traveler Type | `friends` |
| `productTitle` | string | Product Title | `Louvre Museum: Dedicated Entry + Small Group Guided Tour` |
| `productUrl` | string | Product URL | `/en/things-to-do-in-paris-c66746/tickets-for-louvre-museum-d…` |
