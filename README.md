# WhatsApp AI Sales Agent — Production Architecture

> A fully autonomous multi-channel AI sales agent handling inbound leads, quote generation, CRM pipeline, and human-handoff — running live on a real business with 6,000+ contacts.

---

## Overview

This system replaced a manual WhatsApp sales workflow for a vehicle import business. A single AI agent now handles the full journey from inbound lead to quotation — across WhatsApp and Telegram — with no human in the loop for standard enquiries.

**What it does autonomously:**
- Receives and qualifies inbound leads from WhatsApp (Facebook ad clicks, organic contacts, blast campaigns)
- Classifies intent and vehicle interest in real time
- Quotes prices with import duty calculations (CIF pricing, currency conversion, brokerage fees)
- Generates PDFs (quotations, invoices, purchase orders) from official templates
- Syncs every lead into a Supabase CRM with auto-classification and priority scoring
- Routes WA label changes to reflect CRM status (hot → follow-up label, cold → archive)
- Alerts the operator on Telegram with full context for anything requiring human judgment
- Detects human takeover and goes silent immediately — no message overlap

---

## Architecture

```mermaid
graph TD
    A[Facebook Ad / Organic] -->|WhatsApp message| B[Baileys WA Gateway]
    B --> C[Agent Runtime]
    C --> D{Intent Router}

    D -->|New lead / vehicle inquiry| E[Sales Agent LLM]
    D -->|Human already in thread| F[Silent Stand-Down]

    E --> G[Quote Engine]
    E --> H[CRM API]
    E --> I[Telegram Alert]

    G -->|PDF via Python/PyMuPDF| J[Invoice Generator]
    J -->|Send as WA document| B

    H -->|Upsert lead| K[(Supabase)]
    K -->|Status change webhook| L[WA Label Sync]
    L -->|Baileys label apply| B

    F -->|Exec tool call only| I

    subgraph LLM Stack
        E
        M[Claude Sonnet primary]
        N[Opus fallback]
        O[Haiku fallback]
        P[Kimi-K3 last resort]
        M --> N --> O --> P
    end
```

---

## Component Breakdown

### 1. Inbound Channel — WhatsApp via Baileys
- **Baileys** (Node.js) runs the WA Web session — no Meta Business API, no approval gating
- Each inbound message creates or resumes a per-conversation session keyed by phone number
- Media messages (images, audio, documents) are downloaded locally before the agent sees them
- `fromMe` detection: if the operator sends from their phone, the agent detects it and immediately routes to stand-down path — no overlapping replies

### 2. Agent Runtime
- Custom gateway (Node.js) handles session state, message routing, model selection, and tool execution
- Sessions are isolated per conversation — each WhatsApp thread gets its own context window
- System prompt loaded fresh per session from a rules file (`AGENTS.md`) — rules hot-reload without restart
- Tool execution is sandboxed: `exec` tool for shell commands, `message` tool for cross-channel sends

### 3. Sales Agent LLM
- Primary: **Claude Sonnet 4.6** (Anthropic) via Claude CLI OAuth
- Fallback chain: Opus 4.8 → Haiku 4.5 → Kimi-K3 (Moonshot)
- Extended thinking enabled for complex pricing calculations
- Behavioral rules enforced via AGENTS.md: sign every message, never use customer name unprompted, never leak internal reasoning into customer-facing text, currency inference from phone country code

### 4. Quote / Invoice Engine
- Python + **PyMuPDF (fitz)** renders PDFs by writing directly onto a locked template
- Handles: name overflow (auto-split or font shrink for long joint names), remarks word-wrap inside box boundaries, stamp clearance
- Pricing formula: `landed_price = (CIF + duty) × 210 + flat_brokerage_fee`
  - CIF = FOB + freight/insurance (~$1,200 USD fixed)
  - Exchange rate pegged (not live market rate — business decision for quote stability)
- Output sent back to customer as WA document (not image) via Baileys

### 5. CRM — Supabase
- `crm_leads` table: phone (PK), status, priority, vehicle_interest, conversation_summary, last_contact_at
- Auto-sync cron (hourly): any WA contact that replies gets upserted as a lead
- Status flow: `new → contacted → follow_up_needed → negotiating → closed_won / closed_lost`
- Accessed via REST edge function (no service-role key in agent environment — scoped read/write only)

### 6. WA Label Sync
- Cron (`*/15 * * * *`) reads CRM status changes → builds a label-apply queue
- Baileys applies labels to WA contacts to match CRM state:
  - `follow_up_needed` → "Follow Up — Sales Team"
  - `negotiating` → "Waiting for Payment"
  - `new` → "New Leads"
- Gateway stops for ~10s during apply, then restarts — avoids concurrent Baileys conflicts

### 7. Human Handoff Protocol
- Agent detects `fromMe=true` message from a non-agent device → immediately stops producing text output
- Only action: exec a Telegram alert to the operator with full context
- Text output = WA message to customer. Any narration ("standing down...") would go to the customer. So standing down means **zero text output**, not a goodbye message.
- Operator resumes Kai manually by replying in the WA thread

---

## Key Engineering Challenges

### Behavioral Correctness > Benchmark Performance
Getting the agent to behave correctly in production required explicit, layered rules — not prompt engineering tricks:
- **Internal reasoning leak**: The agent's text output is literally what the customer receives. Any "let me think..." narration becomes a WA message. Solution: explicit rule that the first character of output must be the start of the customer reply.
- **Human takeover detection**: `fromMe` signals from a different device. Solution: pattern match on message metadata, then hard stop on text output (tool calls only).
- **Conflicting rules accumulation**: Multiple rule iterations introduced contradictions (e.g., "sign every message" vs. "never sign"). Solution: treat AGENTS.md like versioned code — audit for conflicts on every change.

### Session Isolation vs. Context Continuity
Each WA conversation is a separate session. When a customer sends a new message hours later, the agent starts fresh with no memory of prior context. Solution: CRM summary is injected at session start — the agent knows the deal status, vehicle interest, and last interaction before the first message is processed.

### Multi-Model Fallback Without Degradation
Primary model (Claude Sonnet) handles complex tasks well. Fallbacks (Kimi-K3) lose context on multi-turn conversations with media attachments. Solution: model-specific behavior rules — simpler response patterns when on fallback, flag to operator if fallback is active too long.

### Rate-Limited Blast Campaigns
Sending to 240 contacts without WA spam detection: 120-second delay between sends, send as image (not bulk broadcast), stop gateway before running blast, restart after. No automated bulk — human initiates, script executes.

---

## Stack

| Layer | Technology |
|-------|-----------|
| WhatsApp | Baileys (Node.js) |
| Telegram | Bot API (polling) |
| Agent Runtime | Custom OpenClaw gateway |
| LLM Primary | Claude Sonnet 4.6 (Anthropic) |
| LLM Fallback | Kimi-K3 (Moonshot AI) |
| CRM / Database | Supabase (PostgreSQL + REST) |
| PDF Generation | Python · PyMuPDF (fitz) |
| Cron / Automation | systemd + shell scripts |
| Contact Resolution | SQLite · regex · vision OCR (Kimi) |
| Infrastructure | Single VPS (AMD EPYC 8-core, 15GB RAM) |

---

## What This Proves (for hiring managers reading this)

1. **Production, not prototype** — live system, real customers, real money on the line
2. **Full-stack AI engineering** — LLM selection, prompt architecture, tool design, infrastructure, PDF rendering, database schema
3. **Behavioral alignment under real conditions** — not "does the model answer correctly?" but "does the system behave correctly when a customer is frustrated and the operator's phone is also in the thread?"
4. **Constraint-driven design** — no Meta Business API approval, no big budget, single VPS, shipping anyway
5. **Forward Deployed mindset** — embedded in the actual business workflow, not building a demo that approximates it

---

## Related

- [LinkedIn: How I built an AI agent that manages 6,000+ car sales leads autonomously](#)
- [demo.schejoule.com](#) — live demo of the agent framework

---

*Built by Jamal Gilbert — CTO & Chief AI Officer, Schejoule*  
*[linkedin.com/in/jamalgilbertgy](https://linkedin.com/in/jamalgilbertgy) · jamal.gilbert@gmail.com*
