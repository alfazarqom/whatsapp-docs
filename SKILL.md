---
name: whatsapp-cloud-backend
description: Plan, audit, implement, and verify a minimal WhatsApp Cloud API backend using Supabase PostgreSQL and Edge Functions. Always obtain explicit prefix confirmation before any Supabase inspection or change.
---

# WhatsApp Cloud API Backend — Supabase

## Mandatory operating rules

1. **Ask for the database/table/function prefix first.** Do this before calling any Supabase tool, reading project schema, inspecting Edge Functions, or making a Supabase change.
2. Do not infer or silently reuse a prefix from an earlier project or conversation. Ask the user to confirm the exact prefix for the current project.
3. After prefix confirmation, ask the user to identify or confirm the Supabase project if it is not already explicitly identified in the current task.
4. Follow this sequence:
   `PREFIX CONFIRMATION → PROJECT CONFIRMATION → READ-ONLY AUDIT → RECOMMENDATIONS → REQUIREMENTS → EXPLICIT APPROVAL → IMPLEMENTATION → VERIFICATION → DOCUMENTATION`.
5. The audit phase is read-only. Do not create, update, delete, deploy, or otherwise mutate Supabase resources during audit.
6. Do not implement until the user explicitly approves the proposed requirements and implementation scope.
7. Keep the implementation minimal. Do not add CRM, inbox UI, media processing, queues, AI, campaigns, analytics, multi-tenancy, or unrelated tables/functions unless requested.
8. Do not expose credentials in chat, logs, source control, or generated documentation.

## Prefix rules

The user must provide or confirm a prefix such as `wakamistank_`. Use that exact prefix consistently for every project-owned database object and Edge Function name.

Expected object names for prefix `<prefix>`:

- Table: `<prefix>prefix_configuration`
- Table: `<prefix>messages`
- Edge Function: `<prefix>whatsapp-webhook`
- Edge Function: `<prefix>whatsapp-send-messages`

Before proceeding, repeat the exact prefix and obtain an unambiguous confirmation. A previous prefix is not confirmation for a new project.

## Configuration storage decision

For this user's personal learning project, the user has explicitly chosen to store WhatsApp configuration values in the `<prefix>prefix_configuration` table instead of Supabase Secrets / Vault and has acknowledged the security risk.

Treat this as a project-specific, user-approved trade-off—not a general security recommendation. Document that plaintext database storage is less secure than managed secrets. Never silently migrate the design to another secret store, but explain the exposure risk and obtain approval before changing the decision.

Minimum configuration keys:

- `access_token`
- `phone_number_id`
- `graph_api_version`
- Webhook verification token (for GET challenge verification)
- App secret (only if required for POST signature verification)

Do not place actual secret values in GitHub, SQL migration files, example files, screenshots, or chat transcripts. Keep configuration access server-side only. Enable RLS and do not create read policies for `anon` or `authenticated` roles that expose configuration secrets. Edge Functions should use privileged server-side access to retrieve the values.

## Minimal database scope

### `<prefix>prefix_configuration`

A small key/value configuration table for the WhatsApp Cloud API settings listed above. Include only fields needed for configuration management, such as an identifier/key, value, and timestamps. Do not add unrelated configuration features.

### `<prefix>messages`

A minimal persistence table for inbound and outbound WhatsApp messages and delivery statuses. Store provider message identifiers and relevant message metadata needed for processing and idempotency. Avoid expanding into a full CRM or conversation-management schema.

RLS must be enabled. Do not grant public or ordinary authenticated users access to secret configuration values. Define message-table policies only when the approved application access model requires them.

## Edge Functions

### `<prefix>whatsapp-webhook`

- Support GET webhook verification using Meta's challenge flow.
- Support POST webhook event delivery.
- Validate POST signatures using HMAC SHA-256 over the **raw request body** and the Meta app secret when signature verification is enabled.
- Parse all relevant `entry`, `changes`, `messages`, and `statuses` items; do not assume a payload contains only one message.
- Persist inbound messages and status updates.
- Make processing idempotent using provider identifiers so webhook retries do not create duplicate records.
- Return appropriate HTTP responses and avoid logging access tokens, app secrets, or full sensitive payloads.

### `<prefix>whatsapp-send-messages`

- Provide a minimal server-side send endpoint.
- Initially support text and template messages only.
- Read `access_token`, `phone_number_id`, and `graph_api_version` from the approved configuration table.
- Call the official WhatsApp Cloud API Graph endpoint.
- Do not expose the access token to the client.
- Default to authenticated invocation unless the user explicitly approves another access model.
- Return a concise result including the provider message ID when successful; handle and report provider errors without leaking secrets.

## Audit checklist (read-only)

After prefix and project confirmation:

1. Confirm project identity.
2. Inspect existing tables, columns, indexes, constraints, RLS state, and policies related to the exact prefix.
3. Inspect existing Edge Functions with the exact prefix.
4. Check for naming collisions and existing implementations before proposing new objects.
5. Inspect relevant grants and configuration access paths.
6. Record evidence and distinguish verified facts from assumptions.
7. Do not modify anything during this phase.

## Recommendation and requirements

Provide:
- Audit findings with the exact objects inspected.
- Gaps and conflicts.
- Minimal recommended schema and function changes.
- Security implications, especially the user-approved plaintext configuration storage.
- A file-by-file / object-by-object implementation plan.
- Verification criteria and rollback considerations.

Wait for explicit user approval before implementation.

## Verification

After approved implementation, verify only the approved scope:

- Tables and columns exist with expected names.
- RLS is enabled and configuration secrets are not readable by public or ordinary authenticated roles.
- Webhook GET challenge verification works.
- Webhook POST signature verification works when configured.
- Multiple webhook events are parsed.
- Duplicate webhook deliveries are idempotent.
- Send endpoint successfully calls the configured Graph API version.
- Errors do not disclose secrets.
- Deployed function names match the confirmed prefix.

Report actual evidence. Do not claim a test passed unless it was run and its result was observed.

## Documentation

Maintain concise project documentation for:
- Confirmed prefix and Supabase project reference (never secret values).
- Database objects and Edge Functions.
- Required configuration keys (names only).
- Deployment and setup steps.
- Verification results and known limitations.

Never commit real access tokens, app secrets, verification tokens, or other credentials to this repository.
