---
tags:
  - cbpr/kasus
edisi: "SR 2026"
---

# Debit langsung dari awal

**Anggap pelanggan mengizinkan perusahaan listrik menagih rekeningnya.** Kreditur meminta uang, tetapi uang bergerak dari debitur ke kreditur. Dalam transfer kredit biasa justru sisi pembayar yang memulai. Dengan memisahkan arah pesan dari arah dana, peran pada diagram berikut lebih mudah dibaca.

```mermaid
sequenceDiagram
  participant K as Perusahaan listrik
  participant A as Bank penagih
  participant B as Bank pembayar
  participant P as Pelanggan
  K->>A: pain.008 berdasarkan mandat
  A->>B: pacs.003 dengan INDA
  alt Debit berhasil
    B->>B: Catat debit pelanggan
    B-->>P: Laporan rekening sesuai perjanjian
    B-->>A: pacs.002 ACSC pada contoh
    A-->>K: pain.002 sesuai kesepakatan
  else Rekening ditutup sebelum debit
    B-->>A: pacs.002 RJCT dengan alasan
    A-->>K: pain.002 RJCT dengan alasan
  end
```

Contoh disederhanakan dari [[Sumber pacs.003#H0525|h. 525]] dan [[Sumber pacs.003#H0526|h. 526]]. [[Sumber pacs.003#H0527|h. 527]] menampilkan variasi pembayaran lanjutan melalui pacs.008. Jangan membuat langkah itu otomatis hanya karena debit berhasil.

## Lima data yang perlu dipisah

1. ID mandat mengenali izin yang bisa mendasari beberapa periode tagihan.
2. Referensi tagihan mengenali kewajiban tertentu, misalnya LISTRIK-MEI. Bulan berikutnya mempunyai tagihan lain walau mandatnya tetap sama.
3. ID perintah mengidentifikasi instruksi tertentu kepada tetangga. Pengulangan pengiriman perlu dibandingkan dengan riwayat.
4. Tanggal penagihan yang diminta berbeda dari saat rekening benar-benar didebit.
5. Referensi entri rekening menunjukkan apa yang tercatat di buku pengelola. Ini diperlukan saat mencocokkan laporan.

## Perbedaan profil

| Pesan | Banyak transaksi menurut buku | InstrId | UETR pada diagram | Referensi |
|---|---|---|---|---|
| pain.001 | Satu | 0..1, hingga 35 karakter | 1..1 | [[Sumber pain.001#H0053\|h. 53]], [[Sumber pain.001#H0074\|h. 74]] |
| pain.008 | Dapat beberapa, anjuran satu kecuali kesepakatan lain | 0..1, hingga 35 karakter | 1..1 | [[Sumber pain.008#H0144\|h. 144]], [[Sumber pain.008#H0150\|h. 150]], [[Sumber pain.008#H0167\|h. 167]] |
| pacs.003 | Satu | 1..1, hingga 16 karakter | 0..1 | [[Sumber pacs.003#H0493\|h. 493]], [[Sumber pacs.003#H0497\|h. 497]] |
| pacs.010 | Satu | 1..1, hingga 16 karakter | 1..1 | [[Sumber pacs.010#H0459\|h. 459]], [[Sumber pacs.010#H0469\|h. 469]] |
| pacs.008 | Satu | 1..1, hingga 16 karakter | 1..1 | [[Sumber pacs.008#H0198\|h. 198]], [[Sumber pacs.008#H0209\|h. 209]] |

Kardinalitas yang dibahas adalah pembacaan label pada diagram buku. Dalam alur penerusan, informasi yang sudah ada dan harus tetap dibawa tidak boleh dibuang hanya karena struktur tujuan mengizinkan absen. Uji terhadap profil dan aturan jalur yang berlaku.

**Mengapa bisa berbeda?** [[Sumber pain.008#H0144|h. 144]] menyebut pemrosesan kumpulan oleh ACH untuk inisiasi debit. Satu elemen Number of Transactions yang wajib muncul tepat sekali dapat berisi nilai lebih dari satu pada profil yang mengizinkannya. Jangan mencampur jumlah kemunculan kolom dengan nilai angka di dalam kolom itu.

## Tagihan yang salah

Perusahaan menemukan nominal salah setelah instruksi diteruskan. Ikuti [[Sumber camt.055#H0818|h. 818]] dan [[Sumber camt.055#H0819|h. 819]]. Pihak penerus meminta pembatalan inisiasi melalui [[camt.055]]. Bank penagih dapat memerlukan [[camt.056]] bila [[pacs.003]] sudah dikeluarkan. Simpan hasil [[camt.029]] untuk kasus, lalu periksa tindakan uang yang masih diperlukan. Jika belum pernah dibuat instruksi kedua, jangan membatalkan instruksi yang tidak ada.

## Kapan memakai debit lembaga?

Pada penagihan margin antarlembaga, bandingkan [[pacs.010]] dan [[Sumber pacs.010#H0485|h. 485]]–[[Sumber pacs.010#H0486|h. 486]]. Bila perlu transfer antarbank setelah debit, buku memperlihatkan [[pacs.009 core]]. Catat hak penagihan lembaga, objek tagihan, tanggal dan sisa nilai. Jangan menganggap seluruh aturan mandat konsumen berlaku sama pada kasus ini.
