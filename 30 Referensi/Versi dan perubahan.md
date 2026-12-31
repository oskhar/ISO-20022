---
tags:
  - cbpr/referensi
edisi: "SR 2026"
---

# Versi dan perubahan

Acuan belajar adalah buku pengguna edisi Maret 2026, [[Sumber Panduan sumber#H0001|h. 1]]–[[Sumber Panduan sumber#H0003|h. 3]]. Log perubahan penting karena contoh, tabel dan teks hasil ekstraksi kadang masih membawa bentuk lama.

## Urutan verifikasi praktis

1. Tentukan layanan, tanggal berlaku, arah, definisi pesan dan BizSvc. Catat pula versi yang benar-benar diterima.
2. Buka [koleksi CBPR+ MyStandards](https://www2.swift.com/mystandards/#/c/cbpr/landing) sesuai [[Sumber Fondasi#H0017|h. 17]]. Akses dapat memerlukan akun. Perluas rincian dan periksa aturan formal, tekstual serta panduan. Jangan membangun spesifikasi final dari judul slide.
3. Untuk kode eksternal gunakan [daftar resmi ISO 20022](https://www.iso20022.org/catalogue/additional-content-messages/external-code-sets). Siklus pembaruannya terpisah dari skema. Periksa pula kombinasi Bank Transaction Code dan batas profil, [[Sumber Fondasi#H0021|h. 21]] dan [[Sumber camt.052#H0583|h. 583]].
4. Cek deskripsi layanan dan perjanjian dua pihak untuk hal seperti penerimaan laporan dan biaya. Jika sumber berbeda, catat pertanyaan spesifik dan konfirmasikan kepada pemilik aturan. Pertahankan versi lama untuk audit.
5. Uji pesan lama dan baru, periksa efek perubahan ke penyimpanan, pemetaan, penolakan, rekonsiliasi dan tampilan operasional. Catat tanggal aktivasi serta rencana pemulihan.

## Catatan perubahan yang berdampak ke kode

| Bukti | Dampak yang harus diperiksa |
|---|---|
| [[Sumber Panduan sumber#H0003\|h. 3]] dan [[Sumber Panduan sumber#H0005\|h. 5]], [[Sumber pacs.010#H0452\|h. 452]]–[[Sumber pacs.010#H0486\|h. 486]] | Margin collection digabung dalam pacs.010. Daftar isi masih menyebutnya terpisah. |
| [[Sumber Fondasi#H0024\|h. 24]], [[Sumber pain.001#H0058\|h. 58]], [[Sumber pacs.008#H0231\|h. 231]], [[Sumber pacs.009 core#H0286\|h. 286]] | Hapus asumsi alamat bebas murni sebagai pilihan CBPR+ saat pengisian alamat tersebut. Di [[Sumber pacs.009 core#H0286\|h. 286]] contoh lama dicoret tetapi muncul dalam ekstrak. |
| [[Sumber Fondasi#H0025\|h. 25]], [[Sumber pain.001#H0051\|h. 51]], [[Sumber pain.001#H0062\|h. 62]], [[Sumber pain.002#H0120\|h. 120]], [[Sumber pain.008#H0148\|h. 148]] | Bedakan waktu dengan offset dan tanggal bisnis. |
| [[Sumber head.001#H0033\|h. 33]]–[[Sumber head.001#H0035\|h. 35]], [[Sumber pacs.008 STP#H0259\|h. 259]] | Perbarui pasangan versi, cek profil STP dan jangan memakai nilai .05 ilustratif sebagai tabel aktif. Market Practice perlu koordinasi. |
| [[Sumber pain.001#H0069\|h. 69]], [[Sumber pacs.008#H0228\|h. 228]]–[[Sumber pacs.008#H0229\|h. 229]], [[Sumber camt.060#H0747\|h. 747]], [[Sumber camt.060#H0754\|h. 754]] | Tinjau Country of Residence bila berbeda dari negara alamat pos, serta penempatan pihak akhir. |
| [[Sumber pain.001#H0093\|h. 93]], [[Sumber pacs.008#H0242\|h. 242]] | Periksa perubahan rincian alamat pada Related Remittance Information. |
| [[Sumber pain.001#H0105\|h. 105]]–[[Sumber pain.001#H0111\|h. 111]], [[Sumber pacs.009 core#H0300\|h. 300]]–[[Sumber pacs.009 core#H0304\|h. 304]], [[Sumber camt.057#H0717\|h. 717]]–[[Sumber camt.057#H0718\|h. 718]] | Tambahkan uji pembayaran gabungan serta pihak yang terlibat pada transaksi efek. |
| [[Sumber pacs.008#H0214\|h. 214]], [[Sumber pacs.008#H0217\|h. 217]]–[[Sumber pacs.008#H0219\|h. 219]], [[Sumber pacs.004#H0421\|h. 421]], [[Sumber pacs.003#H0502\|h. 502]] | Instructed Amount atau Returned Instructed Amount wajib di konteks tersebut. |
| [[Sumber pacs.008#H0239\|h. 239]], [[Sumber pacs.008#H0253\|h. 253]], [[Sumber pacs.009 core#H0261\|h. 261]], [[Sumber pacs.009 COV#H0335\|h. 335]] | Tinjau petunjuk agen, kasus mata uang terbatas dan pembedaan core dengan COV. |
| [[Sumber camt.052#H0564\|h. 564]], [[Sumber camt.052#H0566\|h. 566]], [[Sumber camt.053#H0613\|h. 613]], [[Sumber camt.053#H0615\|h. 615]], [[Sumber camt.054#H0663\|h. 663]] | Nomor elektronik wajib untuk 052 dan 053. Bedakan dari nomor legal dan ketentuan 054. |
| [[Sumber camt.029#H0765\|h. 765]]–[[Sumber camt.029#H0795\|h. 795]], [[Sumber camt.055#H0798\|h. 798]]–[[Sumber camt.055#H0802\|h. 802]], [[Sumber camt.056#H0820\|h. 820]]–[[Sumber camt.056#H0847\|h. 847]] | Bandingkan jalur Stop and Recall dan serial. [[Sumber camt.056#H0821\|h. 821]] tidak memaksakan SRP untuk setiap transaksi dasar. |
| [[Sumber camt.029#H0782\|h. 782]], [[Sumber camt.029#H0784\|h. 784]], [[Sumber camt.056#H0834\|h. 834]], [[Sumber camt.056#H0836\|h. 836]] | Perubahan NARR dan INDM terbatas pada konteks terkait. Lihat juga [[Sumber camt.058#H0736\|h. 736]] dan [[Sumber camt.055#H0816\|h. 816]]. |
| [[Sumber camt.055#H0806\|h. 806]], [[Sumber camt.055#H0812\|h. 812]] | Periksa ulang aturan penugasan. Kalimat yang selalu mensyaratkan Creator agen pada camt.055 dicoret. Jangan menyamakan dengan [[Sumber camt.056#H0831\|h. 831]] pada camt.056. |
| [[Sumber camt.105#H0854\|h. 854]], [[Sumber camt.105#H0860\|h. 860]], [[Sumber camt.105 MLP#H0881\|h. 881]] | Periksa kembali pemetaan MT dan bedakan pemilik rekening biaya dari peminta. |
| [[Sumber camt.105#H0867\|h. 867]], [[Sumber camt.105 MLP#H0886\|h. 886]], [[Sumber camt.106#H0909\|h. 909]], [[Sumber camt.106 MLP#H0933\|h. 933]] | Petakan Debtor dan Debtor Account untuk catatan biaya ketika ada. |
| [[Sumber camt.106#H0900\|h. 900]], [[Sumber camt.106 MLP#H0933\|h. 933]] | Periksa Settlement Instruction termasuk pihak dan rekening untuk pembayaran biaya. |

## Ketika slide membingungkan

- [[Sumber pacs.008#H0215|h. 215]] membahas penghilangan SLEV dengan rujukan historis masa koeksistensi. Jangan menyimpulkan kebijakan aktif hanya dari tabel kode dasar.
- [[Sumber pacs.008#H0237|h. 237]] memuat sebutan pacs.009 dalam bagian pacs.008. Periksa jalur Creditor Account dalam profil yang sebenarnya.
- [[Sumber pacs.002#H0384|h. 384]] memberi definisi ACCP yang menyebut pemeriksaan teknis sudah berhasil, tetapi contoh pada baris sama menyebut sebelum validasi. Periksa definisi eksternal. Hindari mengubah contoh menjadi urutan wajib.
- [[Sumber camt.053#H0614|h. 614]] menyebut Reporting Sequence sebagai alternatif untuk mengidentifikasi urutan. Hasil itu tidak dengan sendirinya menghapus syarat kehadiran Electronic Sequence Number di [[Sumber camt.053#H0613|h. 613]].
- [[Sumber camt.054#H0677|h. 677]] menulis pilihan tanggal atau waktu wajib sementara kotak induknya Min 0. Bedakan wajib memilih ketika induk ada dengan wajib mengirim induknya.
- [[Sumber camt.057#H0701|h. 701]] menyebut belum ada proses pelaporan status camt.057 yang terdokumentasi dalam konteks tersebut. [[Sumber camt.025#H0543|h. 543]] dan [[Sumber camt.025#H0544|h. 544]] memberi contoh tanda terima aplikasi. Jangan mengasumsikan camt.025 otomatis selalu dikirim atau merupakan bukti dana masuk.
- [[Sumber camt.060#H0754|h. 754]] menyebut Account Owner wajib di teks. Angka Min di kotak tidak tercetak. Konfirmasi profil sebelum menurunkan syarat validasi.
- [[Sumber camt.029#H0797|h. 797]] dan [[Sumber camt.056#H0849|h. 849]] memuat sebutan pacs.008 dalam kasus berjudul pacs.009 ADV. Telusuri pesan asal yang sesungguhnya sebelum membuat aturan.
- [[Sumber camt.055#H0817|h. 817]] memakai c.55.2.2 dan [[Sumber camt.055#H0819|h. 819]] menampilkan c55.2.2. Keduanya menuju contoh debit langsung melalui infrastruktur.
- [[Sumber camt.105 MLP#H0873|h. 873]] dan [[Sumber camt.106 MLP#H0918|h. 918]] menyebut profil beberapa transaksi dalam kalimat rujukan tunggal. Gunakan [[Sumber camt.105#H0852|h. 852]], [[Sumber camt.106#H0893|h. 893]] dan tabel [[Sumber head.001#H0034|h. 34]] untuk membedakan layanan.
- [[Sumber camt.106 MLP#H0932|h. 932]] memakai deskripsi Type yang mengarah ke mata uang rekening, sementara [[Sumber camt.105#H0866|h. 866]] dan [[Sumber camt.106#H0908|h. 908]] membahas jenis biaya. Periksa definisi profil mlp terkait.
- [[Sumber camt.108#H0959|h. 959]] dan [[Sumber camt.109#H0979|h. 979]] memakai kata Request dan Report secara tertukar di kalimat pembatasan. Perhatikan arah utama 108 meminta dan 109 menjawab.
- [[Sumber admi.024#H1011|h. 1011]] menyebut narasi opsional dalam teks tetapi diagram bertuliskan Min 1. Batas maksimum tiga kali 2.000 karakter dapat dibaca. Minimum harus diverifikasi di profil.

## Lembar keputusan perubahan

Salin bagian ini ke [[Jurnal belajar]] saat menemukan ketidakcocokan.

- Profil, versi dan tanggal berlaku
- Jalur elemen, nilai contoh yang disamarkan dan pengirim
- Halaman, teks, tanda perubahan dan sumber aturan aktif
- Perbedaan hasil lama dengan hasil yang diharapkan
- Dampak pada nasabah, proses bank, laporan, versi lama dan penanganan manual
- Bukti uji positif dan negatif, penanggung jawab verifikasi dan keputusan

Lihat [[Matriks profil]], [[Kode alasan]] dan [[Validasi]].
