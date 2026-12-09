# Deployment

The project separates scheduled data ingestion from API serving:

- **GitHub Actions** runs the scrapers and stores the current SQLite database in the repository.
- **Vercel** hosts the FastAPI application.
- **Neon PostgreSQL** stores API keys and rate-limit counters.
- The API fetches `databases/mods.db` from GitHub and caches it in `/tmp` for one hour.

This page describes the repository’s deployment architecture and configuration. Configure production credentials in the corresponding GitHub Actions or Vercel project settings; do not commit secrets to the repository.

## API deployment

The FastAPI application is in `api/main.py`. Its Python dependencies are listed in `api/requirements.txt`.

The API’s database fetcher builds a raw GitHub URL in this form:

```text
https://raw.githubusercontent.com/{GITHUB_REPO}/{GITHUB_BRANCH}/databases/mods.db
```

It downloads the SQLite file to `/tmp/mods.db`, refreshes the cache after one hour, and falls back to an existing cached copy if the upstream fetch fails.

The public API is hosted at:

```text
https://beamng-api.neondoesstuff.com
```

## API environment variables

Set these in the Vercel project environment or in a local `.env` file as appropriate:

| Variable | Purpose |
|---|---|
| `GITHUB_REPO` | Repository containing `databases/mods.db`, for example `Neon727/BeamNG-Mod-Index-API` |
| `GITHUB_BRANCH` | Branch containing the database; defaults to `main` |
| `DATABASE_URL` | Neon PostgreSQL connection string for API keys and rate-limit state |
| `TURNSTILE_SITE_KEY` | Cloudflare Turnstile site key for API-key signup |
| `TURNSTILE_SECRET_KEY` | Cloudflare Turnstile secret used to validate signup submissions |
| `ADMIN_SECRET` | Password for the HTTP Basic-authenticated `/dev` dashboard |

The application also reads `GITHUB_TOKEN` from the environment. Keep it secret and configure it only if required by the deployed application’s enabled functionality.

`DATABASE_URL` is needed for API-key and rate-limit operations. Turnstile keys are needed for the `/keys` signup flow. `ADMIN_SECRET` should be set to a strong, private value rather than relying on any code default.

## Scraper workflow deployment

The scheduled ingestion workflow is `.github/workflows/scraper.yml`.

It runs every six hours and can also be started manually. It requires permission to write repository contents so it can commit the updated database. The workflow:

1. Checks out the repository.
2. Sets up Python 3.10.
3. Installs `httpx` and `beautifulsoup4`.
4. Runs `scraper.py`.
5. Runs `detail_scraper.py`.
6. Uploads a short-lived database backup artifact.
7. Commits and pushes the updated `databases/mods.db`.

Manual workflow inputs control the detail re-scrape flag, enrichment limit, and delay between detail-page requests.

## Python SDK publishing

The Python SDK publishing workflow is `.github/workflows/python-publish.yml`. It builds the package from `sdk/python` and publishes it to PyPI using GitHub Actions Trusted Publishing.

It can run on a published release whose tag begins with `sdk`, or by manual dispatch. The publishing environment and PyPI Trusted Publisher configuration must be set up in GitHub and PyPI for publishing to succeed.

The Python package lives in `sdk/python`; its package name is `beamng-mod-api-wrapper`.

## Local API development

From the repository root:

```bash
pip install -r api/requirements.txt
cd api
uvicorn main:app --reload
```

Provide required environment variables through your shell or a local `.env` file. Local API-key operations require a reachable PostgreSQL database configured by `DATABASE_URL`.

## Local scraper run

From the repository root:

```bash
pip install httpx beautifulsoup4
python scraper.py
python detail_scraper.py
```

The listing scraper runs first because the detail scraper uses the mod records it creates.

## Operational notes

- The SQLite index is a checked-in database file; the API does not use it as its primary persistent writable database.
- The API’s one-hour local cache means newly committed scraper data may not be reflected immediately.
- API keys and rate-limit counters are stored in Neon PostgreSQL, separately from the SQLite mod index.
- Store secrets in GitHub/Vercel configuration, not in source files or committed `.env` files.
- The project is unofficial and community-built, and is not affiliated with BeamNG GmbH.

## Related pages

- [Introduction to BeamNG Mod Index API](Introduction-to-BeamNG-Mod-Index-API)
- [API Reference](API-Reference)
- [Go SDK](Go-SDK)
- [Python SDK](Python-SDK)
- [Scraping and Database](Scraping-and-Database)