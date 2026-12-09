# API Reference

The BeamNG Mod Index API exposes BeamNG mod listing data through a REST interface.

- **Base URL:** `https://beamng-api.neondoesstuff.com`
- **Interactive documentation:** `/docs`
- **ReDoc documentation:** `/redoc`
- **Response format:** JSON
- **Authentication:** Optional for normal reads; required for bulk exports

## General behavior

Most read endpoints apply rate limiting and add rate-limit information to the response headers:

- `X-RateLimit-Limit`
- `X-RateLimit-Reset`

Anonymous read requests are normally limited to **15 requests per minute per IP**.

Authenticated read requests using a valid API key are normally limited to **120 requests per minute per API key**.

An API key can be sent using either:

```http
X-API-Key: bng_your_api_key
```

Or:

```http
Authorization: Bearer bng_your_api_key
```

API keys are available through `/keys`. Keys are stored as hashes; the generated key is shown only once.

## Create or obtain an API key

### `GET /keys`

Displays the API-key signup page.

This endpoint requires Cloudflare Turnstile to be configured.

### `POST /keys`

Creates a new API key after a valid Turnstile response.

The key is shown once and cannot be retrieved again.

```http
POST /keys
Content-Type: application/x-www-form-urlencoded
```

Request fields:

- `label` — optional key label
- `cf-turnstile-response` — Cloudflare Turnstile verification token

## Health and information

### `GET /`

Returns API status and basic endpoint information.

Example:

```http
GET /
```

Example fields:

```json
{
  "message": "Welcome to the BeamNG Mod Index API!",
  "status": "online",
  "documentation": "Visit /docs for interactive Swagger UI",
  "anonymous_rate_limit": "15 requests per minute per IP",
  "authenticated_read_limit": "120 requests per minute per API key"
}
```

## List mods

### `GET /mods`

Returns a paginated mod listing.

```http
GET /mods?page=1&limit=10&sort=newest
```

Query parameters:

| Parameter | Type | Default | Description |
|---|---:|---:|---|
| `page` | integer | `1` | Page number; must be at least 1 |
| `limit` | integer | `10` | Records per page; maximum 50 |
| `category` | string | none | Comma-separated categories to include |
| `exclude_category` | string | none | Comma-separated categories to exclude |
| `author` | string | none | Partial author-name match |
| `sort` | string | `newest` | `newest`, `oldest`, `downloads`, `title`, or `author` |

Category examples:

```http
GET /mods?category=vehicles,maps
GET /mods?exclude_category=automation
GET /mods?author=BIGGBOBBY
GET /mods?sort=downloads&limit=50
```

Example response:

```json
{
  "page": 1,
  "limit": 10,
  "total": 1234,
  "data": [
    {
      "id": 12846,
      "title": "Example Mod",
      "author": "Example Author",
      "category": "vehicles",
      "mod_url": "https://www.beamng.com/resources/example.12846/",
      "image_url": "https://www.beamng.com/example-image.jpg",
      "downloads": 12345,
      "indexed_at": "2026-12-09"
    }
  ]
}
```

## Get a single mod

### `GET /mods/{mod_id}`

Returns a mod and any available enrichment detail.

```http
GET /mods/12846
```

Example:

```json
{
  "id": 12846,
  "title": "Example Mod",
  "author": "Example Author",
  "category": "vehicles",
  "mod_url": "https://www.beamng.com/resources/example.12846/",
  "image_url": "https://www.beamng.com/example-image.jpg",
  "downloads": 12345,
  "indexed_at": "2026-12-09",
  "details": {
    "id": 12846,
    "unique_id": "12846",
    "featured": 0,
    "subscriptions": 123,
    "first_release_date": "2024-01-01",
    "last_update_date": "2026-01-01",
    "rating_average": 4.5,
    "rating_count": 32,
    "current_version_name": "2.9",
    "current_version_released_at": "2026-01-01",
    "current_version_downloads": 500,
    "current_version_rating_average": 4.5,
    "current_version_rating_count": 32,
    "screenshots": [
      "https://www.beamng.com/data/attachments/example.jpg"
    ],
    "videos": [],
    "tags": [
      "Ford",
      "Sports"
    ],
    "download_url": "https://www.beamng.com/resources/example.12846/download"
  }
}
```

When the detail scraper has not yet enriched a mod, `details` is `null`.

### Errors

- `404 Not Found` — the mod ID does not exist
- `429 Too Many Requests` — read limit exceeded

## Search mods

### `GET /mods/search`

Searches mod titles by partial, case-insensitive text matching.

```http
GET /mods/search?q=tow
```

Query parameters:

| Parameter | Type | Required | Description |
|---|---:|---:|---|
| `q` | string | yes | Search text |

Example response:

```json
{
  "query": "tow",
  "results_count": 3,
  "data": []
}
```

## Category counts

### `GET /categories`

Returns each category name and the number of indexed mods.

```http
GET /categories
```

Example:

```json
{
  "categories": [
    {
      "category": "vehicles",
      "count": 800
    },
    {
      "category": "maps",
      "count": 250
    }
  ]
}
```

Categories are ordered by mod count in descending order.

## Global statistics

### `GET /stats`

Returns aggregate statistics for the indexed database.

```http
GET /stats
```

Example:

```json
{
  "total_mods": 1234,
  "total_downloads": 987654
}
```

## Export all mods

### `GET /mods/all`

Returns every mod in the database in a single response.

An API key is required.

```http
GET /mods/all
X-API-Key: bng_your_api_key
```

Example:

```json
{
  "total": 1234,
  "data": []
}
```

Bulk exports are limited to **one request per hour per API key**.

Without a valid API key, the endpoint returns:

```json
{
  "detail": "A valid API key is required. Send it in the X-API-Key header."
}
```

## Other public pages

### `GET /docs`

Custom Swagger UI documentation.

### `GET /redoc`

Custom ReDoc documentation.

### `GET /widget`

Returns the dynamic mod spotlight widget as HTML.

### `GET /widget.js`

Returns a JavaScript embed script that adds the widget to a page.

The widget is commonly included by loading:

```html
<script src="https://beamng-api.neondoesstuff.com/widget.js"></script>
```

### `GET /carousel`

Returns an HTML mod carousel for showcasing recent mods.

## Rate limits

### Anonymous reads

Anonymous read requests are grouped by IP address.

- Limit: 15 requests per minute
- Window: 60 seconds
- Scope: read endpoints

### Authenticated reads

Authenticated requests are grouped by API-key hash.

- Limit: 120 requests per minute
- Window: 60 seconds
- Scope: read endpoints

### Bulk export

The `/mods/all` endpoint is restricted separately.

- Limit: 1 request per hour
- Window: 3,600 seconds
- Scope: API key
- Authentication: required

## HTTP status codes

| Status | Meaning |
|---:|---|
| `200` | Successful request |
| `400` | Invalid request or failed Turnstile verification |
| `401` | Missing or invalid authentication |
| `404` | Mod or resource not found |
| `429` | Rate limit exceeded |
| `500` | Server or missing configuration error |
| `502` | Database or upstream service download failure |
| `503` | Required service, such as Neon or Turnstile, is unavailable |

## Caching

The API periodically downloads `databases/mods.db` from GitHub.

- Cache location: `/tmp/mods.db`
- Cache lifetime: one hour
- Network failure behavior: stale cached database is reused when available
- API-key database: Neon PostgreSQL
- Runtime SDK statistics: temporary SQLite database under `/tmp`

## Using the API from Python

The official Python SDK wraps the documented endpoints:

```python
from beamng_api import BeamNGClient

with BeamNGClient(api_key="bng_your_api_key") as client:
    results = client.search("Honda")
    mod = client.get_mod(12846)
    stats = client.get_stats()
```

See [Python SDK](Python-SDK) for installation and complete client usage.

## Related pages

- [Introduction to BeamNG Mod Index API](Introduction-to-BeamNG-Mod-Index-API)
- [Python SDK](Python-SDK)
- [Go SDK](Go-SDK)
- [Scraping and Database](Scraping-and-Database)
- [Deployment](Deployment)