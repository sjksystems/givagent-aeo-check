# GivAgent AEO Docs Readiness Check

A zero-dependency GitHub Action that checks whether AI coding agents can read your public documentation cleanly and gates deploys on a minimum readiness score.

No API keys. No sign-up. Runs in under 2 seconds on `ubuntu-latest`.

## What It Checks (6 Public Web Signals)

1. `/llms.txt` index availability and valid Markdown structure
2. `Accept: text/markdown` content negotiation (`Vary: Accept`, clean `.md` mirrors)
3. Server-rendered text readability without executing JavaScript
4. MCP discovery card (`/.well-known/mcp/server-card.json` or `/.well-known/mcp.json`)
5. `/robots.txt` policy for live documentation retrieval bots (and `Content-Signal` headers)
6. Structured agent discovery spec (`/.well-known/agent-card.json` or indexed spec)

Every run prints the full Markdown breakdown plus copy-paste fixes into the GitHub Actions Step Summary.

## Quick Start (10 Lines)

Add `.github/workflows/aeo-check.yml` to your documentation repository (Docusaurus, Mintlify, Starlight, Nextra, MkDocs, or custom docs):

```yaml
name: Docs Agent Readiness
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  aeo-check:
    runs-on: ubuntu-latest
    steps:
      - name: Check AI agent readability
        id: aeo
        uses: seankwon816/givagent-aeo-check@v1
        with:
          domain: docs.your-project.dev
          min_score: "75"
          fail_on_below: "true"
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `domain` | Yes | | Public hostname to audit (for example: `docs.example.com`) |
| `min_score` | No | `75` | Minimum score (`0` to `100`) required to pass |
| `fail_on_below` | No | `true` | Set `true` to fail the CI job (HTTP `422`) when below `min_score`; set `false` for report-only mode |

## Outputs

| Output | Description |
| --- | --- |
| `score` | Measured score from `0` to `100` |
| `grade` | Grade (`A+`, `A`, `B`, `C`, `D`, or `F`) |
| `passed` | `true` if `score >= min_score`, otherwise `false` |
| `http_status` | HTTP status returned by `https://givagent.io/v1/audit` (`200` or `422`) |

## Live README Badge

Once audited, you can embed a live SVG readiness badge in your repository `README.md`:

```markdown
[![GivAgent AEO](https://givagent.io/badge/aeo/your-domain.com.svg)](https://givagent.io/audit/your-domain.com.md)
```

## How It Works

This composite action sends a single read-only `GET` request to:

```text
https://givagent.io/v1/audit?domain=<domain>&min_score=<min_score>&fail_status=1
```

with `Accept: text/markdown`. No repository source code, environment variables, or secrets are sent.

## License

MIT License. See [LICENSE](LICENSE).
