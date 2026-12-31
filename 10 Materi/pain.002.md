---
tags:
  - cbpr/pain
edisi: "SR 2026"
halaman_awal: 112
halaman_akhir: 141
msg_def: "pain.002.001.10"
biz_svc: "swift.cbprplus.04"
---

# pain.002

**Bagaimana pemrakarsa mengetahui hasil permintaannya?**

`pain.002.001.10` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[pain.001]] · [[pain.008]] · [[pacs.002]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pain.002|Seluruh halaman 112–141]]

## Arah balik

Laporan status menanggapi inisiasi transfer atau debit langsung. Ikuti panah balik melalui pihak penerus ke pemrakarsa. Hasil pemrosesan antarbank bisa memicu pembaruan status inisiasi, namun referensi kedua lapisan berbeda.

[[Sumber pain.002#H0112|Baca h. 112–117]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=112|PDF 112]]

Istilah · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]]

## Pesan baru

Laporan memiliki identitas dan waktu sendiri. Catat Initiating Party dan Forwarding Agent sesuai jalur laporan. Menggunakan ID permintaan sebagai kunci utama semua balasan akan menimpa riwayat.

[[Sumber pain.002#H0118|Baca h. 118–122]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=118|PDF 118]]

Istilah · [[Istilah Orang bank dan rekening#Initiating Party|Initiating Party]] · [[Istilah Orang bank dan rekening#Forwarding Agent|Forwarding Agent]] · [[Istilah Orang bank dan rekening#Party|Party]] · [[Istilah Orang bank dan rekening#Agent|Agent]]

## Mencari permintaan asal

Telusuri Original Group Information, Original Payment Information Identification, kemudian referensi transaksi asli. Ini memungkinkan satu laporan diarahkan ke instruksi dan bagian pembayaran yang benar walau ada beberapa pembaruan.

[[Sumber pain.002#H0123|Baca h. 123–126]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=123|PDF 123]]

Istilah · [[Istilah Laporan dan pengecualian#Original Group Information|Original Group Information]] · [[Istilah Instruksi dan uang#Payment Information|Payment Information]] · [[Istilah Laporan dan pengecualian#Original|Original]]

## Hasil dan alasannya

TxSts menyatakan hasil. Status Reason Information menjelaskan penerbit, alasan dan keterangan. RJCT dengan AC04 berarti ditolak karena rekening ditutup. NARR memerlukan rincian tambahan di konteks ini. Penolakan wajib dilaporkan, pembaruan lain mengikuti kesepakatan bilateral.

[[Sumber pain.002#H0127|Baca h. 127–129]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=127|PDF 127]]

Istilah · [[Istilah Laporan dan pengecualian#Status Reason Information|Status Reason Information]] · [[Istilah Bahasa pembayaran#Bilateral|Bilateral]] · [[Istilah Laporan dan pengecualian#NARR|NARR]]

## Jalur status

Pada relay dan sweep periksa siapa menerima respons tiap bank. Pada debit langsung, penagih yang memulai. Jangan otomatis mengirim hasil ke debitur hanya karena ia pembayar.

[[Sumber pain.002#H0130|Baca h. 130–134]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=130|PDF 130]]

Istilah · [[Istilah Orang bank dan rekening#Relay|Relay]] · [[Istilah Instruksi dan uang#Sweep|Sweep]] · [[Istilah Instrumen dan singkatan lanjutan#Debit|Debit]]

## Beberapa hasil

Bandingkan kuasa pihak ketiga dan pemrakarsa bank. Simpan setiap laporan, termasuk ketika pemeriksaan awal sukses lalu instruksi ditolak karena tidak lengkap. Urutan kedatangan sendiri tidak menentukan hasil terkini.

[[Sumber pain.002#H0135|Baca h. 135–141]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=135|PDF 135]]

Lihat [[Indeks skenario#pain.002|pembahasan kasus per halaman]] untuk bab ini.
