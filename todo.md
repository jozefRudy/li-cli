# li-cli TODO

LinkedIn CLI (Rust, open-source). Reads-only v0. Auth via CDP attach to logged-in Brave (:9222), Voyager API fetches injected as JS (job_search browser.rs pattern). JSON output everywhere.

## v0 — reads

- Repo scaffold: cargo bin, clap, anyhow, serde, tokio, chromiumoxide
- Copy/adapt browser.rs from job_search (CDP connect, tab mgmt, JS eval w/ csrf from JSESSIONID)
- `li posts` — list own posts: `identity/profileUpdatesV2` paginated → batch `socialActivityCounts` → table: date, text snippet, views, reactions, comments, shares
- `li stats <urn>` — single post: `feed/updates/<urn>` → `socialActivityCounts` + reactionTypeCounts breakdown
- `li reactors <urn>` — resolve reaction elements → profiles (name, headline, profile url)
- `li digest` — pull feed posts (N, paginated) → JSON lines to stdout
- `li digest --interests interests.md` — score posts vs interests file via local LLM call (pi agent or configurable cmd), output ranked/filtered JSON
- `li viewers` — who viewed profile (free tier: last 5, accumulate in local sqlite)
- Local sqlite cache: dedupe posts/reactors/viewers over time, engagement deltas between runs
- `--json` flag on all commands (default table for humans)
- README: install, usage, disclaimer (unofficial API, personal use)

## Maybe

- `--cookies` mode: li_at + JSESSIONID from config, reqwest direct, headless (no browser, verify how often cookies change)
- `li post <text>` / `li comment <urn> <text>` — write endpoints (capture payload via browser_capture_network first)
- Extension version if demand validated
