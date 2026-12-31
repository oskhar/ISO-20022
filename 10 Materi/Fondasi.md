---
tags:
  - cbpr/dasar
edisi: "SR 2026"
halaman_awal: 8
halaman_akhir: 26
---

# Fondasi

**Mengapa bank memerlukan bahasa bersama?**

**Pelajari bersama**  [[head.001]] · [[Peran]] · [[Validasi]]

[[Peta materi]] · [[Glosarium]] · [[Sumber Fondasi|Seluruh halaman 8–26]]

## Model sebelum format

Bayangkan tulisan “Bayu untuk Rina”. Manusia bisa menebak siapa membayar siapa. Komputer memerlukan peran, rekening, jumlah dan tujuan yang terpisah. ISO 20022 menyediakan makna bisnis bersama. XML adalah salah satu cara menuliskannya. Data terstruktur bisa diperiksa, diteruskan dan dicocokkan tanpa menebak maksud baris bebas.

[[Sumber Fondasi#H0008|Baca h. 8–9]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=8|PDF 8]]

Istilah · [[Istilah Bahasa pembayaran#ISO 20022|ISO 20022]] · [[Istilah Bahasa pembayaran#ISO|ISO]] · [[Istilah Struktur dan aturan#XML|XML]]

## Membaca nama

Pada pacs.008.001.08, pacs adalah domain kliring dan penyelesaian pembayaran, 008 menunjuk fungsi, 001 varian definisi dan 08 versi. Nol di depan bermakna. Simpan sebagai teks. Varian definisi 001 berbeda dari profil penggunaan seperti STP.

[[Sumber Fondasi#H0010|Baca h. 10–11]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=10|PDF 10]]

Istilah · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Bahasa pembayaran#STP|STP]]

## Dari MT ke MX

Kolom bernomor pada pesan lama dapat memuat beberapa makna sekaligus. Petakan berdasarkan peran. Di FINplus bedakan informasi teknis pengiriman, AppHdr yang membawa konteks bisnis dan Document yang memuat isi. Bukti pengiriman tidak membuktikan saldo berubah.

[[Sumber Fondasi#H0012|Baca h. 12–13]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=12|PDF 12]]

Istilah · [[Istilah Struktur dan aturan#Document|Document]] · [[Istilah Bahasa pembayaran#FINplus|FINplus]] · [[Istilah Struktur dan aturan#AppHdr|AppHdr]]

## Pohon XML

Elemen adalah pasangan tag dan isi. Anak berada di dalam induk. Atribut menempel pada tag pembuka. Nama lokal yang sama dapat bermakna lain pada jalur berbeda. Min 0 berarti boleh absen, Max * berarti dapat berulang sesuai batas lain. Bila induk opsional hadir, syarat anak wajib tetap berlaku. FINplus memeriksa elemen kosong, jadi hilangkan blok opsional yang tidak memiliki data.

[[Sumber Fondasi#H0014|Baca h. 14–16]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=14|PDF 14]]

Istilah · [[Istilah Bahasa pembayaran#FINplus|FINplus]]

## Menemukan aturan

Buka profil penggunaan di MyStandards dan perluas rincian. FormalRule diperiksa jaringan. TextualRule tetap perlu dipenuhi walau jaringan tidak menegakkannya. Guideline memberi anjuran. CrossElementSimpleRule dan CrossElementComplexRule mengaitkan beberapa elemen dari standar dasar. Pisahkan temuan pelanggaran dan saran dalam hasil validasi.

[[Sumber Fondasi#H0017|Baca h. 17–19]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=17|PDF 17]]

Istilah · [[Istilah Bahasa pembayaran#MyStandards|MyStandards]] · [[Istilah Struktur dan aturan#TextualRule|TextualRule]] · [[Istilah Struktur dan aturan#FormalRule|FormalRule]] · [[Istilah Struktur dan aturan#Guideline|Guideline]]

## Versi yang bergerak sendiri

Usage Identifier terdiri atas penerbit, konteks bisnis dan versi dua digit, dipisah titik, maksimal 35 karakter termasuk titik. Segmen teks 1–10 alfanumerik kecil. Kode eksternal dapat diperbarui di luar skema XML. Simpan tanggal berlaku daftar kode agar keputusan validasi lama bisa dijelaskan.

[[Sumber Fondasi#H0020|Baca h. 20–21]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=20|PDF 20]]

Istilah · [[Istilah Struktur dan aturan#Usage Identifier|Usage Identifier]] · [[Istilah Struktur dan aturan#XML|XML]]

## Karakter dan jangkauan data

Ikuti himpunan karakter FIN X dan pengecualian per bidang pada h.22, misalnya nama dan remittance. Saat diterjemahkan ke MT, karakter khusus dapat menjadi titik. Simpan asli. Data point-to-point melayani dua tetangga, data end-to-end harus bertahan sepanjang jalur sesuai aturan elemennya.

[[Sumber Fondasi#H0022|Baca h. 22–23]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=22|PDF 22]]

Istilah · [[Istilah Bahasa pembayaran#Point-to-point|Point-to-point]] · [[Istilah Bahasa pembayaran#End-to-end|End-to-end]] · [[Istilah Struktur dan aturan#FIN X|FIN X]] · [[Istilah Bahasa pembayaran#FIN|FIN]] · [[Istilah Bahasa pembayaran#MT|MT]]

## Mengenali bank

BICFI adalah pilihan yang dianjurkan untuk bank koresponden. Identitas peserta kliring perlu konteks sistemnya. LEI mengenali badan hukum. Nama dan alamat terstruktur atau hibrida merupakan cara lain bergantung profil dan peran. Jangan anggap semua kombinasi sah.

[[Sumber Fondasi#H0024|Baca h. 24]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=24|PDF 24]]

Istilah · [[Istilah Orang bank dan rekening#BICFI|BICFI]] · [[Istilah Orang bank dan rekening#LEI|LEI]]

## Jam dan kalender

DateTime memerlukan selisih terhadap UTC, misalnya 2026-03-20T00:30:00+07:00. Milidetik opsional. Untuk Date pembayaran, anjurannya abaikan selisih zona jika disertakan. Mengubah tanggal bisnis itu ke waktu UTC bisa menggeser hari pembukuan.

[[Sumber Fondasi#H0025|Baca h. 25]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=25|PDF 25]]

Istilah · [[Istilah Struktur dan aturan#DateTime|DateTime]] · [[Istilah Struktur dan aturan#Date|Date]] · [[Istilah Struktur dan aturan#UTC|UTC]]

## Pemetaan kliring

Baca baris negara dan nama skema sebelum memetakan kode nasional lama ke identifikasi sistem kliring ISO. Lihat [[Pemetaan MT dan MX]]. Simpan kode sistem terpisah dari nomor anggota. Nomor sama pada dua sistem tidak menjamin bank sama.

[[Sumber Fondasi#H0026|Baca h. 26]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=26|PDF 26]]

Istilah · [[Istilah Bahasa pembayaran#ISO|ISO]] · [[Istilah Bahasa pembayaran#MT|MT]] · [[Istilah Bahasa pembayaran#MX|MX]]
