# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), versions follow PEP 440.

## [0.1.0] - 2026-12-06

### Added
- Browser diff viewer: paste a GitHub pull request URL or a unified diff, and the page lists every changed file with its unified diff (#1).
- Pull request diffs are fetched from the GitHub API. Public pull requests need no credentials; private ones use `GITHUB_TOKEN`, which is read from the environment and never stored (#1).
- Invalid URLs, unavailable pull requests, GitHub rate limits, malformed diffs, and submitting both or neither input return a readable HTML error and keep what was entered (#1).
- `python -m ki_review` serves the app, with `HOST` and `PORT` from the environment (default `0.0.0.0:8000`), and `GET /health` returns `{"status": "ok"}` (#1).
- Multi-stage Dockerfile whose `runtime` target runs the server (#1).

[0.1.0]: https://github.com/fabiandistler/ki-code-review/releases/tag/v0.1.0
