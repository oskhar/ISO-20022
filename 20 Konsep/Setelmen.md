---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Setelmen

Setelmen adalah pemenuhan kewajiban uang pada **ruas tertentu**. Rekening nostro adalah rekening kami di bank lain. Bank lain menyebut rekening yang sama vostro, rekening Anda di kami. Karena pengelola buku memiliki wewenang mencatat saldo, pertanyaan tentang pengelola menentukan tahap pembayaran.

| Instruksi A → B | Siapa mengelola rekening? | Apa yang telah terjadi saat B menerima? | Jika tidak dapat dilanjutkan |
|---|---|---|---|
| INDA | B memegang rekening A | B masih perlu menyelesaikan ruas | Sebelum setelmen dapat menolak |
| INGA | A memegang rekening B | A telah mengkredit rekening B | Pengembalian diperlukan bila dana harus kembali |
| COVE | Dana lewat jalur lain | Kedatangan instruksi langsung tidak membuktikan dana tiba | Periksa jalur langsung dan pendanaan masing-masing |
| CLRG | Infrastruktur sesuai aturan sistem | Tergantung posisi sebelum atau sesudah penyelesaian sistem | Periksa aturan sistem dan bukti waktunya |

Sumber [[Sumber pacs.008#H0199|h. 199]]–[[Sumber pacs.008#H0205|h. 205]]. CLRG di tabel memberi konteks infrastruktur. Jangan menambahkannya sebagai pilihan profil pacs.008 CBPR+ dari tabel pembelajaran ini.

## Cara memilih respons

```mermaid
flowchart TD
  A["Terjadi masalah"] --> B{"Objeknya apa?"}
  B -->|Permintaan membatalkan| C["camt.055 atau camt.056"]
  B -->|Transfer bermasalah| D{"Ruas sudah selesai?"}
  D -->|Belum dan akan ditolak| E["pacs.002 RJCT"]
  D -->|Sudah dan perlu kembali| F["pacs.004"]
  D -->|Bukti belum cukup| G["Cari status dan mutasi"]
  C --> H["camt.029 untuk hasil kasus"]
  H -->|Bila perlu tindakan atas uang| D
```

**Kontra contoh** · A → B sudah selesai. B → C belum. C menolak karena rekening bermasalah. B melihat pacs.002 atas instruksinya kepada C dan menilai pengembalian pacs.004 kepada A. Keduanya konsisten karena menyasar ruas berbeda. Lihat [[Sumber pacs.004#H0437|h. 437]].

**Pertanyaan penguji** · Mengapa INDA tidak berarti seluruh pembayaran selalu belum selesai? INDA menjelaskan siapa yang akan melakukan setelmen saat instruksi dibuat. Besok ruas itu bisa sudah dibukukan. Simpan peristiwa aktual terpisah dari kode metode.

Terapkan di [[Kasus cover]], [[Status]], [[Rekonsiliasi]] dan [[Idempotensi]].
