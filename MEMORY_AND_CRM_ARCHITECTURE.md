# Ollie — Longitudinal Memory & CRM Architecture

Status: proposal (on branch `feat/memory-crm-architecture`, not yet merged to `main`)

## Goal

Give Ollie memory of customers across conversations, and record every
interaction into a CRM — while staying CRM-agnostic. The same system must work
with **HubSpot**, **Salesforce**, or a **built-in CRM**, switchable by config,
without rewriting Ollie's core.

## Guiding principle: never hard-wire a CRM

Define one internal data model plus a single `CrmProvider` interface. Each CRM
is a thin adapter behind that interface. Ollie's core imports the *interface*,
never a vendor SDK. Switching CRMs is a config change plus (at most) writing one
new adapter — not a rewrite.

```
CRM_PROVIDER = builtin | hubspot | salesforce
```

## System-of-record split

Two stores, two jobs:

- **Memory store (always present, local Postgres/Supabase)** — system of record
  for *conversation memory*: distilled summaries, the background job queue, and
  the raw session reference. This is lifted from the JIE-Mastery pattern
  (`session_summaries`, `memory_jobs`).
- **CRM (builtin or external)** — system of record for the *relationship*: the
  contact, company, lead stage, and a timeline of interactions.

After each conversation, the distilled summary is written locally **and** pushed
to the CRM as a timeline note/activity. If `CRM_PROVIDER=builtin`, the local
Postgres is both stores.

> Do not share a database with any unrelated product (e.g. JIE-Mastery). Energy
> prospect data and tutoring-student data must stay isolated.

## Canonical data model

```
Contact
  id              uuid (internal)
  external_crm_id string | null      # id in HubSpot/Salesforce
  email           string  (identity key)
  name, company, role, phone
  lead_stage      enum
  interests       string[]           # products / topics of interest
  consent         { marketing, data_retention, captured_at }
  created_at, updated_at

Interaction
  id              uuid
  contact_id      uuid
  session_id      string             # ElevenLabs conversation id
  channel         web | phone
  started_at, ended_at
  summary         text               # Claude-distilled
  topics          string[]
  questions_open  string[]           # unresolved questions to follow up
  sentiment       string
  follow_ups      string[]
  transcript_ref  string             # pointer, not stored in CRM

MemoryJob   # background queue (see JIE memory-service pattern)
  id, contact_id, session_id, status, attempts, run_after, last_error
```

## CrmProvider interface

```ts
interface CrmProvider {
  findContactByEmail(email: string): Promise<Contact | null>;
  upsertContact(data: Partial<Contact>): Promise<Contact>;
  getContact(id: string): Promise<Contact | null>;
  updateContact(id: string, fields: Partial<Contact>): Promise<void>;
  logInteraction(contactId: string, interaction: Interaction): Promise<void>;
}
```

### Adapters

- **BuiltInProvider** → Postgres/Supabase. The canonical tables above are the
  CRM. Zero external dependency; ships first.
- **HubSpotProvider** → HubSpot CRM API. `findContactByEmail` = Contacts search;
  `upsert/update` = contact properties; `logInteraction` = a Note/Engagement on
  the contact timeline. Auth: private-app token. Needs a field-mapping table
  (internal field -> HubSpot property).
- **SalesforceProvider** → Salesforce Contact + Task/Activity (or a custom
  object). Auth: OAuth connected app. Needs a field-mapping table.

Because all three satisfy the same interface, adapters 2 and 3 are purely
additive — the core and the ElevenLabs wiring never change.

## End-to-end flow

### 1. First contact (identity capture = lead capture)
Widget collects name + work email + company at the start of the chat. Backend
calls `upsertContact` (creates the lead in the active CRM) and stores it
locally, then starts the ElevenLabs session passing the contact id.

### 2. Returning customer — READ (pre-call)
ElevenLabs **conversation-initiation (pre-call) webhook** hits the backend with
an identifier. Backend resolves the contact, pulls the last N interaction
summaries, and returns **dynamic variables** — e.g. `{{customer_name}}`,
`{{company}}`, `{{last_topic}}`, `{{open_questions}}`, `{{lead_stage}}` — which
ElevenLabs injects into Ollie's system prompt and greeting. Ollie now "knows"
the contact before speaking.

### 3. After the conversation — WRITE (post-call)
ElevenLabs **post-call webhook** posts the transcript. Backend enqueues a
`MemoryJob`. A worker pulls the transcript, asks Claude for a structured summary
(topics, open questions, sentiment, follow-ups), stores the `Interaction`
locally, then calls `logInteraction` so it lands on the CRM timeline. Optionally
updates `lead_stage`.

## Customer login

Magic-link or email + password issues a session; the verified contact id is
passed into the ElevenLabs session as a client dynamic variable, and the
pre-call webhook resolves memory from it. **Verify identity before exposing any
account-specific data** — general product Q&A needs no login; pulling up "your
last conversation" or order-specific info does.

## ElevenLabs dashboard changes (source-of-truth note)

These live in the ElevenLabs agent config, not this repo — and ElevenLabs does
**not** auto-pull from the repo, so they must be set in the dashboard:
- Configure the conversation-initiation (pre-call) webhook URL.
- Configure the post-call webhook URL + signing secret.
- Reference the dynamic variables in the agent's system prompt + first message.
- Keep the repo's `agent/` files as the human-readable source of truth for the
  prompt text.

## Security & compliance

- PII: capture consent, define a retention policy, support deletion on request
  (GDPR/CCPA). Energy/B2B contracts may impose their own data terms.
- Auth + access control before any account-specific disclosure.
- Secrets in environment variables only — never committed.
- Isolated database per product.

## Repo / deployment impact

This turns the static page into a real application: it adds a backend
(serverless functions or a small service) plus a database. The public page and
the ElevenLabs widget stay; the widget snippet is updated to pass the contact
id. New env: `CRM_PROVIDER`, provider credentials, `DATABASE_URL`,
`ELEVENLABS_*`, `ANTHROPIC_API_KEY`.

## Suggested build phases

1. **Built-in CRM + memory loop** — works end to end, no external dependency.
2. **HubSpot adapter** — additive.
3. **Salesforce adapter** — additive.
4. **Login + identity verification.**

Phase 1 delivers a working, memory-equipped agent on day one; later phases swap
or add the external CRM without touching the core.
