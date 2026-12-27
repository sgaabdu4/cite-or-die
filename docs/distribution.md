# Distribution

- Package name: `cite-or-die`
- Docker image: `sgaabdu4/cite-or-die`
- Release version: `1.1.1`
- Security gate: `make release-security`
- SBOM artifact: `dist/security/cite-or-die-1.1.1.cdx.json`
- Local package gate: `make build-dist`
- Local Docker gate: `make docker-build`
- Publish gate: GitHub Actions `Release` workflow, started by hand with the
  confirmation input `ship it`. It does not run from a push or PR.

A new version changes `1.1.1` in `pyproject.toml`, `src/cite_or_die/__init__.py`,
`docker-compose.yml`, `Makefile`, `scripts/release_check.py`, `release.yml`,
`README.md`, and this page. Then run `uv lock`: the release installs with `--locked` and stops
when `uv.lock` has the old version.

## Required publish setup

The release workflow requires a PyPI trusted publisher and Docker Hub credentials
configured outside the repo. It runs only from `main` in the `release` environment.

GitHub secrets path:

```bash
gh secret set DOCKERHUB_USERNAME --repo sgaabdu4/cite-or-die --env release --body sgaabdu4
gh secret set DOCKERHUB_TOKEN --repo sgaabdu4/cite-or-die --env release
gh workflow run Release --repo sgaabdu4/cite-or-die -f confirm='ship it' -f version='1.1.1'
```

PyPI trusted publishing path:

- Owner/repo: `sgaabdu4/cite-or-die`
- Workflow filename: `release.yml`
- Branch: `main`
- Environment: `release`

Register these values under the PyPI project's Publishing settings. For the first
release, create a pending publisher in the PyPI account settings. The workflow
uses `uv publish --trusted-publishing always`, so no long-lived PyPI token is stored.
See [PyPI trusted publisher setup](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/).

Verification after publish:

```bash
curl -fsS https://pypi.org/pypi/cite-or-die/json
docker manifest inspect sgaabdu4/cite-or-die:1.1.1
```
