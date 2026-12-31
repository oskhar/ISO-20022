---
tags:
  - cbpr/backend
edisi: "SR 2026"
---

# Membaca XML dari sudut bisnis

**Tujuan latihan** · Menerjemahkan persyaratan lapangan ke pemeriksaan pada objek yang benar. Jalur di bawah disingkat untuk orientasi. Nama bagian dan kehadiran akhirnya perlu dicocokkan dengan XSD serta profil. Gunakan [[Validasi]] untuk melihat fragmen lengkap latihan.

## Mulai dari objek

| Pertanyaan | Contoh jalur relatif | Risiko salah baca |
|---|---|---|
| Siapa mengirim dan menerima? | AppHdr/Fr dan AppHdr/To | Mengambil nama nasabah sebagai pengirim header |
| Profil apa? | AppHdr/MsgDefIdr dan AppHdr/BizSvc | Mengabaikan varian COV atau STP |
| Kiriman mana? | GrpHdr/MsgId | Mengambil ID transaksi yang dilaporkan |
| Penyelesaian oleh siapa? | GrpHdr/SttlmInf/SttlmMtd | Menyimpulkan saldo dari kode metode saja |
| Perjalanan apa? | CdtTrfTxInf/PmtId/UETR | Menganggap referensi selalu unik per kiriman |
| Mata uang nominal? | CdtTrfTxInf/InstdAmt/@Ccy | Mengambil mata uang setelmen sebagai mata uang instruksi |
| Siapa pengirim dana? | CdtTrfTxInf/Dbtr | Melupakan perbedaan lapisan pada COV |
| Siapa debitur dasar? | CdtTrfTxInf/UndrlygCstmrCdtTrf/Dbtr | Mengganti nasabah dengan bank di lapisan luar |
| Apa status transaksi? | TxInfAndSts/TxSts | Menganggap status pembayaran sama dengan status kasus |
| Apa acuan pengembalian? | TxInf/OrgnlUETR | Menjadikannya kunci unik semua return |
| Entri mana berubah? | Ntfctn/Ntry dan Ntry/CdtDbtInd | Menggabungkan seluruh notifikasi ke satu entri |
| Apa referensi detail? | Ntry/NtryDtls/TxDtls/Refs | Meratakan semua transaksi di bawah satu nilai |

Simbol @ menyatakan atribut pada notasi jalur ini. Ntfctn berarti Notification. TxInfAndSts berarti Transaction Information and Status. Orgnl berarti Original. Rujukan [[Sumber Fondasi#H0013|h. 13]], [[Sumber head.001#H0031|h. 31]]–[[Sumber head.001#H0034|h. 34]], [[Sumber pacs.008#H0199|h. 199]], [[Sumber pacs.008#H0209|h. 209]], [[Sumber pacs.008#H0214|h. 214]], [[Sumber pacs.009 COV#H0364|h. 364]], [[Sumber pacs.002#H0383|h. 383]], [[Sumber pacs.004#H0418|h. 418]] dan [[Sumber camt.054#H0684|h. 684]].

## Kode transaksi laporan

Dari [[Sumber camt.054#H0678|h. 678]]–[[Sumber camt.054#H0680|h. 680]], contoh aktivitas lintas batas yang dikeluarkan memakai domain PMNT, keluarga ICDT dan subkeluarga XBCT. Untuk penerimaan, keluarga menjadi RCDT. Periksa kombinasi keseluruhan. Masing-masing kode bisa dikenal tetapi gabungannya belum tentu diizinkan oleh daftar kombinasi.

- PMNT menunjukkan domain pembayaran.
- ICDT menunjukkan transfer kredit yang diterbitkan. RCDT menunjukkan yang diterima.
- XBCT menunjukkan subjenis lintas batas.
- CdtDbtInd menunjukkan arah mutasi rekening. Jangan menurunkan arah secara buta dari kategori transaksi ketika ada pembalikan.

## Satu karakter, tiga pemeriksaan

Misalkan nama rekaan perusahaan “A & B”. Di teks XML tulis `A &amp; B`. Setelah diurai nilainya berisi ampersand. Periksa pengecualian untuk bidang nama di [[Sumber Fondasi#H0022|h. 22]]. Bila alur kemudian menerjemahkan ke MT, karakter khusus dapat menjadi titik. Simpan nilai asli agar dua nama yang serupa tidak dianggap sama.

[[Sumber Fondasi#H0022|h. 22]] menyebut karakter teks FIN X serta pengecualian untuk nama dan alamat pihak, Related Remittance, Remittance, surel pada proxy serta kota dan provinsi kelahiran di identitas pribadi. Kode mata uang harus berupa kode tiga karakter. Tabel sumber membahas keterbatasan layanan pada masa yang disebutkan, jadi gunakan profil aktif untuk penetapan produksi.

## Nilai kosong dan nilai palsu

- Absen berarti elemen tak dikirim. Kosong berarti elemen ada tanpa isi. Nol adalah angka dan masih harus diperiksa terhadap batas nominal yang berlaku.
- Spasi saja bisa lolos pemeriksaan panjang sederhana. Tinjau aturan tipe teks terkait. Jangan mengisi tanda hubung, angka nol atau NOTPROVIDED untuk setiap bidang yang kosong.
- Perhatikan struktur pilihan. Pada akun, IBAN dan ID lain bisa berada pada cabang pilihan. Periksa jalur akun yang benar dan pilihan profil, bukan setiap elemen Id di dokumen.

## Uji pemetaan dua arah

Ambil data instruksi di [[Sumber pacs.008#H0233|h. 233]]. Catat nilai asli, jalur XML, nilai di model internal dan nilai setelah dibuat menjadi pesan keluar. Jika satu nilai harus berubah, nyatakan dasar perubahan. Untuk setiap tag berulang uji nol bila diizinkan, satu, lebih dari satu dan melebihi batas. Untuk choice uji cabang pertama, kedua, keduanya sekaligus, serta keadaan tanpa cabang. Lihat [[Pemetaan MT dan MX]] dan [[Aturan yang berubah menurut pesan]].
