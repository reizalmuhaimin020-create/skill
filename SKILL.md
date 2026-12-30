---
name: video-klasemen-orisinal
description: Buat video pendek vertikal (Shorts/Reels/TikTok) bergaya cerita klasemen atau eliminasi kompetisi, dengan desain orisinal dan pemeriksaan anti-plagiasi terhadap video referensi.
---

# Video klasemen orisinal

Meniru **format** (hook, data, twist, hasil, pertanyaan), bukan **isi** video orang lain.

## Alur
1. Kumpulkan data: acara, tanggal, nama peserta, angka, hasil. Cek fakta ke sumber resmi (cari di web). Angka yang tidak terverifikasi jangan dipakai; tanyakan ke pengguna.
2. Tulis narasi baru dari daftar fakta, **tanpa menyalin** kalimat referensi. Ubah sudut cerita (misal mulai dari yang tersingkir, selisih angka, atau keputusan juri), urutan adegan, hook, dan pertanyaan penutup.
3. Isi `naskah.json` (lihat `${CLAUDE_PLUGIN_ROOT}/skills/video-klasemen-orisinal/contoh/naskah.json`). Jenis adegan: `judul`, `peringkat`, `status`, `tanya`, `cerita` (2.5D, lihat di bawah).
   Tokoh: 8 desain bawaan, pilih dengan `"tokoh": 0-7` pada tiap peserta (daftar angka pada adegan `judul`); pakai nomor yang sama untuk orang yang sama. Keluarga: `"tokoh"` juga bisa `anak_laki`, `anak_perempuan`, `bapak`, `ibu`, `kakek`, `nenek`, `paman`, `bibi`.
   Jangan meniru karakter dari video referensi.
4. Watermark = nama kanal pengguna. Jangan pernah memakai watermark, logo, karakter, musik, suara, atau potongan video milik orang lain.
5. Render: `python "${CLAUDE_PLUGIN_ROOT}/skills/video-klasemen-orisinal/scripts/render.py" naskah.json hasil.mp4 [--suara vo.mp3]`
   Tanpa `--suara`, video hanya berisi nada latar buatan skrip. Dengan suara, atur `durasi` tiap adegan agar pas.
6. Jika ada video referensi, tulis teks narasinya ke `referensi.txt`, lalu:
   `python "${CLAUDE_PLUGIN_ROOT}/skills/video-klasemen-orisinal/scripts/cek_orisinal.py" naskah.json referensi.txt hasil.mp4 referensi.mp4`
   Jika GAGAL, tulis ulang atau ubah desain, render lagi, cek lagi.
7. Tonton cuplikan frame sebelum menyerahkan: teks tidak terpotong, angka dan nama benar.

## Adegan `cerita` (2.5D)
Contoh: `contoh/cerita-keluarga.json`. `latar`: `halaman`, `ruang_tamu`, `malam`. `kamera`: `dari`, `ke` (geser). Tiap tokoh: `id`, `x` (-300..300 di layar), `z` (1.1 dekat, 2 jauh), `ke` dan `jalan` (detik) untuk berjalan, `mood`, `bicara`, `mulai`, `sampai`.

Urutan kerja: tanya ide, tulis naskah, minta persetujuan, buat `python "${CLAUDE_PLUGIN_ROOT}/skills/video-klasemen-orisinal/scripts/storyboard.py" naskah.json storyboard.png`, minta persetujuan lagi, baru render.

## Batas yang harus disampaikan ke pengguna
Skor pemeriksa adalah perkiraan, bukan jaminan bebas klaim hak cipta atau lolos moderasi platform. Cuplikan acara TV, logo acara, dan foto peserta butuh izin. Sebut sumber data di deskripsi.

## Kebutuhan
Python, Pillow, numpy, ffmpeg.
