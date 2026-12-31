---
tags:
  - cbpr/referensi
edisi: "SR 2026"
---

# Kode alasan

Gunakan gabungan **profil, jalur elemen, status dan kode**. Kode menunjukkan alasan, bukan perintah otomatis untuk mengulang pembayaran. Daftar berikut menerjemahkan tabel dalam buku. Cek versi daftar eksternal dan pembatasan profil yang aktif sebelum digunakan pada produksi.

## Penolakan dan pengembalian

Tabel di [[pacs.002]] [[Sumber pacs.002#H0386|h. 386]]–[[Sumber pacs.002#H0392|h. 392]] dan [[pacs.004]] [[Sumber pacs.004#H0429|h. 429]]–[[Sumber pacs.004#H0435|h. 435]] memperlihatkan banyak kode sama. Bedakan kejadian lebih dulu. Contoh AC04 pada instruksi sebelum pembukuan dapat menjelaskan penolakan. Setelah setelmen, alasan yang sama bisa menjelaskan pengembalian.

### Rekening, agen dan batas · [[Sumber pacs.002#H0386|h. 386]] dan [[Sumber pacs.004#H0429|h. 429]]

| Kode | Makna dalam konteks ini |
|---|---|
| AC01 | Nomor rekening salah atau tidak tersedia |
| AC02 | Nomor rekening debitur tidak valid |
| AC04 | Rekening ditutup |
| AC06 | Rekening diblokir |
| AC07 | Rekening kreditur ditutup |
| AC13 | Jenis rekening debitur tidak valid |
| AGNT | Agen keliru |
| AG01 | Transaksi dilarang |
| AG07 | Debit langsung tidak berhasil |
| AM02 | Nominal tidak diperbolehkan |

### Nilai dan data pihak · [[Sumber pacs.002#H0387|h. 387]] dan [[Sumber pacs.004#H0430|h. 430]]

| Kode | Makna |
|---|---|
| AM03 | Mata uang tidak diperbolehkan |
| AM04 | Dana tidak cukup |
| AM05 | Duplikasi, didukung untuk interoperabilitas, lihat anjuran DUPL |
| AM06 | Nominal terlalu kecil |
| AM07 | Nilai dana diblokir |
| AM09 | Nominal keliru |
| BE01 | Data tidak konsisten dengan nasabah akhir |
| BE04 | Alamat kreditur tidak ada |
| BE05 | Pemrakarsa tidak dikenali |
| BE07 | Alamat debitur tidak ada |

### Identitas dan kalender · [[Sumber pacs.002#H0388|h. 388]] dan [[Sumber pacs.004#H0431|h. 431]]

| Kode | Makna |
|---|---|
| BE10 | Negara debitur tidak valid |
| BE11 | Negara kreditur tidak valid |
| BE16 | Kode identitas debitur tidak valid |
| BE17 | Kode identitas kreditur tidak valid |
| CN01 | Otorisasi dibatalkan |
| CNOR | Bank kreditur tidak terdaftar |
| CURR | Mata uang keliru |
| CUST | Diminta nasabah |
| DT01 | Tanggal tidak valid |
| DT04 | Tanggal mendatang tidak didukung |

### Pembayaran dan instrumen · [[Sumber pacs.002#H0389|h. 389]] dan [[Sumber pacs.004#H0432|h. 432]]

| Kode | Makna |
|---|---|
| DUPL | Pembayaran ganda |
| ERIN | Opsi informasi pembayaran tambahan ERI tidak didukung |
| ED05 | Penyelesaian gagal |
| FF03 | Informasi jenis pembayaran tidak sah |
| FF04 | Kode tingkat layanan tidak sah |
| FF05 | Kode instrumen lokal tidak sah |
| FF06 | Kode kategori tujuan tidak sah |
| FF07 | Tujuan pembayaran tidak sah |
| FOCR | Menyusul permintaan pembatalan |
| FR01 | Alasan terkait penipuan |
| MD01 | Tidak ada mandat |

### Mandat dan penjelasan · [[Sumber pacs.002#H0390|h. 390]] dan [[Sumber pacs.004#H0433|h. 433]]

| Kode | Makna |
|---|---|
| MD02 | Informasi wajib mandat tidak lengkap |
| MD05 | Penagihan belum jatuh tempo |
| MD07 | Nasabah akhir meninggal |
| MS02 | Alasan dari nasabah tidak diperinci |
| MS03 | Alasan dari agen tidak diperinci |
| NARR | Alasan dalam narasi, lihat syarat keterangan tambahan |
| NOAS | Tidak ada jawaban nasabah |
| NOCM | Ketidaksesuaian secara umum |
| RC01 | Pengenal bank keliru |
| RC03 | Pengenal bank debitur tidak valid |

### Bank dan pelaporan · [[Sumber pacs.002#H0391|h. 391]] dan [[Sumber pacs.004#H0434|h. 434]]

| Kode | Makna |
|---|---|
| RC04 | Identitas bank kreditur tidak valid |
| RC08 | ID anggota kliring tidak valid |
| RC11 | Agen perantara tidak valid |
| RF01 | Referensi transaksi tidak unik |
| RR01 | Rekening atau identitas debitur tidak ada |
| RR02 | Nama atau alamat debitur tidak ada |
| RR03 | Nama atau alamat kreditur tidak ada |
| RR04 | Alasan regulasi |
| RR05 | Informasi regulasi tidak valid |
| RR06 | Informasi pajak tidak valid |

### Rincian dan waktu · [[Sumber pacs.002#H0392|h. 392]] dan [[Sumber pacs.004#H0435|h. 435]]

| Kode | Makna |
|---|---|
| RR07 | Informasi pencocokan pembayaran tidak valid |
| RR08 | Informasi pencocokan terpotong |
| RR09 | Referensi kreditur terstruktur tidak valid |
| RR11 | ID layanan bank debitur tidak valid |
| RR12 | ID pihak tidak valid |
| RUTA | Dikembalikan karena tidak dapat diterapkan |
| TM01 | Batas waktu pemrosesan tidak sesuai |
| UPAY | Pembayaran tidak semestinya |

**Menunggu** · G004 pada [[Sumber pacs.002#H0393|h. 393]] berarti kredit tertunda karena menunggu dana cover. Jangan menafsirkannya sebagai penolakan.

## Tanda terima · [[Sumber camt.025#H0541|h. 541]]

AC01 rekening salah, AM14 nilai di atas batas kesepakatan, CHCO jenis biaya tidak diterima, CHRG biaya DEBT diminta padahal transaksi dasar tidak memakai DEBT, DUPL tagihan atau pembayaran ganda, NARR memerlukan penjelasan berbentuk narasi. Cocokkan dengan [[camt.025]].

## Permintaan pembatalan

[[Sumber camt.055#H0815|h. 815]]–[[Sumber camt.055#H0816|h. 816]] dan [[Sumber camt.056#H0835|h. 835]]–[[Sumber camt.056#H0836|h. 836]] mencantumkan AGNT agen salah, AM09 jumlah salah, CURR mata uang salah, CUST permintaan nasabah, CUTA pembatalan saat perbaikan tidak mungkin, DUPL ganda, FRAD dugaan asal penipuan, TECH masalah teknis, UPAY pembayaran tidak semestinya. Perbedaan penting antara tabel adalah NARR di [[camt.055]] dan COVR untuk cover dibatalkan atau dikembalikan di [[camt.056]]. Periksa [[Sumber Panduan sumber#H0003|h. 3]] sebelum memakai NARR. Jangan menyamakan FRAD dengan FR01.

## Hasil investigasi

[[Sumber camt.029#H0782|h. 782]]–[[Sumber camt.029#H0784|h. 784]] pada [[camt.029]] memberi AC04 rekening tutup, AGNT keputusan agen, AM04 dana kurang, ARDT sudah kembali, CUST keputusan nasabah, INDM permintaan ganti rugi, LEGL keputusan terkait aturan, NOAS tanpa jawaban, NOOR transaksi asal tidak diterima, PTNA sudah diteruskan, RQDA sedang meminta kuasa debit. Perhatikan AGNT di sini bermakna keputusan agen, berbeda dari agen salah pada permintaan.

## Korespondensi

[[Sumber admi.024#H1010|h. 1010]] pada [[admi.024]] memakai ADDR perubahan alamat, ATAC syarat rekening, COUP kontak, CUHO hari libur mata uang, INFO informasi umum, MERG merger, OPEN perubahan jam buka, SSIS pembaruan instruksi penyelesaian tetap, SUSP penghentian sementara, SYST permintaan akses, TERM akhir layanan, INCH perubahan industri.

Kembali ke [[Status]] atau [[Glosarium]].
