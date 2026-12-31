---
tags:
  - cbpr/indeks
edisi: "SR 2026"
---

# Peta graf

Hubungan yang bisa diklik ada pada tautan antarcatatan. Diagram berikut menjelaskan **arti** hubungan. Graph View bawaan menampilkan koneksi tanpa nama hubungan bisnis. Garis di graf sendiri tidak menunjukkan pergerakan uang.

```mermaid
flowchart LR
  A["pain.001"] -->|memulai| B["pacs.008"]
  A -->|status inisiasi| C["pain.002"]
  B -->|didanai bila COVE| D["pacs.009 COV"]
  B -->|status ruas| E["pacs.002"]
  B -->|pengembalian| F["pacs.004"]
  B -->|permintaan pembatalan| G["camt.056"]
  G -->|hasil kasus| H["camt.029"]
  B -->|dapat menghasilkan entri| J["Rekening"]
  J -->|notifikasi| K["camt.054"]
  J -->|laporan intrahari| L["camt.052"]
  J -->|rekening koran| M["camt.053"]
```

- **Memulai dan melaporkan** · [[pain.001]] → [[pacs.008]] atau [[pain.002]]. [[pain.008]] → [[pacs.003]]. [[pacs.010]] dapat memicu [[pacs.009 core]].
- **Menyediakan dana** · [[pacs.008]] bersanding dengan [[pacs.009 COV]]. [[pacs.009 ADV]] bersanding dengan [[pacs.009 core]].
- **Menjelaskan hasil** · [[pacs.002]] → [[Status]] → [[Kode alasan]]. [[pacs.004]] → [[Nominal]] dan [[Identitas]].
- **Mengurus kasus** · [[camt.055]] → [[camt.056]] → [[camt.029]]. Hasilnya dapat perlu tindakan pembayaran.
- **Membuktikan catatan** · [[camt.054]] ↔ [[camt.052]] ↔ [[camt.053]] → [[Rekonsiliasi]].
- **Menguji aturan** · [[head.001]] → [[Matriks profil]] → [[Validasi]] → [[Praktikum backend]].

## Filter untuk penelitian

Gunakan di kolom pencarian Graph View. Matikan tampilan lampiran jika simpul PDF mendominasi. Untuk grup warna, pakai satu kueri per grup.

| Tujuan | Kueri |
|---|---|
| Menampilkan materi inti | `path:"10 Materi"` |
| Menyembunyikan arsip dan indeks | `-path:"90 Sumber" -tag:#cbpr/indeks` |
| Inisiasi | `tag:#cbpr/pain` |
| Penyelesaian | `tag:#cbpr/pacs` |
| Manajemen kas | `tag:#cbpr/camt` |
| Pola aplikasi | `tag:#cbpr/backend` |
| Latihan | `tag:#cbpr/ujian` |

Properti halaman_awal dan halaman_akhir menyatakan batas fisik. msg_def dan biz_svc menyatakan pasangan versi bila tercantum pada [[Sumber head.001#H0034|h. 34]]. Gunakan Backlinks, yaitu daftar catatan yang menunjuk halaman aktif, untuk menemukan soal yang berkaitan dengan bab yang sedang dibaca.

Coba riset dari [[camt.054]]. Buka backlink dari [[Kasus cover]], tentukan rekening yang dilaporkan, lalu cari [[Sumber camt.054#H0691|h. 691]]. Susun kesimpulan dalam [[Jurnal belajar]] dengan bukti dan satu kemungkinan yang belum bisa disimpulkan.
