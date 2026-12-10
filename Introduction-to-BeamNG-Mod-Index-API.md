# BeamNG Mod Index API

BeamNG Mod Index API is an unofficial, community-built API for discovering and retrieving data from the BeamNG.drive mod repository.

The project automatically:

- Scrapes BeamNG mod listings from GitHub Actions every six hours
- Stores indexed mods in a SQLite database
- Enriches entries with screenshots, videos, tags, ratings, versions, and download URLs
- Publishes updated data through a FastAPI REST API
- Provides Python and Go SDKs
- Supplies examples and embeddable widgets

**Live API:** https://beamng-api.neondoesstuff.com  
**API documentation:** https://beamng-api.neondoesstuff.com/docs

## What It Provides

The API lets applications search and browse the mod index, view category and download statistics, retrieve detailed mod information, and access bulk exports with an API key.

Available endpoints include:

- `GET /mods`
- `GET /mods/{mod_id}`
- `GET /mods/search`
- `GET /categories`
- `GET /stats`
- `GET /mods/all`
- `GET /keys`

Anonymous users receive a limited number of requests. Higher read limits and bulk access are available using a generated API key.

## Architecture

The repository uses a serverless, low-cost architecture:

1. GitHub Actions runs listing and detail scrapers on a schedule.
2. Scrapers update `databases/mods.db`.
3. GitHub Actions commits the updated SQLite database back to the repository.
4. The FastAPI service downloads the database from GitHub into `/tmp`.
5. SQLite data is cached for one hour and served as JSON.
6. Neon PostgreSQL stores API-key records and rate-limit counters.

## Repository Layout

- `api/main.py` — FastAPI application, endpoints, authentication, rate limits, and widgets
- `scraper.py` — BeamNG category and listing scraper
- `detail_scraper.py` — Detailed mod enrichment scraper
- `databases/mods.db` — SQLite database containing indexed mod data
- `sdk/python/` — Python SDK package and CLI
- `sdk/go/` — Go SDK
- `examples/` — Python SDK usage examples
- `.github/workflows/` — Scheduled scraping and SDK publishing workflows

## SDKs

### Python

Install the Python SDK:

```bash
pip install beamng-mod-api-wrapper