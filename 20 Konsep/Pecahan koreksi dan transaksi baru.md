---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Pecahan koreksi dan transaksi baru

## Empat pola yang mirip di layar

| Kejadian | Identitas | Mengapa |
|---|---|---|
| Meneruskan transaksi yang sama | Pertahankan UETR sesuai [[Sumber pacs.008#H0209\|h. 209]] | Agar beberapa ruas tetap dapat dilacak sebagai satu perjalanan |
| Langsung dan cover | UETR sama pada pacs.008 dan pacs.009 COV, [[Sumber pacs.009 COV#H0338\|h. 338]] | Dua jalur terkait untuk satu transaksi |
| Memperbaiki perantara cover yang salah pada contoh [[Sumber pacs.009 COV#H0368\|h. 368]] | B memakai UETR sama saat merutekan kembali ke C setelah Z menolak | Kewajiban awal belum berubah menjadi dua pembayaran |
| Memecah pembayaran yang melampaui ambang sistem pada [[Sumber pacs.008#H0247\|h. 247]] dan [[Sumber pacs.009 core#H0291\|h. 291]] | Setiap pecahan memiliki UETR baru serta penanda layanan pemecahan | Setiap bagian berjalan sebagai pembayaran tersendiri |

Ada pula pembayaran baru untuk biaya. Di [[Sumber camt.025#H0547|h. 547]] dan [[Sumber camt.106#H0911|h. 911]] pelunasan mendapat UETR baru, sementara Charges Identification menghubungkan ke permintaan biaya. Pengembalian memiliki Original UETR pada [[Sumber pacs.004#H0437|h. 437]]. Jangan menciptakan aturan tunggal “setiap kiriman baru mendapat UETR baru” maupun “semua yang berkaitan dengan faktur wajib satu UETR”.

## Latihan pemecahan

Skenario rekaan untuk memodelkan skema yang **memang mendukung** pemecahan seperti dua contoh buku. Angka berikut tidak mewakili batas layanan asli. Mekanisme ini tidak boleh diasumsikan berlaku pada jalur lain.

| Objek | Nilai EUR | Keadaan |
|---|---:|---|
| Induk U0 | 150 | Menunggu hasil bagian |
| Bagian U1 | 90 | Terselesaikan pada ruas yang diperiksa |
| Bagian U2 | 60 | Ditolak pada ruas yang diperiksa |

Jumlah yang direncanakan 90 + 60 = 150. Jumlah yang telah diselesaikan pada ruas yang ditinjau 90. Sisa yang perlu ditelusuri 60. Jangan menjumlahkan induk dan anak menjadi 300. Jangan mengulang seluruh induk, sebab bagian pertama telah diproses. Tindakan lanjutan memerlukan aturan skema dan keputusan operasional.

**Model lokal** · Simpan hubungan induk, anak, nomor bagian, nilai, mata uang, acuan sistem dan status setiap bagian. Catat percobaan rute terpisah dari bagian. Bila ada dua percobaan untuk U2, jumlah bagian tetap dua.

## Latihan koreksi

B mengirim cover ke Z. Z menolak karena tidak memegang rekening D. B lalu menggunakan jalur C. Bila penyaring duplikat menolak semua UETR yang pernah terlihat, uang tidak mencapai C. Bila pengolah selalu mendebit setiap kiriman baru, timbul risiko ganda. Pertanyaan yang diperlukan adalah apakah ada tindakan keuangan yang sudah selesai dan apa buktinya. Periksa penolakan sebelum koreksi dan jejak buku setelahnya. Contoh spesifik [[Sumber pacs.009 COV#H0368|h. 368]] tidak memberikan izin untuk otomatis mengirim ulang semua pembayaran gagal.

Pelajari [[Identitas]], [[Kasus cover]], [[Idempotensi]] dan [[pacs.009 core]].
