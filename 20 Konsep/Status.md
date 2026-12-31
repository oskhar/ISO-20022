---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Status

**Status selalu memiliki subjek.** Tanyakan apakah yang dilaporkan adalah penerimaan dokumen, instruksi pembayaran, penyelesaian satu ruas, pembukuan rekening atau kasus pembatalan.

## Status transaksi pembayaran

Tabel belajar dari [[Sumber pain.002#H0128|h. 128]]–[[Sumber pain.002#H0129|h. 129]] dan [[Sumber pacs.002#H0384|h. 384]]–[[Sumber pacs.002#H0385|h. 385]]. Tidak semua tahap akan dikirim. Pelaporan penolakan RJCT wajib di konteks yang dijelaskan. Pembaruan lain mengikuti kesepakatan. Simpan urutan per objek, jangan memaksa satu urutan linear untuk semua metode.

| Kode | Arti praktis | Yang masih perlu dicari |
|---|---|---|
| RCVD | Instruksi telah diterima | Hasil pemeriksaan |
| ACTC | Lolos autentikasi dan validasi teknis, sintaks serta semantik | Profil, dana, pelaksanaan |
| ACCP | Pemeriksaan teknis dan profil pelanggan berhasil menurut definisi | Bukti dana dan pelaksanaan |
| ACFC | Pemeriksaan dana otomatis positif setelah pemeriksaan sebelumnya | Pembukuan nyata |
| ACSP | Diterima untuk dieksekusi, penyelesaian dalam proses | Hasil penyelesaian |
| ACSC | Penyelesaian ruas sudah lengkap | Apakah ini juga rekening kreditur akhir? |
| ACCC | Penyelesaian pada rekening kreditur selesai | Rekening dan transaksi mana yang dimaksud? |
| ACWC | Diterima dengan perubahan | Apa yang berubah, misalnya tanggal? |
| ACWP | Diterima tanpa pembukuan pada rekening kreditur | Tindak lanjut kredit |
| ACIS | Instruksi cek diterima dan cek diterbitkan | Apakah cek sudah diuangkan? |
| CPUC | Kreditur sudah mengambil tunai | Acuan pencairan |
| PDNG | Pemeriksaan masih berlangsung | Alasan dan pembaruan selanjutnya |
| RJCT | Transaksi atau instruksi ditolak | Alasan dan dampak ke ruas lain |

[[Sumber pacs.002#H0384|h. 384]] memuat deskripsi contoh ACCP yang tidak selaras dengan definisi di kolom sebelahnya. Gunakan definisi dan periksa sumber kode aktif. Jangan menganggapnya bukti selesai.

## Status lain yang mirip

| Objek | Arti kode | Konteks |
|---|---|---|
| Permintaan aplikasi | ACPT diterima, PART sebagian, PDNG ditinjau, RJCT ditolak | [[camt.025]] [[Sumber camt.025#H0540\|h. 540]] |
| Kasus pembatalan | PDCR menunggu, RJCR ditolak, CNCL dibatalkan | [[camt.029]] [[Sumber camt.029#H0775\|h. 775]] |
| Penghentian cek | ACCP diterima, REJT ditolak dan perlu rincian | [[camt.109]] [[Sumber camt.109#H0994\|h. 994]] |
| Entri rekening | BOOK dibukukan, RvslInd menunjukkan pembalikan | [[camt.054]] [[Sumber camt.054#H0677\|h. 677]] |

## Mengapa mesin status tunggal gagal

Contoh yang konsisten pada jam 10.00 adalah ruas A → B sudah ACSC, ruas B → C belum selesai, kasus pembatalan PDCR dan rekening akhir belum dikredit. Jika kolom terakhir menimpa status sebelumnya menjadi “pending”, staf kehilangan bukti dana pada B.

Desain belajar menyimpan kejadian menurut (jenis objek, ID objek, sumber, waktu peristiwa, waktu diterima, kode, alasan). Bila ACCC tiba lebih dahulu lalu RCVD lama datang terlambat, simpan keduanya tanpa menurunkan status hanya karena urutan terima. Bila ada RJCT dan bukti BOOK untuk ruas yang tampak sama, periksa identitas, waktu, pembalikan dan kemungkinan salah kait. Jangan menyelesaikan konflik dengan urutan alfabet kode.

Baca [[Kode alasan]], [[pacs.002]], [[pain.002]], [[Rekonsiliasi]].
