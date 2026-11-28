# API reference

The browser sends same-origin requests to the Flask service. Responses include
an attribution string when search data is returned.

## `GET /api/health`

Returns `status: "ok"` and product metadata when the Flask process is running.
It does not check external provider availability.

## `POST /api/chat`

The JSON body contains `message` (1–1000 characters), with optional
`user_location` (`lat` and `lon`), `last_context` (`location_name`, `lat`,
`lon`, and `category`), and `pending_category`.

Successful responses use one of these statuses:

- `ready`: places were found.
- `needs_location`: the request needs a named area or device location.
- `unsupported_category`: the requested place category is not supported.
- `location_not_found`: the named area could not be resolved.
- `no_results`: the search completed without matching places.

Invalid requests return 400, oversized requests return 413, provider or
capacity failures return 503, and unexpected failures return 500. Search
results are bounded to ten named places and use a five-kilometre search radius.
