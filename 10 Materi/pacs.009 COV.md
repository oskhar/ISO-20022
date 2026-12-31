---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 334
halaman_akhir: 372
msg_def: "pacs.009.001.08"
biz_svc: "swift.cbprplus.cov.04"
---

# pacs.009 COV

**Bagaimana dana pendukung membawa konteks nasabah?**

`pacs.009.001.08` · `swift.cbprplus.cov.04` · [[Matriks profil]]

**Pelajari bersama**  [[pacs.008]] · [[pacs.009 core]] · [[pacs.009 ADV]] · [[Kasus cover]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.009 COV|Seluruh halaman 334–372]]

## Dua lapisan

Pada pacs.008 langsung, bank A dan D bertindak sebagai agen nasabah. Pada jalur dana COV mereka dapat menjadi debitur dan kreditur antarlembaga. Di dalam COV masih ada blok nasabah asal. Perubahan peran ini memungkinkan bank perantara memahami siapa yang mendasari transfer.

[[Sumber pacs.009 COV#H0334|Baca h. 334–338]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=334|PDF 334]]

Istilah · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Instruksi dan uang#COV|COV]]

## Menyelesaikan cover

Baca identitas, waktu, jumlah transaksi dan rekening penyelesaian. COVE ada pada instruksi langsung yang membutuhkan pendanaan. Ruas COV sendiri diselesaikan menggunakan INDA atau INGA di konteks h.343. Hindari membuat cover untuk cover.

[[Sumber pacs.009 COV#H0339|Baca h. 339–344]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=339|PDF 339]]

Istilah · [[Istilah Instruksi dan uang#Cover|Cover]] · [[Istilah Instruksi dan uang#INDA|INDA]] · [[Istilah Instruksi dan uang#INGA|INGA]] · [[Istilah Instruksi dan uang#COVE|COVE]] · [[Istilah Instruksi dan uang#COV|COV]]

## Hubungan referensi

EndToEndId pada COV berasal dari InstrId pacs.008 yang ditopang. Jangan otomatis menyalin EndToEndId nasabah. Pertahankan UETR transaksi. Periksa jenis, jumlah antarbank dan waktu terhadap jalur pendanaan.

[[Sumber pacs.009 COV#H0345|Baca h. 345–350]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=345|PDF 345]]

Istilah · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Instruksi dan uang#InstrId|InstrId]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Instruksi dan uang#UETR|UETR]] · [[Istilah Instruksi dan uang#COV|COV]]

## Lapisan bank

Bedakan tetangga saat ini, penginstruksi lama dan perantara tujuan. Debtor dan Creditor lapisan luar adalah lembaga keuangan. Rekening agen menggambarkan jalur pembukuan. Tulis jalur data lengkap saat menanyakan nama Debtor agar jelas lapisan mana.

[[Sumber pacs.009 COV#H0351|Baca h. 351–360]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=351|PDF 351]]

Istilah · [[Istilah Orang bank dan rekening#Creditor|Creditor]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]]

## Lapisan nasabah

Baca instruksi, tujuan dan informasi pencocokan di lingkup masing-masing. Underlying Customer Credit Transfer wajib mengandung Debtor, Debtor Agent, Creditor Agent dan Creditor. Cocokkan dengan pacs.008. Instruksi untuk bank kreditur dari blok dasar tidak harus disertakan menurut h.364.

[[Sumber pacs.009 COV#H0361|Baca h. 361–364]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=361|PDF 361]]

Istilah · [[Istilah Instruksi dan uang#Underlying Customer Credit Transfer|Underlying Customer Credit Transfer]] · [[Istilah Instruksi dan uang#Credit Transfer|Credit Transfer]] · [[Istilah Orang bank dan rekening#Creditor Agent|Creditor Agent]] · [[Istilah Orang bank dan rekening#Debtor Agent|Debtor Agent]] · [[Istilah Laporan dan pengecualian#Underlying|Underlying]]

## Variasi pendanaan

Ikuti posisi bank penerima terhadap korespondennya. Amati siapa mengelola rekening, bentuk pemberitahuan yang diterima dan kapan dana dapat dicocokkan dengan perintah langsung.

[[Sumber pacs.009 COV#H0365|Baca h. 365–368]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=365|PDF 365]]

## Rantai campuran

Pada gabungan serial dan cover tandai titik perubahan metode. Jangan menghitung ruas langsung dan ruas pendanaan sebagai dua transaksi nasabah. Pisahkan permintaan biaya agen penerima dari pokok yang didanai.

[[Sumber pacs.009 COV#H0369|Baca h. 369–372]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=369|PDF 369]]

Istilah · [[Istilah Instruksi dan uang#Serial|Serial]] · [[Istilah Instruksi dan uang#Cover|Cover]]

Lihat [[Indeks skenario#pacs.009 COV|pembahasan kasus per halaman]] untuk bab ini.
