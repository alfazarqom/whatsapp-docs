# WhatsApp Docs

Dokumentasi sumber untuk plugin **whatsapp-docs**: backend minimal WhatsApp Cloud API menggunakan Supabase PostgreSQL dan Edge Functions.

## Source of truth
Repository ini menjadi sumber utama dokumentasi dan skill. Plugin ChatGPT menggunakan salinan skill yang disinkronkan dari repository ini melalui pembaruan release plugin.

Sinkronisasi tidak otomatis. Setelah perubahan repository, salin skill terbaru ke plugin dan verifikasi versi/release plugin.

## Aturan wajib
- Setiap workflow setup WhatsApp baru harus meminta konfirmasi exact prefix.
- Setelah prefix dikonfirmasi, lakukan prefix collision audit read-only.
- Finalisasi requirement dan rencana sebelum perubahan.
- Implementasi hanya setelah approval eksplisit.
- Jangan overwrite, replace, atau drop object existing.
- Jangan commit nilai secret atau credential ke GitHub.

## Workflow
`PREFIX CONFIRMATION → PREFIX AUDIT → SUPABASE CONNECTION → DOCUMENTATION RESEARCH → ARCHITECTURE → REQUIREMENT → APPROVAL → IMPLEMENTATION → VERIFICATION → DOCUMENTATION`

## Scope backend
| Jenis | Template |
|---|---|
| Table | `<prefix>configuration` |
| Table | `<prefix>messages` |
| Edge Function | `<prefix>whatsapp-webhook` |
| Edge Function | `<prefix>whatsapp-send-messages` |

## Keputusan implementasi WhatsMistank v1.0
Untuk project `mvwflakurihhakdrlteg`, prefix yang dikonfirmasi adalah `whatsmistank_` untuk tabel dan `whatsmistank-` untuk Edge Functions.

- `public.whatsmistank_configuration`: konfigurasi dan secret WhatsApp disimpan di tabel sesuai keputusan pemilik project.
- `public.whatsmistank_messages`: catatan pesan inbound/outbound.
- `whatsmistank-whatsapp-webhook`: verifikasi webhook Meta dan pemrosesan pesan/status.
- `whatsmistank-whatsapp-send-messages`: pengiriman pesan text/template; JWT diwajibkan.
- Tidak membuat Supabase Secrets khusus WhatsApp.
- Tabel mengaktifkan RLS dan tidak memberi akses ke `anon` atau `authenticated`; Edge Functions mengakses melalui service role runtime.
- Nilai credential sungguhan tidak boleh disimpan di repository.

Konfigurasi yang perlu diisi pada tabel: `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_APP_SECRET`, `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_BUSINESS_ACCOUNT_ID`, dan `WHATSAPP_GRAPH_API_VERSION`.

## Struktur repository
- `SKILL.md` — instruksi operasional plugin/AI agent.
- `docs/STRUCTURE.md` — struktur plugin, backend, dan workflow.
- `docs/PLUGIN-SYNC.md` — prosedur sinkronisasi GitHub ke plugin.
