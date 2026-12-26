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

## Supabase backend target

Nama berikut adalah template; `<prefix>` harus dikonfirmasi pada setiap workflow setup baru.

```text
Supabase Project
├── Database: public
│   ├── <prefix>prefix_configuration
│   └── <prefix>messages
└── Edge Functions
    ├── <prefix>whatsapp-webhook
    └── <prefix>whatsapp-send-messages
```

## Workflow

```text
01 Prefix Configuration
02 Prefix Audit (read-only)
03 Supabase Connection
04 Documentation Research
05 Architecture Design
06 Implementation Planning
07 Approval
08 Implementation
09 Verification
10 Documentation
```

## Configuration keys

- `<prefix>access_token`
- `<prefix>app_secret`
- `<prefix>verify_token`
- `<prefix>phone_number_id`
- `<prefix>graph_api_version`

Nilai credential tidak boleh disimpan di repository.
