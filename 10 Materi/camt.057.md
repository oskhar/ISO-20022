---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 692
halaman_akhir: 718
msg_def: "camt.057.001.06"
biz_svc: "swift.cbprplus.04"
---

# camt.057

**Bagaimana bank mengetahui dana yang diharapkan?**

`camt.057.001.06` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[camt.025]] · [[camt.058]] · [[camt.054]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.057|Seluruh halaman 692–718]]

## Perkiraan penerimaan

Pemilik rekening atau kuasanya memberi tahu pengelola bahwa dana diperkirakan masuk. Arah ini terbalik dari pemberitahuan mutasi oleh bank. Simpan ekspektasi terpisah dari saldo.

[[Sumber camt.057#H0692|Baca h. 692–695]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=692|PDF 692]]

## Siapa mengirim

Identitas dan waktu pesan serta Message Sender menjelaskan siapa memberitahu. Cocokkan kewenangan terhadap rekening. Pemrakarsa notifikasi bisa berbeda dari pengirim dana yang akan datang.

[[Sumber camt.057#H0696|Baca h. 696–699]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=696|PDF 696]]

Istilah · [[Istilah Laporan dan pengecualian#Message Sender|Message Sender]]

## Apa yang diperkirakan

Catat Notification Identification, rekening, pemilik, pengelola, rekening terkait, total dan Expected Value Date. Bila tanggal lewat, tandai perlu pemeriksaan. Dana tidak boleh diciptakan dari perkiraan.

[[Sumber camt.057#H0700|Baca h. 700–706]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=700|PDF 700]]

Istilah · [[Istilah Laporan dan pengecualian#Expected Value Date|Expected Value Date]] · [[Istilah Laporan dan pengecualian#Notification|Notification]] · [[Istilah Laporan dan pengecualian#Value Date|Value Date]] · [[Istilah Struktur dan aturan#Date|Date]]

## Dari siapa

Debtor dan agennya, perantara serta rincian Item mempersempit pencocokan. Jika dua setoran sama besar, gunakan referensi item dan identitas pengirim sebelum memilih pasangan.

[[Sumber camt.057#H0707|Baca h. 707–711]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=707|PDF 707]]

Istilah · [[Istilah Orang bank dan rekening#Debtor|Debtor]] · [[Istilah Laporan dan pengecualian#Item|Item]]

## Nasabah, bank dan cover

Bedakan pembayaran biasa dan jalur dana pendukung. Tentukan rekening mana yang diharapkan menerima dana. Pemberitahuan dapat menunjuk dana cover milik bank, sementara transaksi dasarnya untuk nasabah.

[[Sumber camt.057#H0712|Baca h. 712–716]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=712|PDF 712]]

Istilah · [[Istilah Instruksi dan uang#Cover|Cover]]

## Efek

Bandingkan dana terkait efek dari perusahaan dengan dana dari lembaga keuangan. Tandai pihak ekonomi dan rekening kas tujuan. Bukti penerimaan uang dan penyelesaian efek perlu ditelusuri masing-masing.

[[Sumber camt.057#H0717|Baca h. 717–718]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=717|PDF 717]]

Lihat [[Indeks skenario#camt.057|pembahasan kasus per halaman]] untuk bab ini.
