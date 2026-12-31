---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 892
halaman_akhir: 916
msg_def: "camt.106.001.03"
biz_svc: "swift.cbprplus.01"
---

# camt.106

**Siapa meminta pembayaran biaya?**

`camt.106.001.03` · `swift.cbprplus.01` · [[Matriks profil]]

**Pelajari bersama**  [[camt.105]] · [[camt.106 MLP]] · [[camt.025]] · [[pacs.009 core]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.106|Seluruh halaman 892–916]]

## Permintaan

Sebuah lembaga meminta lembaga lain membayar biaya, bunga atau pengeluaran yang belum diketahui penerima. Untuk profil ini satu transaksi biaya per InterAct. Bandingkan MT 191 dan MT 291. Permintaan dan bukti pelunasan adalah dua peristiwa.

[[Sumber camt.106#H0892|Baca h. 892–895]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=892|PDF 892]]

Istilah · [[Istilah Bahasa pembayaran#InterAct|InterAct]] · [[Istilah Bahasa pembayaran#MT|MT]]

## Instruksi pelunasan

Catat pengenal, waktu dan peminta. H.900 menguraikan tanggal setelmen diminta, kreditur biaya yang seharusnya peminta, rekeningnya, agen kreditur dan rekening agen. Bedakan rekening untuk pembayaran biaya dari rekening pokok. H.901 menyarankan Charges Account Agent hanya bila biaya tidak terkait pembayaran dasar, misalnya investigasi.

[[Sumber camt.106#H0896|Baca h. 896–902]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=896|PDF 896]]

Istilah · [[Istilah Biaya cek dan administrasi#Charges Account Agent|Charges Account Agent]] · [[Istilah Biaya cek dan administrasi#Charges Account|Charges Account]] · [[Istilah Orang bank dan rekening#Agent|Agent]]

## Lacak dasar tarif

Telusuri Charges Identification lalu Record, transaksi asal dan rincian jenis biaya. Bedakan Debtor awal dari bank penerima permintaan sekarang. Periksa perjanjian tarif dan riwayat permintaan agar biaya sama tidak tertagih dua kali.

[[Sumber camt.106#H0903|Baca h. 903–909]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=903|PDF 903]]

Istilah · [[Istilah Biaya cek dan administrasi#Charges Identification|Charges Identification]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]] · [[Istilah Biaya cek dan administrasi#Record|Record]]

## Peminta pertama

Ikuti perantara pertama dan bank kreditur pada jalur langsung serta cover. Tentukan siapa menanggung biaya, siapa mengirim permintaan dan referensi mana yang perlu ikut dalam pelunasan.

[[Sumber camt.106#H0910|Baca h. 910–912]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=910|PDF 910]]

Istilah · [[Istilah Instruksi dan uang#Cover|Cover]]

## Penerusan

Bandingkan permintaan perantara kedua serta bank kreditur secara langsung dan melalui penerus. Pertahankan identitas klaim ketika ID pesan berubah. Simpan camt.025 terkait bila jawaban diberikan.

[[Sumber camt.106#H0913|Baca h. 913–916]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=913|PDF 913]]

Istilah · [[Istilah Bahasa pembayaran#camt|camt]]

Lihat [[Indeks skenario#camt.106|pembahasan kasus per halaman]] untuk bab ini.
