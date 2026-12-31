---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 597
halaman_akhir: 648
msg_def: "camt.053.001.08"
biz_svc: "swift.cbprplus.04"
---

# camt.053

**Bagaimana memeriksa rekening koran?**

`camt.053.001.08` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[camt.052]] · [[camt.054]] · [[camt.060]] · [[Rekonsiliasi]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.053|Seluruh halaman 597–648]]

## Sumber pemeriksaan periode

Pengelola melaporkan entri yang dibukukan dan saldo pada waktu tertentu. Bandingkan contoh pemetaan MT 940 dan MT 935. Satu bidang lama dapat merangkum informasi yang kini punya beberapa elemen. Simpan bentuk asal sebelum mengubahnya.

[[Sumber camt.053#H0597|Baca h. 597–601]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=597|PDF 597]]

Istilah · [[Istilah Bahasa pembayaran#MT|MT]]

## Pengiriman

Identifikasi pesan dan waktu, penerima, acuan permintaan bisnis dan keterangan tambahan. Penerima laporan yang sah bisa pihak berkuasa. Simpan bukti hak akses dan ruang lingkup rekening secara terpisah.

[[Sumber camt.053#H0602|Baca h. 602–607]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=602|PDF 602]]

## Satu laporan logis

Statement dapat terpotong menjadi beberapa pesan mengikuti batas ukuran. Gunakan identitas rekening, laporan, urutan dan halaman. Periksa kesinambungan saldo penutup sementara ke saldo pembuka halaman berikut.

[[Sumber camt.053#H0608|Baca h. 608–612]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=608|PDF 608]]

Istilah · [[Istilah Laporan dan pengecualian#Statement|Statement]]

## Urutan

Electronic Sequence Number wajib dan sama pada semua halaman satu statement. Pisahkan nomor legal dan urutan pelaporan. Simpan rentang From To dan waktu dibuat. Dua laporan dicetak pada hari sama bisa meliputi periode berbeda.

[[Sumber camt.053#H0613|Baca h. 613–617]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=613|PDF 613]]

Istilah · [[Istilah Laporan dan pengecualian#Electronic Sequence Number|Electronic Sequence Number]] · [[Istilah Laporan dan pengecualian#Statement|Statement]]

## Asal dan akun

Bedakan salinan, duplikat, sumber dan rekening yang dilaporkan. Related Account memberi kaitan ke rekening lain. Jangan menggunakannya untuk mengganti identitas rekening utama. Periksa lingkup bunga.

[[Sumber camt.053#H0618|Baca h. 618–623]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=618|PDF 618]]

Istilah · [[Istilah Orang bank dan rekening#Related Account|Related Account]] · [[Istilah Struktur dan aturan#Related|Related]]

## Memeriksa saldo

OPBD adalah saldo buku awal dan CLBD saldo buku akhir. Subtipe INTM menunjukkan posisi sementara pada pemenggalan halaman. Periksa tanda debit atau kredit saldo itu sendiri. Ringkasan transaksi menjadi pembanding tambahan.

[[Sumber camt.053#H0624|Baca h. 624–627]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=624|PDF 624]]

Istilah · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]]

## Membaca baris

Pisahkan jumlah, arah, pembalikan, status, tanggal buku, tanggal nilai serta referensi. Bank Transaction Code menjelaskan kegiatan pemicu. Tanggal berbeda dapat menjelaskan selisih periode walau dua nominal sama.

[[Sumber camt.053#H0628|Baca h. 628–631]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=628|PDF 628]]

Istilah · [[Istilah Laporan dan pengecualian#Bank Transaction Code|Bank Transaction Code]]

## Klasifikasi dan agregat

Periksa kombinasi kode eksternal, rincian nilai asal, biaya dan bunga. Simpan acuan jika rincian dikirim di pesan lain. Baris agregat tidak selalu bisa dipecah dari statement saja.

[[Sumber camt.053#H0632|Baca h. 632–635]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=632|PDF 632]]

Istilah · [[Istilah Laporan dan pengecualian#Statement|Statement]]

## Menemukan pembayaran sumber

Periksa referensi transaksi, termasuk UETR bila tersedia, lalu pihak, agen dan informasi pendukung. Cocokkan per rincian tanpa menggandakan nilai induk. Jika ada dua kandidat yang sama kuat, tahan untuk verifikasi.

[[Sumber camt.053#H0636|Baca h. 636–640]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=636|PDF 636]]

Istilah · [[Istilah Instruksi dan uang#UETR|UETR]]

## Tiga sudut

Bank kreditur, debitur dan perantara melaporkan rekening berbeda. Kredit pada rekening penerima bukan perintah untuk mengkreditnya sekali lagi. Identifikasi siapa pemilik rekening tiap laporan.

[[Sumber camt.053#H0641|Baca h. 641–644]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=641|PDF 641]]

## Empat penerima

Bandingkan salinan tambahan, kirim ulang kepada pemilik, kirim ulang salinan pihak ketiga dan penerusan atas kuasa. Cocokkan COPY, DUPL dan CODU dengan [[head.001]]. Simpan riwayat kiriman tanpa mengulang mutasi.

[[Sumber camt.053#H0645|Baca h. 645–648]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=645|PDF 645]]

Istilah · [[Istilah Bahasa pembayaran#head|head]]

Lihat [[Indeks skenario#camt.053|pembahasan kasus per halaman]] untuk bab ini.
