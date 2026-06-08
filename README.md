# Quorum Agent Skills

Skills that guide Claude in using the **Quorum** MCP server
(`https://mcp.quorum.live/mcp`) — deterministic, privacy-safe, real-world ground truth for
advertising and CTV, resolved to ~74.6M opt-in U.S. households (aggregate, k-anonymous; never PII).

## Skills in this repository

| Skill | Description |
|---|---|
| **quorum-ground-truth** (`quorum-ground-truth/SKILL.md`) | Teaches Claude when and how to use Quorum's public tools — `quorum_overview`, `quorum_cross_shop`, `quorum_brand_graph`, `quorum_enrich_list`, `quorum_grade_list` — for real-world questions (store visits, who a brand's customers are, cross-shop/conquest, audience profiling from a device-ID list, and "is this traffic real?"). Covers tool routing and honest-coverage / k-anonymity framing (e.g., unresolved IDs are *unverified*, not junk). |

## Pairs with

The **Quorum** MCP connector — add `https://mcp.quorum.live/mcp` in Claude (no auth required
for the public tools). The skill guides Claude on which verb to reach for and how to present
results honestly.

## Notes

- Skills are independent of the connector and require no credentials.
- All Quorum outputs are aggregate, k-anonymous cohorts — the skill reinforces presenting them
  that way (no individual-level claims, honest coverage, no overclaiming traffic "junk").
