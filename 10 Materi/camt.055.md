---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 798
halaman_akhir: 819
msg_def: "camt.055.001.08"
biz_svc: "swift.cbprplus.03"
---

# camt.055

**Bagaimana membatalkan inisiasi?**

`camt.055.001.08` · `swift.cbprplus.03` · [[Matriks profil]]

**Pelajari bersama**  [[pain.001]] · [[pain.008]] · [[camt.056]] · [[camt.029]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.055|Seluruh halaman 798–819]]

## Target permintaan

Agen meminta pembatalan inisiasi yang sebelumnya dikirim ke agen terkait. Bandingkan relay, pemegang kuasa dan pemrakarsa lembaga. Bila bank sudah menerbitkan instruksi antarbank, perlu menangani instruksi itu juga.

[[Sumber camt.055#H0798|Baca h. 798–803]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=798|PDF 798]]

Istilah · [[Istilah Orang bank dan rekening#Relay|Relay]]

## Penugasan

Catat identitas penugasan, pemberi, penerima serta waktu. Bedakan pengirim teknis, pemohon pembatalan dan pemilik rekening. Mereka dapat berbeda.

[[Sumber camt.055#H0804|Baca h. 804–807]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=804|PDF 804]]

## Referensi berlapis

Cari Original Payment Information Identification dan Original Group Information. Cancellation Identification menandai pembatalan. Case mengikat ID kasus dan penciptanya. Lihat [[Versi dan perubahan]] untuk penghapusan syarat Creator pada h.812.

[[Sumber camt.055#H0808|Baca h. 808–812]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=808|PDF 808]]

Istilah · [[Istilah Laporan dan pengecualian#Cancellation Identification|Cancellation Identification]] · [[Istilah Laporan dan pengecualian#Original Group Information|Original Group Information]] · [[Istilah Instruksi dan uang#Payment Information|Payment Information]] · [[Istilah Laporan dan pengecualian#Original|Original]] · [[Istilah Laporan dan pengecualian#Creator|Creator]]

## Alasan

Referensi transaksi memilih objek yang hendak dibatalkan. Alasan menjelaskan pemicu, misalnya nominal salah. Periksa pilihan kode pada profil camt.055 sendiri sebelum menyalin kode ke permintaan antarbank.

[[Sumber camt.055#H0813|Baca h. 813–816]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=813|PDF 813]]

Istilah · [[Istilah Bahasa pembayaran#camt|camt]]

## Debit langsung salah jumlah

Kreditur meminta penarikan kembali tagihan. Penerus mengirim camt.055 untuk pain.008 dengan AM09. Agen kreditur menggunakan camt.056 untuk pacs.003 bila sudah diterbitkan. Jawaban investigasi harus ditautkan ke masing-masing permintaan.

[[Sumber camt.055#H0817|Baca h. 817–819]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=817|PDF 817]]

Istilah · [[Istilah Bahasa pembayaran#pain|pain]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Bahasa pembayaran#camt|camt]]

Lihat [[Indeks skenario#camt.055|pembahasan kasus per halaman]] untuk bab ini.
