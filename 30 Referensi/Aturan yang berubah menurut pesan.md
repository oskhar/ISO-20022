---
tags:
  - cbpr/referensi
edisi: "SR 2026"
---

# Aturan yang berubah menurut pesan

**Kesalahan berbahaya dalam pemrograman adalah memakai satu pemeriksa untuk semua bidang bernama sama.** Jadikan konteks profil, jalur, syarat dan edisi bagian dari definisi aturan. Tabel ini adalah pilihan perbedaan penting dari buku.

| Yang diperiksa | Konteks pertama | Konteks lain | Bukti |
|---|---|---|---|
| Referensi instruksi | pain.001 dapat memuat hingga 35 karakter | pacs.008 dibatasi 16 | [[Sumber pain.001#H0074\|h. 74]], [[Sumber pacs.008#H0209\|h. 209]] |
| Jenis jumlah | pain.001 memilih Instructed atau Equivalent | pacs.008 memerlukan Instructed | [[Sumber pain.001#H0076\|h. 76]], [[Sumber pacs.008#H0214\|h. 214]] |
| Penanggung biaya | Pada pain.001 pilih level pembayaran atau transaksi | Pada pacs.008 wajib di transaksi | [[Sumber pain.001#H0070\|h. 70]], [[Sumber pacs.008#H0215\|h. 215]] |
| Kode DEBT | Di pacs.008 memiliki syarat biaya prabayar | Di pacs.004 dihapus | [[Sumber pacs.008#H0216\|h. 216]], [[Sumber pacs.004#H0422\|h. 422]] |
| Pengiriman rincian | Dua blok Related Remittance dan Remittance dapat dipakai bersama di pain.001 dan pain.008 | Keduanya tidak boleh bersama di pacs.008 dan pacs.003 | [[Sumber pain.001#H0093\|h. 93]], [[Sumber pain.008#H0183\|h. 183]], [[Sumber pacs.008#H0242\|h. 242]], [[Sumber pacs.003#H0521\|h. 521]] |
| Rincian terstruktur | pacs.008 reguler mendukung bila syarat dipenuhi | Profil STP menyingkirkan pilihan ini | [[Sumber pacs.008#H0243\|h. 243]], [[Sumber pacs.008 STP#H0259\|h. 259]] |
| Rekening penerima | Pada tabel reguler opsional | Pada STP wajib | [[Sumber pacs.008 STP#H0259\|h. 259]] |
| COVE | pacs.008 didanai COV | pacs.009 ADV dilunasi oleh core | [[Sumber pacs.008#H0199\|h. 199]], [[Sumber pacs.009 ADV#H0312\|h. 312]] |
| Nomor elektronik | camt.052 dan 053 wajib | camt.054 opsional | [[Sumber camt.052#H0564\|h. 564]], [[Sumber camt.053#H0613\|h. 613]], [[Sumber camt.054#H0663\|h. 663]] |
| Pelaporan | 052 dan 053 dibatasi per laporan rekening sesuai uraian | 054 dapat memuat beberapa notifikasi | [[Sumber camt.052#H0551\|h. 551]], [[Sumber camt.053#H0598\|h. 598]], [[Sumber camt.054#H0650\|h. 650]] |
| NARR | Ada di contoh kode camt.055 | Dihapus pada konteks camt.056 di log | [[Sumber camt.055#H0816\|h. 816]], [[Sumber Panduan sumber#H0003\|h. 3]], [[Sumber camt.056#H0836\|h. 836]] |
| Creator | Kalimat pembatas pada 055 dicoret | Pada 056 tetap menyatakan agen di konteks CBPR+ | [[Sumber camt.055#H0812\|h. 812]], [[Sumber camt.056#H0831\|h. 831]] |
| Biaya beberapa transaksi | Profil biasa satu transaksi | mlp memuat beberapa Record dengan kesepakatan | [[Sumber camt.105#H0852\|h. 852]], [[Sumber camt.105 MLP#H0873\|h. 873]], [[Sumber camt.106#H0893\|h. 893]], [[Sumber camt.106 MLP#H0918\|h. 918]] |
| ACCP | Profil pelanggan diterima dalam status pembayaran | Penghentian cek diterima | [[Sumber pacs.002#H0384\|h. 384]], [[Sumber camt.109#H0994\|h. 994]] |
| Penolakan | RJCT untuk pembayaran | RJCR untuk pembatalan, REJT untuk cek | [[Sumber pacs.002#H0385\|h. 385]], [[Sumber camt.029#H0775\|h. 775]], [[Sumber camt.109#H0994\|h. 994]] |

## Ketika dua bagian sumber sama-sama penting

Perusahaan menggunakan jasa pemberitahuan faktur lewat surel sekaligus meminta rincian faktur dibawa dalam pembayaran. [[pain.001]] dapat membawa dua blok pada contoh tersebut. Saat bank membentuk [[pacs.008]], menyalin keduanya langsung melanggar eksklusivitas.

1. Simpan permintaan awal utuh dan kenali siapa yang memerlukan setiap bagian.
2. Tentukan bagian mana dilaksanakan sebagai jasa bank asal menurut kontrak dan bagian mana boleh masuk ke tujuan.
3. Bila kesepakatan mengharuskan kedua informasi sampai tetapi tidak ada jalur yang mendukung, minta penyelesaian sebelum meneruskan. Jangan membuang salah satunya tanpa jejak.
4. Uji kasus dua blok pada masing-masing profil serta transisinya. Pastikan keputusan dan hasil transformasi bisa dijelaskan.

Lihat [[Validasi]], [[Pemetaan MT dan MX]] dan [[Versi dan perubahan]].
