# egress-relay

[![egress-fetch](https://github.com/Jineshgoud/egress-relay/actions/workflows/fetch.yml/badge.svg)](https://github.com/Jineshgoud/egress-relay/actions/workflows/fetch.yml)
[![egress-fetch-git](https://github.com/Jineshgoud/egress-relay/actions/workflows/fetch-git.yml/badge.svg)](https://github.com/Jineshgoud/egress-relay/actions/workflows/fetch-git.yml)

A small GitHub Actions relay that fetches a URL on demand, for machines whose own internet access is restricted.

## Why

Some sandboxes, CI jobs and VMs can reach GitHub but not the host you need: an allowlist covers the API, a proxy blocks the domain, or the machine is offline apart from one connection. GitHub's runners have normal internet. This repo lets you ask a runner to fetch a URL and hand the bytes back.

## How it works

Two workflows, both started by hand from the Actions tab (or with `gh workflow run`), each taking a `url` input:

| Workflow | Timeout | Result goes to | Commits? |
|---|---|---|---|
| **egress-fetch** ([`fetch.yml`](.github/workflows/fetch.yml)) | 60 s | workflow artifact named `result` (file `result.txt`) | no |
| **egress-fetch-git** ([`fetch-git.yml`](.github/workflows/fetch-git.yml)) | 240 s | `fetched/` in this repo | yes |

`egress-fetch` is the quiet one: fetch, artifact, done, nothing added to the repo.

`egress-fetch-git` writes to the repo so the result is reachable over `git` even when the Actions API is not. A result over 95 MB is split into 40 MB parts named `fetched/part_aa`, `part_ab`, … and `fetched/MODE` says whether the result is `single` or `split`. Join the parts in order with `cat fetched/part_* > result.bin`.

## Quickstart

With the GitHub CLI, from anywhere that can reach `api.github.com`:

```bash
# 1. Fetch a URL. The runner does the request.
gh workflow run fetch.yml -R Jineshgoud/egress-relay -f url=https://example.com/data.json

# 2. Wait for it, then take the artifact.
gh run list -R Jineshgoud/egress-relay --workflow fetch.yml --limit 1
gh run watch <run-id> -R Jineshgoud/egress-relay
gh run download <run-id> -R Jineshgoud/egress-relay -n result
```

For the git variant, nothing to download:

```bash
gh workflow run fetch-git.yml -R Jineshgoud/egress-relay -f url=https://example.com/archive.tar.gz
git pull
ls fetched/          # result.bin, or part_aa… plus MODE
```

From the web: **Actions** → pick a workflow → **Run workflow** → paste the URL → **Run**.

## Limits

- A failed fetch still saves a small file recording the failure, so check the contents before trusting them: you get `FETCH_FAILED <exit code>` instead of the body, and `egress-fetch-git` logs `SIZE: <bytes>` for a result it actually saved.
- Public URLs only, and only what a plain `curl` can fetch: no logins, no cookies, no custom headers.
- `egress-fetch` follows redirects and caps the response at the runner's disk, not at a byte limit. `egress-fetch-git` has a 240 s wall clock, so very large files need a fast origin.
- **Everything `egress-fetch-git` writes is public**, because this repo is. Do not relay anything private — no tokens, no signed URLs carrying secrets, no internal documents.

## Without gh

Nothing here is a service; it is a repo with two workflows. Trigger them with `curl` against the workflow-dispatch endpoint if `gh` is not installed:

```bash
curl -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/Jineshgoud/egress-relay/actions/workflows/fetch.yml/dispatches \
  -d '{"ref":"main","inputs":{"url":"https://example.com/data.json"}}'
```

## License

No license file yet; treat it as a personal tool. Ask if you want to reuse it.
