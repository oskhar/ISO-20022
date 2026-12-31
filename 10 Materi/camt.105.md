---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 850
halaman_akhir: 871
msg_def: "camt.105.001.03"
biz_svc: "swift.cbprplus.01"
---

# camt.105

**Biaya apa yang diberitahukan bank?**

`camt.105.001.03` · `swift.cbprplus.01` · [[Matriks profil]]

**Pelajari bersama**  [[camt.105 MLP]] · [[camt.106]] · [[camt.053]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.105|Seluruh halaman 850–871]]

## Pemberitahuan

Pengelola rekening memberi tahu pemilik mengenai biaya, bunga atau penyesuaian yang sebelumnya belum diketahui. Bedakan pemberitahuan biaya satu transaksi ini dari permintaan agar bank lain membayar. Bandingkan dengan MT 190 dan 290.

[[Sumber camt.105#H0850|Baca h. 850–854]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=850|PDF 850]]

Istilah · [[Istilah Bahasa pembayaran#MT|MT]]

## Pemilik dan peminta

Catat ID, waktu, Charges Requestor, Charges Account dan pemiliknya. Jangan mengisi pemilik rekening dengan peminta biaya secara otomatis. Periksa hubungan rekening pada perjanjian yang sesuai.

[[Sumber camt.105#H0855|Baca h. 855–860]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=855|PDF 855]]

Istilah · [[Istilah Biaya cek dan administrasi#Charges Requestor|Charges Requestor]] · [[Istilah Biaya cek dan administrasi#Charges Account|Charges Account]]

## Catatan biaya

Charges Identification mengenali biaya. Record merujuk Underlying Transaction dan menjelaskan Total Charges Per Record serta Charge Breakdown per jenis. Hitung jumlah komponen dan nilai total secara terpisah. Dua komponen biaya dapat berkaitan dengan satu transaksi.

[[Sumber camt.105#H0861|Baca h. 861–866]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=861|PDF 861]]

Istilah · [[Istilah Biaya cek dan administrasi#Charges Identification|Charges Identification]] · [[Istilah Biaya cek dan administrasi#Underlying Transaction|Underlying Transaction]] · [[Istilah Biaya cek dan administrasi#Charge Breakdown|Charge Breakdown]] · [[Istilah Biaya cek dan administrasi#Total Charges|Total Charges]] · [[Istilah Laporan dan pengecualian#Underlying|Underlying]]

## Konteks asal

Debtor dan rekeningnya serta Debtor Agent dan rekening agen membedakan nasabah yang mendasari pembayaran dari bank yang memprosesnya. Data tersebut membantu penelusuran jika biaya muncul belakangan.

[[Sumber camt.105#H0867|Baca h. 867]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=867|PDF 867]]

Istilah · [[Istilah Orang bank dan rekening#Debtor Agent|Debtor Agent]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]] · [[Istilah Orang bank dan rekening#Agent|Agent]]

## Variasi

Perantara dapat memberi tahu biaya transfer, biaya bisa terkait penghentian cek, atau penggunaan kredit di luar fasilitas. Tentukan objek biaya terlebih dahulu. Jangan memaksa semua catatan memiliki induk pacs.008.

[[Sumber camt.105#H0868|Baca h. 868–871]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=868|PDF 868]]

Istilah · [[Istilah Bahasa pembayaran#pacs|pacs]]

Lihat [[Indeks skenario#camt.105|pembahasan kasus per halaman]] untuk bab ini.
