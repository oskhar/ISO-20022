---
tags:
  - cbpr/kasus
edisi: "SR 2026"
---

# Rekonsiliasi

Rekonsiliasi berarti mencocokkan dua sumber bukti untuk menemukan selisih. Pertama cocokkan peristiwa dengan rekening yang benar. Berikutnya uji apakah angka keseluruhan masuk akal. Saldo yang pas saja belum membuktikan semua entri cocok. Dua kesalahan bisa saling menutupi.

## Satu laporan tiga halaman

Contoh latihan mengikuti pola [[Sumber camt.053#H0610|h. 610]]. Semua halaman untuk rekening X dalam EUR dengan Electronic Sequence Number 16. INTM adalah subtipe sementara.

| Halaman | Awal | Aktivitas BOOK | Akhir | Terakhir |
|---|---:|---|---:|---|
| 1 | OPBD 1.000 | CRDT 120 | CLBD INTM 1.120 | Tidak |
| 2 | OPBD INTM 1.120 | DBIT 40 | CLBD INTM 1.080 | Tidak |
| 3 | OPBD INTM 1.080 | DBIT 120 pembalikan halaman 1 | CLBD 960 | Ya |

Periksa 1.000 + 120 − 40 − 120 = 960. DBIT sudah menunjukkan tanda negatif bagi rekening pemilik. Membalik tanda sekali lagi karena RvslInd akan menghasilkan 1.200 yang salah. Bila halaman 3 datang lebih dahulu, kita sudah tahu nomor terakhir tetapi masih kekurangan halaman 1 dan 2.

## Kamus saldo

| Pasangan | Arti |
|---|---|
| OPBD dan CLBD | Saldo buku pembuka dan penutup |
| OPAV dan CLAV | Saldo tersedia pembuka dan penutup |
| ITBD dan ITAV | Saldo buku dan tersedia selama hari berjalan |
| PRCD | Saldo buku penutup sebelumnya |
| FWAV | Saldo tersedia pada waktu mendatang |
| INFO | Saldo untuk informasi |
| XPCD | Perkiraan jika transaksi yang diketahui terlaksana |

Cek daftar yang diizinkan per profil di [[Sumber camt.052#H0576|h. 576]] dan [[Sumber camt.053#H0625|h. 625]]. Untuk saldo debit gunakan tanda sesuai indikator saldonya. Bedakan pembukuan, tanggal nilai dan ketersediaan. Rumus saldo buku berlaku untuk entri lengkap pada rekening, mata uang dan periode yang sama.

## Algoritme pencocokan lokal

1. Kelompokkan pengelola, rekening, mata uang, jenis laporan, periode dan identitas laporan. Jaga cakupan nomor urut saat siklus diatur ulang.
2. Periksa halaman yang hilang, dua halaman dengan nomor sama tetapi isi berbeda, dan kecocokan saldo INTM. Simpan duplikat identik sebagai bukti penerimaan ulang.
3. Dalam satu entri periksa arah, jumlah, status dan referensi bank. Cari rincian transaksi jika ada. Hindari menjumlah entri induk dan rinciannya.
4. Temukan kandidat mutasi yang sama di [[camt.054]], [[camt.052]] dan [[camt.053]]. Utamakan referensi stabil yang dijamin penyedia dalam lingkup rekening. UETR membantu tetapi jumlah dan tanggal saja berisiko ambigu.
5. Cocokkan ke buku internal. Simpan hubungan banyak laporan dengan satu mutasi. Buat daftar selisih berupa laporan tanpa buku, buku tanpa laporan, nominal salah atau bukti bertentangan.
6. Minta laporan tambahan melalui [[camt.060]] bila tersedia. Jangan membukukan transaksi kedua hanya karena rekening koran tiba.

## Latihan penyelidikan

Dua kredit EUR 120 dengan referensi bank berbeda dan satu notifikasi tanpa referensi ditemukan. Meskipun total saldo cocok, pasangannya masih ambigu. Cari detail UETR, tanggal, pihak dan acuan tagihan. Tahan jika bukti tetap tidak cukup. Lihat [[Sumber camt.054#H0675|h. 675]]–[[Sumber camt.054#H0687|h. 687]] dan [[Praktikum backend]].
