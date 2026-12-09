# Scraping and Database

The mod index is built by two Python scrapers that run from GitHub Actions. The listing scraper discovers and updates basic mod records; the detail scraper visits selected mod pages and enriches those records. Both write to `databases/mods.db`, which is committed to the repository and used by the API.

## Data flow

1. `scraper.py` fetches BeamNG resource category pages and upserts listing data.
2. `detail_scraper.py` selects new, stale, or incomplete records and extracts additional resource details.
3. The GitHub Actions workflow uploads a database backup artifact and commits the updated database to the repository.
4. The API fetches the committed SQLite database from GitHub and caches it in `/tmp`.

The scheduled workflow runs every six hours. It can also be started manually from the Actions tab.

## Listing scraper: `scraper.py`

The listing scraper covers these categories:

- `vehicles`
- `scenarios`
- `maps`
- `ui_apps`
- `license_plates`
- `sounds`
- `track_builder`
- `mods_of_mods`
- `skins`
- `automation`

For each category, it tracks a `last_page` value in the `scraper_state` table. Each run processes up to 20 pages per category, beginning at the saved page. It extracts the resource ID, title, author, category, resource URL, image URL, download count, and index date.

Records are inserted or updated by BeamNG resource ID. The scraper commits its database updates and runs SQLite `VACUUM` to reclaim unused database space.

Run locally from the repository root:

```bash
python scraper.py
```

Dependencies:

```bash
pip install httpx beautifulsoup4
```

## Detail scraper: `detail_scraper.py`

The detail scraper enriches records in `mod_details`. It can extract:

- Unique resource ID and featured status
- Subscription count
- First release and last update dates
- Overall and current-version ratings
- Current version name, release date, and downloads
- Screenshots and video links
- Tags
- Direct download URL

It selects records that are missing details, have incomplete fields, or are older than the refresh threshold. The default refresh period is 30 days.

Run locally from the repository root:

```bash
python detail_scraper.py
```

### Detail scraper settings

| Environment variable | Default in script | Purpose |
|---|---:|---|
| `DETAIL_LIMIT` | `50` | Maximum records selected for enrichment in one run |
| `DETAIL_REFRESH_DAYS` | `30` | Age after which existing detail data is eligible for refresh |
| `REQUEST_DELAY_SECONDS` | `2.0` | Delay between resource-page requests |
| `RESCRAPE_ALL` | unset | Set to `1`, `true`, or `yes` to mark detail rows for a full rebuild |

The scheduled workflow supplies its own default `DETAIL_LIMIT` of `2000` and `REQUEST_DELAY_SECONDS` of `2.0`. Manual workflow runs expose inputs for the detail limit, request delay, and full re-scrape option.

After each successful detail update, the script commits and vacuums the database.

## SQLite tables

The scrapers create or update these tables:

| Table | Purpose |
|---|---|
| `mods` | Core mod listing fields |
| `scraper_state` | Last processed page for each category |
| `mod_details` | Enriched details associated with a mod ID |
| `scraper_meta` | Scraper metadata, including full re-scrape state |

The API reads `mods` for listing, search, category, and statistics endpoints. The single-mod endpoint also looks up the matching `mod_details` row when one exists.

## GitHub Actions workflow

The scraper workflow is `.github/workflows/scraper.yml`.

- Runs on a six-hour schedule or by manual dispatch
- Checks out the repository and sets up Python 3.10
- Installs `httpx` and `beautifulsoup4`
- Runs `scraper.py`, then `detail_scraper.py`
- Uploads `databases/mods.db` as a backup artifact with a three-day retention period
- Commits and pushes the updated database to `main`

The workflow needs repository contents write permission to push the database update.

## Database size

Both scraper scripts run SQLite `VACUUM` after making updates. `VACUUM` rebuilds the database file and can reclaim unused pages after inserts, updates, or migrations. It runs after a commit because SQLite requires it to run outside an active transaction.

## Related pages

- [Introduction to BeamNG Mod Index API](Introduction-to-BeamNG-Mod-Index-API)
- [API Reference](API-Reference)
- [Deployment](Deployment)