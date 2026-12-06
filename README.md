# egress-relay

A small GitHub Actions relay that fetches a URL on demand, for machines whose own internet access is blocked.

## Why

Some sandboxes and VMs cannot reach the internet directly. GitHub's runners can. This repo lets you ask a runner to fetch a URL for you and hand the result back.

## How it works

Two workflows, both started by hand from the Actions tab with a URL:

- **egress-fetch** (`fetch.yml`): fetches the URL (60 second timeout) and uploads the result as a workflow artifact called `result`. Nothing is committed.
- **egress-fetch-git** (`fetch-git.yml`): fetches the URL (240 second timeout) and commits the result into `fetched/`, then pushes to main. Results over 95 MB are split into 40 MB parts, and `fetched/MODE` says whether the result is `single` or `split`.

## Use

1. Open the Actions tab.
2. Pick a workflow, click Run workflow, paste the URL.
3. For `egress-fetch`, download the `result` artifact. For `egress-fetch-git`, pull the repo and look in `fetched/`.

## Limits

- A failed fetch still saves a small file noting the failure, so check the contents before trusting them.
- Public URLs only, and only what a plain `curl` can fetch.
