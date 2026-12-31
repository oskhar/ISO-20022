---
tags:
  - cbpr/referensi
edisi: "SR 2026"
---

# Pemetaan MT dan MX

**Gunakan perbandingan untuk belajar arti.** Pemetaan satu arah tidak menjamin informasi dapat dipulihkan pada arah sebaliknya. Format tujuan bisa lebih sempit, pilihan bisa bergantung pada jenis MT serta pasar, dan data wajib baru bisa tidak tersedia di masukan.

## Panduan orientasi

| Sumber lama | Konsep yang perlu dicari | Rujukan |
|---|---|---|
| MT 101 | Permintaan transfer, pemrakarsa dan agen penerus dalam pain.001 | [[Sumber pain.001#H0043\|h. 43]] |
| MT 104 | Penagihan debit langsung, mandat dan kreditur pada pain.008 | [[Sumber pain.008#H0143\|h. 143]] |
| 50a dan 59a pembayaran nasabah | Debtor dan Creditor serta rekening masing-masing, periksa opsi | [[Sumber Fondasi#H0012\|h. 12]], [[Sumber pacs.008#H0233\|h. 233]] |
| 52a, 56a, 57a | Agen pembayar, perantara dan agen penerima menurut konteks | [[Sumber Fondasi#H0012\|h. 12]], [[Sumber pacs.008#H0225\|h. 225]], [[Sumber pacs.008#H0234\|h. 234]] |
| 53a, 54a, 55a | Peran penggantian dana pada jalur terkait | [[Sumber Fondasi#H0012\|h. 12]], [[Sumber pacs.008#H0206\|h. 206]] |
| 20 | Bandingkan dengan InstrId pada pacs.008, jangan samakan dengan semua MsgId | [[Sumber pain.001#H0050\|h. 50]], [[Sumber pacs.008#H0209\|h. 209]] |
| 32A | Tanggal nilai, mata uang, nominal antarbank menjadi data berbeda | [[Sumber pacs.008#H0212\|h. 212]] |
| 33B | Mata uang dan jumlah instruksi sebelum biaya | [[Sumber pain.001#H0076\|h. 76]] |
| 71A BEN, OUR, SHA | CRED, DEBT, SHAR sesuai profil | [[Sumber pacs.008#H0215\|h. 215]] |
| 71F dan 71G | Rincian biaya dan agen terkait | [[Sumber pacs.008#H0216\|h. 216]] |
| 72 dengan INS | Riwayat agen penginstruksi | [[Sumber pacs.008#H0222\|h. 222]] |
| MT 202 COV urutan B | Data transfer nasabah dasar pada pacs.009 COV | [[Sumber pacs.009 COV#H0364\|h. 364]] |
| MT 942 | Laporan aktivitas intrahari dengan perhatian pada ukuran dan halaman | [[Sumber camt.052#H0561\|h. 561]] |
| MT 940 | Rekening koran dengan urutan, saldo dan mutasi | [[Sumber camt.053#H0600\|h. 600]] |
| MT 935 | Pemberitahuan terkait suku bunga, bandingkan elemen statement | [[Sumber camt.053#H0601\|h. 601]] |
| MT 900 dan 910 | Konfirmasi debit dan kredit, bandingkan camt.054 | [[Sumber camt.054#H0675\|h. 675]], [[Sumber camt.054#H0676\|h. 676]] |
| MT 190 dan 290 | Pemberitahuan biaya | [[Sumber camt.105#H0854\|h. 854]] |
| MT 191 dan 291 | Permintaan biaya | [[Sumber camt.106#H0895\|h. 895]] |

## Membaca MT 940 dari statement

- ID statement menjadi acuan untuk bidang 20. Identitas rekening untuk 25a. Nomor dan urutan halaman berhubungan dengan 28C. Periksa aturan pengelola saat memilih nomor legal atau lainnya.
- OPBD awal berkaitan dengan 60F. OPBD bertanda INTM pada halaman lanjutan berkaitan dengan 60M.
- CLBD sementara dengan INTM berkaitan dengan 62M. Penutup final berkaitan dengan 62F. Entry berkaitan dengan 61. Batas jumlah entri contoh [[Sumber camt.053#H0600|h. 600]] berkaitan dengan ukuran terjemahan dasar, jangan menjadikannya batas universal ISO.
- Satu entri dapat memiliki rincian tambahan di format baru. Periksa apa yang terpotong pada penerjemahan. Simpan dokumen asli untuk menyelesaikan pertanyaan kemudian.

## Sistem kliring pada tabel h.26

Peta baca dari [[Sumber Fondasi#H0026|h. 26]]. Gunakan versi daftar kode yang sesuai untuk aplikasi. **SW memiliki dua kemungkinan di Swiss** sehingga tabel terjemahan yang hanya memakai kode MT sebagai kunci akan kehilangan satu entri.

| Pasar | Kode MT | Identifikasi ISO |
|---|---|---|
| Australia | AU | AUBSB |
| Austria | AT | ATBLZ |
| Kanada | CC | CACPA |
| Tiongkok | CN | CNAPS |
| Jerman | BL | DEBLZ |
| Yunani | GR | GRBIC |
| Hong Kong | HK | HKNCC |
| India | IN | INFSC |
| Irlandia | IE | IENCC |
| Italia | IT | ITNCC |
| Jepang | JP | JPZGN |
| Selandia Baru | NZ | NZNCC |
| Polandia | PL | PLKNR |
| Portugal | PT | PTNCC |
| Rusia | RU | RUCBC |
| Afrika Selatan | ZA | ZANCC |
| Spanyol | ES | ESNCC |
| Swiss, kode BC | SW | CHBCC |
| Swiss, kode SIC | SW | CHSIC |
| Taiwan | TW | TWNCC |
| Inggris | SC | GBDSC |
| Amerika Serikat, peserta CHIPS | CP | USPID |
| Amerika Serikat, routing number | FW | USABA |

## Latihan kehilangan data

Ambil contoh nama panjang dan alamat di [[Sumber pacs.008#H0233|h. 233]]. Pisahkan nama, jalan, nomor rumah, kode pos, kota, negara, identitas pribadi dan IBAN. Ubah ke sejumlah baris yang terbatas, lalu coba pulihkan. Bila bagian nama dipotong, dua orang berbeda bisa terlihat sama. Perubahan karakter khusus menjadi titik juga dapat membuat dua nilai bertabrakan. Gunakan data asli untuk verifikasi, tandai transformasi yang kehilangan makna dan arahkan kasus ambigu untuk diperiksa.

Kembali ke [[Aturan yang berubah menurut pesan]] dan [[Rekonsiliasi]].
