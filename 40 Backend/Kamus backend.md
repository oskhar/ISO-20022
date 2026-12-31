---
tags:
  - cbpr/backend
edisi: "SR 2026"
---

# Kamus backend

Untuk istilah perbankan lihat [[Glosarium]]. Istilah di sini menjelaskan desain latihan, bukan kata wajib di XML.

| Istilah | Arti praktis |
|---|---|
| Backend | Bagian sistem yang mengolah data dan keputusan di balik aplikasi |
| Payload | Isi data yang diterima atau dikirim |
| Parser | Komponen yang membaca teks menjadi struktur data |
| Schema | Definisi bentuk data, misalnya XSD untuk XML |
| Validator | Pemeriksa apakah input memenuhi seperangkat aturan tertentu |
| Routing | Pemilihan pengolah atau tujuan berdasarkan data seperti jenis dan profil pesan |
| Mapping | Penetapan hubungan antara bidang asal dan bidang tujuan |
| Canonical model | Model data internal bersama dengan arti yang stabil di tengah perubahan format eksternal |
| Enrichment | Penambahan data dari sumber yang dapat ditelusuri |
| Repair | Perbaikan data bermasalah melalui prosedur yang diizinkan |
| Truncation | Pemotongan data ketika batas format tujuan lebih kecil |
| Correlation | Menghubungkan bukti terpisah yang merujuk objek bisnis yang sama |
| Event | Catatan bahwa sesuatu terjadi pada waktu tertentu |
| State | Keadaan objek yang disimpulkan dari bukti saat ini |
| State machine | Aturan perpindahan dari satu keadaan ke keadaan lain |
| Invariant | Syarat yang harus selalu benar, misalnya jumlah pengembalian tidak melampaui sisa pokok pada simulasi satu mata uang |
| Ledger | Buku besar yang mencatat pergerakan nilai |
| Posting | Tindakan mencatat efek ke buku |
| Idempotency | Mengolah ulang perintah yang sama tanpa menambah efek bisnis lagi |
| Deduplication | Mendeteksi dan menangani masukan ganda |
| Retry | Mengulangi upaya setelah suatu kegagalan |
| Timeout | Batas menunggu terlampaui. Proses di sisi lain bisa saja sudah berhasil |
| Replay | Memproses kembali data yang pernah datang |
| Race condition | Hasil bergantung pada urutan operasi serentak, misalnya dua pekerja sama-sama menganggap tagihan belum dibayar |
| Database transaction | Sekumpulan operasi penyimpanan yang disahkan atau dibatalkan bersama |
| Atomic | Semua perubahan berhasil bersama atau tidak satupun diterapkan |
| Commit dan rollback | Mengesahkan atau membatalkan perubahan dalam transaksi basis data |
| Unique constraint | Aturan basis data yang mencegah nilai atau gabungan kolom tertentu berulang |
| Foreign key | Hubungan yang mengharuskan acuan menunjuk baris induk yang ada |
| Inbox | Tabel penanda pesan masuk yang sudah diproses |
| Outbox | Tabel rencana pengiriman yang disimpan bersama perubahan lokal |
| Worker | Proses pelaksana pekerjaan dari antrean atau tabel |
| Audit trail | Riwayat bukti, tindakan, versi aturan, waktu dan pelaku |
| Quarantine | Penahanan data yang belum aman diproses sampai diperiksa |
| Fail closed | Bila belum dapat memverifikasi, hentikan tindakan berisiko hingga syarat jelas |
| Snapshot | Salinan keadaan ketika peristiwa terjadi |
| Fixture | Data contoh yang dikontrol untuk pengujian |
| Assertion | Pemeriksaan hasil yang diharapkan oleh program uji |
| Regression test | Pengujian ulang untuk mendeteksi rusaknya fungsi lama setelah perubahan |
| API | Antarmuka yang menyediakan operasi suatu sistem untuk sistem lain |
| SQL | Bahasa untuk mengelola dan menanyakan data relasional |
| SQLite | Mesin basis data tertanam yang dipakai dalam latihan tanpa server tambahan |
| Decimal | Tipe angka desimal yang dapat mewakili nilai seperti 0,1 secara tepat |
| Byte | Satuan ukuran data. Jumlah byte teks tidak selalu sama dengan jumlah karakter |
| UTF-8 | Cara menyandikan teks menjadi byte dengan panjang bervariasi |
| Cut-off | Batas waktu operasional agar proses masih masuk siklus tertentu |
| Reconciliation | Rekonsiliasi, mencocokkan dua sumber bukti serta menjelaskan selisih |

Lanjut ke [[Validasi]], [[Idempotensi]] dan [[Praktikum backend]].
