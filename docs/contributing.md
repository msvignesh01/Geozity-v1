# Contributing

Keep frontend and backend changes within their respective directories. Reuse
existing validation, provider, and error-handling helpers. Run the focused
frontend and backend checks listed in [verification](verification.md) before
submitting behavior changes.

Behavior changes should include focused tests for new status handling,
validation, provider fallback, or UI request behavior. Do not use the
synthetic browser fixture server as the real product server. Live-provider
checks require explicit opt-in because they use external services.
