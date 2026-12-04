# terra-public-captures

Companion public-capture repository to [`terra-public-record`](https://github.com/coachbruce/terra-public-record), preserving public website documentation snapshots, viewport-rendered SPA captures, historical Commonwealth governance Markdown backups, and public Discourse JSON records (`forum.phoenix.money`, `forum.cosmos.network`, `forum.osmosis.zone`).

## Contents

- **[`captures/websites-2026-12-02/`](./captures/websites-2026-12-02/)** (`81` files) — Public HTML, CSS, and documentation pages captured `2026-12-02` across `docs.erisprotocol.com`, `www.erisprotocol.com`, `phoenix.money`, `dao.phoenix.money`, `creda.finance`, `docs.creda.finance`, `votion.money`, and `superbolt.wtf`. *(Compiled SPA JavaScript bundles are archived directly at `web.archive.org` and hash-indexed in `terra-public-record`.)*
- **[`captures/rendered-spas-2026-12-02/`](./captures/rendered-spas-2026-12-02/)** (`22` files) — Client-rendered DOM snapshots (`.rendered.html`) and `1440×2400` viewport screenshots (`.rendered.png`) captured `2026-12-02`.
- **[`captures/commonwealth-agora-2022-2025/`](./captures/commonwealth-agora-2022-2025/)** (`42` files) — Verbatim Markdown copies of historical Terra Agora & Commonwealth governance threads (`2022–2025`), byte-identical to `common_backup/` in upstream `phoenix-directive/docs` (`ee361d66c5f9`).
- **[`captures/forum-phoenix-money/`](./captures/forum-phoenix-money/)** (`183` files) — `56` public topic JSON exports (`topic_001.json` through `topic_104.json` for all publicly accessible topic IDs, including full multi-page post streams for `topic_016` [`22` posts], `topic_047` [`92` posts], and `topic_072` [`40` posts]), `4` forum index JSONs (`categories.json`, `latest.json`, `posts.json`, `site.json`), and **`revisions/`** (`123` raw public `/posts/<id>/revisions/<v>.json` responses).
- **[`captures/cross-chain-forums/`](./captures/cross-chain-forums/)** (`3` files) — Assembled public post exports from `forum.cosmos.network` and `forum.osmosis.zone` covering ERIS Protocol, Superbolt, Votion, and `0xphilipp_eris` / `0xPhilipp` governance/grant threads.
- **[`proofs/`](./proofs/)** — `SHA256SUMS.txt` covering all `335` payload files in this repository (excluding `proofs/` itself), signed by **DigiCert**, **Sectigo**, and **Apple** RFC 3161 Time Stamping Authorities (`.tsr`) plus an **OpenTimestamps** calendar receipt (`SHA256SUMS.txt.ots`, `PendingAttestation` until upgraded via `ots upgrade` after Bitcoin block confirmation). Identical `CAPTURES_SHA256SUMS.*` proofs are mirrored inside [`terra-public-record`](https://github.com/coachbruce/terra-public-record).

## Verify Integrity Locally

```bash
# 1. Verify all 335 payload files match proofs/SHA256SUMS.txt
shasum -a 256 -c proofs/SHA256SUMS.txt

# 2. Inspect & verify RFC 3161 Time Stamping Authority tokens (OpenSSL 3.x)
openssl ts -reply -in proofs/SHA256SUMS.digicert.tsr -text
openssl ts -verify -data proofs/SHA256SUMS.txt -in proofs/SHA256SUMS.digicert.tsr -CAfile /etc/ssl/cert.pem
```

## Non-Affiliation & Provenance Notice
Independent public-record preservation repository; not affiliated with, endorsed by, or operated on behalf of Terraform Labs, Phoenix Foundation, Phoenix Directive, ERIS Protocol, Backbone Labs, Creda, Votion, Astroport, or DAO DAO. Archived public forum posts and documentation pages remain subject to their respective upstream terms/licenses and are preserved for factual archival verification and governance review. If any public record raises a legitimate copyright or privacy concern, open an Issue on `terra-public-record`.
