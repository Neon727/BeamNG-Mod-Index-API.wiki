# Go SDK

The Go SDK is a small, typed client for the BeamNG Mod Index API. It uses Go’s standard `net/http` and JSON packages and accepts a `context.Context` for requests.

- **Package:** `github.com/Neon727/BeamNG-Mod-Index-API/sdk/go/beamng_api`
- **Go version:** 1.21+
- **API base URL:** `https://beamng-api.neondoesstuff.com`
- **Source:** [`sdk/go/beamng_api/`](https://github.com/Neon727/BeamNG-Mod-Index-API/tree/main/sdk/go/beamng_api)

## Install

```bash
go get github.com/Neon727/BeamNG-Mod-Index-API/sdk/go/beamng_api
```

## Create a client

For standard read requests, create a client without an API key:

```go
client := beamng_api.New()
```

To authenticate requests, use `NewWithKey`:

```go
client := beamng_api.NewWithKey("your-api-key")
```

The API key is sent in the `X-API-Key` header for endpoints that need it. In particular, `GetAllMods` requires a key.

The `Client` exposes `BaseURL`, `APIKey`, and `HTTP`, so you can customize the endpoint or HTTP client if needed.

## Quick start

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/Neon727/BeamNG-Mod-Index-API/sdk/go/beamng_api"
)

func main() {
	ctx := context.Background()
	client := beamng_api.New()

	mods, err := client.GetMods(ctx, beamng_api.ModQuery{
		Sort: "downloads",
	})
	if err != nil {
		log.Fatal(err)
	}

	for _, mod := range mods.Data {
		fmt.Println(mod.Title, mod.Downloads)
	}
}
```

## Available methods

All API methods accept a context and return an error when the request or response fails.

| Method | Description |
|---|---|
| `Ping(ctx)` | Checks whether the API root can be reached |
| `GetStats(ctx)` | Gets total mod and download counts |
| `GetCategories(ctx)` | Gets categories and their mod counts |
| `GetMod(ctx, id)` | Gets one mod, including available detail data |
| `GetMods(ctx, query)` | Gets one page of mods with optional filters |
| `SearchMods(ctx, q)` | Searches mod titles |
| `GetAllMods(ctx)` | Gets the full mod index; requires an API key |

### Listing and filtering

`GetMods` accepts a `ModQuery`:

```go
page := 1
limit := 20

mods, err := client.GetMods(ctx, beamng_api.ModQuery{
	Page:     &page,
	Limit:    &limit,
	Category: "vehicles",
	Sort:     "downloads",
})
```

Available fields are `Page`, `Limit`, `Category`, `ExcludeCategory`, `Author`, and `Sort`. `Page` and `Limit` are pointers so they can be omitted and the API can apply its defaults. Categories can be comma-separated.

### Search

```go
matches, err := client.SearchMods(ctx, "Honda")
if err != nil {
	log.Fatal(err)
}

for _, mod := range matches {
	fmt.Println(mod.ID, mod.Title)
}
```

### Full index

The bulk endpoint is rate-limited and requires an API key:

```go
client := beamng_api.NewWithKey("your-api-key")

mods, err := client.GetAllMods(ctx)
if err != nil {
	log.Fatal(err)
}
```

## Response types

The SDK defines typed structures for the API’s main responses:

- `Mod` and `ModDetails`
- `Video`
- `ModPage`
- `Stats`
- `Category`
- `ModQuery`

Optional detail fields use pointers where the API may return `null`. For example, `Mod.Details` is nil if the mod has not been enriched with detail data.

## Errors

Non-success HTTP responses are returned as `*APIError`, which includes:

- `StatusCode` — HTTP status code
- `Body` — response body text

```go
var apiErr *beamng_api.APIError
if errors.As(err, &apiErr) {
	fmt.Println(apiErr.StatusCode, apiErr.Body)
}
```

`GetAllMods` also returns a local error if the client has no API key configured.

## Related pages

- [Introduction to BeamNG Mod Index API](Introduction-to-BeamNG-Mod-Index-API)
- [API Reference](API-Reference)
- [Python SDK](Python-SDK)