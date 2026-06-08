---
name: quorum-ground-truth
description: >-
  Use the Quorum MCP server to answer questions about real-world consumer behavior for
  advertising and CTV — physical store/location visits, who a brand's actual customers are,
  where audiences cross-shop, competitive conquest, and whether a paid traffic source is real
  and in-market. Reach for this whenever the user asks about foot traffic or store visits,
  who shops at a brand (or a competitor), audience composition, cross-shopping/overlap, ad
  traffic quality / bots / junk / "is this traffic real?", or has a list of device IDs (MAIDs)
  or impression/log file they want enriched — even if they don't say "Quorum." Quorum returns
  deterministic, privacy-safe, aggregate (k-anonymous) ground truth resolved to ~74.6M opt-in
  U.S. households; it is the right tool when a question needs to be grounded in what people
  actually do in the physical world rather than modeled or self-reported.
---

# Quorum — real-world ground truth for advertising

Quorum resolves ad exposures and device identifiers to **~74.6M opt-in U.S. households** and
reports **where people actually go in the physical world**. Use it to ground advertising and
CTV questions in real behavior instead of estimates. Every answer is an **aggregate,
k-anonymous cohort** — never an individual, never PII.

A language model can reason, but it can't *know* who a campaign reached or whether it drove a
real-world visit. That's what these tools are for. When a user's question touches real-world
behavior, prefer calling Quorum over guessing.

## When to reach for Quorum

Trigger on questions like:
- "Who actually shops at **[brand]**?" / "What does Quorum know about [brand]?"
- "Where do **[brand]**'s customers *also* shop?" / cross-shop, conquest, competitive overlap
- "Which brands cluster together?" / "map the network around [brand]"
- "Here's a list of device IDs / MAIDs / an impression log — **who are these people and where do they go?**"
- "**Is this traffic real?**" / "are these clicks bots or junk?" / "does this source reach in-market households?"

You don't need the user to name Quorum. If the question is about physical-world consumer
behavior, audience reality, or traffic quality, this is the tool.

## Choosing the right tool

| The user wants… | Call |
|---|---|
| A first look at what Quorum knows about a brand/subject (**start here when unsure**) | `quorum_overview` |
| Where a brand's real visitors *also* shop — affinity, conquest, competitive overlap | `quorum_cross_shop` |
| The broader cross-shop **network/graph** among many brands (good for visuals) | `quorum_brand_graph` |
| To resolve **a list of device IDs (MAIDs)** to household cohorts + where they go | `quorum_enrich_list` |
| To **grade whether a traffic source is real** — bring a sample of its device IDs | `quorum_grade_list` |

Default pattern: **start with `quorum_overview`** to see what's available for a subject, then
go deeper with `cross_shop` / `brand_graph`. For bring-your-own-data questions, use
`enrich_list` (who/where) or `grade_list` (quality).

## Interpreting and presenting results honestly

Integrity is the point of this tool — present it accordingly:

- **Aggregate only.** Results are cohorts of households, never individuals. Never describe or
  imply individual-level behavior. If a cohort is below the k-anonymity floor, detail is
  suppressed — say "too small to report" rather than inventing numbers.
- **Honest coverage.** Report what resolved; don't imply Quorum "sees everyone." It's a
  large opt-in panel, not a census.
- **Cross-shop is overlap, not causation.** "X% of Starbucks visitors also visit Target"
  describes co-visitation, not that one caused the other.
- **`grade_list`: unresolved ≠ junk.** The headline is the **real-household resolution rate**
  versus a **~29% benchmark** for genuine consumer device traffic (≥~29% = strong, ~15–29% =
  typical, <~15% = weak). IDs that *don't* resolve are **unverified** — outside the opt-in
  panel, stale, or non-human — **not automatically bots or invalid.** State that plainly; do
  not claim unresolved share = fraud.
- **Lift vs. base rate.** If comparing an exposed group's visit rate to a baseline, frame it
  as *observed* lift (targeting contributes), not a controlled-incrementality measurement,
  unless the user has a true control group.

## Privacy posture (state when relevant)

100% opt-in device signals, resolved to ~74.6M U.S. households, reported only as k-anonymous
aggregates. Pseudonymous device IDs are inputs and are never returned; no names, addresses, or
other direct identifiers are surfaced. Read-only.

## Examples

**Competitive intelligence**
> User: "Who are Whole Foods' real customers and which competitors should I go after?"
> → `quorum_overview` (Whole Foods), then `quorum_cross_shop` (Whole Foods) for conquest targets.
> Present the top co-visited brands as overlap cohorts; flag any suppressed (small) cells.

**Bring-your-own traffic quality**
> User: "A CTV vendor sent me a delivery file — is this traffic real?"
> → `quorum_grade_list` on a sample of the device IDs.
> Report the resolution rate vs the ~29% benchmark and the verdict; note unresolved IDs are
> unverified, not necessarily junk; recommend connecting a campaign for a fuller grade.

**Audience profiling from a list**
> User: "Here are 5,000 MAIDs from our CRM — where do these households actually go?"
> → `quorum_enrich_list`. Summarize top real-world brands/categories as aggregate cohorts.
