---
tags:
  - cbpr/ujian
edisi: "SR 2026"
---

# Jalur ujian

**Jalur prioritas yang dipilih** adalah *ISO 20022 and CBPR+ phase 1 messages Certification Exam*. Nama ujian pengguna belum ditentukan lebih khusus. [Katalog pelatihan Swift](https://www.swift.com/swift-training-catalogue/iso-20022-and-cbpr-phase-1-messages-certification-exam) menyebut enam kelompok di bawah serta kemampuan menemukan aturan, mengikuti perubahan dan menilai dampak operasional. Periksa katalog untuk edisi ujian yang akan diikuti. SR 2026 adalah edisi handbook dan belum tentu identik dengan edisi ujian yang tersedia.

| Pokok | Target kemampuan | Halaman awal |
|---|---|---|
| [[head.001]] | Memilih profil dan menjelaskan identitas serta duplikasi | [[Sumber head.001#H0027\|h. 27]] |
| [[pacs.008]] dan [[pacs.008 STP]] | Menalar peran, biaya, urutan agen dan metode | [[Sumber pacs.008#H0192\|h. 192]] |
| [[pacs.009 core]], [[pacs.009 COV]], [[pacs.009 ADV]] | Membedakan kepentingan, data dasar dan jalur pendanaan | [[Sumber pacs.009 core#H0260\|h. 260]] |
| [[pacs.002]] | Menjelaskan cakupan status beserta alasan | [[Sumber pacs.002#H0373\|h. 373]] |
| [[pacs.004]] | Menentukan kapan mengembalikan dana dan bagaimana mengaitkan asal | [[Sumber pacs.004#H0406\|h. 406]] |
| [[camt.054]] | Menafsirkan mutasi, arah, status dan penerima notifikasi | [[Sumber camt.054#H0649\|h. 649]] |

## Latihan mandiri

Soal dibuat khusus untuk belajar. Jumlah, waktu dan ambang di sini adalah pilihan latihan. Rujukan [ringkasan sertifikasi Swift](https://www.swift.com/sites/default/files/files/certification-summary-iso-20022-and-cbpr-phase-1-messages.pdf) menjelaskan penggunaan soal pilihan ganda dan situasi bisnis. Tidak ada klaim bahwa soal ini pernah dipakai Swift.

| Sesi | Fokus | Setelah menjawab |
|---|---|---|
| [[Simulasi A]] | Dasar, header, pacs.008 | [[Pembahasan A]] |
| [[Simulasi B]] | pacs.009, status, return dan notifikasi | [[Pembahasan B]] |
| [[Simulasi C]] | Pendalaman lintas handbook di luar fokus utama | [[Pembahasan C]] |
| [[Simulasi D]] | Soal kasus berbahasa Inggris | [[Pembahasan D]] |

Gunakan 25–35 menit untuk 20 butir. Tiap jawaban tepat bernilai satu. Catat nilai persentase sebagai jumlah benar × 5. Sasaran lokal 17 dari 20 pada tiap sesi dan mampu menjelaskan ulang jawaban salah. Untuk menghindari hafalan huruf, ubah satu kondisi kasus dan terangkan kapan jawaban lain akan benar. Ulangi setelah dua hari.

## Cara membedah pertanyaan Inggris

1. Cari kata kerja. *Initiate* memulai, *advise* memberitahukan, *request* meminta, *report* melaporkan, *settle* menyelesaikan kewajiban, *return* mengembalikan dana.
2. Lingkari subjek. *Account servicer* mengelola rekening. *Account owner* memilikinya. *Instructed* menerima instruksi. *Instructing* mengirim.
3. Tandai waktu. *Already settled* berarti ruas selesai. *Pending* berarti masih menunggu. *Not yet booked* berarti belum dibukukan.
4. Pisahkan kekuatan kata. *Must* wajib, *should* anjuran atau harapan sesuai konteks, *may* dibolehkan. Periksa klasifikasi aturan di [[Sumber Fondasi#H0019|h. 19]]. Jangan mengandalkan satu kata tanpa konteks.
5. Tentukan bukti yang kurang. Soal yang baik menguji apakah kita menyadari batas kesimpulan.

## Ujian lisan untuk diri sendiri

- Gambarkan [[Kasus cover]] ketika dana tiba lebih dahulu. Jelaskan alasan tidak boleh memakai UETR sebagai satu-satunya batas unik.
- Jelaskan mengapa status ACSC dan keluhan “belum menerima dana” bisa sama-sama benar. Identifikasi rekening yang harus diperiksa.
- Diminta mengubah suatu validator karena nomor urut elektronik. Tunjukkan [[Sumber Panduan sumber#H0003|h. 3]], [[Sumber camt.052#H0564|h. 564]], [[Sumber camt.053#H0613|h. 613]], [[Sumber camt.054#H0663|h. 663]] dan cara memeriksa MyStandards.
- Buka [[Versi dan perubahan]]. Pilih satu perubahan dan jelaskan tiga dampak ke basis data, aturan validasi, serta uji regresi.

Catat hasil di [[Jurnal belajar]]. Lanjutkan [[Kartu ingatan]] dan [[Rencana belajar]].
