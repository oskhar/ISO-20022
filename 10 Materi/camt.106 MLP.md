---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 917
halaman_akhir: 936
msg_def: "camt.106.001.03"
biz_svc: "swift.cbprplus.mlp.01"
---

# camt.106 MLP

**Bagaimana melunasi beberapa tagihan?**

`camt.106.001.03` · `swift.cbprplus.mlp.01` · [[Matriks profil]]

**Pelajari bersama**  [[camt.106]] · [[camt.025]] · [[pacs.009 core]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.106 MLP|Seluruh halaman 917–936]]

## Permintaan gabungan

Profil ini perlu kesepakatan bilateral dan tidak memiliki mekanisme halaman. Periksa ukuran byte sebelum pengiriman. FileAct disebut sebagai alternatif pada h.918. Pertahankan identitas setiap tagihan asal.

[[Sumber camt.106 MLP#H0917|Baca h. 917–920]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=917|PDF 917]]

Istilah · [[Istilah Bahasa pembayaran#Bilateral|Bilateral]] · [[Istilah Bahasa pembayaran#FileAct|FileAct]]

## Total dan agen

Validasi jumlah Record, jumlah nilai setiap Record dan DBIT di kepala. Identifikasi bank rekening biaya beserta rekening agennya. Jangan memakai jumlah rincian terkecil sebagai hitungan Record.

[[Sumber camt.106 MLP#H0921|Baca h. 921–926]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=921|PDF 921]]

Istilah · [[Istilah Biaya cek dan administrasi#Record|Record]]

## Tagihan individual

Record berulang di bawah Per Transaction. Tiap record menyimpan peminta, transaksi dasar, rincian dan total. Periksa instruksi tambahan, pihak asal dan Settlement Instruction pada rincian. Simpan mata uang saat menjumlah.

[[Sumber camt.106 MLP#H0927|Baca h. 927–933]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=927|PDF 927]]

Istilah · [[Istilah Biaya cek dan administrasi#Settlement Instruction|Settlement Instruction]] · [[Istilah Biaya cek dan administrasi#Per Transaction|Per Transaction]] · [[Istilah Instruksi dan uang#Settlement|Settlement]] · [[Istilah Biaya cek dan administrasi#Record|Record]]

## DEBT atau NSTP

H.935 menagih biaya beberapa transfer dengan DEBT. H.936 berdasarkan kesepakatan biaya pemrosesan manual NSTP. Contohnya melunasi dengan pacs.009 yang memakai Charges Identification pada EndToEndId. Cocokkan total pembayaran dengan permintaan yang disetujui.

[[Sumber camt.106 MLP#H0934|Baca h. 934–936]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=934|PDF 934]]

Istilah · [[Istilah Biaya cek dan administrasi#Charges Identification|Charges Identification]] · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Bahasa pembayaran#NSTP|NSTP]] · [[Istilah Bahasa pembayaran#pacs|pacs]]

Lihat [[Indeks skenario#camt.106 MLP|pembahasan kasus per halaman]] untuk bab ini.
