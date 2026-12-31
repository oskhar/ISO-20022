---
tags:
  - cbpr/camt
edisi: "SR 2026"
halaman_awal: 550
halaman_akhir: 596
msg_def: "camt.052.001.08"
biz_svc: "swift.cbprplus.04"
---

# camt.052

**Apa posisi rekening selama hari berjalan?**

`camt.052.001.08` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[camt.053]] · [[camt.054]] · [[camt.060]] · [[Rekonsiliasi]]

[[Peta materi]] · [[Glosarium]] · [[Sumber camt.052|Seluruh halaman 550–596]]

## Laporan sementara

Pengelola rekening mengirim laporan kepada pemilik atau pihak berkuasa. Bisa berisi saldo, entri atau keduanya pada suatu waktu. Gunakan untuk memantau posisi kas. Dua laporan harian bisa memuat entri yang sama.

[[Sumber camt.052#H0550|Baca h. 550–552]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=550|PDF 550]]

## Alamat laporan

Group Header menyatakan ID, waktu, penerima, acuan permintaan bila ada dan informasi tambahan. Pemilik rekening mungkin memberi izin bendahara grup menerima laporan. Periksa hak penerima sebelum menampilkan data.

[[Sumber camt.052#H0553|Baca h. 553–558]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=553|PDF 553]]

Istilah · [[Istilah Instruksi dan uang#Group Header|Group Header]]

## Laporan berhalaman

H.551 menyebut batas InterAct 100.000 byte. Simpan ID laporan, rekening, mata uang, urutan elektronik serta nomor halaman. Last Page memberi tahu batas akhir. Untuk laporan berisi transaksi dan saldo, menaruh saldo di halaman akhir merupakan anjuran.

[[Sumber camt.052#H0559|Baca h. 559–563]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=559|PDF 559]]

Istilah · [[Istilah Bahasa pembayaran#InterAct|InterAct]]

## Urutan dan periode

Electronic Sequence Number wajib. Nilainya tetap antarhalaman laporan yang sama, bertambah untuk laporan berikut. Reporting Sequence, Legal Sequence Number dan waktu cakupan punya fungsi terpisah. Copy Duplicate menjelaskan pengiriman ulang dan Reporting Source menyatakan sumber.

[[Sumber camt.052#H0564|Baca h. 564–570]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=564|PDF 564]]

Istilah · [[Istilah Laporan dan pengecualian#Electronic Sequence Number|Electronic Sequence Number]] · [[Istilah Laporan dan pengecualian#Legal Sequence Number|Legal Sequence Number]] · [[Istilah Laporan dan pengecualian#Reporting Sequence|Reporting Sequence]] · [[Istilah Laporan dan pengecualian#Reporting Source|Reporting Source]]

## Lingkup saldo

Identifikasi rekening, rekening terkait dan bunga. Jangan gabungkan nilai dua rekening bermata uang sama kecuali ada kebutuhan agregasi. Bunga yang dilaporkan sebagai rincian belum tentu entri pembukuan tersendiri.

[[Sumber camt.052#H0571|Baca h. 571–574]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=571|PDF 571]]

## Saldo mana

ITAV adalah saldo tersedia sementara, ITBD saldo buku sementara. CLBD saldo buku penutup, CLAV saldo tersedia penutup dan FWAV ketersediaan mendatang. Cocokkan tipe dan waktu yang sama. Transaction Summary merangkum aktivitas, jangan menambahkannya lagi sebagai entri.

[[Sumber camt.052#H0575|Baca h. 575–578]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=575|PDF 575]]

Istilah · [[Istilah Laporan dan pengecualian#Transaction Summary|Transaction Summary]]

## Entri

Pasangkan nominal dengan CRDT atau DBIT. Baca penanda pembalikan, status, tanggal buku, tanggal nilai dan ketersediaan. Gunakan referensi pengelola untuk investigasi. Rekam status agar entri belum dibukukan tidak masuk total buku.

[[Sumber camt.052#H0579|Baca h. 579–582]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=579|PDF 579]]

## Kategori

Bank Transaction Code berjenjang dari domain ke keluarga dan subkeluarga. Validasi kombinasi dari daftar eksternal. Periksa rincian biaya, jumlah asal dan acuan pesan tambahan sebelum menyimpulkan penyebab selisih.

[[Sumber camt.052#H0583|Baca h. 583–586]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=583|PDF 583]]

Istilah · [[Istilah Laporan dan pengecualian#Bank Transaction Code|Bank Transaction Code]]

## Menelusuri rincian

Turun dari Entry ke Entry Details dan Transaction Details. Referensi, pihak, bank dan informasi faktur membantu menemukan asal satu baris gabungan. Jumlah rincian menjelaskan entri induk. Menambahkan keduanya menggandakan hasil.

[[Sumber camt.052#H0587|Baca h. 587–591]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=587|PDF 587]]

Istilah · [[Istilah Laporan dan pengecualian#Transaction Details|Transaction Details]] · [[Istilah Laporan dan pengecualian#Entry Details|Entry Details]] · [[Istilah Laporan dan pengecualian#Entry|Entry]]

## Empat pola

Bandingkan laporan saldo saja, transaksi intrahari, beberapa laporan disusul rekening koran, serta transaksi dan saldo bersama. Tandai entri yang sama antar laporan untuk menguji deduplikasi.

[[Sumber camt.052#H0592|Baca h. 592–596]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=592|PDF 592]]

Lihat [[Indeks skenario#camt.052|pembahasan kasus per halaman]] untuk bab ini.
