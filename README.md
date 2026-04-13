# Meridian — AI Onboarding Agent for Tax & Advisory Firms

Meridian is a web chat-based AI intake agent built for accounting and tax advisory practices. It handles the full prospect onboarding conversation — from first message to qualified lead brief — and routes every outcome (qualified, disqualified, or urgent) to the team with a structured handoff payload.

Built with n8n and Claude (Anthropic).

---

## What it does

A prospect lands on the firm's website and opens the chat. Meridian takes it from there:

1. Opens with a direct qualifying question — no generic welcome, no drift
2. Collects three required fields: client type, primary need, and current filing situation
3. Silently runs eligibility checks against firm criteria — the client never sees the evaluation
4. Routes qualified prospects to handoff and collects contact details for the team
5. Disqualifies out-of-scope cases honestly, provides a referral direction, and still fires a handoff record
6. Handles Tier 1 emergencies (criminal investigations, legal jeopardy) with an immediate alert

Every conversation ends with a structured lead record sent to the team — qualified, disqualified, or urgent.

---

## Architecture

| Layer | Detail |
|---|---|
| Channel | Web chat (n8n chat trigger) |
| Orchestration | n8n |
| AI model | Claude (Anthropic API) via n8n AI Agent node |
| Memory | n8n Simple Memory + Workflow static data (per-session, last 20 turns) |
| Output format | Structured XML — parsed with regex for reliable field extraction |
| Knowledge base | Firm services, eligibility rules, geographic scope, disqualification criteria |

---

## Node pipeline

```
Chat Trigger
    → Input Processor (+ Tier 1 keyword gate)
    → Tier 1 Gate
        → [Tier 1 hit] → Tier 1 Chat Response + Tier 1 Alert
        → [No hit]     → Prompt Builder
                           → Meridian AI (Claude)
                           → Output Parser
                           → Handoff Gate
                               → [No]  → Chat Response — Reply
                               → [Yes] → Chat Response — Handoffs + Update DB
```

### Input Processor
Extracts the incoming message and session ID from the chat trigger, loads conversation history from static workflow memory (last 20 turns), detects the current state from the last assistant turn, builds the history string for the prompt, and runs the **Tier 1 keyword gate** before the AI is ever called.

**Tier 1 keywords (immediate escalation, no AI call):**
`criminal investigation`, `tax fraud`, `criminal division`, `court hearing tomorrow`, `arrested`

### Prompt Builder
Assembles the full prompt: inlined system prompt + conversation history string + current state context + latest user message. Passes the complete payload to the AI node.

### Meridian AI (Claude)
Runs the conversation using a strict 4-state machine. State transitions are autonomous — Claude advances when required fields are met, not when the client signals readiness.

**States:**
- `GREETING` — direct open, one qualifying question to begin discovery
- `DISCOVERY` — collects three required fields: client type, primary need, current situation
- `QUALIFICATION` — silent eligibility check against firm criteria; routes to handoff or disqualifies with referral
- `HANDOFF` — collects name and email, fires atomic escalation payload

**Disqualification criteria (checked silently in Qualification):**
- Active IRS criminal investigation
- Non-resident alien without US residency or ITIN
- Business revenue over $25M
- Payroll tax liabilities over 90 days past due without an IRS payment plan
- FBAR violations over $100K unreported assets
- Estate or gift tax returns
- Tax Court petition needed within 90 days

**Conversion mandate:** the only valid reasons to end without a completed handoff are a Tier 1 hit, confirmed disqualification, or the client explicitly ending the conversation. Every other case keeps moving toward handoff.

### Output Parser
Extracts all structured fields from Claude's XML output: `reply`, `escalate`, `escalationReason`, `currentState`, `intent`, `leadData`. Saves the assistant turn to memory. Determines `readyToHandoff` (requires both `escalate: true` and a populated `escalationReason`). Builds the team alert and selects the appropriate acknowledgment message based on outcome type (qualified, disqualified, emergency, or booked).

### Handoff Gate
IF node on `readyToHandoff`. Routes to the standard reply path or the handoff path (client acknowledgment + team alert + DB update).

---

## System prompt design

The system prompt encodes:

- **Personality frame** — professional and direct, max 2 paragraphs per response, no hollow affirmations, lead with substance
- **State machine rules** — strict entry/exit conditions, forbidden shortcuts (Greeting → Handoff is never permitted), conversation recovery instructions for off-track clients
- **Conversion mandate** — every eligible prospect must reach handoff; the only valid exits are Tier 1, confirmed disqualification, or client-initiated end
- **Qualification logic** — full disqualification criteria checklist, run silently against the knowledge base
- **Atomic handoff sequence** — name + email collected → escalate, escalationReason, leadData, and confirmation message all fire in the same response
- **Escalation template** — mandatory structured format for every escalationReason, with urgency definitions (High / Medium / Low) and a valid example
- **Guardrails** — no tax advice of any kind, no fee quotes, no outcome guarantees, no residency analysis
- **Knowledge base** — 6 confirmed services, eligibility rules per service, geographic scope (35 states, no Form 1040-NR)

---

## Output format (Claude → workflow)

Every Claude response uses this structure — no text outside the tags:

```xml
<reply>Client-facing message</reply>
<escalate>false</escalate>
<escalationReason></escalationReason>
<currentState>discovery</currentState>
<intent>discovery</intent>
<leadData></leadData>
```

At handoff, `leadData` carries a structured JSON object:

```json
{
  "name": "",
  "email": "",
  "phone": "",
  "callTime": "",
  "primaryNeed": "",
  "clientType": "",
  "situation": ""
}
```

The escalationReason follows a mandatory template ensuring every lead record is actionable:

```
[Name]. Situation: [what brought them + current status]. Primary need: [stated need].
Entity/filer type: [type]. Urgency: [High/Medium/Low] — [reason].
Flags: [disqualifying conditions or 'None']. Contact: [email | phone | preferred time].
```

---

## Stack

- [n8n](https://n8n.io) — workflow orchestration
- [Anthropic Claude API](https://anthropic.com) — `claude-sonnet` via n8n AI Agent node
- n8n Chat Trigger — client channel
- n8n Simple Memory + Workflow Static Data — conversation memory (swap for Supabase/Postgres for production scale)

---

## Notes

- Credentials (Anthropic API key) are not included. Add them via the n8n AI Agent node credential config before importing.
- Memory is scoped to the n8n instance. For multi-instance or production deployments, replace static data with a persistent database layer.
- Built for Meridian Tax & Advisory. The knowledge base, eligibility rules, services list, and disqualification criteria are specific to this firm — update before deploying for a different client.
- The Tier 1 keyword list is intentionally short. Expand with care — over-triggering Tier 1 bypasses the AI entirely and degrades the prospect experience.
