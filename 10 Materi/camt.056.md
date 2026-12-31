---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 820
halaman_akhir: 849
msg_def: "camt.056.001.08"
biz_svc: "swift.cbprplus.04"
---

# camt.056

**Bagaimana bank meminta penghentian pembayaran?**

`camt.056.001.08` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[camt.055]] · [[camt.029]] · [[pacs.004]] · [[Kasus cover]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.056|Seluruh halaman 820–849]]

## Pilih jalur

Kirim permintaan antaragen secara serial atau melalui Stop and Recall. Catatan perubahan menegaskan tidak ada mandat umum untuk selalu melalui SRP. H.821 tidak menganjurkan camt.056 atas pacs.004 dan mengarahkan ke investigasi pengecualian.

[[Sumber camt.056#H0820|Baca h. 820–823]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=820|PDF 820]]

Istilah · [[Istilah Instruksi dan uang#Serial|Serial]] · [[Istilah Laporan dan pengecualian#Recall|Recall]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Bahasa pembayaran#camt|camt]] · [[Istilah Laporan dan pengecualian#SRP|SRP]]

## Siapa ditugaskan

Tentukan ID assignment, Assigner, Assignee dan waktu. Jika dikirim ke BIC SRP Tracker, Assignee juga harus BIC SRP Tracker sesuai h.827. Penerima instruksi pembatalan bisa berbeda dari penerima transfer asli.

[[Sumber camt.056#H0824|Baca h. 824–828]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=824|PDF 824]]

Istilah · [[Istilah Laporan dan pengecualian#Assignment|Assignment]] · [[Istilah Laporan dan pengecualian#Assigner|Assigner]] · [[Istilah Laporan dan pengecualian#Assignee|Assignee]] · [[Istilah Bahasa pembayaran#Tracker|Tracker]] · [[Istilah Orang bank dan rekening#BIC|BIC]]

## Identitas

Pisahkan Cancellation Identification, Case ID dan Creator, lalu cari ID serta nama pesan asli dan referensi transaksi. H.831 mengharapkan agen sebagai Creator pada profil ini. Periksa profil sebelum menerapkan asumsi yang sama pada camt.055.

[[Sumber camt.056#H0829|Baca h. 829–833]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=829|PDF 829]]

Istilah · [[Istilah Laporan dan pengecualian#Cancellation Identification|Cancellation Identification]] · [[Istilah Laporan dan pengecualian#Creator|Creator]] · [[Istilah Bahasa pembayaran#camt|camt]]

## Alasan dan ganti rugi

Gunakan pilihan alasan khusus, misalnya DUPL untuk pembayaran ganda. NARR dihapus di konteks ini menurut log. Untuk menyatakan kesediaan membuat perjanjian ganti rugi, awali Additional Information dengan INDM lalu garis miring sebelum teks lanjutan. Ini belum membuktikan perjanjian telah dibuat.

[[Sumber camt.056#H0834|Baca h. 834–836]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=834|PDF 834]]

Istilah · [[Istilah Laporan dan pengecualian#Additional Information|Additional Information]] · [[Istilah Laporan dan pengecualian#NARR|NARR]]

## Selesai atau dalam proses

Bandingkan permintaan setelah pembayaran mencapai nasabah dengan permintaan saat masih berjalan. Tandai lokasi transaksi dan izin yang perlu dicari. Pengiriman permintaan belum menentukan hasil.

[[Sumber camt.056#H0837|Baca h. 837–841]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=837|PDF 837]]

## Cover dan penghentian

Baca empat contoh untuk jalur langsung dan pendukung. Temukan bank yang dapat bertindak serta lokasi dana saat itu. Satu pembatalan tidak boleh mengakibatkan dua pengembalian untuk pokok yang sama.

[[Sumber camt.056#H0842|Baca h. 842–845]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=842|PDF 842]]

## Pembayaran terkait

Untuk jalur cover yang gagal atau pembayaran lembaga, cocokkan ID pesan yang benar dan penugasan. Bandingkan dengan resolusi h.794–797. Simpan status investigasi terpisah dari riwayat setelmen.

[[Sumber camt.056#H0846|Baca h. 846–849]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=846|PDF 846]]

Istilah · [[Istilah Instruksi dan uang#Cover|Cover]]

Lihat [[Indeks skenario#camt.056|pembahasan kasus per halaman]] untuk bab ini.
