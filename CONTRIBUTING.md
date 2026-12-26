# Contributing

Run the full local gate before opening a pull request:

```bash
uv sync --locked --all-extras
.he/hard-eng check --base origin/main
.he/hard-eng verify --base origin/main
make typecheck
```

Changes that touch retrieval, providers, guardrails, tenancy, or audit logging need tests for the failure path as well as the happy path.
