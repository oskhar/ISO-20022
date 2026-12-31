---
tags:
  - cbpr/pain
edisi: "SR 2026"
halaman_awal: 142
halaman_akhir: 189
msg_def: "pain.008.001.08"
biz_svc: "swift.cbprplus.03"
---

# pain.008

**Mengapa penagih dapat memulai debit?**

`pain.008.001.08` · `swift.cbprplus.03` · [[Matriks profil]]

**Pelajari bersama**  [[pain.002]] · [[pacs.003]] · [[pacs.010]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pain.008|Seluruh halaman 142–189]]

## Arah instruksi

Penagih meminta pendebitan berdasarkan mandat, yaitu persetujuan pihak yang akan didebit sesuai skema. Uang mengalir dari debitur ke kreditur. Bandingkan MT 104 dan urutan relay, lalu bedakan permintaan dari bukti debit.

[[Sumber pain.008#H0142|Baca h. 142–145]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=142|PDF 142]]

Istilah · [[Istilah Orang bank dan rekening#Relay|Relay]] · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]] · [[Istilah Bahasa pembayaran#MT|MT]]

## Asal dan otorisasi

Catat MsgId, waktu, otorisasi sesuai kesepakatan bilateral, jumlah transaksi, pemrakarsa dan penerus. H.150 memperbolehkan beberapa transaksi tetapi menganjurkan satu kecuali disepakati lain. Bandingkan [[Debit langsung dari awal]] dengan pembatasan pacs.003. Kewenangan mengirim pesan atas nama penagih berbeda dari izin mendebit rekening pembayar.

[[Sumber pain.008#H0146|Baca h. 146–153]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=146|PDF 146]]

Istilah · [[Istilah Bahasa pembayaran#Bilateral|Bilateral]] · [[Istilah Instruksi dan uang#MsgId|MsgId]] · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]] · [[Istilah Bahasa pembayaran#pacs|pacs]]

## Cara menagih

Identifikasi kelompok, metode wajib DD untuk debit langsung, pilihan pembukuan dan tanggal penagihan yang diminta. Batch Booking meminta kredit gabungan pada rekening penagih. Bila absen berlaku pembukuan kredit satu per satu dalam contoh profil ini.

[[Sumber pain.008#H0154|Baca h. 154–159]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=154|PDF 154]]

Istilah · [[Istilah Instruksi dan uang#Batch Booking|Batch Booking]] · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]] · [[Istilah Instrumen dan singkatan lanjutan#DD|DD]]

## Sisi penagih

Rekening kreditur menerima uang. Rekening Creditor Agent melayani hubungan bank. Jika biaya masuk rekening lain, simpan rekening biaya dan bila relevan agen pengelolanya. Memotong langsung dari tagihan bisa menghasilkan total yang salah.

[[Sumber pain.008#H0160|Baca h. 160–165]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=160|PDF 160]]

Istilah · [[Istilah Orang bank dan rekening#Creditor Agent|Creditor Agent]] · [[Istilah Orang bank dan rekening#Creditor|Creditor]] · [[Istilah Orang bank dan rekening#Agent|Agent]]

## Transaksi

Baca identitas, tipe pembayaran, jumlah instruksi dan penanggung biaya. SLEV tidak diizinkan pada pain.008 interbank CBPR+ di sini. Keberadaan kode di daftar dasar belum berarti boleh digunakan.

[[Sumber pain.008#H0166|Baca h. 166–170]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=166|PDF 166]]

Istilah · [[Istilah Bahasa pembayaran#CBPR+|CBPR+]] · [[Istilah Bahasa pembayaran#pain|pain]] · [[Istilah Instrumen dan singkatan lanjutan#SLEV|SLEV]]

## Mandat dan pemberitahuan

Mandate Related Information dapat menjelaskan nomor, tanggal dan tanda tangan mandat. Creditor Scheme Identification mengenali pihak penagih dalam skema. Pre Notification menunjukkan pemberitahuan terpisah tentang nominal dan waktu. Bukti pemberitahuan saja tidak memberikan kuasa.

[[Sumber pain.008#H0171|Baca h. 171–172]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=171|PDF 171]]

Istilah · [[Istilah Instruksi dan uang#Creditor Scheme Identification|Creditor Scheme Identification]] · [[Istilah Instruksi dan uang#Pre Notification|Pre Notification]] · [[Istilah Laporan dan pengecualian#Notification|Notification]] · [[Istilah Orang bank dan rekening#Creditor|Creditor]] · [[Istilah Struktur dan aturan#Related|Related]]

## Sisi pembayar

Pisahkan pemilik kewajiban akhir, agen pendebit, rekening agen, debitur dan rekeningnya. Periksa data mandat terhadap rekening yang sungguh didebit. Catat instruksi khusus bagi agen kreditur pada tempatnya.

[[Sumber pain.008#H0173|Baca h. 173–179]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=173|PDF 173]]

## Bukti untuk penagih

Purpose, pelaporan, pajak dan informasi faktur melayani penerima data berbeda. Pada pain.008 dua blok rincian bisa hadir bersama menurut h.183. Untuk mencocokkan tagihan rutin gunakan referensi periode yang jelas. ID mandat dapat sama pada beberapa penagihan.

[[Sumber pain.008#H0180|Baca h. 180–186]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=180|PDF 180]]

Istilah · [[Istilah Instruksi dan uang#Purpose|Purpose]] · [[Istilah Bahasa pembayaran#pain|pain]]

## Dua jalur

Gambar alur langsung dan lewat infrastruktur. Tandai kapan pain.008 diteruskan dan kapan bank mengubahnya menjadi instruksi antarbank. Gunakan pain.002 untuk menjawab lapisan inisiasi.

[[Sumber pain.008#H0187|Baca h. 187–189]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=187|PDF 187]]

Istilah · [[Istilah Bahasa pembayaran#pain|pain]]

Lihat [[Indeks skenario#pain.008|pembahasan kasus per halaman]] untuk bab ini.
