---
tags:
  - cbpr/konsep
edisi: "SR 2026"
---

# Satu pembayaran dari nol

**Kasus rekaan.** Rani membayar faktur Toko Bumi sebesar USD 100. Rani punya rekening di Bank A, toko di Bank B. Bank A juga punya rekening USD di Bank B. Kita abaikan kurs dan biaya. Bank B mengizinkan Bank A memakai rekening tersebut untuk penyelesaian.

## Mengapa ada beberapa pesan

Toko ingin tahu faktur mana yang lunas. Bank A perlu tahu apakah Rani berhak membayar. Bank B perlu tahu rekening mana yang harus didebit sebelum mengkredit toko. Petugas pembukuan memerlukan bukti mutasi. Satu kata “berhasil” tidak menjawab semua pertanyaan itu.

```mermaid
sequenceDiagram
  participant R as Rani
  participant A as Bank A
  participant B as Bank B
  participant T as Toko
  R->>A: Minta bayar USD 100
  A->>B: pacs.008 INDA
  B->>B: Debit rekening A dan kredit toko
  B-->>A: pacs.002 bila sesuai kesepakatan
  B-->>T: camt.054 bila dilanggan
  B-->>T: camt.053 periode terkait
```

Diagram menyederhanakan keputusan internal. Kanal aplikasi nasabah bisa berbentuk lain. Untuk alur inisiasi antarbank terstruktur lihat [[pain.001]]. Perhatikan perbedaan instruksi dan respons di [[Sumber pain.001#H0045|h. 45]], [[Sumber pacs.008#H0194|h. 194]], [[Sumber pacs.008#H0202|h. 202]], [[Sumber pacs.002#H0385|h. 385]] dan [[Sumber camt.054#H0689|h. 689]].

## Telusuri angka

| Rekening yang dilihat | Sebelum | Sesudah | Selisih USD |
|---|---:|---:|---:|
| Rani di A | 350 | 250 | −100 |
| A di B | 900 | 800 | −100 |
| Toko di B | 40 | 140 | +100 |

Mengapa dua debit? Satu adalah berkurangnya hak Rani atas dana di A. Yang lain adalah berkurangnya hak A atas dana di B. Pada buku A, kewajiban kepada Rani berkurang dan aset simpanan A di B juga berkurang. Pada buku B, kewajiban kepada A turun dan kewajiban kepada toko naik. Ketiga baris adalah tampilan rekening berbeda, sehingga tidak boleh dijumlahkan sebagai rugi laba.

Di B toko bisa mendapat camt.054 dan camt.053 untuk kredit yang sama. Toko tetap menerima 100. Jika 100 itu dimasukkan dua kali, saldo aplikasi menjadi 240 padahal rekening 140. Itulah alasan [[Rekonsiliasi]] memisahkan laporan dari mutasi.

## Jika kondisi berubah

- Bila B belum mendebit A dan rekening toko ditutup, periksa [[pacs.002]] dan alasan AC04.
- Bila ruas sudah selesai tetapi dana perlu dikembalikan, lihat [[pacs.004]].
- Bila toko menerima uang lalu mengembalikan harga barang karena stok habis, bandingkan pembayaran baru di [[Sumber pacs.004#H0442|h. 442]].
- Bila A dan B memerlukan koresponden untuk pendanaan terpisah, pelajari [[Kasus cover]].

**Uji diri** · Jika dua pesan memiliki nominal sama, apakah itu duplikat?

> [!success]- Jawaban
> Belum tentu. Bisa dua tagihan sah, dua ruas, salinan laporan, atau dua pesan yang melaporkan entri sama. Identifikasi objek dan buktinya dulu di [[Identitas]] serta [[Idempotensi]].
