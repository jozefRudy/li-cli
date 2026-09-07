# li-cli TODO

LinkedIn CLI (Rust, open-source). Reads-only v0. Auth via CDP attach to logged-in Brave (:9222). JSON output everywhere.

## Findings (2026-08): API surface

- Web frontend migrated off Voyager to `flagship-web/rsc-action` (SDUI server components, protobuf-encoded state payloads) — **do not target**, too fragile
- Voyager alive but per-endpoint: `/voyager/api/me` 200, `/voyager/api/feed/updatesV2` 400 (exists, needs params), `/voyager/api/identity/profiles/me` 410 Gone. Every planned endpoint must be probed first
- Hashtag pages gone: `/feed/hashtag/<tag>/` redirects to search; follower counts not exposed anywhere in web UI
- Search/hashtag data: only via rendered HTML of `search/results/all/?keywords=...&sortBy="date_posted"` (7.7MB SSR page, timestamps + engagement parseable)

Strategy: Voyager-first where alive, HTML scraping fallback, per-endpoint health probe.

## v0 — reads

- Repo scaffold: cargo bin, clap, anyhow, serde, tokio, chromiumoxide
- Copy/adapt browser.rs from job_search (CDP connect, tab mgmt, JS eval w/ csrf from JSESSIONID)
- `li doctor` — probe every endpoint used below (Voyager + HTML routes), report alive/degraded/dead. Run first, gate other commands on results
- `li posts` — list own posts: `identity/profileUpdatesV2` paginated → batch `socialActivityCounts` → table: date, text snippet, views, reactions, comments, shares
- `li stats <urn>` — single post: `feed/updates/<urn>` → `socialActivityCounts` + reactionTypeCounts breakdown
- `li reactors <urn>` — resolve reaction elements → profiles (name, headline, profile url)
- `li digest` — pull feed posts (N, paginated) → JSON lines to stdout
- `li digest --interests interests.md` — score posts vs interests file via local LLM call (pi agent or configurable cmd), output ranked/filtered JSON
- `li viewers` — who viewed profile (free tier: last 5, accumulate in local sqlite)
- `li tag <tags...>` — hashtag research: fetch `search/results/all/?keywords=%23<tag>&sortBy="date_posted"` HTML per tag, parse relative timestamps (17h/2d/3w) from top N → stats: latest post age, posts last 7d/30d, posts/day. Table + `--json`. NOTE: no follower counts available (verified 2026-08), activity is the only signal
- Local sqlite cache: dedupe posts/reactors/viewers over time, engagement deltas between runs
- `--json` flag on all commands (default table for humans)
- README: install, usage, disclaimer (unofficial API, personal use)

## Maybe

- `--cookies` mode: li_at + JSESSIONID from config, reqwest direct, headless (no browser, verify how often cookies change). Also makes HTML scraping of search pages possible without CDP
- `li post <text>` / `li comment <urn> <text>` — write endpoints (capture payload via browser_capture_network first)
- `li tag --watch` — snapshot tag stats into sqlite, show trend deltas between runs
- `li tag suggest "post text"` — LLM call (same hook as digest interests) recommending tags from watched set
- `li digest --tag <tag>` — reuse feed pipeline per hashtag
- Extension version if demand validated
