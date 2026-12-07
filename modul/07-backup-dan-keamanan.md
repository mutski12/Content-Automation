# 07 Backup dan keamanan

**Tujuan:** kerja aman terhadap kehilangan data dan kebocoran rahasia.

| Jenis | Lokasi utama | Cadangan |
|---|---|---|
| Teks, skrip, skill | folder lokal | repo GitHub private |
| Media berat | folder lokal | Google Drive |
| Rahasia (`.env`, kunci API) | hanya lokal | pengelola kata sandi |

- Pasang `.gitignore` sebelum commit pertama.
- Jangan tulis ID akun atau token di catatan yang akan di-commit.
- Pindai pola kunci sebelum push. Kalau ketemu, berhenti.

**Verifikasi:** `git ls-files` tidak memuat `.env`, ID akun, atau media berat.

## Studi kasus
Lihat contoh lengkap di [studi-kasus/zahlearn/07-struktur-repo.md](../studi-kasus/zahlearn/07-struktur-repo.md). Semua isi adalah ilustrasi.
