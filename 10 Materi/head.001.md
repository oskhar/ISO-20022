---
tags:
  - cbpr/head
edisi: "SR 2026"
halaman_awal: 27
halaman_akhir: 40
---

# head.001

**Bagaimana penerima memilih pengolah pesan?**

**Pelajari bersama**  [[Fondasi]] · [[Validasi]] · [[Idempotensi]]

[[Peta materi]] · [[Glosarium]] · [[Sumber head.001|Seluruh halaman 27–40]]

## BAH dan alfabet

Business Application Header memberi konteks sebelum isi bisnis diolah. Character Set dapat menjelaskan alfabet tambahan. Keberadaan bidang ini saja tidak memberi izin memakai alfabet tersebut pada layanan CBPR+.

[[Sumber head.001#H0027|Baca h. 27–28]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=27|PDF 27]]

Istilah · [[Istilah Struktur dan aturan#Character Set|Character Set]] · [[Istilah Bahasa pembayaran#CBPR+|CBPR+]]

## From dan To

Fr dan To menunjukkan pembuat dan pemroses dokumen bisnis. BIC diutamakan jika data tambahan bertentangan. Misalnya dua bank bertukar pacs.008 untuk dua nasabah. Nama nasabah ada di isi, sementara kedua bank menjadi pihak pada header.

[[Sumber head.001#H0029|Baca h. 29–30]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=29|PDF 29]]

Istilah · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Orang bank dan rekening#BIC|BIC]]

## Tiga pertanyaan tentang identitas

BizMsgIdr menjawab “kiriman mana”, cocokkan dengan MsgId untuk dokumen yang memakai Group Header itu. MsgDefIdr menjawab “jenis dan versi apa”, cocokkan dengan definisi Document. BizSvc menjawab “profil mana”. Gunakan pasangan dua yang terakhir untuk memilih aturan. Versi profil dapat naik tanpa versi pesan berubah. Lihat [[Matriks profil]].

[[Sumber head.001#H0031|Baca h. 31–34]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=31|PDF 31]]

Istilah · [[Istilah Instruksi dan uang#Group Header|Group Header]] · [[Istilah Struktur dan aturan#BizMsgIdr|BizMsgIdr]] · [[Istilah Struktur dan aturan#MsgDefIdr|MsgDefIdr]] · [[Istilah Struktur dan aturan#Document|Document]] · [[Istilah Struktur dan aturan#BizSvc|BizSvc]]

## Praktik pasar dan waktu

Market Practice belum direncanakan untuk CBPR+ menurut buku. Koordinasikan penggunaan dengan pengelola layanan. CreDt adalah waktu membuat header, simpan beserta offset. Jangan menyamakannya dengan tanggal efektif dana.

[[Sumber head.001#H0035|Baca h. 35–36]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=35|PDF 35]]

Istilah · [[Istilah Bahasa pembayaran#Market Practice|Market Practice]] · [[Istilah Bahasa pembayaran#CBPR+|CBPR+]] · [[Istilah Struktur dan aturan#CreDt|CreDt]]

## Tiga salinan dan satu kecurigaan

Pada pelaporan camt, COPY adalah salinan untuk pihak tambahan, DUPL duplikat laporan sebelumnya, CODU duplikat dari salinan. Cocokkan dengan isi jika digunakan. PssblDplct bernilai true meminta pemeriksaan pengolahan ulang. Ketiadaan tanda tidak menjamin kiriman baru. PDIndicator di header teknis merupakan sinyal terpisah.

[[Sumber head.001#H0037|Baca h. 37–38]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=37|PDF 37]]

Istilah · [[Istilah Struktur dan aturan#PDIndicator|PDIndicator]] · [[Istilah Struktur dan aturan#PssblDplct|PssblDplct]] · [[Istilah Bahasa pembayaran#camt|camt]]

## Prioritas dan asal

Prty bila dipakai mengikuti prioritas instruksi pacs yang sesuai. Related dapat memuat header asli. Contohnya pengembalian bisa dikirim ke pengolah cover berdasarkan layanan asal. Jangan menimpa identitas pesan baru dengan identitas di Related.

[[Sumber head.001#H0039|Baca h. 39–40]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=39|PDF 39]]

Istilah · [[Istilah Struktur dan aturan#Related|Related]] · [[Istilah Instruksi dan uang#Cover|Cover]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Struktur dan aturan#Prty|Prty]]
