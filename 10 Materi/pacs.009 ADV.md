---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 305
halaman_akhir: 333
msg_def: "pacs.009.001.08"
biz_svc: "swift.cbprplus.adv.04"
---

# pacs.009 ADV

**Mengapa memberi tahu lebih dini?**

`pacs.009.001.08` · `swift.cbprplus.adv.04` · [[Matriks profil]]

**Pelajari bersama**  [[pacs.009 core]] · [[pacs.009 COV]] · [[Identitas]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.009 ADV|Seluruh halaman 305–333]]

## Dua jam bisnis

Bank penerima mungkin menutup hari kerja sebelum dana sampai. Pemberitahuan awal memungkinkan perencanaan posisi kas. Tandai dana sebagai diperkirakan. Pembayaran core menyelesaikan kewajiban tersebut.

[[Sumber pacs.009 ADV#H0305|Baca h. 305–307]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=305|PDF 305]]

Istilah · [[Istilah Instruksi dan uang#Core|Core]]

## Kepala pemberitahuan

Identitas dan waktu milik pemberitahuan. Metode ditetapkan COVE di ADV ini. Agen penggantian dana membantu penerima mengetahui dari mana dana akan datang. COVE di sini tidak otomatis berarti pesan pendamping berprofil COV.

[[Sumber pacs.009 ADV#H0308|Baca h. 308–313]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=308|PDF 308]]

Istilah · [[Istilah Instruksi dan uang#COVE|COVE]] · [[Istilah Instruksi dan uang#ADV|ADV]] · [[Istilah Instruksi dan uang#COV|COV]]

## Kunci penghubung

InstrId ADV harus dibawa pada EndToEndId pacs.009 yang menyelesaikannya. Misalnya ADV mempunyai InstrId ADV17 dan EndToEndId TREASURY9. Cari ADV17 di EndToEndId pembayaran core. Simpan kedua referensi secara terpisah.

[[Sumber pacs.009 ADV#H0314|Baca h. 314–316]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=314|PDF 314]]

Istilah · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Instruksi dan uang#InstrId|InstrId]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Instruksi dan uang#Core|Core]] · [[Istilah Instruksi dan uang#ADV|ADV]]

## Perkiraan waktu dan jumlah

Baca layanan, mata uang, nilai dan tanggal serta permintaan waktu. Perbedaan zona waktu adalah alasan penting mencatat waktu pemberitahuan dan waktu realisasi secara terpisah.

[[Sumber pacs.009 ADV#H0317|Baca h. 317–319]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=317|PDF 317]]

## Para pihak

Pasangan pengirim dan penerima ADV belum tentu pasangan pada tiap ruas pembayaran dana. Baca pihak, agen dan rekening dari pesan masing-masing. Pertahankan tujuan dan instruksi yang relevan saat mencocokkan keduanya.

[[Sumber pacs.009 ADV#H0320|Baca h. 320–330]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=320|PDF 320]]

Istilah · [[Istilah Instruksi dan uang#ADV|ADV]]

## Uji kedatangan terbalik

Gambarkan langkah paralel pada dua contoh. Coba proses core lebih dulu. Saat ADV menyusul, kaitkan dengan dana yang sudah dicatat. Pembukuan kedua akan membuat posisi kas berlebih.

[[Sumber pacs.009 ADV#H0331|Baca h. 331–333]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=331|PDF 331]]

Istilah · [[Istilah Instruksi dan uang#Core|Core]] · [[Istilah Instruksi dan uang#ADV|ADV]]

Lihat [[Indeks skenario#pacs.009 ADV|pembahasan kasus per halaman]] untuk bab ini.
