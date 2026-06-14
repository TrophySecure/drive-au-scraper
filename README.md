[Drive Au Scraper](https://apify.com/crawlerbros/drive-au-scraper?fpr=data)

# Carsales.com.au Scraper

Scrape Australian car listings from [carsales.com.au](https://www.carsales.com.au/).

## What this actor extracts

Per listing (when DataDome permits):

- `type`, `url`, `listingId`, `title`
- `priceText`, `priceNumeric`, `year`
- `odometerKm`, `transmission`, `fuelType`, `bodyType`, `colour`
- `sellerType`, `location`, `imageUrl`, `specs`
- `scrapedAt`

## Input

| Field | Type | Description |
| --- | --- | --- |
| `startUrls` | string[] | Carsales URLs (search, brand, detail). |
| `make` | string | Build search URL from make if no startUrls. |
| `model` | string | Model filter combined with make. |
| `maxItems` | integer | Max listings per run. |

## ⚠️ Important: DataDome protection

Carsales.com.au is protected by **DataDome**, which challenges every fetch with a JavaScript proof-of-work that must be solved in a real browser. This actor uses `curl_cffi` (Chrome TLS fingerprint) with a rotating Apify RESIDENTIAL proxy pool — but even residential AU/NZ/US sessions frequently hit 403 responses.

**When the actor cannot retrieve listings**, it emits a single `carsales_datadome_blocked` sentinel record with the attempted URLs and a description, so you can detect block events and trigger a retry on your end.

**For guaranteed scraping**, route this actor through a paid anti-bot service (ZenRows, ScrapingBee, ScraperAPI) by providing its proxy URL as the RESIDENTIAL proxy. The actor code will continue to work unchanged.

## How it works

1. Rotate through 5 residential proxy configurations (AU → NZ → US → any → direct).
2. `curl_cffi` chrome131 impersonation + organic-traffic-style headers (Google referer, sec-fetch-* cookie set).
3. Parse listing cards by finding every `a[href*="/cars/details/"]` anchor and walking up to the nearest sensible container for title, price, image, location.
4. Detail pages parse `<h1>`, page text for price / year / odometer / specs.

## Limitations

- **403 rates are high**. Expect sub-50% success against DataDome.
- **Advanced filter-to-URL** (year range, price range, body type, fuel type) not implemented — user must supply pre-filtered search URLs.
- **No pagination beyond the first page of a startUrl** — append `?offset=20` etc. manually.

## FAQ

**Do I need a proxy?** No — RESIDENTIAL is baked in, but it may not bypass DataDome on every run.

**Why does my daily test return 0 records?** Because DataDome blocked every retry. The actor emits a `carsales_datadome_blocked` sentinel so the run has non-zero items.