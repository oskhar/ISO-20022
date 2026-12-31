---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Nominal

Uang memiliki **nilai, mata uang, peran dan waktu**. Nilai 100 pada tagihan, 100 pada setelmen dan 100 pada laporan bisa menunjuk satu peristiwa dari tiga perspektif. Menambahkan semuanya menghasilkan angka yang tidak bermakna.

## Tiga contoh hitung

1. **Biaya dipotong** · Instruksi USD 100, B mengambil 10 dan C mengambil 5. Ruas pertama 100, berikutnya 90 lalu 85. Instructed Amount tetap 100. Biaya debitur yang ditagih terpisah tidak dapat diketahui hanya dari 85. Lihat [[Sumber pacs.008#H0217|h. 217]].
2. **Prabayar** · Untuk instruksi 100 dengan biaya agen 30 yang dipersiapkan sebelumnya, ruas dapat membawa 130. Agen mengambil 30 dan meneruskan 100. Jangan mencatat 130 sebagai pokok pelanggan. Lihat [[Sumber pacs.008#H0218|h. 218]]–[[Sumber pacs.008#H0219|h. 219]].
3. **Valuta asing** · CAD 100 × 0,83 USD per CAD = USD 83. Jika setelah penukaran ada potongan USD 3 sesuai perjanjian, hasilnya USD 80. Kurs tidak otomatis menjadi 0,80. Contoh hitung memperluas [[Sumber pacs.008#H0214|h. 214]] dan [[Sumber pacs.008#H0220|h. 220]].

## Pemeriksaan backend

- Simpan nilai sebagai desimal tepat atau bilangan unit terkecil dengan skala sesuai mata uang. Contoh USD 10,25 dapat disimpan sebagai 1025 sen. Hindari angka pecahan biner untuk penjumlahan uang.
- Simpan kurs dengan arah, sumber, ketelitian, waktu dan aturan pembulatan yang disepakati. Jangan memakai dua desimal untuk semua mata uang dan kurs.
- Bedakan biaya yang sudah dikurangkan, prabayar, serta biaya dibukukan terpisah. Charges Information bisa membawa riwayat. Tentukan mana yang baru pada ruas sekarang sebelum menghitung selisih.
- DEBT di [[pacs.008]] dan DEBT pada [[pacs.004]] mempunyai batas berbeda, [[Sumber pacs.008#H0216|h. 216]] dan [[Sumber pacs.004#H0422|h. 422]]. Terapkan kebijakan per profil.
- Untuk pengembalian sebagian cek akumulasi pada dasar mata uang dan jumlah yang sama. Jangan bandingkan jumlah antarbank setelah biaya dengan pokok sebelum biaya tanpa normalisasi.

**Latihan** · Atas pokok USD 100 sudah dikembalikan 35. Dua pekerja serentak masing-masing meminta pengembalian 40. Berapa risiko?

> [!success]- Jawaban
> Jika masing-masing membaca sisa 65 lalu keduanya lolos, total menjadi 115. Kunci catatan pokok atau perbarui bersyarat dalam satu transaksi basis data. Satu permintaan 40 menyisakan 25. Tahan yang kedua untuk pemeriksaan. Ini contoh batas lokal tanpa kurs dan biaya. Lihat [[Praktikum backend]].
