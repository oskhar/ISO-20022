---
tags:
  - cbpr/pain
edisi: "SR 2026"
halaman_awal: 41
halaman_akhir: 111
msg_def: "pain.001.001.09"
biz_svc: "swift.cbprplus.04"
---

# pain.001

**Siapa berwenang meminta transfer?**

`pain.001.001.09` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[pain.002]] · [[pacs.008]] · [[pacs.009 core]] · [[Peran]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pain.001|Seluruh halaman 41–111]]

## Dari perintah ke pelaksanaan

Initiation berarti memulai permintaan. Bandingkan MT 101 dengan tiga tingkat pain.001 yakni Group Header untuk kiriman, Payment Information untuk cara bayar dan rekening sumber, lalu Credit Transfer Transaction Information untuk transaksi tertentu.

[[Sumber pain.001#H0041|Baca h. 41–44]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=41|PDF 41]]

Istilah · [[Istilah Instruksi dan uang#Credit Transfer Transaction Information|Credit Transfer Transaction Information]] · [[Istilah Instruksi dan uang#Payment Information|Payment Information]] · [[Istilah Instruksi dan uang#Credit Transfer|Credit Transfer]] · [[Istilah Instruksi dan uang#Group Header|Group Header]] · [[Istilah Instrumen dan singkatan lanjutan#Credit|Credit]]

## Tiga jalur

Relay berarti Forwarding Agent meneruskan permintaan ke bank pemegang rekening. Authorised Party memerintah atas kuasa pemilik. Lembaga keuangan juga dapat menginisiasi untuk kepentingannya sendiri. Periksa perjanjian kewenangan sebelum menerima perintah. Pihak yang menekan tombol belum tentu pemilik uang.

[[Sumber pain.001#H0045|Baca h. 45–48]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=45|PDF 45]]

Istilah · [[Istilah Orang bank dan rekening#Authorised Party|Authorised Party]] · [[Istilah Orang bank dan rekening#Forwarding Agent|Forwarding Agent]] · [[Istilah Orang bank dan rekening#Party|Party]] · [[Istilah Orang bank dan rekening#Agent|Agent]] · [[Istilah Orang bank dan rekening#Relay|Relay]]

## Identitas kiriman

MsgId adalah referensi antar tetangga hingga 35 karakter. Dalam relay perhatikan anjuran menghormati ID pemrakarsa. Catat waktu pembuatan, otorisasi bila disepakati secara bilateral dan jumlah transaksi. Profil pembayaran antarbank ini membatasi satu transaksi sehingga satu kegagalan dapat ditangani terpisah.

[[Sumber pain.001#H0049|Baca h. 49–53]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=49|PDF 49]]

Istilah · [[Istilah Bahasa pembayaran#Bilateral|Bilateral]] · [[Istilah Orang bank dan rekening#Relay|Relay]] · [[Istilah Instruksi dan uang#MsgId|MsgId]]

## Pengirim perintah

Initiating Party mengenali pemrakarsa, bisa debitur atau pemegang kuasa. Forwarding Agent dibutuhkan pada relay. Simpan hubungan kuasa dengan rekening dan masa berlaku secara terpisah dari nama pemrakarsa.

[[Sumber pain.001#H0054|Baca h. 54–56]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=54|PDF 54]]

Istilah · [[Istilah Orang bank dan rekening#Initiating Party|Initiating Party]] · [[Istilah Orang bank dan rekening#Forwarding Agent|Forwarding Agent]] · [[Istilah Orang bank dan rekening#Party|Party]] · [[Istilah Orang bank dan rekening#Agent|Agent]] · [[Istilah Orang bank dan rekening#Relay|Relay]]

## Bentuk alamat

Untuk bentuk terstruktur gunakan komponen bernama. Bentuk hibrida menggabungkan komponen dan baris alamat. Perhatikan Town Name dan Country. Saat pindah dari inisiasi ke jalur domestik, validasi ulang syarat tujuan. Bila kota hilang, minta perbaikan yang bersumber jelas.

[[Sumber pain.001#H0057|Baca h. 57–58]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=57|PDF 57]]

## Apa dan kapan

PmtInfId mengidentifikasi kelompok informasi pembayaran. CHK meminta cek, TRF transfer buku. Payment Type Information menyatakan karakter layanan. Pilih level pembayaran atau transaksi untuk blok itu, utamakan transaksi kecuali ada kesepakatan lain menurut h.61 dan 75. Requested Execution Date menentukan kapan diminta diproses. Pooling Adjustment Date mengoreksi tanggal nilai untuk pergerakan dana gabungan yang telah dibukukan.

[[Sumber pain.001#H0059|Baca h. 59–63]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=59|PDF 59]]

Istilah · [[Istilah Instruksi dan uang#Payment Type Information|Payment Type Information]] · [[Istilah Instruksi dan uang#Requested Execution Date|Requested Execution Date]] · [[Istilah Instruksi dan uang#Pooling Adjustment Date|Pooling Adjustment Date]] · [[Istilah Instruksi dan uang#PmtInfId|PmtInfId]] · [[Istilah Struktur dan aturan#Date|Date]]

## Empat objek yang mudah tertukar

Debtor adalah pihak yang rekeningnya didebit. Debtor Account adalah rekening tersebut. Debtor Agent mengelolanya. Debtor Agent Account merujuk rekening milik agen dalam hubungan antarbank. Instruksi kepada agen memiliki tujuan operasional sendiri.

[[Sumber pain.001#H0064|Baca h. 64–68]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=64|PDF 64]]

Istilah · [[Istilah Orang bank dan rekening#Debtor Account|Debtor Account]] · [[Istilah Orang bank dan rekening#Agent Account|Agent Account]] · [[Istilah Orang bank dan rekening#Debtor Agent|Debtor Agent]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]] · [[Istilah Orang bank dan rekening#Agent|Agent]]

## Pemilik kewajiban dan biaya

Ultimate Debtor adalah pihak yang sebenarnya berutang ketika pihak lain membayar. Charge Bearer di tingkat pembayaran dan transaksi saling meniadakan. Utamakan tingkat transaksi kecuali disepakati lain. Rekening biaya relevan ketika biaya dibebankan terpisah. Agen rekening biaya relevan jika berbeda.

[[Sumber pain.001#H0069|Baca h. 69–72]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=69|PDF 69]]

Istilah · [[Istilah Orang bank dan rekening#Ultimate Debtor|Ultimate Debtor]] · [[Istilah Instruksi dan uang#Charge Bearer|Charge Bearer]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]]

## Identifikasi dan jumlah

Bedakan InstrId lokal, EndToEndId milik pemrakarsa dan UETR untuk pelacakan. Pada Amount pilih Instructed Amount atau Equivalent Amount. Yang kedua menetapkan nilai dalam mata uang rekening debitur dan mata uang tujuan transfer. Kurs menjelaskan konversi. Jangan mengirim keduanya untuk berjaga-jaga.

[[Sumber pain.001#H0073|Baca h. 73–77]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=73|PDF 73]]

Istilah · [[Istilah Instruksi dan uang#Instructed Amount|Instructed Amount]] · [[Istilah Instruksi dan uang#Equivalent Amount|Equivalent Amount]] · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Instruksi dan uang#InstrId|InstrId]] · [[Istilah Instruksi dan uang#UETR|UETR]]

## Biaya dan cek

CRED membebankan pada penerima, DEBT pembayar, SHAR berbagi sesuai aturan. Jika metode cek, identifikasi jenis cek dan instruksi penyerahannya. Jenis menentukan rekening penarik sehingga tidak bisa disimpulkan hanya dari nominal.

[[Sumber pain.001#H0078|Baca h. 78–79]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=78|PDF 78]]

## Rute penerima

Pisahkan pihak ekonomi akhir dari bank perantara bernomor sesuai urutan. Rekening perantara dan rekening bank penerima adalah relasi antarbank. Creditor Account menunjuk rekening yang akan dikredit. Ultimate Creditor dipakai jika manfaat akhir milik pihak lain.

[[Sumber pain.001#H0080|Baca h. 80–87]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=80|PDF 80]]

Istilah · [[Istilah Orang bank dan rekening#Ultimate Creditor|Ultimate Creditor]] · [[Istilah Orang bank dan rekening#Creditor Account|Creditor Account]] · [[Istilah Orang bank dan rekening#Creditor|Creditor]]

## Instruksi dan alasan

Pesan untuk agen penerima berbeda tujuan dari instruksi ke bank pembayar. Purpose adalah alasan transaksi, Regulatory Reporting dan Tax membawa informasi pelaporan dan pajak. Jangan taruh perintah operasional dalam catatan faktur karena sistem agen mungkin tidak membacanya.

[[Sumber pain.001#H0088|Baca h. 88–92]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=88|PDF 88]]

Istilah · [[Istilah Instruksi dan uang#Regulatory Reporting|Regulatory Reporting]] · [[Istilah Instruksi dan uang#Purpose|Purpose]]

## Mencocokkan faktur

Pada pain.001 kedua blok rincian berikut dapat hadir bersama sesuai konteks h.93. Bandingkan [[Aturan yang berubah menurut pesan]]. Related Remittance Information memberi cara menemukan rincian terpisah. Remittance Information membawa rincian langsung. Bentuk terstruktur bisa memuat dokumen dan referensi kreditur ISO 11649 berawalan RF dengan dua digit pemeriksa. Vendor memasok referensi, pembayar meneruskannya, vendor mencocokkan kredit dengan piutang.

[[Sumber pain.001#H0093|Baca h. 93–96]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=93|PDF 93]]

Istilah · [[Istilah Instruksi dan uang#Related Remittance Information|Related Remittance Information]] · [[Istilah Instruksi dan uang#Remittance Information|Remittance Information]] · [[Istilah Struktur dan aturan#Related|Related]] · [[Istilah Bahasa pembayaran#pain|pain]] · [[Istilah Bahasa pembayaran#ISO|ISO]]

## Relay dan sweep

Ikuti urutan dari instruksi, penerusan, pembayaran, status lalu laporan. Sweep memindahkan saldo antar rekening berdasarkan kesepakatan. Pada jalur lewat infrastruktur pasar, periksa apakah pemilik rekening dan pengirim pesan tetap sama di setiap langkah.

[[Sumber pain.001#H0097|Baca h. 97–100]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=97|PDF 97]]

Istilah · [[Istilah Instruksi dan uang#Sweep|Sweep]]

## Kuasa

Bandingkan pemegang kuasa yang membayar pihak lain, memindahkan saldo sekuritas, membayar dirinya sendiri, dan bank yang menginisiasi pembayaran. Uji negatif yang berguna adalah kuasa untuk melihat saldo dipakai untuk memberi perintah bayar.

[[Sumber pain.001#H0101|Baca h. 101–104]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=101|PDF 101]]

## Satu debit untuk banyak gaji

Contoh membagi dua pembayaran menjadi dua pain.001 dengan PmtInfId bersama dan urutan 1/2 serta 2/2 di instruksi agen. Bank dapat mencatat satu debit gabungan. Bedakan jumlah transaksi per pesan dan jumlah entri pada rekening. Simpan seluruh anggota kelompok sebelum mencocokkan total.

[[Sumber pain.001#H0105|Baca h. 105–106]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=105|PDF 105]]

Istilah · [[Istilah Instruksi dan uang#PmtInfId|PmtInfId]] · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]] · [[Istilah Bahasa pembayaran#pain|pain]]

## Penyelesaian sekuritas

Saat transaksi efek memicu pembayaran tunai, identifikasi siapa pihak transaksi uang dan siapa bertindak atas kuasa. Telusuri lima contoh dan tandai kapan penerima berupa perusahaan. Instruksi kas tidak cukup untuk menyimpulkan perpindahan kepemilikan efek.

[[Sumber pain.001#H0107|Baca h. 107–111]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=107|PDF 107]]

Lihat [[Indeks skenario#pain.001|pembahasan kasus per halaman]] untuk bab ini.
