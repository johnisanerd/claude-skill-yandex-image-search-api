# Gotchas: Yandex image search API (johnvc/Scrape-Yandex, Images vertical)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing, on the free plan: a setup fee of about $0.08 per run, charged only once the first page is delivered, plus about $0.05 per page of results. One page fee covers every result type you turned on for that page, so ads or a knowledge graph do not add to the bill. Paid plans pay less (Bronze about $0.07 setup and $0.035 per page). A run that returns nothing is not charged. Confirm the live price with `apify actors info "johnvc/Scrape-Yandex" --json --user-agent apify-awesome-skills/apify-yandex-image-search-api 2>/dev/null` (look at `pricingInfo`), or on the Store card.

Estimate before running: cost is about $0.08 + (`max_pages` times the per-page price). The image filters do not change the price; they change how many rows a page yields.

- Default 2-page image run: about $0.28.
- 10 queries at 2 pages each: about $2.80.
- 100-query dataset build: about $28; get explicit confirmation first.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| No image rows in the dataset | `include_image_search` not set, or nested array not read | Set the flag true; filter items on `item_type` = "image_search" and read the `image_results` array (about 30 rows per page item). |
| Very few rows | Over-constrained filters | Relax exact `image_width`/`image_height` first, then color and site. |
| Dead image URLs later | Hotlinked third-party files rot | Persist needed files at collection time, where licensing allows. |
| Wrong-market images | Domain, language, region not aligned | Set `yandex_domain`, `lang`, and `lr` together. |

## Actor-specific notes

- The Images vertical shares the Actor and pricing with the web SERP skill; one run can return both if you leave `include_organic_results` true.
- `image_site` takes one hosting site (for example commons.wikimedia.org), useful for license-friendly sourcing.
- `image_recent` limits to recently indexed images; combine with `image_type` "photo" for news-adjacent work.
- The Actor returns listing data only; it does not download files and it does not check usage rights.
- Reverse lookups (find where an image appears) belong to `johnvc/yandex-reverse-image-search`, not this Actor.
