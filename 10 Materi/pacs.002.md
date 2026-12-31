---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 373
halaman_akhir: 405
msg_def: "pacs.002.001.10"
biz_svc: "swift.cbprplus.04"
---

# pacs.002

**Apa tepatnya yang dikonfirmasi bank?**

`pacs.002.001.10` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[pain.002]] · [[pacs.004]] · [[Status]] · [[Setelmen]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.002|Seluruh halaman 373–405]]

## Respons per ruas

Status mengarah ke penginstruksi sebelumnya untuk pesan antarbank. Penerusan dapat menghasilkan laporan pada lebih dari satu ruas. Tentukan pesan asli yang dirujuk sebelum memperbarui tampilan nasabah.

[[Sumber pacs.002#H0373|Baca h. 373–376]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=373|PDF 373]]

## Identitas dan korelasi

Beri ID dan waktu pada laporan sendiri. Cari Original Group Information untuk ID dan jenis pesan yang dilaporkan. Referensi asli lain mempersempit ke transaksi. Simpan laporan yang belum menemukan induk agar bisa dicocokkan saat induk datang.

[[Sumber pacs.002#H0377|Baca h. 377–382]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=377|PDF 377]]

Istilah · [[Istilah Laporan dan pengecualian#Original Group Information|Original Group Information]] · [[Istilah Laporan dan pengecualian#Original|Original]]

## Status dan alasan

TxSts menjelaskan tahap. Reason memberi alasan. Contohnya RJCT dengan AC04 berarti rekening ditutup. Jika NARR digunakan di konteks ini, keterangan tambahan diperlukan. Pelaporan RJCT wajib menurut h.385, status lain berdasarkan kesepakatan. Diagram menunjukkan urutan logis yang mungkin.

[[Sumber pacs.002#H0383|Baca h. 383–385]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=383|PDF 383]]

Istilah · [[Istilah Laporan dan pengecualian#NARR|NARR]]

## Menyelidiki penolakan

Gunakan indeks [[Kode alasan]] untuk membedakan rekening salah, rekening ditutup, kekurangan dana dan masalah lain. Kode penolakan dipilih karena kegagalan spesifik. Simpan kode asli walau aplikasi menampilkan penjelasan Indonesia.

[[Sumber pacs.002#H0386|Baca h. 386–392]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=386|PDF 386]]

## Menunggu

PDNG berarti pemeriksaan belum selesai. Catat alasan, siapa memegang pekerjaan susulan dan kapan perlu ditinjau. Effective Interbank Settlement Date menerangkan tanggal aktual. Pasangan agen pada status mengikuti arah laporan.

[[Sumber pacs.002#H0393|Baca h. 393–395]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=393|PDF 393]]

Istilah · [[Istilah Instruksi dan uang#Effective Interbank Settlement Date|Effective Interbank Settlement Date]] · [[Istilah Instruksi dan uang#Interbank Settlement Date|Interbank Settlement Date]] · [[Istilah Instruksi dan uang#Settlement|Settlement]] · [[Istilah Struktur dan aturan#Date|Date]]

## Pembaruan dan penolakan

Buat garis waktu untuk beberapa laporan atas pembayaran sama. Pada penolakan pacs.008 atau core periksa ruas mana belum diselesaikan dan mana sudah. Laporan negatif pada ruas hilir tidak menghapus entri yang sudah dibukukan di hulu.

[[Sumber pacs.002#H0396|Baca h. 396–399]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=396|PDF 396]]

Istilah · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Instruksi dan uang#Core|Core]]

## Kegagalan cover

Jika rekening ditutup sebelum cover tiba, jalur langsung dapat ditolak. Dana yang kemudian tiba dan telah diselesaikan perlu dikembalikan. Pada variasi INDA yang belum selesai, cover masih bisa ditolak. Status dua jalur harus disimpan sendiri-sendiri.

[[Sumber pacs.002#H0400|Baca h. 400–401]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=400|PDF 400]]

Istilah · [[Istilah Instruksi dan uang#Cover|Cover]] · [[Istilah Instruksi dan uang#INDA|INDA]]

## Debit langsung

Bandingkan status pacs.010 dan pacs.003 ketika pendebitan berhasil atau gagal. Cari rekening mana yang dicoba didebit dan bukti penyelesaian. Jawaban untuk pemrakarsa asli bisa memerlukan pain.002 tersendiri.

[[Sumber pacs.002#H0402|Baca h. 402–405]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=402|PDF 402]]

Istilah · [[Istilah Bahasa pembayaran#pain|pain]] · [[Istilah Bahasa pembayaran#pacs|pacs]]

Lihat [[Indeks skenario#pacs.002|pembahasan kasus per halaman]] untuk bab ini.
