---
name: sales-pipeline-orchestrator
description: Chains lead research, Apollo enrichment, and a GoHighLevel CRM push (with a Zapier webhook fallback) into one end-to-end sales pipeline, then drafts outreach for each qualified lead.
---

# Sales Pipeline Orchestrator

Turns "find leads for X" into CRM-ready records with drafted outreach, by chaining four existing capabilities in sequence instead of running each one manually: research and qualify leads, optionally enrich contact data, push the result into GoHighLevel, then draft (or send) personalized outreach.

This skill does not introduce new tools. It orchestrates:
1. `lead-research-assistant` — research and score leads
2. Apollo.io via Composio's Rube MCP (see `apollo-automation`) — optional contact enrichment
3. GoHighLevel via Rube MCP (see `highlevel-automation`), or a Zapier webhook as fallback — push leads into the CRM
4. `connect` / `connect-apps` — draft or send outreach email

## When to Use This Skill

- You have a product/service and want a ready-to-work pipeline of leads sitting in GoHighLevel, not just a list
- You want verified contact details (email/phone) for your highest-priority leads before they hit the CRM
- You want personalized outreach drafted per lead, using the same research that qualified them
- You're setting up a repeatable "prospect → enrich → CRM → outreach" loop rather than doing each step by hand each time

## What This Skill Does

1. **Research & Qualify** — Runs `lead-research-assistant` against the user's product/ICP description to produce a prioritized, scored lead list (company, decision-maker, fit score, contact strategy, conversation starters).
2. **Enrich (optional)** — For leads above a priority threshold (default: score ≥ 7), enriches contact data via Apollo:
   - `APOLLO_PEOPLE_SEARCH` to locate the decision-maker at the target company if not already known
   - `APOLLO_PEOPLE_ENRICHMENT` (single) or `APOLLO_BULK_PEOPLE_ENRICHMENT` (batches of up to 10) to get verified email/phone
   - Skip this stage entirely if the user only wants company/name-level leads
3. **Push to GoHighLevel** — Two paths, tried in this order:
   - **Primary (Rube MCP)**: `RUBE_SEARCH_TOOLS` (use_case: "highlevel contact create/upsert") → `RUBE_MANAGE_CONNECTIONS` with toolkit `highlevel` to confirm an ACTIVE connection → search for an existing contact by email/phone before creating → `RUBE_MULTI_EXECUTE_TOOL` to upsert the contact (and an opportunity, if the user tracks pipeline stages in GHL)
   - **Fallback (Zapier webhook)**: if there's no active Rube↔HighLevel connection, use `mcp__Zapier__webhooks_by_zapier_post` to POST the lead's JSON payload to a pre-built "New Lead → GoHighLevel" Zap's catch-hook URL. This skill does not create that Zap — it must already exist, with a Webhook trigger connected to a GoHighLevel "Create/Update Contact" action.
4. **Draft Outreach** — Turns each lead's conversation starters and value proposition into a short, personalized email (or SMS, if that's the GHL contact's primary channel). Only actually sends it via `connect`/`connect-apps` (Gmail/Outlook) if the user asked for outreach to be sent; otherwise present it as a draft for review.
5. **Report Back** — A summary table: leads found → enriched → pushed to GHL (with the CRM contact/opportunity reference returned by the tool call) → outreach drafted/sent. Call out any lead that failed a stage and why (e.g. enrichment found no verified email, GHL push hit a duplicate).

## How to Use

### Basic Usage

```
I'm building [product description]. Run the sales pipeline: find 10 leads in
[location/industry], push the good ones into GoHighLevel, and draft outreach.
```

### With Enrichment Threshold

```
Find 20 leads for [product]. Only enrich and push to GHL leads scoring 8+.
Draft outreach for the enriched ones but don't send yet.
```

### Skip Enrichment, Skip CRM Push

```
Just research 15 leads for [product] in [industry] — no enrichment, no CRM push,
I'll review the list first.
```

## Prerequisites / Setup

- **Rube MCP** (`https://rube.app/mcp`) added as an MCP server, for stages 2 and 3's primary path. Before running the pipeline for the first time:
  1. Confirm `RUBE_SEARCH_TOOLS` responds
  2. Call `RUBE_MANAGE_CONNECTIONS` with toolkit `highlevel` (and `apollo`, if enrichment is wanted) — follow the returned auth link if not yet ACTIVE
- **Zapier MCP fallback**: if GoHighLevel isn't connected via Rube yet, a Zapier webhook Zap (Webhook trigger → GoHighLevel "Create/Update Contact" action) must already exist. This skill posts to it via `webhooks_by_zapier_post`; it does not build the Zap.
- **`connect`/`connect-apps`**: only needed if outreach should actually be sent (not just drafted) — requires a Composio API key or the `composio-toolrouter` plugin, per those skills' own setup.

## Instructions

When a user asks for the sales pipeline:

1. **Confirm scope** if not already stated: enrichment on/off (and threshold), whether outreach should be drafted-only or sent, and whether GHL push should use Rube or the Zapier fallback (default to Rube; fall back automatically if the HighLevel connection isn't ACTIVE).
2. **Run stage 1** using `lead-research-assistant`'s instructions verbatim to produce the scored lead list.
3. **Run stage 2** only for leads at/above the threshold, using the Apollo tool-call pattern above. Record which leads got verified contact info vs. which didn't.
4. **Run stage 3** for every lead that has enough data to create a CRM record (name + company at minimum; email/phone preferred). Always search for an existing contact before creating one, to avoid duplicates. Use the Zapier fallback only if the Rube HighLevel connection check fails.
5. **Run stage 4** per pushed lead, using its conversation starters from stage 1. Default to draft-only unless the user explicitly asked for outreach to be sent.
6. **Produce the stage 5 summary table** and stop — don't loop back into further stages unless asked.

## Known Pitfalls

- **Always discover HighLevel tools first**: `highlevel-automation` tool schemas are not statically documented — never hardcode a HighLevel tool slug or argument shape without calling `RUBE_SEARCH_TOOLS` first.
- **Check connection status before pushing**: an inactive `highlevel` toolkit connection in `RUBE_MANAGE_CONNECTIONS` means the primary path will fail — switch to the Zapier fallback rather than retrying.
- **Dedupe before create**: neither GoHighLevel nor Apollo dedupe automatically. Search for an existing contact (by email or phone) before creating a new one at both the Apollo and GHL stages.
- **Apollo bulk enrichment caps at 10**: `APOLLO_BULK_PEOPLE_ENRICHMENT` only accepts 10 records per call — batch larger lead lists accordingly.
- **Apollo 403s mean bad credentials, not rate limits**: don't retry an Apollo call that returns 403; it means the API key/plan needs fixing.
- **Zapier fallback is push-only, one-way**: the webhook path can create/update a GHL contact but can't read back a CRM record ID the way the Rube path can — the stage 5 summary should note "sent via Zapier, no CRM ref returned" for those leads.
- **Don't send outreach by default**: only send via `connect`/`connect-apps` when the user explicitly asks; otherwise present drafts.

## Example

**User**: "I run a consulting practice for remote team productivity. Find 10 companies in the Bay Area that recently went remote, push the strong ones into GoHighLevel, and draft outreach."

**Output**:
```
# Sales Pipeline Results

## Summary
- Leads researched: 10
- Enriched (score ≥ 7): 6
- Pushed to GoHighLevel: 6 (5 via Rube, 1 via Zapier fallback — HighLevel connection dropped mid-run)
- Outreach drafted: 6 (0 sent — draft-only per request)

---

## Lead 1: Acme Robotics
**Fit score**: 9/10 — recently posted 8 remote engineering roles
**Decision maker**: Priya Nair, VP of Engineering (verified email via Apollo)
**GoHighLevel**: Contact created (contact_id: 8f2a...), Opportunity created in "New Leads" pipeline
**Outreach draft**:
  Subject: Scaling Acme's new remote eng team
  Hi Priya, saw Acme's push into distributed hiring this quarter...

---
[Repeat for each lead]
```

## Tips for Best Results

- Set an explicit enrichment/push threshold up front to avoid enriching or CRM-polluting low-fit leads
- Ask for draft-only outreach until you've spot-checked a few CRM pushes for accuracy
- If the Rube HighLevel connection is flaky, say so explicitly and confirm the Zapier fallback Zap exists before relying on it
- Re-run enrichment-only or CRM-push-only stages on an existing lead list rather than re-researching from scratch

## Related Use Cases

- Building a CRM-ready pipeline without manual copy-paste between research, enrichment, and CRM tools
- Re-enriching a stale GoHighLevel contact list with fresh Apollo data
- Drafting a batch of personalized outreach messages from an existing lead list
- Auditing which leads failed to reach the CRM and why

## Related Skills

- [Lead Research Assistant](../lead-research-assistant/) — stage 1
- [Apollo Automation](../composio-skills/apollo-automation/) — stage 2
- [HighLevel Automation](../composio-skills/highlevel-automation/) — stage 3 primary path
- [Connect](../connect/) / [Connect Apps](../connect-apps/) — stage 4
