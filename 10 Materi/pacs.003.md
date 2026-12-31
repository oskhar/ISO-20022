---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 487
halaman_akhir: 527
msg_def: "pacs.003.001.08"
biz_svc: "swift.cbprplus.03"
---

# pacs.003

**Bagaimana bank menagih atas nama nasabah?**

`pacs.003.001.08` · `swift.cbprplus.03` · [[Matriks profil]]

**Pelajari bersama**  [[pain.008]] · [[pacs.010]] · [[pacs.002]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.003|Seluruh halaman 487–527]]

## Memisahkan dua permintaan

Penagih mengirim inisiasi ke banknya. Bank tersebut meminta bank pembayar mendebit nasabah. Arah instruksi berlawanan dengan manfaat ekonomi. Jika diminta membedakan dari pacs.010, periksa pihak yang mendasari tagihan.

[[Sumber pacs.003#H0487|Baca h. 487–489]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=487|PDF 487]]

Istilah · [[Istilah Bahasa pembayaran#pacs|pacs]]

## Setelmen

Header memuat identitas, waktu, jumlah transaksi dan informasi penyelesaian. H.493 menetapkan satu transaksi. INDA masuk akal bila bank penerima instruksi akan mendebit rekening. INGA berarti penyelesaian oleh penginstruksi telah terjadi. CLRG berada dalam konteks infrastruktur.

[[Sumber pacs.003#H0490|Baca h. 490–495]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=490|PDF 490]]

Istilah · [[Istilah Instruksi dan uang#INDA|INDA]] · [[Istilah Instruksi dan uang#INGA|INGA]] · [[Istilah Instruksi dan uang#CLRG|CLRG]]

## Tanggal dan nilai

Label UETR di h.497 menunjukkan 0..1. Periksa profil sebelum menyamakan dengan pacs.010. Ikuti identitas transaksi, instrumen, jumlah dan tanggal antarbank, prioritas serta waktu. Instructed Amount wajib pada h.502. Jika ada pertukaran mata uang dokumentasikan arah dan dasar kurs.

[[Sumber pacs.003#H0496|Baca h. 496–502]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=496|PDF 496]]

Istilah · [[Istilah Instruksi dan uang#Instructed Amount|Instructed Amount]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Instruksi dan uang#UETR|UETR]]

## Biaya dan izin

Penanggung biaya berbeda dari catatan nominal biaya. SLEV dihapus dalam profil ini. Requested Collection Date adalah tanggal diminta. Tinjau mandat dan identitas penagih dalam skema sebelum mengaitkan permintaan dengan rekening.

[[Sumber pacs.003#H0503|Baca h. 503–507]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=503|PDF 503]]

Istilah · [[Istilah Instruksi dan uang#Requested Collection Date|Requested Collection Date]] · [[Istilah Struktur dan aturan#Date|Date]] · [[Istilah Instrumen dan singkatan lanjutan#SLEV|SLEV]]

## Dua sisi

Mulai dari kreditur dan rekeningnya, lalu dua bank dan rekening bank masing-masing. Ultimate parties menyatakan pemilik manfaat atau kewajiban sebenarnya. Initiating Party menjelaskan pemrakarsa. Pengirim instruksi saat ini dapat berubah.

[[Sumber pacs.003#H0508|Baca h. 508–514]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=508|PDF 508]]

Istilah · [[Istilah Orang bank dan rekening#Initiating Party|Initiating Party]] · [[Istilah Orang bank dan rekening#Party|Party]]

## Debitur

Ikuti perantara ke pemilik rekening yang akan didebit. Bedakan pemilik tersebut dari Ultimate Debtor pada contoh. Kaitan mandat dengan rekening dan identitas pihak tetap perlu diperiksa walaupun pengirim adalah bank yang dikenal.

[[Sumber pacs.003#H0515|Baca h. 515–518]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=515|PDF 515]]

Istilah · [[Istilah Orang bank dan rekening#Ultimate Debtor|Ultimate Debtor]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]]

## Tujuan dan pencocokan

Pisahkan tujuan bisnis, detail regulator, alamat pencarian dokumen dan rincian langsung. Pakai struktur faktur bila didukung untuk menghindari salah cocok antara beberapa tagihan sama besar.

[[Sumber pacs.003#H0519|Baca h. 519–523]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=519|PDF 519]]

## Tiga keluaran

Pada h.525 pendebitan berhasil menghasilkan ACSC dan status dapat diteruskan sesuai perjanjian. H.526 rekening tertutup menghasilkan RJCT dengan alasan. H.527 pendebitan dapat diikuti pembayaran pacs.008. Jangan otomatis membuat transfer lanjutan untuk setiap sukses.

[[Sumber pacs.003#H0524|Baca h. 524–527]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=524|PDF 524]]

Istilah · [[Istilah Bahasa pembayaran#pacs|pacs]]

Lihat [[Indeks skenario#pacs.003|pembahasan kasus per halaman]] untuk bab ini.
