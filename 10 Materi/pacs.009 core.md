---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 260
halaman_akhir: 304
msg_def: "pacs.009.001.08"
biz_svc: "swift.cbprplus.04"
---

# pacs.009 core

**Kapan bank membayar untuk kepentingan lembaga keuangan?**

`pacs.009.001.08` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[pacs.009 ADV]] · [[pacs.009 COV]] · [[pacs.008]] · [[pacs.010]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.009 core|Seluruh halaman 260–304]]

## Transfer lembaga

Core memindahkan dana antarlembaga keuangan, misalnya bank memindahkan likuiditasnya. COV menopang transfer nasabah. ADV memberi pemberitahuan awal sebelum pembayaran core. Semuanya dapat memakai definisi pesan yang sama. Periksa BizSvc dan hubungan bisnis.

[[Sumber pacs.009 core#H0260|Baca h. 260–262]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=260|PDF 260]]

Istilah · [[Istilah Struktur dan aturan#BizSvc|BizSvc]] · [[Istilah Instruksi dan uang#Core|Core]] · [[Istilah Instruksi dan uang#ADV|ADV]] · [[Istilah Instruksi dan uang#COV|COV]]

## Kepala pesan

Identifikasi kiriman, waktu dan satu transaksi. Periksa Settlement Method dan Settlement Account terhadap bank yang mengelola rekening. Jangan mengambil COVE dari pemberitahuan awal dan menyalinnya begitu saja ke instruksi penyelesaian.

[[Sumber pacs.009 core#H0263|Baca h. 263–268]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=263|PDF 263]]

Istilah · [[Istilah Instruksi dan uang#Settlement Account|Settlement Account]] · [[Istilah Instruksi dan uang#Settlement Method|Settlement Method]] · [[Istilah Instruksi dan uang#Settlement|Settlement]] · [[Istilah Instruksi dan uang#COVE|COVE]]

## Transaksi

InstrId lokal, EndToEndId dan UETR memiliki jangkauan berbeda. Tambahkan identitas transaksi atau acuan kliring bila relevan. Baca jenis pembayaran, nominal antarbank, tanggal dan batas waktu. Untuk penyelesaian ADV perhatikan aturan pemetaan referensi di h.315.

[[Sumber pacs.009 core#H0269|Baca h. 269–274]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=269|PDF 269]]

Istilah · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Instruksi dan uang#InstrId|InstrId]] · [[Istilah Instruksi dan uang#UETR|UETR]] · [[Istilah Instruksi dan uang#ADV|ADV]]

## Perantara

Urutkan siapa sebelumnya memberi instruksi, siapa pasangan saat ini dan siapa yang masih harus dilewati. Pada setiap penerusan, cek ulang peran. Kehadiran perantara sendiri tidak menjadikan pesan itu COV.

[[Sumber pacs.009 core#H0275|Baca h. 275–278]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=275|PDF 275]]

Istilah · [[Istilah Instruksi dan uang#COV|COV]]

## Pihak dan rekening

Debtor dan Creditor adalah lembaga yang kepentingan dananya diwakili. Agen mereka dapat berbeda dari pemilik dana. Simpan rekening masing-masing berdasarkan pemilik serta pengelola, agar rekening koresponden tidak tertukar dengan rekening lembaga tujuan.

[[Sumber pacs.009 core#H0279|Baca h. 279–284]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=279|PDF 279]]

Istilah · [[Istilah Orang bank dan rekening#Creditor|Creditor]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]]

## Informasi operasional

Pisahkan petunjuk agen, tujuan transfer dan informasi pencocokan. Jika bank memerlukan tindakan khusus, periksa kemampuan profil dan tujuan instruksi sebelum memasukkannya sebagai narasi. H.286 meminta awalan /UDLC/ pada kemunculan terakhir Instruction Information yang tersedia untuk memuat kreditur dasar ADV saat core menyelesaikannya.

[[Sumber pacs.009 core#H0285|Baca h. 285–288]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=285|PDF 285]]

Istilah · [[Istilah Instruksi dan uang#Core|Core]] · [[Istilah Instrumen dan singkatan lanjutan#UDLC|UDLC]] · [[Istilah Instruksi dan uang#ADV|ADV]]

## Perjalanan pokok

Bandingkan pembayaran melewati sistem kliring, jalur terpisah dan pembayaran yang sudah diberitahukan. Pada pemecahan di h.291 masing-masing bagian memakai UETR baru. Pada kasus terakhir cari pesan ADV yang terkait sebelum membuat catatan penerimaan baru.

[[Sumber pacs.009 core#H0289|Baca h. 289–292]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=289|PDF 289]]

Istilah · [[Istilah Instruksi dan uang#UETR|UETR]] · [[Istilah Instruksi dan uang#ADV|ADV]]

## Permintaan biaya

Telusuri siapa meminta biaya, perantara pertama, kedua, atau bank penerima. Beberapa permintaan diteruskan. Penerus tidak otomatis menjadi pemilik tagihan. Cocokkan transaksi pokok dan permintaan biaya secara terpisah.

[[Sumber pacs.009 core#H0293|Baca h. 293–297]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=293|PDF 293]]

## Valuta dan efek

Pembayaran antarlembaga dapat menyelesaikan kontrak valuta atau sisi tunai transaksi efek. Pada contoh kustodian, bedakan pihak yang menyimpan aset dari peserta depository. Bandingkan dengan h.107–111 untuk melihat dampak pihak korporasi terhadap pemilihan pesan.

[[Sumber pacs.009 core#H0298|Baca h. 298–304]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=298|PDF 298]]

Lihat [[Indeks skenario#pacs.009 core|pembahasan kasus per halaman]] untuk bab ini.
