---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Identitas

Misalkan Rani mengirim satu instruksi untuk faktur INV7 lewat A → B → D. Saat B meneruskan, ia membuat kiriman kepada tetangga baru. Toko tetap memerlukan INV7 untuk melunasi piutang. Itulah alasan ada beberapa identitas.

| Acuan contoh | A → B | B → D | Menjawab pertanyaan |
|---|---|---|---|
| BizMsgIdr dan MsgId | MSG-A9 | MSG-B8 | Kiriman mana? |
| InstrId | IA17 | IB09 | Instruksi antar tetangga mana? |
| EndToEndId | INV7 | INV7 | Referensi bisnis apa yang harus sampai? |
| UETR | U1 | U1 | Perjalanan transaksi mana? |
| TxId bila digunakan | TX77 | TX77 | Apa acuan agen pertama? |
| Referensi kliring | sesuai ruas | sesuai ruas | Apa acuan infrastruktur? |

U1 adalah singkatan ilustratif. Contoh bentuk UUID v4 adalah `b5e8f289-54bd-4cf0-b6fe-18236cfa2a78`. Baca [[Pecahan koreksi dan transaksi baru]] untuk pengecualian seperti pemecahan di [[Sumber pacs.008#H0247|h. 247]] dan [[Sumber pacs.009 core#H0291|h. 291]]. Buat pengenal baru menggunakan pustaka UUID v4 untuk transaksi baru sesuai peran pembuat. Jangan menghasilkan ulang pada setiap penerusan. Lihat [[Sumber head.001#H0031|h. 31]], [[Sumber pain.001#H0050|h. 50]], [[Sumber pain.001#H0074|h. 74]], [[Sumber pacs.008#H0209|h. 209]]–[[Sumber pacs.008#H0210|h. 210]].

## Pemetaan yang perlu diingat

| Asal | Tujuan | Alasan |
|---|---|---|
| InstrId pacs.008 langsung | EndToEndId pacs.009 COV, [[Sumber pacs.009 COV#H0346\|h. 346]] | Mengaitkan jalur pendanaan |
| InstrId pacs.009 ADV | EndToEndId pacs.009 core pelunasnya, [[Sumber pacs.009 ADV#H0315\|h. 315]] | Mencocokkan pemberitahuan |
| UETR asli | Original UETR pacs.004, [[Sumber pacs.004#H0437\|h. 437]] | Mengaitkan pengembalian |
| Charges Identification camt.106 | EndToEndId pacs.009 contoh [[Sumber camt.106 MLP#H0935\|h. 935]] | Mencocokkan biaya |
| ID kasus dan pencipta | Resolved Case di camt.029, [[Sumber camt.029#H0779\|h. 779]] | Menjawab kasus tertentu |

**Jebakan** · Aturan “pertahankan EndToEndId” berlaku di rantai terkait. Saat membentuk rantai pendanaan baru untuk COV ada aturan pembentukan tersendiri. Jika InstrId langsung IA17 dan referensi faktur INV7, cari IA17 di EndToEndId COV. Simpan INV7 pada konteks pelanggan.

**Pilihan desain** · Pisahkan tabel kiriman, instruksi ruas, transaksi bisnis, hubungan antar pesan dan efek pembukuan. Gunakan referensi untuk mencari kandidat, lalu verifikasi peran dan konteks. NOTPROVIDED dapat muncul berkali-kali. Baca [[Idempotensi]] dan [[Kasus cover]].
