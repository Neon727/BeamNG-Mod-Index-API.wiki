# Python SDK

The BeamNG Mod Index Python SDK provides synchronous and asynchronous clients for searching the BeamNG Mod Index API, retrieving mod data, checking versions, and downloading mods.

- **PyPI package:** `beamng-mod-api-wrapper`
- **Python:** 3.8+
- **API base URL:** `https://beamng-api.neondoesstuff.com`
- **Source:** [`sdk/python/`](https://github.com/Neon727/BeamNG-Mod-Index-API/tree/main/sdk/python)

## Install

```bash
pip install beamng-mod-api-wrapper
```

An API key is optional for general reads. Authenticated requests use the `X-API-Key` header and have higher rate limits. The API’s `/keys` page is where users can request a key.

## Quick start

```python
from beamng_api import BeamNGClient

with BeamNGClient() as client:
    results = client.search("Honda")
    for mod in results:
        print(mod.title, mod.author)

    mod = client.get_mod(12846)
    print(mod.title)

    if mod.details:
        print(mod.details.download_url)
```

The client can also be created with an API key:

```python
client = BeamNGClient(api_key="your-api-key")
```

Use it as a context manager to close the underlying HTTP client when you are done.

## Browsing and searching

`get_mods()` returns a paginated `ModListResponse`. Its synchronous client supports filtering by category, excluded category, and author, and sorting by `newest`, `oldest`, `downloads`, `title`, or `author`.

```python
with BeamNGClient() as client:
    page = client.get_mods(
        page=1,
        limit=20,
        category="vehicles",
        sort="downloads",
    )

    print(f"{page.total} mods found")
    for mod in page.data:
        print(mod.id, mod.title, mod.downloads)
```

Search by title with `search()`:

```python
results = client.search("Honda")
```

Other handy queries:

```python
top_mods = client.get_top_mods(limit=10)
stats = client.get_stats()

print(stats.total_mods, stats.total_downloads)
```

## Get one mod and its details

```python
mod = client.get_mod(12846)

print(mod.title, mod.author, mod.category)

if mod.details:
    print(mod.details.current_version_name)
    print(mod.details.download_url)
    print(mod.details.screenshots)
    print(mod.details.tags)
```

The client caches fetched mods in memory. Pass `bypass_cache=True` to fetch a mod again:

```python
mod = client.get_mod(12846, bypass_cache=True)
```

## Iterate through pages

Use `iter_all_mods()` to walk through paginated results without writing the paging loop yourself. A delay is inserted between page requests.

```python
with BeamNGClient() as client:
    for mod in client.iter_all_mods(category="vehicles", delay=1.0):
        print(mod.title)
```

## Download mods and screenshots

The SDK provides download helpers that use the mod’s available detail data:

```python
with BeamNGClient() as client:
    saved_path = client.download_mod(12846, save_directory="./mods")
    print(f"Saved to {saved_path}")

    client.download_screenshots(12846, save_directory="./screenshots")
```

You can also download several mod IDs:

```python
with BeamNGClient() as client:
    client.download_multiple_mods(
        [12846, 12847],
        save_directory="./mods",
    )
```

A mod must have a detail record with a download URL for `download_mod()` to work. Downloads use a progress bar provided by `tqdm`.

## Check installed versions

Use `is_mod_outdated()` for one mod:

```python
with BeamNGClient() as client:
    if client.is_mod_outdated(mod_id=12846, local_version="2.9"):
        print("A newer version is available")
```

Or use `sync_mods()` with a mapping of mod IDs to local version strings:

```python
local_mods = {
    12846: "2.9",
    12847: "1.0",
}

with BeamNGClient() as client:
    outdated = client.sync_mods(local_mods)
    for mod in outdated:
        print(mod.id, mod.title)
```

## Async client

For async applications, import `AsyncBeamNGClient` and use `async with` so its HTTP client is closed correctly:

```python
import asyncio
from beamng_api import AsyncBeamNGClient

async def main():
    async with AsyncBeamNGClient() as client:
        top_mods = await client.get_top_mods(limit=3)
        for mod in top_mods.data:
            print(mod.title)

asyncio.run(main())
```

The async client also includes methods for listing mods, searching, fetching a mod, fetching multiple mods, checking local versions, getting stats, choosing a random mod, and downloading a mod.

## Type-safe models

Responses are represented by Pydantic models, including:

- `Mod` — basic mod information and optional `details`
- `ModDetails` — available detail fields such as version, rating, tags, screenshots, and download URL
- `ModListResponse` — page, limit, total count, and mod list
- `StatsResponse` — total mod and download counts

For JSON output, use Pydantic’s model methods:

```python
mod = client.get_mod(12846)
print(mod.model_dump_json(indent=2))
```

## Export to CSV

The synchronous client can export a list of mods to a CSV file:

```python
with BeamNGClient() as client:
    mods = client.get_top_mods(limit=50).data
    client.export_to_csv(mods, "top_mods.csv")
```

The CSV includes basic mod fields and, when available, the download URL and current version.

## Command-line interface

The SDK includes a CLI for searching, inspecting, and downloading mods:

```bash
beamng search "honda"
beamng get 12846
beamng download 12846 --dir ./mods
```

The installed command is registered by the package as `beamng`.

## Errors and request behavior

The SDK defines these exceptions:

- `BeamNGError` — base SDK exception for API or download errors
- `BeamNGRateLimitError` — the API rate limit was exceeded
- `BeamNGNotFoundError` — the requested mod was not found

The clients retry server errors (HTTP 5xx) up to three attempts with increasing delays. Slow down requests if you encounter rate limiting; an API key provides a higher read limit.

## Package details

The package is built with setuptools and declares `httpx`, Pydantic, and `tqdm` as dependencies. Its metadata and CLI entry point are in [`pyproject.toml`](https://github.com/Neon727/BeamNG-Mod-Index-API/blob/main/sdk/python/pyproject.toml).

## Related pages

- [Introduction to BeamNG Mod Index API](Introduction-to-BeamNG-Mod-Index-API)
- [API Reference](API-Reference)
- [Examples](Examples)