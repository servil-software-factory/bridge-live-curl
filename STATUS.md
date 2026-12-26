# Live `bolt-bridge` Mirror: `curl/curl` (`master`)

Continuously synced SHA-1 <-> native SHA-256 Git mirror verified by canonical 256-bit BLAKE3 ([`git-bolt`](https://github.com/servil-software-factory/git-bolt) + [`bolt-bridge`](https://github.com/servil-software-factory/bolt-bridge)).

| Metric | Value |
|---|---|
| Updated (UTC) | `2026-12-26T18:17:06Z` |
| Upstream | `https://github.com/curl/curl.git` (`master`) |
| Total Commits Bridged | **40,994** (+0 this run in 0.05 s) |
| SHA-1 Tip | `e31d22f8650c2d7673f1db78aa1f404f8bdbd133` |
| Native SHA-256 Tip | `a4f9080a514e74065255298e655b28a71e6c40ea63e8a15833227493ef0c1156` |
| Canonical 256-bit BLAKE3 (`git-bolt` 6) | `p8pah57e3w0y5r1n45qz2jsxrwq24ysbff3ns8zhry27j4d4ra81` |
| Parity Verified (`bolt-bridge verify`) | **PASS** (7.61 s) |

## Native SHA-256 Git Bundle

- File: `curl-sha256.bundle` (106.6 MiB)
- SHA-256: `e49d4f86b54d6fefac3ffb6ddf9631cb4eeeb510d104bf5ad97b572d18429eff`
- Clone natively as SHA-256: `git clone --branch master curl-sha256.bundle repo && cd repo && git rev-parse --show-object-format`
