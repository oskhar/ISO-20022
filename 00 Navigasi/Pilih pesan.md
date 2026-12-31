---
tags:
  - cbpr/indeks
edisi: "SR 2026"
---

# Pilih pesan

Mulai dari **pekerjaan yang diminta**, lalu tentukan pengirim, penerima dan objeknya. Setiap bagian mengandung contoh, bukan keputusan lengkap routing produksi. Baca [[Matriks profil]] sebelum memilih versi.

## Uang bergerak atau baru diberi tahu?

| Pekerjaan | Pesan | Pembeda |
|---|---|---|
| Meminta transfer dari rekening | [[pain.001]] | Inisiasi ke bank terkait |
| Meminta penagihan debit langsung | [[pain.008]] | Penagih memulai berdasarkan mandat |
| Melaporkan hasil inisiasi | [[pain.002]] | Menunjuk permintaan pain |
| Menjalankan transfer nasabah antarbank | [[pacs.008]] | Pihak ekonomi nasabah |
| Menjalankannya dengan pembatasan pemrosesan otomatis | [[pacs.008 STP]] | Profil khusus dan pembatasan data |
| Menjalankan transfer milik lembaga | [[pacs.009 core]] | Termasuk penyelesaian pemberitahuan ADV |
| Memberi tahu lebih awal akan transfer lembaga | [[pacs.009 ADV]] | Dana datang melalui core |
| Menyediakan dana bagi transfer nasabah langsung | [[pacs.009 COV]] | Memuat transfer nasabah dasar |
| Menagih debit nasabah antarbank | [[pacs.003]] | Bandingkan pemrakarsa dengan pain.008 |
| Menagih debit lembaga | [[pacs.010]] | Dapat berupa pemindahbukuan atau memicu transfer |

## Ada masalah atau perlu laporan?

| Pertanyaan | Pilihan |
|---|---|
| Apa status instruksi pacs? | [[pacs.002]] |
| Dana yang sudah diselesaikan perlu kembali? | [[pacs.004]] |
| Batalkan permintaan awal? | [[camt.055]] |
| Minta pembatalan pembayaran antarbank? | [[camt.056]] |
| Berikan hasil atau perkembangan investigasi pembatalan? | [[camt.029]] |
| Bagaimana aplikasi menangani notifikasi atau permintaan biaya terkait? | [[camt.025]] |
| Posisi atau aktivitas intrahari? | [[camt.052]] |
| Mutasi buku dan saldo pada periode? | [[camt.053]] |
| Kabarkan debit atau kredit tertentu? | [[camt.054]] |
| Pemilik memperkirakan penerimaan dana? | [[camt.057]] |
| Batalkan pemberitahuan perkiraan? | [[camt.058]] |
| Minta laporan rekening tertentu? | [[camt.060]] |

## Biaya, cek, dan administrasi

- Pengelola memberitahukan biaya melalui [[camt.105]] atau [[camt.105 MLP]]. Permintaan pelunasan menggunakan [[camt.106]] atau [[camt.106 MLP]].
- Rincian pengajuan cek menggunakan [[camt.107]]. Permintaan penghentian menggunakan [[camt.108]]. Tindakan bank tertarik dilaporkan lewat [[camt.109]].
- Kabar operasional satu arah menggunakan [[admi.024]]. Untuk investigasi lihat objek kasusnya. Header bisnis [[head.001]] menyertai dokumen terkait.

## Latihan memilih sebelum melihat solusi

Sebuah perusahaan meminta pembatalan pembayaran yang penagihannya terduplikasi. Apa satu pesan yang pasti benar?

> [!success]- Cara menjawab
> Informasinya belum cukup. Jika objeknya inisiasi, mulai dari camt.055. Jika bank harus menghentikan instruksi pembayaran antaragen, lihat camt.056. Jika dana sudah diselesaikan, pelajari pengembalian. Jika yang ganda hanya pemberitahuan, selidiki salinan dan rekonsiliasi. Minta identitas transaksi dasar dan status setiap ruas.
