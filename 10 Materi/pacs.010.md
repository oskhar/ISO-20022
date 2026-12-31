---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 452
halaman_akhir: 486
msg_def: "pacs.010.001.03"
biz_svc: "swift.cbprplus.04"
---

# pacs.010

**Bagaimana lembaga menagih lembaga lain?**

`pacs.010.001.03` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[pacs.009 core]] · [[pacs.002]] · [[pacs.003]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.010|Seluruh halaman 452–486]]

## Buku sendiri atau pembayaran

Direct Debit antarlembaga dapat memicu pemindahbukuan di satu bank atau pembayaran lewat pacs.009. Contoh penagihan margin menggunakan model yang sama. Margin adalah jaminan untuk menutup risiko kewajiban transaksi.

[[Sumber pacs.010#H0452|Baca h. 452–455]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=452|PDF 452]]

Istilah · [[Istilah Instruksi dan uang#Direct Debit|Direct Debit]] · [[Istilah Instrumen dan singkatan lanjutan#Margin|Margin]] · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]] · [[Istilah Bahasa pembayaran#pacs|pacs]]

## Dari grup ke kredit

Group Header mengenali pesan dan h.459 menetapkan satu transaksi. Credit Instruction menjelaskan sisi kredit yang diminta. Bedakan Credit Identification, jenis pembayaran, pengirim dan penerima instruksi serta perantara dari identitas tagihan individual.

[[Sumber pacs.010#H0456|Baca h. 456–464]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=456|PDF 456]]

Istilah · [[Istilah Instruksi dan uang#Credit Identification|Credit Identification]] · [[Istilah Instruksi dan uang#Credit Instruction|Credit Instruction]] · [[Istilah Instruksi dan uang#Group Header|Group Header]] · [[Istilah Instrumen dan singkatan lanjutan#Credit|Credit]]

## Penerima

Tentukan bank kreditur, rekening bank itu, pihak kreditur dan rekening penerima. Kesalahan menaruh nomor rekening pada tingkat agen dapat mengarahkan uang ke pembukuan yang salah.

[[Sumber pacs.010#H0465|Baca h. 465–467]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=465|PDF 465]]

## Perintah debit

InstrId lokal dibatasi 16 karakter, EndToEndId berasal dari sisi kreditur dan UETR di h.469 wajib. Identitas pembayaran, jenis, jumlah, tanggal dan permintaan waktu mendeskripsikan penagihan. Pisahkan tanggal diminta dari waktu proses aktual agar keterlambatan dapat dijelaskan.

[[Sumber pacs.010#H0468|Baca h. 468–474]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=468|PDF 468]]

Istilah · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Instruksi dan uang#InstrId|InstrId]] · [[Istilah Instruksi dan uang#UETR|UETR]]

## Sumber uang

Temukan debitur, rekening, bank pendebit serta petunjuk untuk bank tersebut. Purpose menjelaskan alasan dan remittance membantu mengaitkan dana dengan tagihan. Verifikasi hak penagihan secara terpisah.

[[Sumber pacs.010#H0475|Baca h. 475–480]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=475|PDF 475]]

Istilah · [[Istilah Instruksi dan uang#Purpose|Purpose]]

## Tiga hasil

Pembayaran lewat bank lain menghasilkan instruksi transfer lembaga. Pemindahbukuan internal dapat diselesaikan pada satu buku. Penolakan perlu dihubungkan ke tagihan sehingga pembayaran lanjutan tidak dimulai.

[[Sumber pacs.010#H0481|Baca h. 481–484]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=481|PDF 481]]

## Penagihan margin

Bandingkan tagihan margin yang sukses melalui pacs.009 dan yang ditolak. Gunakan jenis pesan yang sama dengan skenario debit lembaga lainnya. Jangan menambah profil margin berdasarkan judul lama pada daftar isi.

[[Sumber pacs.010#H0485|Baca h. 485–486]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=485|PDF 485]]

Istilah · [[Istilah Instrumen dan singkatan lanjutan#Margin|Margin]] · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]] · [[Istilah Bahasa pembayaran#pacs|pacs]]

Lihat [[Indeks skenario#pacs.010|pembahasan kasus per halaman]] untuk bab ini.
