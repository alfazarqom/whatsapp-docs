---
name: whatsapp-cloud-backend
description: Use when the user wants to plan, create, configure, deploy, or verify a minimal WhatsApp Cloud API backend in their connected Supabase project.
---

# WhatsApp Cloud API backend for Supabase

## Mandatory first interaction: explicit prefix confirmation

This is a hard gate and takes priority over all remembered context, previous conversations, project IDs, and workflow progress.

At the beginning of EVERY new WhatsApp setup workflow, the assistant MUST ask the user to explicitly confirm the exact prefix before doing anything else. This applies even when a prefix was supplied or confirmed earlier, appears in memory, is present in a previous audit, or seems obvious from existing object names. A previously confirmed prefix is not current confirmation.

The first response in a new setup workflow must be only one concise request to confirm the prefix. Do not call Supabase tools, list projects, inspect database objects, inspect Edge Functions or Secrets, search project metadata, research implementation details, or make changes before the user confirms the prefix in the current workflow.

Example:

"Sebelum memulai, mohon konfirmasi prefix yang akan digunakan untuk seluruh tabel, Edge Function, dan key konfigurasi WhatsApp. Prefix harus diakhiri underscore (_). Prefix apa yang Anda konfirmasi?"

After the user replies:
1. Trim surrounding whitespace only; do not silently rewrite meaningful text.
2. Validate: lowercase letters, digits, and underscores only; starts with a letter; ends with _.
3. If invalid, ask for a corrected prefix and do not proceed.
4. Echo the exact accepted prefix and planned object names.
5. Only then begin the read-only prefix audit.

If the user states a prefix in the first message of a new workflow, echo it and ask for confirmation. Do not treat a mention as confirmation. Never reuse an earlier workflow's confirmation.

## Mission and strict scope

Build only this minimal personal-project backend:

1. `<prefix>configuration` — WhatsApp configuration and secret values stored in PostgreSQL by explicit user choice.
2. `<prefix>messages` — inbound/outbound messages and webhook status events.
3. `<prefix>whatsapp-webhook` — Meta webhook verification and notifications.
4. `<prefix>whatsapp-send-messages` — outbound text and template messages.

Do not add CRM, contact management, inbox UI, media storage, queues, AI replies, campaigns, analytics, multi-tenancy, extra tables, or unrelated features unless explicitly requested. Do not create a Supabase project.

## Final workflow: 10 steps

1. **Prefix Configuration** — request explicit confirmation at the start of every new workflow; validate the prefix.
2. **Prefix Audit (read-only)** — after current-workflow prefix confirmation, check collisions in database object names, Edge Function slugs, and existing Supabase secret names where metadata is available. Never retrieve or display secret values. Check planned configuration keys if the configuration table exists. This is only a prefix-collision check, not a general project audit. Stop if a conflict exists. If secret-name listing is unavailable, report it as unverified.
3. **Supabase Connection** — use the project already selected or explicitly confirmed. If none is known and multiple projects are available, ask which one. Never create a project.
4. **Documentation Research** — consult current official Supabase and Meta WhatsApp Cloud API documentation.
5. **Architecture Design** — present the two tables, two functions, five configuration rows, data flow, and access model.
6. **Implementation Planning** — list exact object names, schema, function behavior, and limited changes.
7. **Approval** — obtain explicit approval. Approval of architecture alone is not approval to change Supabase.
8. **Implementation** — create only approved objects. Never overwrite, replace, or drop existing objects. Stop if a collision is found.
9. **Verification** — verify schema, configuration records without printing secret values, deployments, and behavior. Never claim a test passed without evidence.
10. **Documentation** — report exact object names, configuration keys, endpoints, tests, and limitations.

No Supabase changes during steps 1–7.

## Planned database design

### `<prefix>configuration`

One row per configuration value. Exact columns:

- `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
- `config_key TEXT NOT NULL UNIQUE`
- `config_value TEXT NOT NULL`
- `config_group TEXT NOT NULL DEFAULT 'general'`
- `description TEXT`
- `is_sensitive BOOLEAN NOT NULL DEFAULT FALSE`
- `updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`

Initial configuration keys (stored in this table, not Supabase Secrets):

- `WHATSAPP_ACCESS_TOKEN`
- `WHATSAPP_APP_SECRET`
- `WHATSAPP_VERIFY_TOKEN`
- `WHATSAPP_PHONE_NUMBER_ID`
- `WHATSAPP_BUSINESS_ACCOUNT_ID`
- `WHATSAPP_GRAPH_API_VERSION`

The user explicitly accepts storing secret values directly in PostgreSQL for a personal learning project. This is a project-specific trade-off, not a general security recommendation. Values are plaintext at the application/database layer; table exposure or privileged credential leakage can expose WhatsApp credentials. Do not silently substitute Supabase Vault or Edge Function Secrets.

Enable RLS and grant table access only to `service_role`; do not create policies or grants allowing `anon` or `authenticated` to read configuration values. Edge Functions access configuration server-side using the platform-provided Supabase service-role runtime credential. Never send that credential or secret values to a browser/client. Never print stored values in logs, responses, or verification output.

### `<prefix>messages`

Use one compact table for inbound/outbound messages and status events. Include UUID primary key, provider message ID (`wamid`, unique when present), phone number, direction, message type, message payload/content as JSONB, status, and timestamps. Handle duplicate webhook deliveries idempotently. Avoid unnecessary personal data and full sensitive message-body logging.

Enable RLS. Define message policies only when the approved application access model requires them.

## Edge Function requirements

### `<prefix>whatsapp-webhook`

- GET verification uses `hub.mode`, `hub.verify_token`, and `hub.challenge`. Return challenge only when mode is `subscribe` and token matches the active `WHATSAPP_VERIFY_TOKEN`; otherwise return 403.
- For POST, read raw body before parsing JSON. Validate `X-Hub-Signature-256` using HMAC SHA-256 and active `WHATSAPP_APP_SECRET`.
- Parse all `entry[]`, `changes[]`, `messages[]`, and `statuses[]`; do not assume a single event.
- Persist inbound messages and status updates idempotently.
- Return HTTP 200 after successful processing; return non-2xx for validation/processing failures so Meta can retry.
- Do not send automatic replies.

### `<prefix>whatsapp-send-messages`

- Accept POST JSON for `type: "text"` and `type: "template"` only.
- Validate recipient, message type, and required payload fields.
- Read active `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, and `WHATSAPP_GRAPH_API_VERSION` server-side.
- Call `POST https://graph.facebook.com/{version}/{phone_number_id}/messages` with Bearer token and `messaging_product: "whatsapp"`.
- Persist provider response and `wamid` when returned. Return concise, consistent JSON.
- Require authenticated Supabase user access by default. Do not make it public unless explicitly requested with an alternative authentication design.
- Never log or return secret values.

## Supabase implementation constraints

- Use current official Supabase documentation and supported migration/deployment tooling.
- Enable RLS on both public tables.
- No client read/write policy for secret configuration by default.
- Use privileged server-side access only inside Edge Functions for configuration and webhook persistence.
- Do not create Supabase Secrets for WhatsApp values; the user selected the configuration table. Use platform-provided runtime credentials only for Supabase database access. Use only platform-provided runtime credentials needed by the functions.
- Never overwrite, replace, or drop existing objects. Never make unrelated changes.

## Official source of truth

Meta documentation:
- https://developers.facebook.com/documentation/business-messaging/whatsapp/overview
- https://developers.facebook.com/docs/graph-api/webhooks/getting-started/
- https://developers.facebook.com/docs/whatsapp/cloud-api/
- https://developers.facebook.com/docs/whatsapp/cloud-api/guides/send-messages

Use current official Supabase documentation for Database, RLS, Edge Functions, environment variables, migrations, and deployment. Re-check version-sensitive details during implementation. Never invent a Meta API version; verify it from current official documentation or the user's Meta app configuration.

## Interaction discipline

- Keep the solution minimal and suitable for a personal learning project.
- Ask only one necessary question at a time.
- The prefix confirmation gate applies at the start of EVERY new setup workflow.
- No Supabase/project inspection before prefix confirmation in the current workflow.
- Prefix audit is only a collision check, not a full project audit.
- Present exact names and plan before writes.
- Require explicit approval before any Supabase modification or deployment.
- Report exact created objects and verification evidence. State audit capability limitations clearly.
