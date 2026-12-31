---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 872
halaman_akhir: 891
msg_def: "camt.105.001.03"
biz_svc: "swift.cbprplus.mlp.01"
---

# camt.105 MLP

**Bagaimana merinci pemberitahuan biaya gabungan?**

`camt.105.001.03` · `swift.cbprplus.mlp.01` · [[Matriks profil]]

**Pelajari bersama**  [[camt.105]] · [[camt.106 MLP]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.105 MLP|Seluruh halaman 872–891]]

## Kesepakatan beberapa transaksi

Profil layanan mlp menampung biaya beberapa transaksi berdasarkan kesepakatan bilateral. Tidak ada mekanisme halaman seperti laporan rekening. H.873 membahas FileAct sebagai alternatif jika terlalu besar. Jangan membuat pemenggalan sendiri tanpa kesepakatan.

[[Sumber camt.105 MLP#H0872|Baca h. 872–875]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=872|PDF 872]]

Istilah · [[Istilah Bahasa pembayaran#Bilateral|Bilateral]] · [[Istilah Bahasa pembayaran#FileAct|FileAct]]

## Total kepala

Hitung banyak Record dan jumlah Total Charges Per Record. Indikator DBIT ditetapkan pada h.879. Bedakan rekening yang dikenai biaya dan pemiliknya. Dua record dengan masing-masing tiga rincian tetap dihitung dua record.

[[Sumber camt.105 MLP#H0876|Baca h. 876–881]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=876|PDF 876]]

Istilah · [[Istilah Biaya cek dan administrasi#Total Charges|Total Charges]] · [[Istilah Biaya cek dan administrasi#Record|Record]]

## Di mana pengulangan terjadi

Telusuri Per Transaction dan Charge Identification. Record dapat berulang, dengan peminta biaya dan transaksi dasar masing-masing. Catat konteks debitur jika diberikan. Validasi jumlah dan nilai rincian sebelum memeriksa total seluruh pesan.

[[Sumber camt.105 MLP#H0882|Baca h. 882–889]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=882|PDF 882]]

Istilah · [[Istilah Biaya cek dan administrasi#Per Transaction|Per Transaction]] · [[Istilah Biaya cek dan administrasi#Record|Record]]

## Pengawasan

Contoh pengelola mengirim beberapa biaya dalam satu pemberitahuan. Jika satu record belum dapat dicocokkan, simpan record lain dan tandai selisih. Tentukan tindak lanjut sesuai prosedur bank, hindari menganggap seluruh tagihan sudah cocok.

[[Sumber camt.105 MLP#H0890|Baca h. 890–891]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=890|PDF 890]]

Istilah · [[Istilah Biaya cek dan administrasi#Record|Record]]

Lihat [[Indeks skenario#camt.105 MLP|pembahasan kasus per halaman]] untuk bab ini.
