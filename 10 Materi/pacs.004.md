---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 406
halaman_akhir: 451
msg_def: "pacs.004.001.09"
biz_svc: "swift.cbprplus.04"
---

# pacs.004

**Bagaimana mengembalikan dana yang sudah berpindah?**

`pacs.004.001.09` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[pacs.002]] · [[camt.056]] · [[camt.029]] · [[Kasus cover]] · [[Nominal]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.004|Seluruh halaman 406–451]]

## Gerakan dana balik

Payment Return merupakan instruksi pengembalian yang berkaitan dengan transaksi lama. Identifikasi ruas yang sudah selesai. Penolakan pada ruas lain dapat menjadi pemicunya. Jangan mengubah catatan saldo lama seolah pembayaran tidak pernah terjadi.

[[Sumber pacs.004#H0406|Baca h. 406–408]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=406|PDF 406]]

Istilah · [[Istilah Laporan dan pengecualian#Return|Return]]

## Kepala pengembalian

Buat MsgId, waktu dan informasi penyelesaian untuk arah balik. Tentukan rekening dan metode dari hubungan bank pada arah ini. Menyalin semua nilai dari pesan awal dapat menunjuk buku yang salah.

[[Sumber pacs.004#H0409|Baca h. 409–414]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=409|PDF 409]]

Istilah · [[Istilah Instruksi dan uang#MsgId|MsgId]]

## Identitas lama dan baru

Return Identification opsional mengenali pengembalian per ruas. Original Message Identification dan Name, Original EndToEndId, Original UETR, nilai serta tanggal antarbank lama membantu menemukan pembayaran. Satu transaksi dapat memiliki pengembalian parsial sehingga Original UETR saja tidak unik sebagai ID pengembalian.

[[Sumber pacs.004#H0415|Baca h. 415–418]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=415|PDF 415]]

Istilah · [[Istilah Laporan dan pengecualian#Return Identification|Return Identification]] · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Laporan dan pengecualian#Original|Original]] · [[Istilah Laporan dan pengecualian#Return|Return]] · [[Istilah Instruksi dan uang#UETR|UETR]]

## Jumlah kembali

Bedakan jumlah antarbank yang dikembalikan, tanggal baru, prioritas, Returned Instructed Amount wajib sebelum biaya dan kurs. Dalam pengembalian sebagian atas USD 100, instruksi balik USD 40 dapat sah. Jangan memaksa kedua angka identik.

[[Sumber pacs.004#H0419|Baca h. 419–421]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=419|PDF 419]]

Istilah · [[Istilah Laporan dan pengecualian#Returned Instructed Amount|Returned Instructed Amount]] · [[Istilah Instruksi dan uang#Instructed Amount|Instructed Amount]]

## Biaya pengembalian

H.422 menunjukkan CRED dan SHAR. DEBT dihapus pada profil ini. Bila menerima DEBT dari luar CBPR+, anjuran untuk penerusan adalah SHAR. Dokumentasikan keputusan transformasi dan simpan nilai sumber.

[[Sumber pacs.004#H0422|Baca h. 422–423]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=422|PDF 422]]

Istilah · [[Istilah Bahasa pembayaran#CBPR+|CBPR+]]

## Dua perspektif

Instructing Agent menunjuk pengirim sekarang. Return Chain menggambarkan peran pada perjalanan balik. Pihak yang dulu membayar menjadi penerima pengembalian dalam contoh biasa. Periksa siapa memulai return sebelum menyusun seluruh rantai.

[[Sumber pacs.004#H0424|Baca h. 424–427]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=424|PDF 424]]

Istilah · [[Istilah Orang bank dan rekening#Instructing Agent|Instructing Agent]] · [[Istilah Laporan dan pengecualian#Return Chain|Return Chain]] · [[Istilah Laporan dan pengecualian#Return|Return]] · [[Istilah Orang bank dan rekening#Agent|Agent]]

## Mengapa dikembalikan

Return Reason wajib. Originator dapat menjelaskan pemicu. Additional Information memperinci alasannya. Gunakan daftar alasan pengembalian, meski sebagian label sama dengan penolakan. Lihat [[Kode alasan]].

[[Sumber pacs.004#H0428|Baca h. 428–435]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=428|PDF 428]]

Istilah · [[Istilah Laporan dan pengecualian#Additional Information|Additional Information]] · [[Istilah Laporan dan pengecualian#Originator|Originator]] · [[Istilah Laporan dan pengecualian#Return|Return]]

## Potret sebelum dan sesudah

Original Transaction Reference menggambarkan peran pada pembayaran semula. Original UETR mengambil acuan asal. Contoh dua ruas sudah selesai dan satu ditolak menunjukkan bahwa pacs.002 dan pacs.004 dapat hadir dalam satu peristiwa bisnis.

[[Sumber pacs.004#H0436|Baca h. 436–437]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=436|PDF 436]]

Istilah · [[Istilah Laporan dan pengecualian#Original Transaction Reference|Original Transaction Reference]] · [[Istilah Laporan dan pengecualian#Original|Original]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Instruksi dan uang#UETR|UETR]]

## Utuh, sebagian, atau pembayaran baru

Bandingkan pengembalian ketika kredit penerima belum terjadi dan sesudah selesai. H.441 memperlihatkan sebagian. H.442 menunjukkan refund komersial berupa pembayaran baru, misalnya toko tidak bisa menyediakan barang. Tanyakan apakah ada proses return bank atau kesepakatan dagang baru.

[[Sumber pacs.004#H0438|Baca h. 438–442]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=438|PDF 438]]

Istilah · [[Istilah Laporan dan pengecualian#Return|Return]] · [[Istilah Laporan dan pengecualian#Refund|Refund]]

## Infrastruktur dan lembaga

Tandai batas tempat infrastruktur menyelesaikan ruas, lalu bedakan pengembalian transfer nasabah dan lembaga. Referensi pesan asal menentukan jenis instruksi yang sedang dikembalikan.

[[Sumber pacs.004#H0443|Baca h. 443–446]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=443|PDF 443]]

## Cover bermasalah

Cari jalur yang gagal, apakah nasabah sudah dikredit, dan di mana dana pendukung tertahan. H.451 memperlihatkan penolakan cover, pengembalian pada ruas terselesaikan, lalu permintaan pembatalan jalur langsung. Tiga tindakan menangani tiga keadaan.

[[Sumber pacs.004#H0447|Baca h. 447–451]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=447|PDF 447]]

Istilah · [[Istilah Instruksi dan uang#Cover|Cover]]

Lihat [[Indeks skenario#pacs.004|pembahasan kasus per halaman]] untuk bab ini.
