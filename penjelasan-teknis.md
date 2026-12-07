# Penjelasan teknis tiap modul

Pendamping `modul/`. Tiap modul dijelaskan dengan pola yang sama: apa itu, cara kerjanya, kenapa dibuat begitu, dan apa yang terjadi kalau salah.

## Prinsip di balik semua modul

AI itu cepat tapi bisa salah dengan nada yakin. Manusia lambat tapi bisa bertanggung jawab. Pembagian kerjanya: AI mengerjakan bagian yang banyak dan berulang (menulis, merender, memformat), manusia memegang tiga keputusan yang nggak bisa ditarik kembali: **fakta benar**, **boleh tayang**, dan **rahasia aman**. Setiap modul adalah penerapan dari pembagian itu.

## 00 Mulai: kode unik dan satu gerbang

**Apa itu.** Dua hal sederhana: setiap konten punya kode (misalnya AKN-001), dan ada satu orang yang berhak menyetujui.

**Cara kerja.** Kode dipakai di nama folder, naskah, jadwal, dan log, jadi satu kode selalu menunjuk ke satu konten dari ide sampai tayang. Satu pemegang persetujuan berarti ada satu titik di alur tempat semua konten harus lewat.

**Kenapa begitu.** Tanpa kode, konten ke-40 sudah susah dilacak: slide yang mana, caption yang mana, jadwal yang mana. Kode juga memungkinkan skrip mencocokkan file otomatis. Satu gerbang dipilih karena kalau persetujuan tersebar, tiap orang mengira orang lain sudah mengecek.

**Kalau salah.** Kode ganda membuat skrip menimpa atau menolak konten. Tanpa pemegang gerbang yang jelas, konten bisa tayang tanpa ada yang bertanggung jawab. Catat semua kode di satu indeks dan cek indeks itu sebelum memberi kode baru.

## 01 Brand dan suara: satu file yang dibaca semua AI

**Apa itu.** `BRAND.md`: audiens, nada, kata yang dipakai dan dilarang, warna, font, contoh kalimat bagus dan jelek, serta hal yang nggak boleh diklaim.

**Cara kerja.** AI nggak punya ingatan antar sesi, tiap sesi baru mulai dari nol. File ini adalah ingatan tertulisnya: sebelum menulis, AI disuruh membaca file ini dulu.

**Kenapa begitu.** Kalau aturan brand cuma ada di kepala atau di prompt yang diketik ulang, hasilnya beda-beda tiap sesi. Dengan satu file, kamu memperbaiki sekali dan semua sesi, juga semua model AI, ikut. Bagian "yang nggak boleh diklaim" paling penting: itu pagar pengaman terhadap janji hasil atau klaim bermasalah.

**Kalau salah.** Nada konten meleset dari brand. Aturannya: kalau caption meleset, perbaiki `BRAND.md`, bukan captionnya. Kalau cuma caption yang diperbaiki, masalah yang sama muncul lagi besok.

## 02 Ide dan naskah: pilar, format, dan klaim yang bisa ditunjuk sumbernya

**Apa itu.** Naskah dan caption untuk tiga format. Pilar topik (3 sampai 5) adalah tema besar yang berulang, supaya akun nggak melebar ke mana-mana.

**Cara kerja per format.**

- **Carousel:** slide 1 harus membuat orang berhenti menggulir (hook). Satu gagasan per slide, karena orang membaca sekilas. Akhiri dengan ajakan menyimpan, karena "simpan" adalah sinyal bahwa isinya berguna.
- **Reel:** ditulis untuk telinga, kalimat pendek, dihitung per detik. Naskah per detik ini nanti dipakai menyinkronkan video dan suara (modul 04).
- **Thread:** pembuka kuat, satu poin per balasan. Tiap balasan harus masih masuk akal kalau dibaca terpisah.

**Kenapa begitu.** Tiap platform punya cara orang membaca yang beda. Menyalin teks yang sama ke tiga format hasilnya datar. Tiga file (`naskah-dan-QC.md`, caption carousel, caption reel) dipisah supaya skrip dan QC tahu persis mana yang diperiksa dan mana yang diunggah.

**Kalau salah.** Klaim tanpa sumber lolos sampai ke QC dan menumpuk di sana. Karena itu verifikasinya: setiap klaim faktual harus bisa kamu tunjuk sumbernya sebelum lanjut.

## 03 Visual: HTML jadi PNG dan video

**Apa itu.** Slide dan video dibuat dari HTML, bukan digambar manual satu-satu.

**Cara kerja.** Warna dan font disimpan sebagai token (variabel) yang diambil dari `BRAND.md`. Tiap slide adalah halaman HTML yang memakai token itu, lalu diekspor jadi PNG pada ukuran yang pas (misalnya 1080x1350 untuk carousel). Untuk reel, HTML dianimasikan lalu direkam jadi video dengan ffmpeg (alat baris perintah untuk memproses video).

**Kenapa begitu.** Dengan HTML hasilnya deterministik: input yang sama selalu menghasilkan gambar yang sama. Ganti satu warna di token, semua slide ikut berubah. Ini yang membuat puluhan konten tetap seragam tanpa desainer. Gambar dari generator AI cenderung beda tiap kali dan susah dijaga konsisten.

**Kalau salah.** Teks terpotong atau terlalu kecil di ponsel. Selalu cek di ukuran ponsel, bukan di layar laptop. Gambar ringkasan urutan slide dibuat supaya kamu bisa review semua slide sekali lihat.

## 04 Voiceover: suara sinkron ke kata

**Apa itu.** Narasi dari text-to-speech (TTS), dipasang ke video.

**Cara kerja.** Naskah dikirim ke layanan TTS dan menghasilkan audio. Video lalu disesuaikan dengan stempel waktu kata: slide atau animasi berganti tepat saat kata terkait diucapkan.

**Kenapa begitu.**

- *Satu suara dipakai terus:* supaya akun terasa punya "orang" yang sama.
- *Video menyesuaikan suara, bukan sebaliknya:* kalau suara dipaksa melar atau menyusut agar pas dengan video, hasilnya terdengar nggak wajar. Menggeser slide jauh lebih aman.
- *Lafal ditulis sebagaimana dibaca:* TTS membaca teks apa adanya. Singkatan, nama domain, dan istilah teknis sering salah. Menulis ejaan bunyinya (fonetik) di prompt memperbaikinya. Cara paling cepat menemukan ejaan yang pas adalah mencoba beberapa sampel pendek.
- *Beri tahu bila suara AI:* soal kejujuran ke penonton, dan beberapa platform mewajibkannya.

**Kalau salah.** Angka atau istilah teknis terbaca keliru dan itu terbit. Karena itu: dengarkan penuh dengan telinga manusia. Satu take TTS memakai kredit, jadi uji dulu di sampel pendek, bukan di naskah penuh.

## 05 QC: dua alat dan status LOLOS

**Apa itu.** Pemeriksaan sebelum konten boleh masuk antrian.

**Cara kerja.** Ada dua alat:

- **Prompt QC:** menyuruh AI berperan sebagai editor yang skeptis, yang tugasnya mencari salah, bukan memuji.
- **Checklist fakta atau regulasi:** daftar fakta yang sudah diverifikasi ke sumber resmi, lengkap dengan sumber dan tanggal cek.

Hasilnya satu status per konten (`LOLOS` atau belum), dicatat di file konten. Skrip jadwal membaca status itu.

**Kenapa begitu.**

- *Prompt yang skeptis:* AI yang menulis cenderung membela tulisannya sendiri. Peran terpisah dengan tugas "cari salah" memberi sudut pandang berbeda.
- *Checklist dari sumber resmi:* AI bisa keliru soal angka atau nomor aturan dengan nada yakin. Checklist menggeser kebenaran ke dokumen yang kamu verifikasi sendiri, bukan ke ingatan AI.
- *Verifikasi berat sekali di sumber:* kalau semua konten diturunkan dari satu materi (misalnya e-book), fakta dicek sekali di materi itu. QC per konten lalu cukup mencocokkan ke checklist, jadi ringan dan cepat.
- *Status yang bisa dibaca mesin:* membuat gerbang di modul 06 bisa otomatis menolak konten yang belum lolos.

**Kalau salah.** Konten salah fakta terbit dan nggak bisa ditarik dari timeline orang. Ini kesalahan paling mahal di seluruh alur, makanya QC punya status tegas dan bukan sekadar "kayaknya aman".

## 06 Jadwal: dua langkah, satu gerbang

**Apa itu.** Perpindahan dari folder konten ke jadwal posting di alat penjadwal (misalnya Repliz).

**Cara kerja.**

1. **Setujui:** skrip memindahkan konten berstatus `LOLOS` ke folder `1 - Antrian`. Konten yang belum lolos ditolak.
2. **Jadwalkan:** skrip membuat `PREVIEW.html`, memeriksa kelengkapan (teks, media, jam), lalu berhenti dan menunggu kamu mengetik `YA`.
3. Setelah `YA`, skrip mengirim jadwal ke alat penjadwal. Hasilnya dipindah dari `Antrian` ke `Terjadwal`, lalu `Selesai`.

Untuk impor massal, jadwal disusun dalam xlsx: baris dengan nomor Post sama membentuk satu thread, kolom Schedule hanya diisi di post utama, dan kolom Delay (menit, kumulatif) mengatur jeda tiap balasan.

**Kenapa begitu.**

- *Pratinjau sebelum YA:* kamu melihat persis apa yang akan tayang, termasuk jam, bukan hanya membaca file mentah.
- *Mengetik YA adalah tindakan sengaja:* tombol "kirim" mudah kepencet. Mengetik kata khusus memaksa jeda berpikir.
- *AI tidak pernah mengetik YA atau memanggil API tulis:* kalau AI boleh, gerbangnya hilang. Aturan ini juga melindungi kamu dari kesalahan AI yang yakin dirinya benar.
- *Dijalankan di laptopmu:* kunci akses ke alat penjadwal hanya ada di sana, jadi AI di cloud memang nggak punya akses ke akun media sosialmu.
- *Jam tetap:* supaya perbandingan antar konten (A/B test) adil. Kalau jam berubah-ubah, kamu nggak bisa tahu apakah hasilnya karena kontennya atau karena jamnya.
- *Folder bertahap (Antrian, Terjadwal, Selesai):* status konten kelihatan dari lokasinya, nggak perlu database.

**Kalau salah.** Konten tayang di jam atau akun yang salah. Karena itu skrip menolak konten tanpa `LOLOS` dan ada pratinjau. Latihan: sengaja masukkan konten tanpa `LOLOS` dan pastikan skrip menolaknya.

## 07 Backup dan keamanan: apa yang boleh masuk GitHub

**Apa itu.** Pembagian tempat simpan berdasarkan jenis file, dan aturan untuk rahasia.

**Cara kerja.** Teks, skrip, dan skill (kecil dan penting) disimpan di repo GitHub private. Media berat (video, gambar) disimpan di Google Drive. Rahasia (`.env` berisi kunci akses dan ID akun) hanya ada di laptop dan pengelola kata sandi. File `.gitignore` memberi tahu Git mana yang tidak boleh ikut dicatat.

**Kenapa begitu.**

- *Git mengingat segalanya:* begitu sebuah kunci masuk riwayat commit, menghapusnya dari file nggak cukup. Kunci itu tetap ada di riwayat dan harus dianggap bocor lalu diganti.
- *`.gitignore` sebelum commit pertama:* mencegah masalah di atas, jauh lebih murah daripada membersihkannya.
- *Media berat di luar Git:* Git dirancang untuk teks. Video membuat repo membengkak dan lambat.
- *Repo kerja private:* isinya berisi struktur sistem dan nama konten. Yang dibagikan ke publik adalah panduan yang sudah dibersihkan dan memakai data fiktif, seperti repo ini.
- *`templates/env.example`:* berisi nama variabel tanpa nilai asli, supaya orang tahu apa yang perlu diisi tanpa melihat rahasiamu.

**Kalau salah.** Kunci bocor sehingga orang lain bisa menjadwalkan atau menghapus post di akunmu. Pindai pola kunci sebelum push, dan kalau ketemu, berhenti.

## Yang belum tercakup

Repo belum memuat tiga hal yang dipakai di praktik: rancangan A/B test (cerita inti dikalikan pola hook, diputar supaya adil), jam tayang tetap beserta alasannya, dan A/B log untuk membaca hasil. Ketiganya bisa jadi modul berikutnya dengan pola penjelasan yang sama.
