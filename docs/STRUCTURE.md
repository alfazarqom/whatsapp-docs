# Struktur WhatsApp Docs

## Repository
```text
whatsapp-docs/
├── README.md
├── SKILL.md
└── docs/
    ├── STRUCTURE.md
    └── PLUGIN-SYNC.md
```

## Plugin package
```text
whatsapp-docs (ChatGPT plugin)
├── .app.json
├── .codex-plugin/
│   └── plugin.json
├── plugin.json
├── README.md
└── skills/
    └── whatsapp-cloud-backend/
        └── SKILL.md
```

## Supabase backend: WhatsMistank v1.0
Project: `mvwflakurihhakdrlteg`

```text
Supabase Project
├── Database: public
│   ├── whats... (existing objects remain unchanged)
│   ├── whats... (existing objects remain unchanged)
│   ├── whats... (existing objects remain unchanged)
│   ├── whats... (existing objects remain unchanged)
│   ├── whats... (existing objects remain unchanged)
│   ├── whats... 
│   └── whats... 
└── Edge Functions
    ├── whats... (existing functions remain unchanged)
    ├── whats... (existing functions remain unchanged)
    ├── whats...-whatsapp-webhook
    └── whats...-whatsapp-send-messages
```

Exact new objects:
- `public.whatsmistank_configuration`
- `public.whatsmistank_messages`
- `whatsmistank-whatsapp-webhook`
- `whatsmistank-whatsapp-send-messages`

## Configuration table
Columns: `id`, `config_key`, `config_value`, `config_group`, `description`, `is_sensitive`, `updated_at`.

Keys to configure:
- `WHATSAPP_ACCESS_TOKEN`
- `WHATSAPP_APP_SECRET`
- `WHATSAPP_VERIFY_TOKEN`
- `WHATSAPP_PHONE_NUMBER_ID`
- `WHATSAPP_BUSINESS_ACCOUNT_ID`
- `WHATSAPP_GRAPH_API_VERSION`

Secret values stay in the database only and must never be committed to GitHub. RLS is enabled; `anon` and `authenticated` have no table access. Edge Functions use the platform-provided service-role runtime credential for server-side database access.

## Function behavior
- Webhook: public Meta GET verification and signed POST webhook; `verify_jwt=false`.
- Send messages: POST text/template payload; `verify_jwt=true`.
- Both read WhatsApp settings from `whatsmistank_configuration`.
- Messages are stored in `whatsmistank_messages`.

## Workflow
`PREFIX CONFIRMATION → PREFIX AUDIT → SUPABASE CONNECTION → DOCUMENTATION RESEARCH → ARCHITECTURE → REQUIREMENT → APPROVAL → IMPLEMENTATION → VERIFICATION → DOCUMENTATION`

Repository documentation is not a credential store. Do not add real tokens, secrets, or private keys.
