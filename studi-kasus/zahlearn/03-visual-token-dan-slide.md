# Visual (contoh: zah.learn)

## Token
```json
{ "surface": "#F8F7F2", "ink": "#252831", "mint": "#BFE8D5", "lavender": "#BCA8E8", "yellow": "#F5DE91" }
```
Ukuran slide 1080x1350. Headline 70 sampai 80 px, body 31 px, sumber minimal 19 px.

## Kerangka satu slide (HTML)
```html
<section class="slide">
  <p class="eyebrow">Learning Notes · Seri AI Agent</p>
  <h2>Agent itu punya <span class="hl">tujuan</span></h2>
  <p class="body">Bukan cuma menjawab, tapi mengambil beberapa langkah.</p>
  <div class="flow"><!-- maksimal 5 node: Tujuan, Cari data, Analisis, Usulan --></div>
  <p class="source">Sumber: dokumentasi resmi (isi tautan)</p>
  <footer>@zah.learn · 03 / 10</footer>
</section>
```
```css
.slide { width:1080px; height:1350px; background:#F8F7F2; color:#252831;
  padding:88px 96px 72px; font-family:'Plus Jakarta Sans',sans-serif; }
.hl { background:#BCA8E8; white-space:nowrap; }
.source { font-size:19px; }
```

## Aturan diagram
Maksimal 5 node, satu arah baca, satu node berwarna mint, label node maksimal 3 kata, satu ikon per node, tanpa logo merek asli.

## Render
Tulis HTML ke file, buka dengan Chrome (Playwright) lewat `file://`, tunggu `document.fonts.ready`, lalu screenshot per slide. Simpan pembuat slide sebagai tiga berkas: komponen, isi, dan render, supaya revisi cukup mengganti teks.

## Cek otomatis
Teks tidak melebihi kotak (`scrollHeight <= clientHeight`), sorotan tidak keluar dari margin kanan, font benar-benar termuat.
