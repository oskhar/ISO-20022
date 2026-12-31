---
tags:
  - cbpr/kasus
edisi: "SR 2026"
---

# Kasus cover

**Masalah.** Bank A mengenal Bank D sebagai bank penerima. Dana mata uang terkait perlu melewati koresponden B dan C. D ingin menerima rincian nasabah secara langsung. A mengirim instruksi ke D dan menyiapkan pendanaan melalui B.

```mermaid
sequenceDiagram
 participant A as A bank pembayar
 participant B as B koresponden
 participant C as C pengelola rekening D
 participant D as D bank penerima
 par Instruksi nasabah
 A->>D: pacs.008 COVE, InstrId IA17
 and Dana
 A->>B: pacs.009 COV, EndToEndId IA17
 B->>C: pacs.009 COV
 C->>C: Kredit rekening D
 C-->>D: camt.054 bila disepakati
 end
 D->>D: Cocokkan dan proses kredit sesuai bukti
```

Ini salah satu bentuk alur di [[Sumber pacs.009 COV#H0336|h. 336]]–[[Sumber pacs.009 COV#H0338|h. 338]] dan [[Sumber camt.054#H0691|h. 691]]. C tidak selalu mengirim COV ke D dalam pola ini. C dapat menyelesaikan dengan mengkredit rekening D. Bandingkan variasi [[Sumber pacs.002#H0401|h. 401]] ketika C meneruskan COV ke D menggunakan INDA.

## Tiga pemeriksaan sebelum menyimpulkan hasil

1. **Peran** · Pada jalur langsung, nasabah pembayar dan penerima adalah Debtor dan Creditor. Pada lapisan luar COV, A dan D dapat menjadi Debtor dan Creditor. Di blok dasar COV cari kembali nasabah, agen debitur, agen kreditur dan penerima, [[Sumber pacs.009 COV#H0364|h. 364]].
2. **Acuan** · Cocokkan InstrId langsung ke EndToEndId COV dan UETR terkait, [[Sumber pacs.009 COV#H0346|h. 346]]. Pastikan isi dasar konsisten. Kiriman keduanya punya identitas sendiri.
3. **Bukti** · Kredit di C atas rekening D adalah pendanaan bank. Kredit atas rekening toko di D adalah hasil bagi pelanggan. Dua camt.054 dapat muncul untuk rekening berbeda. Nominal dapat berbeda pada contoh mata uang terbatas [[Sumber pacs.008#H0253|h. 253]].

## Empat urutan kejadian

| Yang terjadi | Catatan operasional | Bahaya |
|---|---|---|
| Langsung datang dulu | Tunggu bukti pendanaan sesuai kebijakan, bila relevan PDNG dengan G004, [[Sumber pacs.002#H0393\|h. 393]] | Menyimpulkan saldo dari instruksi |
| Pendanaan datang dulu | Simpan sebagai dana belum berpasangan, cari instruksi lewat acuan | Menebak nasabah dari jumlah |
| D menolak langsung sebelum dana tiba | Catat penolakan. Jika C kemudian sudah mengkredit D, proses pengembalian dana, [[Sumber pacs.002#H0400\|h. 400]] | Menghapus kasus saat penolakan pertama |
| C gagal meneruskan cover | Evaluasi penolakan ruas belum selesai, pengembalian ruas sebelumnya dan permintaan batal jalur langsung, [[Sumber pacs.004#H0451\|h. 451]] | Membatalkan tanpa menelusuri dana |

## Bandingkan jalur lembaga

Jika kebutuhan awalnya pemberitahuan transfer lembaga, gunakan [[pacs.009 ADV]] dan [[pacs.009 core]]. ADV juga memakai COVE di [[Sumber pacs.009 ADV#H0312|h. 312]]. Yang menjawab pertanyaan “apakah ada transfer nasabah dasar” adalah tujuan bisnis, profil dan blok Underlying Customer Credit Transfer. Kode COVE sendiri belum cukup.

**Uji diri** · Ada dua pesan dengan UETR sama dan satu camt.054. Berapa kredit akhir nasabah?

> [!success]- Pembahasan
> Belum dapat diketahui. Periksa apakah keduanya jalur langsung dan pendanaan, rekening pada notifikasi serta status entri. Baca [[Rekonsiliasi]] dan [[Idempotensi]].
