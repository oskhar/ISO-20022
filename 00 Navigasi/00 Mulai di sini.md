---
tags:
  - cbpr/mulai
edisi: "SR 2026"
---

# 00 Mulai di sini

> **Baca dari awal sampai akhir di satu berkas**
>
> [[00 Buku Utama ISO 20022|ISO 20022 untuk programmer backend]] memuat seluruh alur belajar, XML, validasi proyek, pembahasan ujian dan lampiran sumber. Catatan terpisah di bawah tetap tersedia untuk penelusuran graf.

**ISO 20022 untuk programmer backend · CBPR+ SR 2026**

Bayangkan tombol transfer ditekan dua kali. Setelah itu dua pesan masuk, disusul pemberitahuan kredit dan rekening koran. Berapa kali uang benar-benar berpindah? Kita baru bisa menjawab setelah tahu objek tiap pesan, siapa yang mengirim dan di buku siapa perubahan dicatat.

## Mulai dalam 20 menit

1. **5 menit** · Baca [[Satu pembayaran dari nol]] dan [[Mengapa standarnya seperti ini]]. Gambar jalur pesan dan perubahan saldo secara terpisah.
2. **5 menit** · Buka [[Peran]] lalu [[Setelmen]]. Coba jelaskan mengapa bank yang sama dapat menerima instruksi dan kemudian menjadi pengirim.
3. **5 menit** · Di [[Identitas]], pilih acuan yang mengikuti transaksi. Temukan alasan acuan tersebut berbahaya sebagai kunci tunggal.
4. **5 menit** · Kerjakan lima nomor pertama [[Simulasi A]]. Baca [[Pembahasan A]] setelah mencatat jawaban dan alasannya.

## Pilih kebutuhan

| Saya ingin | Mulai dari | Hasil yang perlu bisa ditunjukkan |
|---|---|---|
| Belajar dari awal | [[Rencana belajar]] | Menjelaskan alur tanpa hafalan kode |
| Membaca seluruh handbook | [[Peta materi]] · [[Indeks halaman]] | Menemukan penjelasan dan halaman asli |
| Membedakan dua pesan | [[Pilih pesan]] · [[Aturan yang berubah menurut pesan]] · [[Matriks profil]] | Menunjuk pemicu, penerima, versi, dan konsekuensi |
| Meneliti kasus sulit | [[Indeks skenario]] · [[Kasus cover]] · [[Pecahan koreksi dan transaksi baru]] | Melacak lokasi dana saat terjadi kegagalan |
| Mengartikan istilah | [[Glosarium]] · [[Indeks elemen]] · [[Kamus backend]] | Menjelaskan istilah dengan kata sendiri |
| Menelusuri status | [[Status]] · [[Kode alasan]] | Menentukan objek yang berubah |
| Menulis layanan | [[Praktikum backend]] · [[Validasi]] · [[Membaca XML dari sudut bisnis]] · [[Proyek akhir]] | Menjalankan contoh dan menguji efek ganda |
| Menyiapkan ujian | [[Jalur ujian]] · [[Kartu ingatan]] | Menjawab dengan bukti dan alasan |
| Meneliti perubahan | [[Versi dan perubahan]] · [[Audit cakupan]] | Menilai apa yang perlu diverifikasi ulang |

## Cara menggunakan di Obsidian

Buka folder yang juga berisi PDF sebagai vault. Gunakan Quick Switcher untuk membuka nama catatan, misalnya pacs.009 COV. Di Local Graph pilih kedalaman 1 lalu 2. Mulailah dari [[pacs.008]], lihat hubungannya dengan [[pacs.009 COV]], [[pacs.002]] dan [[pacs.004]]. Lihat [[Peta graf]] untuk arti hubungan dan filter. Diagram Mermaid ada di dalam berkas Markdown. Tautan antarnota tetap berguna tanpa diagram.

**Baca h.** menuju ekstrak teks yang dapat dicari. **PDF** membuka slide asli. Untuk gambar, warna, tanda hapus dan batas kemunculan percayai tampilan aslinya. Gunakan pencarian global dengan frasa seperti "Original UETR". Tambahkan filter `-path:"90 Sumber"` bila hanya ingin pembahasan.

## Batas pengetahuan

Acuan utama adalah *CBPR+ User Handbook SR 2026 Edition*, Maret 2026, [[Sumber Panduan sumber#H0001|h. 1]]–[[Sumber Panduan sumber#H0003|h. 3]]. Materi Indonesia merupakan penjelasan dan contoh belajar. Arsip Inggris membantu penelusuran seluruh halaman. Buku ini tidak memuat seluruh spesifikasi ISO, semua daftar kode aktif atau aturan setiap bank. Untuk keputusan implementasi, ikuti [[Versi dan perubahan]]. Contoh program dan penilaian latihan adalah desain pembelajaran lokal. Jangan memasukkan data nasabah nyata ke catatan latihan.
