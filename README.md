# WhatsApp Cloud API — Supabase Backend

Dokumentasi workflow untuk merancang, mengaudit, mengimplementasikan, dan memverifikasi backend minimal WhatsApp Cloud API menggunakan Supabase PostgreSQL dan Edge Functions.

## Aturan utama

- Konfirmasi prefix wajib diminta **sebelum** akses atau inspeksi Supabase.
- Konfirmasi project Supabase setelah prefix.
- Audit dilakukan secara read-only.
- Implementasi hanya setelah approval eksplisit.
- Gunakan scope minimal dan hindari fitur tambahan yang tidak diminta.
- Jangan pernah commit nilai secret atau credential.

## Workflow

`PREFIX CONFIRMATION → PROJECT CONFIRMATION → READ-ONLY AUDIT → RECOMMENDATIONS → REQUIREMENTS → EXPLICIT APPROVAL → IMPLEMENTATION → VERIFICATION → DOCUMENTATION`

## Struktur minimal

Untuk prefix `<prefix>`:

| Jenis | Nama |
|---|---|
| Table | `<prefix>prefix_configuration` |
| Table | `<prefix>messages` |
| Edge Function | `<prefix>whatsapp-webhook` |
| Edge Function | `<prefix>whatsapp-send-messages` |

## Konfigurasi

Dokumentasi skill mengakomodasi keputusan project pribadi untuk menyimpan konfigurasi WhatsApp di tabel `<prefix>prefix_configuration`, sesuai persetujuan dan penerimaan risiko oleh pemilik project. Penyimpanan plaintext di database memiliki risiko keamanan lebih tinggi daripada secret manager. Akses konfigurasi harus dibatasi ke server-side; jangan membuat policy publik untuk membaca secret.

**Jangan menyimpan nilai credential sungguhan di repository ini.** Simpan hanya nama key, contoh placeholder, dan instruksi konfigurasi.

## File panduan

- [SKILL.md](./SKILL.md) — instruksi operasional lengkap untuk AI agent.

