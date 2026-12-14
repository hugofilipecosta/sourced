# Sourced — Weekly Image Source Research Log

Automated weekly pass looking for new image/visual-content APIs to extend
`PROVIDERS` in `index.html`. Criteria applied every run: (1) genuinely
design/art-forward content, (2) a real JSON/REST API, (3) permissive licensing,
(4) keyless+CORS *or* a free key (acceptable now that a serverless proxy
pattern exists), (5) not redundant with what's already integrated, with real
weight given to whether it widens the daily `FEATURED_SEEDS` rotation rather
than duplicating existing visual territory.

**Environment note for this run:** this agent's sandbox could not reach
external API hosts directly (outbound network is allowlisted; `curl`/`WebFetch`
to e.g. `api.smk.dk`, `api.artic.edu`, `collection.cooperhewitt.org` all failed
to resolve). All evaluation below is based on official documentation and
corroborating secondary sources found via search, not a live request from this
session. Anything proposed for merge should get one real browser-side CORS
check before shipping — flagged explicitly where it applies.

---

## 2026-12-14

Currently integrated (9 defined in `PROVIDERS`, 8 in the default `PROV_ORDER`
feed, 1 off by default): Are.na (`ch`), Tumblr (`tb`), Art Institute of Chicago
(`ai`), V&A (`va`), Met (`me`), Unsplash (`un`, needs key), Pexels (`px`, needs
key), Pixabay (`pb`, needs key), Wikimedia (`wk`, off by default — too noisy).

### Proposed this run: SMK / Statens Museum for Kunst (National Gallery of Denmark) — PASS

- **API base:** `https://api.smk.dk/api/v1` (search: `/art/search/?keys={q}&filters=[public_domain:true],[has_image:true]`, Swagger docs at `/docs`).
- **License:** SMK waives its own rights on photographic reproductions of
  public-domain works — labeled CC0 historically, Public Domain Mark since a
  2024 relabel following EU copyright-law changes. Filterable via
  `filters=[public_domain:true]`.
- **Access:** Documented as keyless (no `api_key` param in official example
  requests; multiple independent write-ups describe it as one of the more
  open, no-registration museum APIs). **Could not live-verify CORS headers
  from this sandbox** — the host is outside this session's network allowlist.
  This is the one open item before merging; see note in `index.html` next to
  `P_SMK`.
- **Content:** Danish/Nordic art & design history — prints, drawings, Danish
  Golden Age painting through postwar Nordic modernism (CoBrA-adjacent artists,
  Scandinavian graphic/print design). Grouped by maker, same shape as AIC/V&A.
- **Why not redundant:** AIC and Met are both encyclopedic, US-based
  collections with broadly similar coverage of "Western art history." SMK adds
  a genuinely different geography and sensibility — Nordic/Scandinavian visual
  culture, which is a distinct aesthetic territory (muted palettes, Nordic
  modernism, Scandinavian design lineage) that none of the other 5
  always-on sources currently cover. That's a real point in its favor for the
  daily `FEATURED_SEEDS` rotation: it's new visual ground, not a duplicate
  flavor of what AIC/Met already bring.
- **Caveat:** SMK is a national *art* museum (paintings/prints/drawings), not
  a design museum like V&A — so it's closer in profile to AIC/Met than to V&A.
  Proposed anyway because the geographic/stylistic diversity argument holds up
  and the content is still clearly curated/design-and-art-forward, never stock
  photography.
- **Verdict:** Adapter drafted (`P_SMK`, key `sk`) following the exact
  AIC/V&A/Met pattern (`list`/`getColl`/`getCurator`, `groupByCreator`,
  `museumCollFromGroup`). Added to `PROVIDERS`, `PROV_ORDER` (after `me`), and
  `PROV_WEIGHT` (weight 2, same tier as the other museum sources). `sources.md`
  and `CLAUDE.md` updated. **Needs a human to confirm the live JSON field
  names and CORS headers with one real request before this ships** — the
  schema above is reconstructed from documentation/secondary sources, not a
  live response this agent could inspect.

### Considered and rejected this run

- **Cooper Hewitt, Smithsonian Design Museum** — `https://api.collection.cooperhewitt.org/rest/`.
  Literally a design museum (product/industrial/textile/wallpaper design) —
  would be a strong content fit. Rejected *this round* on access-model
  ambiguity: official pages conflict on whether a free self-serve
  `access_token` is required for every call or truly optional, and CORS
  support is undocumented. Worth revisiting once someone can live-test it;
  not "clearly and convincingly" passing criterion 4 today.
- **Rijksmuseum** — documentation is actively in flux: the legacy
  `www.rijksmuseum.nl/api` (keyed) is being superseded by a new
  `data.rijksmuseum.nl` Linked-Open-Data/OAI-PMH API, with docs explicitly
  calling the old endpoints deprecated and giving inconsistent keyless/keyed
  guidance across pages dated at different times. Too unstable a target to
  commit an adapter to right now. Revisit once the migration settles — strong
  design-forward content (posters, prints, decorative arts) if it does.
- **Europeana** — aggregator across hundreds of European cultural institutions,
  metadata is CC0, and Europeana's own docs explicitly state CORS is supported
  on all its APIs (a genuine plus). Needs a free API key. Rejected for *this*
  round because per-item media licensing varies by contributing institution
  (Europeana only guarantees the metadata is CC0, not every image), which adds
  real integration complexity (would need per-item license filtering, not just
  a `public_domain=true` flag). Good candidate to pair with the planned
  backend proxy (item 1 in CLAUDE.md's known issues) — flagging for a future
  run once that exists, since it would add real daily-rotation variety
  (hundreds of European design/poster archives not otherwise reachable).
- **Harvard Art Museums API** — needs a free key, CORS undocumented, and its
  collection profile (old masters, encyclopedic Western art) is redundant with
  AIC/Met/SMK already in or proposed for the mix. Reject.
- **Getty Open Content** — keyless, JSON, CC0-licensed (~88k images). Rejected:
  collection profile (paintings, antiquities, decorative arts, historic
  photography) overlaps heavily with AIC/Met, and the API is Linked-Open-Data
  (JSON-LD) shaped rather than the simple REST+JSON shape every other adapter
  in `PROVIDERS` uses — meaningfully more integration work for a source that
  doesn't clearly widen variety. Not worth it over SMK this round.
- **NYPL Digital Collections** — has a genuinely strong vintage poster/ephemera
  seam (WPA posters, travel posters) that would fit the design-forward bar
  well, but the collection as a whole is huge and dominated by maps,
  manuscripts and general archival material. Would need AIC-style department/
  collection filtering to avoid noise, and CORS/key requirements weren't
  confidently confirmed this run. Flag as a candidate worth a focused look
  (with filtering) in a future run rather than a blanket integration.
- **DPLA (Digital Public Library of America)** — aggregator overlapping NYPL,
  Smithsonian and HathiTrust; broad and noisy, not design-specific. Reject.
- **Rawpixel** — attractive vintage/public-domain design material, but it has
  no documented public API; the only known endpoint
  (`api.rawpixel.com/api/v1/search`) is an undocumented internal route used by
  Openverse's scraper, and licensing is mixed within the same result sets
  (some CC0, some "View license" restricted). Fails criteria 2 and 3. Reject.
- **Behance (Adobe) API** — design-forward content would be an excellent fit,
  but the public API has stopped accepting new app registrations (confirmed
  across multiple independent 2024-era reports, no sign of reopening). No
  viable access path for a new integration. Reject.

### Next run should look at

- Revisiting Cooper Hewitt and Rijksmuseum once their access models are less
  ambiguous (both would be strong content fits if confirmed).
- A focused, filtered look at NYPL's poster/ephemera holdings specifically
  (not the whole digital collection).
- Europeana once the backend proxy exists, specifically for its ability to
  surface non-Anglo-American design archives for daily rotation variety.
