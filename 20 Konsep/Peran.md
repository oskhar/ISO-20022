---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Peran

**Pertanyaan pertama saat membaca diagram adalah siapa mewakili siapa.** Pada pembayaran PT Anak, pusat pembayaran grup mengajukan perintah, PT Induk menyediakan rekening dan toko menerima hasil melalui perusahaan penagihan.

| Pertanyaan | Jawaban contoh | Peran |
|---|---|---|
| Siapa mengajukan instruksi? | Pusat pembayaran | Initiating Party |
| Siapa wajib melunasi faktur? | PT Anak | Ultimate Debtor |
| Rekening siapa didebit? | PT Induk | Debtor |
| Siapa mengelolanya? | Bank A | Debtor Agent |
| Siapa menerima di rekeningnya? | Perusahaan penagihan | Creditor |
| Siapa melayani rekening itu? | Bank D | Creditor Agent |
| Untuk manfaat siapa tagihan dilunasi? | Toko | Ultimate Creditor |

Contoh ini mengandaikan hubungan kelompok dan kuasa yang sah serta terpenuhinya premis ultimate parties. [[Sumber pain.001#H0069|h. 69]] membedakan pemrakarsa dari pemilik kewajiban dan membahas hubungan rekening yang diregulasi. Jangan mengisi ultimate hanya untuk mengulang nama pihak biasa. Pelajari [[Sumber pacs.008#H0227|h. 227]]–[[Sumber pacs.008#H0230|h. 230]].

## Peran berubah menurut ruas

Untuk jalur A → B → C → D, anggap A dan D tetap sebagai agen nasabah. Bila kita sedang memproses B → C, B memberi instruksi dan C menerima. Pada C → D, C memberi instruksi dan D menerima. Pada balasan D → C arah pesan berubah lagi. Jangan jadikan atribut tetap bank C sebagai “penerima”.

- **Riwayat** · Previous Instructing Agents menunjuk pihak yang sudah dilalui.
- **Sekarang** · Instructing dan Instructed Agent adalah pasangan tetangga.
- **Rencana** · Intermediary Agents adalah perantara yang masih relevan untuk mencapai bank tujuan. Periksa diagram [[Sumber pacs.008#H0224|h. 224]] dan batas [[Sumber pacs.008#H0225|h. 225]]. Hindari memasukkan sembarang bank hanya karena muncul dalam sejarah.
- **Rekening** · Nomor rekening pihak, nomor rekening bank dan Settlement Account menjawab pertanyaan berbeda. Cocokkan pemilik, pengelola, mata uang serta tujuan.

## Mengapa ini penting bagi struktur data

Simpan identitas pihak terpisah dari peran. Satu bank bisa muncul sebagai agen nasabah di [[pacs.008]] sekaligus pihak utama di [[pacs.009 COV]]. Contoh kunci lokal untuk peran adalah (pesan, jalur elemen, urutan). Simpan pula potret nama dan alamat yang diterima saat itu. Jika data master berganti besok, audit transaksi kemarin masih harus bisa dibaca.

Baca [[Identitas]], [[Setelmen]] dan [[Sumber pacs.009 COV#H0337|h. 337]] untuk melihat perubahan peran antar pesan.
