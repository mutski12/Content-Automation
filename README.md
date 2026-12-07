# Content Automation

Cara membuat konten media sosial dengan bantuan AI, dari ide sampai terjadwal, tanpa kehilangan kendali atas kualitas. Ditulis dari sistem yang dipakai sungguhan untuk akun edukasi pajak dan keuangan, lalu disederhanakan supaya bisa ditiru.

> **Status: draf.** Isi masih dalam peninjauan penulis. Semua contoh memakai data fiktif.

## Alur besar
```
ide -> naskah -> visual -> suara -> QC -> antrian -> jadwal -> backup
```
Prinsip utama: AI menyiapkan, **manusia yang menyetujui**. Tidak ada postingan yang terkirim tanpa persetujuan eksplisit.

## Modul
| # | Modul | Hasil |
|---|---|---|
| 00 | [Mulai](modul/00-mulai.md) | Gambaran alur dan struktur folder |
| 01 | [Brand dan suara](modul/01-brand-dan-suara.md) | Brand guide yang bisa dibaca AI |
| 02 | [Ide dan naskah](modul/02-ide-dan-naskah.md) | Naskah dan caption per format |
| 03 | [Visual](modul/03-visual.md) | Slide carousel dan reel |
| 04 | [Voiceover](modul/04-voiceover.md) | Narasi suara yang sinkron |
| 05 | [QC](modul/05-qc.md) | Prompt dan checklist pemeriksaan |
| 06 | [Jadwal](modul/06-jadwal.md) | Antrian, pratinjau, gerbang persetujuan |
| 07 | [Backup dan keamanan](modul/07-backup-dan-keamanan.md) | Repo, `.gitignore`, rahasia |

Penjelasan teknis (apa, cara kerja, kenapa, kalau salah) tiap modul ada di [penjelasan-teknis.md](penjelasan-teknis.md).

## Struktur folder yang disarankan
```
Konten/
  Drafts/   PJK-001_carousel_judul/ (naskah, caption, slide, reel)
  Jadwal/   1 - Antrian, 2 - Terjadwal, 3 - Selesai, _sistem
```
`_sistem` berisi skrip dan `.env`. Isinya tidak pernah masuk GitHub.

## Lisensi
Belum ditentukan, menunggu keputusan penulis.
