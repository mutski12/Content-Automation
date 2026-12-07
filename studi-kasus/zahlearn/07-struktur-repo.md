# Struktur repo backup (contoh)

```
zahlearn-konten/
  README.md
  00_INDEX.md           daftar ZL-001, ZL-002, status, tanggal
  Drafts/ZL-001_AI-agent/ naskah.md, caption.txt
  _sistem/              skrip (tanpa .env)
  .gitignore            .env, *.png, *.mp4
  .env.example
```
Gambar slide disimpan di Drive, daftar berkasnya di `MANIFEST_media.md`. Sebelum push: pindai pola kunci dan token, pastikan `git ls-files` bersih.
