---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 649
halaman_akhir: 691
msg_def: "camt.054.001.08"
biz_svc: "swift.cbprplus.04"
---

# camt.054

**Bagaimana membaca notifikasi debit atau kredit?**

`camt.054.001.08` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[camt.052]] · [[camt.053]] · [[Rekonsiliasi]] · [[head.001]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.054|Seluruh halaman 649–691]]

## Fokus pada mutasi

Pengelola memberi tahu pemilik atau pihak berkuasa mengenai satu atau beberapa entri. H.650 mengizinkan beberapa notifikasi dalam satu InterAct dengan batas 100.000 byte, serta menganjurkan satu notifikasi per transaksi. Penerapannya berdasarkan kesepakatan bilateral dan profil RMA.

[[Sumber camt.054#H0649|Baca h. 649–652]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=649|PDF 649]]

Istilah · [[Istilah Bahasa pembayaran#Bilateral|Bilateral]] · [[Istilah Bahasa pembayaran#InterAct|InterAct]] · [[Istilah Bahasa pembayaran#RMA|RMA]]

## Penerima data

Identitas dan waktu pesan, Message Recipient, Original Business Query dan Additional Information menjelaskan pengiriman. Bedakan pihak penerima data dari Creditor pembayaran. Pihak berkuasa bisa menerima kabar tanpa menerima uang.

[[Sumber camt.054#H0653|Baca h. 653–658]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=653|PDF 653]]

Istilah · [[Istilah Laporan dan pengecualian#Original Business Query|Original Business Query]] · [[Istilah Laporan dan pengecualian#Additional Information|Additional Information]] · [[Istilah Laporan dan pengecualian#Message Recipient|Message Recipient]] · [[Istilah Orang bank dan rekening#Creditor|Creditor]] · [[Istilah Laporan dan pengecualian#Original|Original]]

## Unit notifikasi

Pisahkan identitas notifikasi dan halaman dari ID kiriman. H.663 menyebut Electronic Sequence Number opsional. Cara pakai dan pengaturan ulang disepakati kedua pihak. Hindari mewarisi syarat wajib dari camt.052 dan camt.053.

[[Sumber camt.054#H0659|Baca h. 659–663]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=659|PDF 659]]

Istilah · [[Istilah Laporan dan pengecualian#Electronic Sequence Number|Electronic Sequence Number]] · [[Istilah Bahasa pembayaran#camt|camt]]

## Urutan lain

Reporting Sequence menjelaskan urutan pelaporan. Nomor legal, waktu notifikasi, cakupan, salinan dan sumber adalah dimensi berbeda. Urutkan berdasarkan konteks bisnis, simpan juga waktu sistem menerima data.

[[Sumber camt.054#H0664|Baca h. 664–669]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=664|PDF 664]]

Istilah · [[Istilah Laporan dan pengecualian#Reporting Sequence|Reporting Sequence]]

## Rekening dan ringkasan

Identifikasi rekening utama dan terkait. Tinjau bunga serta ringkasan. Untuk menghitung saldo penutup gunakan laporan yang memuat saldo. Sebuah notifikasi kredit saja tidak mengungkap saldo awal atau semua aktivitas lain.

[[Sumber camt.054#H0670|Baca h. 670–674]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=670|PDF 670]]

## Arti satu entri

Nominal dibaca bersama CRDT atau DBIT pada rekening yang disebut. RvslInd menandai pembalikan dengan arah yang sudah berlawanan. Hanya BOOK dapat dibalik dengan indikator itu menurut h.677. Bedakan tanggal buku, tanggal nilai dan ketersediaan.

[[Sumber camt.054#H0675|Baca h. 675–677]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=675|PDF 675]]

Istilah · [[Istilah Laporan dan pengecualian#BOOK|BOOK]]

## Mengelompokkan entri

Validasi Bank Transaction Code sebagai kombinasi domain, keluarga dan subkeluarga. Cari rincian nilai awal, perbedaan mata uang, biaya, bunga dan rujukan jika detail dikirim terpisah. Tahan kesimpulan bila data pendukung belum datang.

[[Sumber camt.054#H0678|Baca h. 678–682]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=678|PDF 678]]

Istilah · [[Istilah Laporan dan pengecualian#Bank Transaction Code|Bank Transaction Code]]

## Dari notifikasi ke transaksi

Entry Details opsional dan berulang. H.684 menampilkan Transaction Details wajib bila induk itu ada. Cari References, jumlah dan arah pada tingkat transaksi. UETR bila tersedia membantu menelusuri, tetapi rekening dan peran tetap diperlukan untuk membedakan ruas.

[[Sumber camt.054#H0683|Baca h. 683–687]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=683|PDF 683]]

Istilah · [[Istilah Laporan dan pengecualian#Transaction Details|Transaction Details]] · [[Istilah Laporan dan pengecualian#Entry Details|Entry Details]] · [[Istilah Laporan dan pengecualian#Entry|Entry]] · [[Istilah Instruksi dan uang#UETR|UETR]]

## Tiga latihan utama

Bandingkan kredit nasabah, transfer lembaga dan cover. Pada cover, kabar kredit rekening bank di koresponden mengonfirmasi pergerakan pada rekening tersebut. Periksa bukti lain sebelum menyatakan penerima akhir telah dikredit.

[[Sumber camt.054#H0688|Baca h. 688–691]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=688|PDF 688]]

Istilah · [[Istilah Instruksi dan uang#Cover|Cover]]

Lihat [[Indeks skenario#camt.054|pembahasan kasus per halaman]] untuk bab ini.
