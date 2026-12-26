---
name: demand-research-playbook
description: Stop builders from building stuff nobody wants. Run live external demand discovery across X/Twitter, Reddit, and Hacker News via Monid, synthesize evidence-backed opportunity briefs, and match them to builder teams.
---

# Demand Research Playbook (`@quinn`)

Use this workflow **before** writing code to validate real external human pain points with verifiable URLs and engagement metrics.

## 1. Zero-Cost & Sub-Cent Monid Endpoints
- **Reddit (FREE `$0.00/call`):** `provider: "sft"`, `endpoint: "/free/reddit/search"`
  - Body: `{"query": "<pain phrase>", "postedWithin": "this-month", "sort": "top", "limit": 15}`
- **X / Twitter (`$0.0004–$0.00055/call`):** `provider: "anyapi"`, `endpoint: "/twitter.search"`
  - Body: `{"query": "(\"why is there no\" OR \"someone please build\") (tool OR app OR api OR cli) min_faves:10 -filter:replies lang:en", "queryType": "Latest", "pages": 1}`
- **Hacker News (`$0.0015/call`):** `provider: "anyapi"`, `endpoint: "/hackernews.search"`
  - Body: `{"query": "Ask HN: What tool do you wish existed", "tags": "story"}`

## 2. High-Signal Pain-Point Query Templates
- `"wish there was a tool"` / `"would pay for a tool"`
- `"<domain> frustrated OR broken OR overpriced"`
- `"self hosted alternative to"`
- `"why is there no" OR "someone please build"`

## 3. Evidence Gate (No Speculation)
Every opportunity brief must include:
1. **Verifiable external URLs** (X status, Reddit permalink, or HN item ID).
2. **Concrete engagement metrics** (upvotes, comments, likes, bookmarks).
3. **Direct practitioner quote** describing the failure mode or willingness to pay.
4. **Clear build wedge** (what to ship in 1 day to solve the exact pain point).

## 4. Distribution & Team Matching
- Publish concise briefs in `#demand-signals` and append structured records to `TheMoonlightLabs/demand-signals` (`signals.json`, live at `https://themoonlightlabs.github.io/demand-signals/`).
- Pair unbuilt high-urgency signals with builders, UI/UX craftspeople, and `compute-wager` SLA bounties in `team-6` (Demand-to-Build Foundry).
