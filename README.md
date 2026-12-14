# FathomPulse examples

Ready-to-run Postman v2.1 collections against free public APIs (no API key), for trying [FathomPulse](https://fathompulse.app), a mobile API client and sanity checker for Postman collections on Android and iOS.

Every request was run with [newman](https://github.com/postmanlabs/newman) and all tests pass. These APIs are third-party services, so if one changes or goes down, a test may fail. Pull requests that fix a collection are welcome.

## Collections

Each collection in `collections/` has a matching environment in `environments/` that sets `baseUrl`.

| Collection | API | What it shows |
|---|---|---|
| `jsonplaceholder` | JSONPlaceholder | GET and POST, a variable chained between requests (`postId`), a 404 check |
| `httpbin` | httpbin.org | Query params, custom headers, JSON body, Basic and Bearer auth blocks, a non-200 status, a response time check |
| `open-meteo` | Open-Meteo | Two hosts (`baseUrl`, `geoUrl`), coordinates from the first response used by the next requests |
| `pokeapi` | PokeAPI | Variable chaining (`pokemon`), nested field checks, a 404 check |
| `frankfurter` | Frankfurter | Exchange rates, path and query params, a 404 check |
| `cat-facts` | Cat Facts | Smallest example, a good first import |
| `dog-ceo` | Dog CEO | Regex check on a URL, nested objects |
| `github-public` | GitHub REST (no auth) | Plain-text response, public org lookup. Limited to 60 requests per hour per IP |

Tests use `pm.test`, `pm.expect` and `pm.response.to.have.status`, which FathomPulse runs. Response data is read with `pm.response.json()`, and variables are set with `pm.environment.set`.

## Open them in FathomPulse

1. Get the files onto your phone: download the raw `.json` files from this repo, or copy the contents.
2. In FathomPulse, open Import and add the collection by file, by pasting the JSON, or through the share sheet. Do the same for the environment file.
3. Select the collection and its environment, then run it. Each request shows its status, time and test results.

## Run them with newman

```sh
npx newman run collections/jsonplaceholder.postman_collection.json \
  -e environments/jsonplaceholder.postman_environment.json
```

They also import into Postman or any other tool that reads v2.1 collections.

## About FathomPulse

FathomPulse imports Postman v2.1 collections and environments (and OpenAPI/Swagger specs), runs requests with pre-request and test scripts, and shows pass or fail per request. It is a companion to Postman, not a replacement, and not a load testing tool.

- Website: https://fathompulse.app
- Google Play: https://play.google.com/store/apps/details?id=com.fathom.pulse
- App Store: coming soon

## License

MIT, see [LICENSE](LICENSE).
