---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Mengapa standarnya seperti ini

**Pertanyaan dasar** · Bila dua bank punya basis data dan jam kerja sendiri, bagaimana mereka dapat memahami kewajiban yang sama tanpa saling mengakses tabel internal?

Berikut penalaran belajar dari contoh handbook. Ini penjelasan konsekuensi desain, bukan klaim tentang maksud historis setiap penyusun standar.

## 1 · Arti datang sebelum bentuk

Tulisan “A membayar B untuk C” bisa berarti A melunasi utang C atau B menerima atas nama C. Menambahkan panjang kolom tidak menjawab pertanyaan tersebut. Peran Debtor, Creditor dan Ultimate memberi tempat berbeda untuk setiap arti. XML membuat batasnya terbaca mesin. Uji pemahaman dengan memindahkan C dari sisi pembayar ke sisi penerima di [[Peran]] dan amati elemen mana yang harus berubah. Lihat [[Sumber Fondasi#H0012|h. 12]] dan [[Sumber pacs.008#H0227|h. 227]].

## 2 · Identitas mengikuti umur objek

Satu faktur dapat dibayar bertahap, satu pembayaran dapat melewati beberapa bank dan satu pesan bisa diterima dua kali. Jika semuanya memakai kunci faktur, pembayaran sah kedua hilang. Jika semuanya memakai kunci kiriman, pengulangan bisnis dengan ID kiriman baru bisa lolos dua kali. Karena itu identitas kiriman, instruksi, transaksi, kasus dan mutasi harus dijaga pada tingkatnya sendiri. Lihat [[Identitas]] serta [[Sumber pacs.008#H0209|h. 209]]–[[Sumber pacs.008#H0210|h. 210]].

## 3 · Kebenaran mempunyai lingkup

Setiap bank dapat memberi bukti kuat tentang bukunya sendiri. Ketika bank B berkata setelmen ruasnya selesai, ia belum tentu tahu apakah D sudah mengkredit toko. Status yang lebih rinci mencegah penerima mengambil kesimpulan di luar kewenangan pelapor. [[Sumber pacs.002#H0384|h. 384]] dan [[Sumber camt.054#H0691|h. 691]] menjelaskan mengapa sistem perlu menyimpan sumber, objek dan waktu untuk setiap klaim.

## 4 · Pemulihan harus meninggalkan jejak

A tidak bisa membatalkan transaksi basis data milik B dengan tombol rollback lokal. Setelah setelmen, pengembalian memiliki instruksi, identitas, nilai dan alasan sendiri. Menghapus transaksi asal merusak kemampuan mencocokkan laporan kedua bank, terutama ketika pengembalian hanya sebagian. Telusuri [[Sumber pacs.004#H0437|h. 437]] dan [[Sumber pacs.004#H0441|h. 441]], lalu coba [[Praktikum backend]].

## 5 · Standar umum perlu batas penggunaan

Model umum melayani banyak pasar. Kebebasan seperti dua bentuk alamat dan beberapa cara mengenali bank memberi ruang interoperabilitas, tetapi makin banyak alternatif makin sulit memproses secara otomatis. Profil layanan memilih kombinasi yang dapat dioperasikan. [[pacs.008 STP]] menukar sebagian keluwesan dengan pemrosesan yang lebih terprediksi. Sebaliknya, bila data tidak muat, perlu kebijakan perbaikan yang transparan. Baca [[Sumber pain.001#H0058|h. 58]], [[Sumber pacs.008#H0233|h. 233]] dan [[Sumber pacs.008 STP#H0259|h. 259]].

## 6 · Waktu pembaruan berbeda

Jenis pesan bisa stabil sementara daftar alasan bertambah. Versi skema, versi profil dan versi kode yang terpisah mencegah perubahan kecil memaksa pergantian semua komponen. Harga yang dibayar adalah kebutuhan menyimpan bukti aturan yang digunakan saat menerima pesan. Baca [[Sumber Fondasi#H0021|h. 21]], [[Sumber head.001#H0033|h. 33]] dan [[Versi dan perubahan]].

**Uji kesimpulan** · Untuk setiap bidang yang hendak dihapus dari model internal, tanyakan siapa yang kehilangan kemampuan mengambil keputusan, kasus mana yang tidak lagi dapat dibedakan dan bukti apa yang sulit dipulihkan. Jika jawabannya “tidak tahu”, buka diagram di [[Indeks skenario]] dan uji dengan satu contoh kegagalan.
