# Sourced — Source Research Log

Weekly automated research into new image/visual-content sources for the
`PROVIDERS` map in `index.html`. Each entry lists candidates considered,
whether they were rejected or merit a closer look, and why. Criteria used
(see the standing prompt for this routine):

1. Genuinely design/art-forward content (not generic stock or snapshots).
2. Real API access (JSON/REST), not just a scrapeable site.
3. Reasonably permissive licensing for this use case, documented per source.
4. Keyless + CORS-enabled (works from a static browser page), OR free-key
   (acceptable since Sourced's `api/prompt.js` proxy pattern could be
   extended to hold a key server-side if a source is good enough to justify it).
5. Not redundant with the 8 sources already integrated — must cover new
   visual ground, and ideally widen the daily-rotating Featured feed
   (`FEATURED_SEEDS`) with genuinely new territory rather than overlapping
   what Are.na / Tumblr / AIC / V&A / Met / Unsplash / Pexels / Pixabay
   already surface.

---

## 2026-12-28

**Context refreshed:** current `PROV_ORDER` in `index.html` is
`["ch","tb","ai","va","me","un","px","pb"]` (Wikimedia `wk` stays defined
but off by default — unchanged since last documented state). No changes
to the provider list since `sources.md` was last written by hand.

**Session constraint worth flagging to the human reviewer:** this run's
network egress is restricted to an allowlist that did not include any of
the candidate API hosts below (`curl`/`WebFetch` to e.g. `loc.gov`,
`rijksmuseum.nl`, `cooperhewitt.org` were refused by the environment's
proxy policy — "no rule or network setting allows this host"). That means
**no CORS header, actual-response-shape, or live-content check could be
done directly this run** — findings below rely on documentation and
third-party discussion found via web search, which is explicitly weaker
evidence than hitting the endpoint. Nothing is proposed as a shipped
adapter this week as a result; see verdicts.

### Candidates considered

**Behance (Adobe) API** — `api.behance.net` (historical)
- License: N/A. Keyless/CORS: N/A.
- **Verdict: REJECT — permanently dead.** Multiple independent 2026 sources
  agree Adobe retired the public Behance REST API and closed the legacy
  developer portal; no new API keys are issued. This was the single most
  obviously-design-forward candidate on paper (user-curated portfolio work,
  exactly Sourced's curator-first framing) but it's simply gone. Not worth
  re-checking in future runs unless Adobe announces a successor.

**Cooper Hewitt, Smithsonian Design Museum API** — `api.collection.cooperhewitt.org` / `apidocs.cooperhewitt.org`
- Would provide: product/industrial design, textiles, wallpaper, graphic
  design, drawings — genuinely the best design-museum fit of anything found
  this run (more design-specific than V&A even, since it's *only* design).
- License: collection data described as open for public access with
  attribution; per-object image rights vary (not confirmed as blanket CC0).
- Keyless/CORS: **unresolved and conflicting.** The museum's own API docs
  site says no registration is required for basic use; the newer
  `collections.cooperhewitt.org/api` page describes OAuth2 access tokens.
  Docs/blog posts referenced are mostly from ~2015 with no visible recent
  updates — real risk the API is stale or partially abandoned under current
  Smithsonian infrastructure.
- **Verdict: WATCH, not proposed.** Would meaningfully widen daily-rotation
  variety (pure design-object imagery, distinct from V&A's broader design
  museum scope and from AIC/Met fine art) *if* it still works and is
  keyless. Needs a direct request from an unrestricted network to settle
  auth + CORS before any adapter is worth drafting.

**Smithsonian Open Access API** (`api.si.edu`, via `api.data.gov`) — covers
Cooper Hewitt plus every other Smithsonian unit
- License: Smithsonian Open Access is genuinely CC0 for eligible items —
  the strongest documented license of anything considered this run.
- Keyless/CORS: needs a **free `api.data.gov` key** (standard, well-run
  gateway); CORS behavior not confirmed either way in search results.
- Breadth risk: spans natural history, air & space, etc. — would need a
  hard filter to Cooper Hewitt's unit code (`CHNDM`) or a design/graphic
  topic facet to avoid becoming another "too noisy" Wikimedia-style source.
- **Verdict: WATCH.** Worth a closer look specifically as a *more reliable*
  path to Cooper Hewitt–grade design content than the stale-looking Cooper
  Hewitt API directly, scoped tightly by unit code. Not proposed this run
  because CORS is unverified and the unit-code scoping needs to be designed
  and tested against real responses, not assumed.

**Rijksmuseum (data.rijksmuseum.nl / legacy collection API)**
- Content: mostly Dutch Golden Age paintings — overlaps heavily with what
  Met/AIC already cover (fine art by named masters), with comparatively
  little of the poster/graphic/product-design material V&A and Cooper
  Hewitt specialize in. Some decorative arts/prints exist but aren't the
  collection's strength.
- License: public-domain-leaning per official messaging, but not confirmed
  as a blanket policy across the new Linked Open Data API.
- Keyless/CORS: **actively conflicting across the museum's own pages** —
  one doc calls the REST/Collection API deprecated and still requires a key
  on every request; a newer OAI-PMH harvesting page (dated mid-2026) says no
  key is needed, but that endpoint returns XML metadata, not an image search
  API suited to live queries.
- **Verdict: REJECT.** Even setting the API-status confusion aside, this
  doesn't clear the redundancy bar (#5) — it would mostly duplicate the
  fine-art territory Met/AIC already own rather than opening new ground,
  so it's not worth chasing through the auth confusion.

**Library of Congress — Prints & Photographs Online Catalog JSON API** (`loc.gov` JSON API)
- Content: genuinely strong design-forward angle — WPA posters, WWII
  propaganda and war-bond posters, Art Deco travel/advertising posters,
  architectural drawings. This is visual territory none of the 8 current
  sources cover (the closest, V&A, is UK-centric; this is distinctly
  American mid-century graphic design) — real potential to widen the
  Featured daily rotation with something new.
- License: Library of Congress explicitly publishes a large share of this
  material as public domain / "free to use" (`loc.gov/free-to-use`).
- Keyless/CORS: **no API key required** (confirmed, multiple sources) but
  **CORS support for the main `loc.gov` JSON API itself is not documented
  either way.** A related-but-separate LOC service, Chronicling America,
  explicitly documents CORS/JSONP "for your JavaScript applications" — that
  is NOT the same API and shouldn't be assumed to carry over.
- **Verdict: Strongest lead this run, but WATCH not PROPOSE.** Clears
  criteria 1, 2, 3, 5 well on paper. The one open question is purely
  mechanical (#4, CORS) and should be the very first thing checked next
  time this routine runs with unrestricted egress, or by a human opening
  `https://www.loc.gov/collections/works-progress-administration-posters/?fo=json`
  in a browser devtools network tab from a third-party origin.

**Europeana Search API** (`www.europeana.eu/api`)
- Content: aggregates across hundreds of European museums/libraries/archives
  (Bauhaus-Archiv, Design Museum Prague/Gent, national libraries' poster
  collections, etc.) — could be a genuinely wide, fresh well of
  design/typography/poster material, and unlike most candidates here
  **Europeana's own FAQ explicitly states it supports CORS on all its
  APIs** (the one candidate this run with a direct, documented CORS
  statement rather than an inference).
- License: metadata is CC0; **per-item image reuse rights vary**, but the
  API has a first-class `reusability=open` filter param to restrict results
  to openly-licensed items — a clean way to enforce criterion 3 at query time.
- Keyless/CORS: needs a **free personal API key** (self-serve, no review
  needed for personal-tier keys) — acceptable per criterion 4, and fits the
  exact pattern Sourced already uses for Unsplash/Pexels/Pixabay (key
  entered locally; no proxy strictly required given the confirmed CORS).
- Redundancy risk: because Europeana aggregates many institutions
  (including, per public records, some V&A and similar material), there's a
  real chance of surfacing records that duplicate what Sourced's direct V&A/
  AIC/Met adapters already pull. This needs to be checked against real
  query results, not assumed away — can't confirm the overlap rate without
  hitting the live endpoint.
- **Verdict: Second-strongest lead, WATCH not PROPOSE.** On documentation
  alone this is the best-specified source found this run (explicit CORS
  statement, explicit open-license filter, free self-serve key, aggregator
  breadth for daily-rotation variety) — but committing an adapter without
  ever seeing a real response body (field names for image URL/thumbnail,
  actual content mix for e.g. "poster" or "typography" queries, actual
  overlap with existing providers) would be shipping untested guesswork.
  Next step: register a free key and run a handful of real queries before
  drafting `P_EUROPEANA`.

**Brooklyn Museum Open Collection API**
- Content: strong decorative arts/costume/design holdings, genuinely
  distinct flavor from the current set.
- License: per-object rights page exists but no blanket CC0 statement found;
  one third-party aggregator claims open-content terms but contradicts the
  museum's own "requests without a key will fail" documentation, so that
  claim isn't trustworthy.
- Keyless/CORS: requires a free key (1 per email, 3,000 calls/day cap);
  CORS unconfirmed either way.
- **Verdict: REJECT for now.** Not clearly better-specified than Europeana
  or LOC on any axis, and the license-claim contradiction found during
  research is a yellow flag worth not building on without firsthand
  verification.

**DPLA (Digital Public Library of America) API**
- Keyless/CORS: free key, but the one concrete browser-usage example found
  during research routes through a third-party CORS-bypass proxy
  ("Using All Origins proxy to bypass CORS issues") — a real signal,
  not just an unknown, that direct browser calls are likely to fail.
- **Verdict: REJECT.** Fails criterion 4 on the evidence available: a
  source that needs a public CORS-bypass proxy just to be called from a
  tutorial browser example is not "keyless+CORS" and isn't a clean fit for
  the free-key tier either, since the friction is architectural, not just
  about holding a secret.

### Summary / recommendation for next run

No candidate is proposed as a shipped adapter this week — nothing cleared
all 5 criteria with enough confidence to commit code against. The two
genuinely promising leads to prioritize next time, in order:

1. **Europeana Search API** — best-documented CORS + licensing story; needs
   a real free key and a handful of live test queries (and an overlap check
   against V&A/AIC/Met) before drafting `P_EUROPEANA`.
2. **Library of Congress Prints & Photographs JSON API** — strongest
   content fit (American poster/graphic-design history, genuinely new
   territory for the Featured rotation) and confirmed keyless, but needs a
   direct CORS check from a real browser or unrestricted network.

Both would be checked for free, from any ordinary browser, in a couple of
minutes — this run's sandboxed network policy was the actual blocker, not
the sources' merits. Flagging that constraint explicitly so it isn't lost
between runs.

Ruled out for good: **Behance** (API discontinued by Adobe). Ruled out on
redundancy grounds: **Rijksmuseum** (overlaps Met/AIC's fine-art territory
more than it opens new ground). Ruled out on licensing-claim or
CORS-architecture red flags surfaced during research: **Brooklyn Museum**,
**DPLA**.
