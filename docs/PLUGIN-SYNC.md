# Sinkronisasi GitHub ↔ Plugin

## Model sinkronisasi

- **Source of truth:** repository `alfazarqom/whatsapp-docs`, branch `main`.
- **Plugin runtime:** release plugin `whatsapp-docs`.
- Sinkronisasi bukan live sync dan tidak berjalan otomatis.
- Perubahan pada repository harus disalin ke file skill plugin, lalu plugin harus dirilis sebagai versi baru.
- Perubahan pada plugin harus disalin kembali ke repository agar tidak terjadi drift.

## File yang harus identik

| Repository | Plugin |
|---|---|
| `SKILL.md` | `skills/whatsapp-cloud-backend/SKILL.md` |

README plugin boleh memiliki ringkasan yang disesuaikan, tetapi instruksi operasional pada kedua file skill harus sama.

## Prosedur GitHub → Plugin

1. Baca versi terbaru `SKILL.md` pada branch `main`.
2. Periksa perubahan dan pastikan tidak ada credential/secret sungguhan.
3. Salin konten ke `skills/whatsapp-cloud-backend/SKILL.md` dalam source plugin.
4. Pertahankan `.app.json`, `plugin.json`, dan `.codex-plugin/plugin.json` kecuali ada perubahan manifest yang memang diperlukan.
5. Naikkan versi plugin melalui proses update release.
6. Baca kembali file skill plugin dan pastikan kontennya sama dengan repository.
7. Catat commit SHA GitHub, versi plugin, dan release ID.

## Prosedur Plugin → GitHub

1. Baca file skill dari release plugin aktif.
2. Bandingkan dengan `SKILL.md` di branch `main`.
3. Jika plugin berisi perubahan yang disetujui, perbarui `SKILL.md` di GitHub.
4. Catat commit SHA dan versi/release plugin yang menjadi sumber.

## Batasan

- Tidak ada webhook atau pipeline otomatis yang menghubungkan GitHub dan plugin pada konfigurasi saat ini.
- Jangan menyatakan sinkronisasi berhasil sebelum kedua file dibandingkan.
- Jangan mengubah konfigurasi aplikasi atau konektor plugin tanpa kebutuhan.
- Jangan commit token, app secret, verify token, service-role key, atau credential lain.
