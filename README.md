# Live `bolt-bridge` Mirror: `curl/curl` (`master`)

This repository is a **continuously updated live SHA-1 ↔ native SHA-256 Git bridge testbed** tracking upstream [`curl/curl`](https://github.com/curl/curl) via [`bolt-bridge`](https://github.com/servil-software-factory/bolt-bridge) and [`git-bolt 5.0`](https://github.com/servil-software-factory/git-bolt).

- **Live status dashboard (GitHub Pages):** https://servil-software-factory.github.io/bridge-live-curl/
- **Live JSON metrics:** https://servil-software-factory.github.io/bridge-live-curl/metrics.json
- **Live sync workflow (every 6 hours):** [`.github/workflows/bridge-sync.yml`](.github/workflows/bridge-sync.yml)
- **Mirrored SHA-1 branch + `git-bolt 5.0` commit lookup index (`GBIX` v2):** `refs/heads/mirror/master` and `refs/bolt/index`

## What runs automatically every 6 hours

1. Fetches new commits from upstream `https://github.com/curl/curl.git` (`master`).
2. Bridges them incrementally from SHA-1 into a persistent native SHA-256 bare repository (`extensions.objectFormat = sha256`) using `bolt-bridge sync` (or `bolt-bridge migrate` on cold start).
3. Independently verifies 100% canonical 256-bit BLAKE3 H3 parity across both repositories (`bolt-bridge verify`).
4. Runs a live bidirectional SHA-1 ↔ SHA-256 push + simultaneous CAS conflict rejection canary.
5. Publishes:
   - Updated `refs/heads/mirror/master` and `refs/bolt/index` (`GBIX` v2) directly in this repository
   - Updated GitHub Pages dashboard (`index.html`, `STATUS.md`, `metrics.json`)
   - Downloadable native SHA-256 Git bundle (`curl-sha256.bundle` + `.sha256` sidecar) as a GitHub Actions artifact

## Try native SHA-256 & cross-format `git-bolt` lookup yourself

```sh
# 1. Download `curl-sha256-bundle` from the latest green Actions run, verify SHA-256, and clone natively as SHA-256:
sha256sum -c curl-sha256.bundle.sha256
git clone curl-sha256.bundle curl-sha256
git -C curl-sha256 rev-parse --show-object-format   # prints: sha256

# 2. Look up any commit by its shared 52-char Crockford Base32 BLAKE3 ID from this repo's refs/bolt/index:
git bolt index fetch https://github.com/servil-software-factory/bridge-live-curl.git <52-char-b3-id>
```
