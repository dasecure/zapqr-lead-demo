# Lead Scoring Demo · Claude + n8n + Supabase

> Built in a day. The first working version of a workflow I want to sell.

**Live demo:** [dasecure.github.io/zapqr-lead-demo](https://dasecure.github.io/zapqr-lead-demo/)
**Dashboard:** [dasecure.github.io/zapqr-lead-demo/dashboard.html](https://dasecure.github.io/zapqr-lead-demo/dashboard.html)

## The problem

Inbound contact forms are noisy. A 200-rep enterprise lead with budget approved lands in the same inbox as a one-line "just looking." Most teams either:

1. **Treat every lead the same** → great leads wait 24-48h while the rep slogs through tire-kickers, and the hottest ones go to a faster competitor.
2. **Hand-score every lead** → costs 5-10 minutes per inbound, doesn't scale past ~20/day, and is the first thing skipped on a busy week.

The cost of getting this wrong is well-documented: leads contacted within **5 minutes** are ~9x more likely to convert than leads contacted within an hour. The bottleneck is almost never the rep — it's the triage.

## The fix

A contact form submission triggers a 4-step automation:

1. **Webhook receives** the form payload (`name, email, company, message`).
2. **Claude scores** the lead 0-100 across signal strength (clarity of need, fit, urgency, decision authority) and tiers it `hot / warm / cold`.
3. **Claude drafts a personalized reply** in the right tone for the tier — warm and specific for a hot lead, qualifying for a cold one.
4. **Supabase logs** the row. The rep sees a prioritized queue, opens the draft in Gmail with one click, edits if needed, sends.

Time from form submit to draft-in-inbox: **~5 seconds**. Cost per lead: **fractions of a cent**.

The rep still presses send — the AI doesn't email strangers on its own. But the rep spends their time on judgment and relationships, not on first-pass triage.

## What's in this repo

| File | What it is |
|---|---|
| [`index.html`](./index.html) | The demo form. Submit a lead, watch Claude score it and draft the reply in ~5s. Includes hot/warm/cold sample buttons for quick demos. |
| [`dashboard.html`](./dashboard.html) | The leads inbox. Sortable, filterable, with a drawer showing the AI rationale + drafted reply per lead. |
| [`DEMO.md`](./DEMO.md) | A 2-minute demo script for showing this to a real prospect. |
| `n8n workflow` | Lives in n8n (not in this repo). See [Architecture](#architecture) below. |
| `Supabase schema` | One `leads` table. See [Architecture](#architecture). |

## Architecture

```
   Browser            n8n Cloud                       External APIs
   ┌─────┐            ┌─────────────────────┐         ┌──────────────┐
   │     │  POST      │ Webhook             │         │ Anthropic    │
   │ HTML├───────────►│   ↓                 │  POST   │ Messages API │
   │ form│  JSON      │ Score Lead (HTTP)   ├────────►│              │
   │     │            │   ↓                 │◄────────┤ score + reply│
   │     │            │ Parse AI Output     │         │ (JSON)       │
   │     │            │   ↓                 │         └──────────────┘
   │     │  ◄─────────┤ Save Lead (HTTP)    │  POST   ┌──────────────┐
   │     │  JSON      │   ↓                 ├────────►│ Supabase     │
   └─────┘            │ Respond to Webhook  │         │ REST  /leads │
                      └─────────────────────┘         └──────────────┘
```

**Why HTTP Request instead of the native Anthropic/Supabase n8n nodes?** The langchain-based Anthropic nodes and the dedicated Supabase node both returned HTTP 500 when programmatically created against this n8n instance. Calling the upstream APIs directly via `n8n-nodes-base.httpRequest` works, is more transparent for a demo, and removes a layer of indirection. Same security model (header auth), same payloads.

### The `leads` table

```sql
create table public.leads (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz not null default now(),
  name text,
  email text,
  company text,
  message text,
  source text,
  lead_score int,
  lead_tier text,            -- 'hot' | 'warm' | 'cold'
  scoring_rationale text,
  drafted_reply text,
  raw_payload jsonb
);
```

**RLS is currently disabled** for the demo so the dashboard can read with the anon key. For production, re-enable RLS and add a policy that only allows inserts from the n8n service role + reads from authenticated team members. See [Production hardening](#production-hardening).

### The Claude prompt

The system prompt is intentionally short:

> You are a sales assistant scoring inbound SaaS leads. Score based on signal strength: clarity of need, company fit, urgency, and decision authority. Penalize vague tire-kicker messages. Always reply in valid JSON only, no markdown fences.

The user message includes the lead fields and asks for strict JSON with `score`, `tier`, `rationale`, `reply`. Model: `claude-sonnet-4-5`, temperature 0.4, max 800 tokens. The output goes through a Set node that pulls each field by `JSON.parse(...)` — no LangChain output parser, no extra dependencies.

## Hard numbers

For a team handling ~50 inbound leads/week:

| Metric | Manual triage | This workflow |
|---|---|---|
| Time to first draft | 30-90 min | ~5 sec |
| Time spent per lead by rep | 5-10 min | 1-2 min (review + send) |
| Hours saved per week | — | **4-8 hours** |
| API cost per lead | $0 | ~$0.002 |
| Total monthly cost | $0 + rep time | ~$0.40 + rep time |

The cost line is real: ~$0.002/lead in Anthropic API spend, n8n self-hosted, Supabase free tier. Total infrastructure: under $20/month for tens of thousands of leads.

## How to run this yourself

1. **Supabase** — create a project, run the SQL above. Note the project URL and anon key.
2. **n8n** — import the workflow (or rebuild from the architecture diagram). Create two `httpHeaderAuth` credentials: one with header `x-api-key` set to your Anthropic key, one with header `apikey` set to your Supabase anon key.
3. **This site** — edit `WEBHOOK_URL` in `index.html` and `SUPABASE_URL` / `SUPABASE_KEY` in `dashboard.html`. Push to GitHub, enable Pages.

Estimated setup time if you've done it before: ~30 minutes. From scratch: ~2 hours.

## Production hardening

The demo cuts corners. Before pointing this at real leads:

1. **Re-enable RLS** on `leads` and gate reads behind auth.
2. **Validate AI output** — if `JSON.parse` fails, the webhook 500s. Add a fallback that logs the raw response and returns a generic 200.
3. **Rate-limit the webhook** — current setup will happily forward bot traffic to Claude (and bill you).
4. **Don't echo PII back to the public webhook response** — currently the demo returns the drafted reply, which is fine for a logged-in form but not for an open endpoint.
5. **Sanitize the rendered reply** — the dashboard uses `textContent` (safe), but if anyone renders `drafted_reply` as HTML elsewhere, escape first.

## Why I built this

This is the first working version of an idea I want to sell — a "concierge AI for inbound" that any SMB with a contact form can install in an afternoon. Building it in public, in one day, is the first datapoint that says: yes, this is achievable, yes, the demo lands, yes, I should keep building.

It's also the proof I needed for myself. Three working systems wired together — n8n, Claude, Supabase — none of which I'd touched at this depth a week ago. The point of this repo is to show it works, show it's not magic, and show what the next 10x version could look like.

— Vincent ([@dasecure](https://github.com/dasecure))
