<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/colorado-startups-512.png" alt="Colorado Startups crest" width="96">

# Mentor Leaderboard Wiki (`Colorado-Startups/mentor-leaderboard`)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFF9E6","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  HUB["Colorado-Startups/mentor-leaderboard<br/>14 Mentors · 12 Verified Addresses"] -->|GitHub Pages JSON| PULL["Colorado-Startups/website<br/>scripts/sources/pull.mjs"]
  PULL --> MAIN["coloradostartups.org/mentors/<br/>+ /mcp/mentorus/server-card"]
  PULL --> REG["6 Regional Workers<br/>10 Surfaces Each"]
```

## KPIs & Dual-Pillar Metrics (`2026-12-15`)

| Metric | Value | Notes |
|---|---|---|
| Ranked Programs | `14` mentors (`12` verified street addresses) | Shipped in [PR #1](https://github.com/Colorado-Startups/mentor-leaderboard/pull/1), [PR #5](https://github.com/Colorado-Startups/mentor-leaderboard/pull/5), and [PR #6](https://github.com/Colorado-Startups/mentor-leaderboard/pull/6) (Unreasonable Group + SCORE Denver + `sba.gov` host validation) |
| `# Metric` | **Time Mentored** (past-year hours) | Measured founder mentoring hours via rolling `/mentors/nominate/` |
| `Karma Metric` | **World Impact Karma** (`7` criteria, `5` tiers) | Live `/mentors/rate/` + `/api/mentor-ratings` (`N >= 5`, `m = 10`) |
| Live Feeds & MCP | [`/mentors/`](https://coloradostartups.org/mentors/) · [`mentor-leaderboard.json`](https://coloradostartups.org/data/mentor-leaderboard.json) · [`mentorus/server-card`](https://coloradostartups.org/mcp/mentorus/server-card) | Synced across `coloradostartups.org` + all 6 regional Workers (`70/70` live) |
| GitHub Tracking | [Project #44 (Mentor Leaderboard)](https://github.com/orgs/Colorado-Startups/projects/44) | `0` open issues (`website#310` closed, Track 12B `PR #6` Done) |
| Hero Agents (Decision 147) | Mentorus is a Hero Agent run by Colorado Startups. It is read-only, powered by AI, can make mistakes, and answers only from Colorado mentor program data. | [`brand@v5.10.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.10.0), [`PR #18`](https://github.com/Colorado-Startups/mentor-leaderboard/pull/18) |
| `#rate-karma` Anchor | `karma-mentors` (`karma_mentors` in D1) | [coloradostartups.org/mentors/rate/#rate-karma](https://coloradostartups.org/mentors/rate/#rate-karma); sign in with a verified Colorado Startups account to submit or update one active rating per mentor ([PR #20](https://github.com/Colorado-Startups/mentor-leaderboard/pull/20)) |

## Regional Distribution (`2026-12-14`)

| Region | Mentor Count | Live Surface |
|---|---|---|
| Photon Mountain | `7` | [`photonmountain.co/mentors/`](https://photonmountain.co/mentors/) |
| Space Peak | `3` | [`spacepeak.co/mentors/`](https://spacepeak.co/mentors/) |
| Fusion Canyon | `2` | [`fusioncanyon.co/mentors/`](https://fusioncanyon.co/mentors/) |
| Genome Basin | `1` | [`genomebasin.co/mentors/`](https://genomebasin.co/mentors/) |
| Therma Mesa | `1` | [`thermamesa.co/mentors/`](https://thermamesa.co/mentors/) |
| Aero Plateau | `0` (statewide fallback) | [`aeroplateau.co/mentors/`](https://aeroplateau.co/mentors/) |
