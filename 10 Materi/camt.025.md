---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 528
halaman_akhir: 549
msg_def: "camt.025.001.08"
biz_svc: "swift.cbprplus.02"
---

# camt.025

**Apa arti tanda terima aplikasi?**

`camt.025.001.08` · `swift.cbprplus.02` · [[Matriks profil]]

**Pelajari bersama**  [[camt.057]] · [[camt.058]] · [[camt.106]] · [[camt.106 MLP]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.025|Seluruh halaman 528–549]]

## Penerimaan di tingkat aplikasi

Penerima pesan terdahulu memberi tahu pengirim bagaimana permintaan ditangani. Bedakan dari tanda pengiriman teknis dan dari mutasi uang. Contoh mencakup pemberitahuan dana masuk serta permintaan biaya.

[[Sumber camt.025#H0528|Baca h. 528–533]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=528|PDF 528]]

## Mengaitkan tanda terima

Message Header memberi ID dan waktu tanda terima. Receipt Detail menunjuk pesan lama. Jangan menebak induk dari kemiripan waktu. Dua permintaan biaya dapat tiba pada detik sama.

[[Sumber camt.025#H0534|Baca h. 534–538]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=534|PDF 534]]

Istilah · [[Istilah Instruksi dan uang#Message Header|Message Header]] · [[Istilah Laporan dan pengecualian#Receipt Detail|Receipt Detail]]

## Membaca keputusan

ACPT diterima, RJCT ditolak, PART diterima sebagian, PDNG masih ditinjau. Untuk tagihan melebihi batas, AM14 bisa menerangkan PART atau RJCT. CHCO menandai jenis biaya tidak diterima. Periksa alasan dan nilai yang benar-benar disetujui sebelum melanjutkan.

[[Sumber camt.025#H0539|Baca h. 539–541]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=539|PDF 539]]

## Notifikasi dan pembatalannya

Pisahkan penerimaan camt.057 dan penerimaan camt.058. Jika pembatalan ditolak, jangan otomatis menghapus ekspektasi lama. Cari ID notifikasi yang dimaksud dan alasan penolakan.

[[Sumber camt.025#H0542|Baca h. 542–546]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=542|PDF 542]]

Istilah · [[Istilah Bahasa pembayaran#camt|camt]]

## Sengketa biaya

Misalkan biaya 12 diminta dan hanya 8 disetujui. Catat diminta, disetujui dan dibayar terpisah. PART tidak menentukan sendiri angka 8. Untuk beberapa tagihan, telusuri rincian persetujuan tiap catatan.

[[Sumber camt.025#H0547|Baca h. 547–549]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=547|PDF 547]]

Lihat [[Indeks skenario#camt.025|pembahasan kasus per halaman]] untuk bab ini.
