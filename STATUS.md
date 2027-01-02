# Live `bolt-bridge` Mirror: `curl/curl` (`master`)

Continuously synced SHA-1 <-> native SHA-256 Git mirror verified by canonical 256-bit BLAKE3 ([`git-bolt`](https://github.com/servil-software-factory/git-bolt) + [`bolt-bridge`](https://github.com/servil-software-factory/bolt-bridge)).

| Metric | Value |
|---|---|
| Updated (UTC) | `2027-01-02T18:17:07Z` |
| Upstream | `https://github.com/curl/curl.git` (`master`) |
| Total Commits Bridged | **41,140** (+3 this run in 0.29 s) |
| SHA-1 Tip | `0b36b22129f525f740906db9b19b57ac4e6521ce` |
| Native SHA-256 Tip | `2f50c8b8f2147247225192e0ce8b0817f448d6dbf3f5843089dd24b5b3731547` |
| Canonical 256-bit BLAKE3 (`git-bolt` 6) | `8h4qmvqsyvyhkkh032q7221ask249ptb7gq19m4chgrpa266g7wh` |
| Parity Verified (`bolt-bridge verify`) | **PASS** (10.50 s) |

## Native SHA-256 Git Bundle

- File: `curl-sha256.bundle` (108.6 MiB)
- SHA-256: `6a15527fd58a2fadd9cca21102671e878d5275ab50df9a8b624d0c494c402386`
- Clone natively as SHA-256: `git clone --branch master curl-sha256.bundle repo && cd repo && git rev-parse --show-object-format`
