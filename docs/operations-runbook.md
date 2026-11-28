# Operations runbook

The production deployment uses the root `Dockerfile` and `render.yaml`.
`/api/health` is the process health check, not an external-provider health
check. Review provider availability and rate limits before increasing traffic.

Operational logs record request method, status, and duration without logging
question text, precise coordinates, or response bodies.

The Render service may sleep on the free plan, so the first request can take
longer while the process starts. A 503 indicates a bounded provider or
capacity failure and should be retried according to the response guidance.

Before a public release, verify the configured browser origins, provider
contact identification, OpenStreetMap attribution, and the privacy treatment
of optional device location. Do not place API keys in frontend variables.
