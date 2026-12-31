---
tags:
  - cbpr/backend
edisi: "SR 2026"
---

# Idempotensi

**Tujuan.** Penerimaan ulang pesan yang sama tidak boleh menyebabkan efek keuangan dua kali. Dua pembayaran sah yang kebetulan sama besar harus tetap diproses masing-masing.

## Pisahkan empat bentuk kemiripan

| Kejadian | Tindakan lokal yang masuk akal |
|---|---|
| Identitas kiriman sama, isi sama | Kembalikan hasil terdahulu, simpan jejak penerimaan ulang |
| Identitas kiriman sama, isi berbeda | Tahan konflik dan selidiki. Jangan timpa versi awal |
| UETR sama, jenis pesan berbeda | Hubungkan perjalanan. Status, cover dan pengembalian punya efek berbeda |
| Nominal, penerima dan tanggal sama, instruksi berbeda | Periksa duplikasi bisnis sesuai kebijakan. Jangan membuang otomatis |

PssblDplct dan PDIndicator di [[Sumber head.001#H0038|h. 38]] adalah sinyal pemeriksaan. COPY, DUPL dan CODU pada [[Sumber head.001#H0037|h. 37]] menjelaskan salinan laporan. DUPL pada [[Sumber camt.056#H0836|h. 836]] adalah alasan pembatalan pembayaran ganda. Menjadikan semua DUPL satu kondisi dapat membatalkan transaksi yang sah.

## Model untuk diskusi desain

```mermaid
erDiagram
    PAYMENT ||--o{ LEG : memiliki
    LEG ||--o{ EVENT : mengalami
    MESSAGE ||--o{ EVENT : membuktikan
    PAYMENT ||--o{ INVESTIGATION : ditelusuri
    PAYMENT ||--o{ RETURN_ITEM : dikembalikan
    ACCOUNT ||--o{ ENTRY : mencatat
    ENTRY ||--o{ OBSERVATION : terlihat
    MESSAGE ||--o{ OBSERVATION : melaporkan
```

Garis dengan dua batang menyatakan tepat satu, lingkaran dan cabang berarti nol atau banyak. PAYMENT adalah transaksi ekonomi, LEG satu ruas, MESSAGE kiriman, EVENT kejadian, INVESTIGATION kasus, RETURN_ITEM satu pengembalian, ACCOUNT rekening, ENTRY mutasi dan OBSERVATION bukti tampilan pada laporan. Ini model parsial. Pada implementasi, sediakan pula penampungan bukti tanpa pasangan dan hubungan transaksi ke rincian mutasi gabungan.

## Batas transaksi lokal

1. Periksa identitas kiriman menurut konteks layanan dan masa keunikan yang disepakati. Contoh lingkup adalah lingkungan, pengirim, penerima, layanan, jenis dan ID bisnis. Identitas bisnis tindakan perlu kontrol terpisah.
2. Dalam satu transaksi basis data, masukkan penanda inbox dengan batas unik, validasi keadaan, simpan perubahan buku yang sah dan rencana outbox. Hindari pemeriksaan “jika belum ada” tanpa proteksi serentak.
3. Sesudah commit, worker mengirim dari outbox. Bila proses mati di antara pengiriman dan penandaan, pesan dapat terkirim lagi. Gunakan acuan stabil dan pemeriksaan penerima. Ini tidak menjamin tepat satu pengiriman melintasi dua sistem.
4. Bila koneksi terputus setelah permintaan debit, hasilnya tidak diketahui. Telusuri bukti sebelum mencoba ulang. Jangan menganggap timeout sebagai penolakan.

## Uji kegagalan

| Gangguan | Harapan |
|---|---|
| Proses mati sebelum commit | Tidak ada efek parsial |
| Mati sesudah commit sebelum balasan | Pengulangan mengembalikan hasil yang telah ada |
| Dua worker mencoba efek yang sama | Hanya satu efek bisnis tercatat |
| Dua return parsial memakai Original UETR sama | Bedakan ID return dan cek sisa pokok secara serentak |
| camt.054 lalu camt.053 memuat entri sama | Dua bukti, satu mutasi |
| PDCR lalu CNCL, dana belum kembali | Kasus selesai, rekonsiliasi dana masih terbuka |

Coba [[Praktikum backend]], [[Identitas]], [[Rekonsiliasi]] dan [[Status]].
