# WhatsApp Docs

Dokumentasi sumber untuk plugin **whatsapp-docs**: workflow minimal WhatsApp Cloud API menggunakan Supabase PostgreSQL dan Edge Functions.

## Source of truth

Repository ini menjadi sumber utama dokumentasi dan skill. Plugin ChatGPT menggunakan salinan skill yang disinkronkan dari repository ini melalui pembaruan release plugin.

> Sinkronisasi tidak berjalan otomatis. Setelah perubahan pada repository, sinkronkan file skill ke plugin dan verifikasi versi/release plugin.

## Aturan wajib

- Setiap workflow setup WhatsApp baru harus dimulai dengan meminta konfirmasi eksplisit atas exact prefix.
- Jangan membaca project, schema, Edge Functions, Secrets, atau metadata Supabase sebelum prefix dikonfirmasi pada workflow saat ini.
- Setelah prefix valid, lakukan prefix collision audit secara read-only.
- Finalisasi rekomendasi, requirement, dan rencana implementasi sebelum perubahan.
- Implementasi Supabase hanya setelah approval eksplisit.
- Jangan overwrite, replace, atau drop object yang sudah ada.
- Jangan commit nilai secret atau credential ke GitHub.

## Workflow

`PREFIX CONFIRMATION → PREFIX AUDIT (READ-ONLY) → SUPABASE CONNECTION → DOCUMENTATION RESEARCH → ARCHITECTURE DESIGN → IMPLEMENTATION PLANNING → APPROVAL → IMPLEMENTATION → VERIFICATION → DOCUMENTATION`

## Scope backend minimal

| Jenis | Nama |
|---|---|
| Table | `<prefix>prefix_configuration` |
| Table | `<prefix>messages` |
| Edge Function | `<prefix>whatsapp-webhook` |
| Edge Function | `<prefix>whatsapp-send-messages` |

Lima key konfigurasi: `access_token`, `app_secret`, `verify_token`, `phone_number_id`, dan `graph_api_version` (semuanya menggunakan prefix yang dikonfirmasi).

## Struktur repository

- `SKILL.md` — instruksi operasional lengkap untuk plugin/AI agent.
- `docs/STRUCTURE.md` — struktur plugin, backend, dan workflow.
- `docs/PLUGIN-SYNC.md` — prosedur sinkronisasi GitHub ke plugin.

## Keputusan penyimpanan konfigurasi

Untuk project pembelajaran pribadi ini, pemilik project memilih menyimpan nilai konfigurasi WhatsApp langsung di tabel `<prefix>prefix_configuration` dan menerima risikonya. Nilai tersebut plaintext pada application/database layer dan tidak seaman secret manager. Akses harus tetap server-side; jangan buat policy publik untuk membaca konfigurasi.

**Repository hanya boleh menyimpan nama key dan placeholder. Jangan pernah menyimpan nilai credential sungguhan.**
