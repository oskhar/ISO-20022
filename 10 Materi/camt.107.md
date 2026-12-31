---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 937
halaman_akhir: 957
msg_def: "camt.107.001.01"
biz_svc: "swift.cbprplus.03"
---

# camt.107

**Bagaimana memberi tahu rincian cek?**

`camt.107.001.01` · `swift.cbprplus.03` · [[Matriks profil]]

**Pelajari bersama**  [[camt.108]] · [[camt.109]] · [[pain.001]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.107|Seluruh halaman 937–957]]

## Arah informasi

Bank penarik atau wakilnya memberi tahu bank tertarik tempat cek ditarik, atau mengonfirmasi rincian kepada bank yang bertanya. Mengetahui cek diterbitkan belum membuktikan cek telah dibayar.

[[Sumber camt.107#H0937|Baca h. 937–940]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=937|PDF 937]]

## Satu cek

Periksa identitas kiriman, waktu dan Number Of Cheques yang ditetapkan satu. Uji pesan yang menyatakan satu tetapi membawa dua blok cek. Hitung elemen aktual selain membaca angka di header.

[[Sumber camt.107#H0941|Baca h. 941–944]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=941|PDF 941]]

## Identitas dan masa berlaku

Bedakan ID instruksi dari nomor cek. Issue Date adalah tanggal diterbitkan. Stale Date bila ada menandai batas setelahnya cek tidak berlaku. Jangan menetapkan 90 hari untuk semua pasar. Catat nominal serta tanggal nilai terpisah.

[[Sumber camt.107#H0945|Baca h. 945–950]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=945|PDF 945]]

Istilah · [[Istilah Biaya cek dan administrasi#Issue Date|Issue Date]] · [[Istilah Biaya cek dan administrasi#Stale Date|Stale Date]] · [[Istilah Struktur dan aturan#Date|Date]]

## Siapa membayar

Payer adalah pembayar, Payee penerima, Drawer Agent bank yang menarik cek. Rekening pembayar dan rekening agen belum tentu sama. Periksa pada bank mana cek ditarik.

[[Sumber camt.107#H0951|Baca h. 951–954]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=951|PDF 951]]

Istilah · [[Istilah Biaya cek dan administrasi#Drawer Agent|Drawer Agent]] · [[Istilah Orang bank dan rekening#Agent|Agent]] · [[Istilah Biaya cek dan administrasi#Payer|Payer]] · [[Istilah Biaya cek dan administrasi#Payee|Payee]]

## Cabang dan pusat

Bandingkan cek atas rekening sendiri dan rekening kantor pusat. Kewenangan cabang menggunakan rekening pusat membuat pemetaan berbasis pengirim pesan saja tidak cukup.

[[Sumber camt.107#H0955|Baca h. 955–957]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=955|PDF 955]]

Lihat [[Indeks skenario#camt.107|pembahasan kasus per halaman]] untuk bab ini.
