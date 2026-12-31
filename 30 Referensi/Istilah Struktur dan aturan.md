---
tags:
  - cbpr/istilah
edisi: "SR 2026"
---

# Istilah Struktur dan aturan

[[Glosarium]] · [[Peta materi]]

## XML

Extensible Markup Language, teks dengan tag berjenjang. Urutan, nama, ruang nama dan isi memengaruhi arti.

[[Fondasi]] · [[Sumber Fondasi#H0014|h. 14]]

## Tag

Penanda batas seperti &lt;Amt&gt; dan &lt;/Amt&gt;. Tulis nilai di antaranya.

[[Fondasi]] · [[Sumber Fondasi#H0014|h. 14]]

## Element

Satu unit XML terdiri atas tag dan isi. Bisa berisi nilai atau elemen anak.

[[Fondasi]] · [[Sumber Fondasi#H0014|h. 14]]

## Attribute

Sifat pada tag pembuka. Pada &lt;Amt Ccy="USD"&gt;10&lt;/Amt&gt;, Ccy adalah atribut mata uang.

[[Fondasi]] · [[Sumber Fondasi#H0014|h. 14]]

## Nested element

Elemen yang berada di dalam elemen lain. Syaratnya dinilai pada masing-masing induk.

[[Fondasi]] · [[Sumber Fondasi#H0014|h. 14]]

## Path

Jalur dari induk ke anak. Nama Id tanpa jalur belum cukup untuk memetakan data.

[[Fondasi]] · [[Sumber Fondasi#H0016|h. 16]]

## Namespace

Ruang nama yang membedakan kumpulan tag. Awalan seperti ns1 bisa berubah tanpa mengubah arti jika ruang nama sama.

[[Fondasi]] · [[Sumber Fondasi#H0013|h. 13]]

## XSD

XML Schema Definition, berkas aturan struktur, urutan dan tipe data XML. Aturan tambahan tetap perlu diperiksa.

[[Fondasi]] · [[Sumber Fondasi#H0015|h. 15]]

## Instance

Satu dokumen konkret yang mengikuti definisi pesan.

[[Fondasi]] · [[Sumber Fondasi#H0014|h. 14]]

## Cardinality

Batas minimal dan maksimal kemunculan elemen dalam satu induk. Disebut juga multiplicity.

[[Fondasi]] · [[Sumber Fondasi#H0016|h. 16]]

## Choice

Alternatif dalam struktur. Bila blok pilihan tunggal dipakai, pilih satu cabang yang diizinkan.

[[Fondasi]] · [[Sumber Fondasi#H0016|h. 16]]

## Mandatory

Wajib di konteks yang berlaku. Anak wajib pada induk opsional baru diperlukan ketika induk muncul.

[[Fondasi]] · [[Sumber Fondasi#H0016|h. 16]]

## Optional

Boleh absen sesuai kondisi lain. Tidak serta-merta boleh hadir kosong.

[[Fondasi]] · [[Sumber Fondasi#H0016|h. 16]]

## Mutually exclusive

Saling meniadakan. Dua elemen tidak boleh sama-sama hadir. Periksa aturan lain untuk mengetahui apakah salah satu wajib.

[[pain.001]] · [[Sumber pain.001#H0070|h. 70]]

## FormalRule

Aturan CBPR+ yang divalidasi jaringan.

[[Fondasi]] · [[Sumber Fondasi#H0019|h. 19]]

## TextualRule

Kewajiban tertulis yang tidak diperiksa jaringan. Perlu kontrol aplikasi atau proses.

[[Fondasi]] · [[Sumber Fondasi#H0019|h. 19]]

## Guideline

Anjuran praktik. Jangan mengubah setiap anjuran menjadi penolakan otomatis.

[[Fondasi]] · [[Sumber Fondasi#H0019|h. 19]]

## CrossElementRule

Aturan hubungan antarelemen, misalnya ketergantungan kurs pada dua mata uang.

[[Fondasi]] · [[Sumber Fondasi#H0019|h. 19]]

## MVal

Message Validation pada FINplus, antara lain memeriksa elemen kosong.

[[Fondasi]] · [[Sumber Fondasi#H0015|h. 15]]

## External code list

Daftar kode yang dipelihara terpisah dari definisi pesan. Perubahan dapat terjadi tanpa perubahan versi pesan.

[[Fondasi]] · [[Sumber Fondasi#H0021|h. 21]]

## Embedded code

Pilihan kode yang melekat pada definisi atau batasan profil.

[[Fondasi]] · [[Sumber Fondasi#H0021|h. 21]]

## Proprietary

Nilai khusus yang dipahami pihak tertentu. Gunakan hanya pada cabang dan kesepakatan yang mengizinkan.

[[pacs.008]] · [[Sumber pacs.008#H0211|h. 211]]

## FIN X

Himpunan karakter teks dasar pada layanan. Cek pengecualian tiap bidang dan pengodean karakter XML.

[[Fondasi]] · [[Sumber Fondasi#H0022|h. 22]]

## Character Set

Himpunan karakter. Di header dapat menyatakan penggunaan alfabet tambahan.

[[head.001]] · [[Sumber head.001#H0028|h. 28]]

## BAH

Business Application Header, bagian konteks pengiriman bisnis bernama AppHdr.

[[head.001]] · [[Sumber head.001#H0027|h. 27]]

## AppHdr

Tag akar header bisnis yang memuat penerima, pengirim dan identitas pesan.

[[Fondasi]] · [[Sumber Fondasi#H0013|h. 13]]

## Document

Akar bagian isi bisnis yang memuat instruksi atau laporan.

[[Fondasi]] · [[Sumber Fondasi#H0013|h. 13]]

## From dan To

Fr dan To, pembuat serta pemroses dokumen bisnis dalam BAH.

[[head.001]] · [[Sumber head.001#H0029|h. 29]]

## BizMsgIdr

Business Message Identifier, pengenal satu pesan bisnis.

[[head.001]] · [[Sumber head.001#H0031|h. 31]]

## MsgDefIdr

Message Definition Identifier, nama lengkap jenis pesan beserta versi.

[[head.001]] · [[Sumber head.001#H0032|h. 32]]

## BizSvc

Business Service, bidang yang memuat Usage Identifier untuk memilih profil layanan.

[[head.001]] · [[Sumber head.001#H0033|h. 33]]

## Usage Identifier

Pengenal konteks penggunaan dan versinya, misalnya swift.cbprplus.cov.04.

[[Fondasi]] · [[Sumber Fondasi#H0020|h. 20]]

## Request Sub Type

Subtipe di header teknis InterAct yang mendukung pemilihan pemeriksaan layanan.

[[head.001]] · [[Sumber head.001#H0034|h. 34]]

## CreDt

Creation Date pada BAH, waktu pembuatan header dengan offset.

[[head.001]] · [[Sumber head.001#H0036|h. 36]]

## CpyDplct

Copy Duplicate. COPY untuk salinan, DUPL duplikat, CODU duplikat salinan laporan.

[[head.001]] · [[Sumber head.001#H0037|h. 37]]

## PssblDplct

Possible Duplicate, peringatan kemungkinan kiriman ulang. Periksa apakah pesan asal pernah diproses.

[[head.001]] · [[Sumber head.001#H0038|h. 38]]

## PDIndicator

Sinyal kemungkinan duplikat pada header teknis.

[[head.001]] · [[Sumber head.001#H0038|h. 38]]

## Prty

Priority, prioritas pesan. Bedakan dari prioritas setelmen.

[[head.001]] · [[Sumber head.001#H0039|h. 39]]

## Related

Rltd, salinan informasi header pesan yang berhubungan, misalnya asal pengembalian.

[[head.001]] · [[Sumber head.001#H0040|h. 40]]

## UTC

Coordinated Universal Time, acuan waktu global. Offset +07:00 berarti jam lokal tujuh jam lebih maju.

[[Fondasi]] · [[Sumber Fondasi#H0025|h. 25]]

## Date

Tanggal kalender. Simpan sebagai tanggal bisnis bila profil menyatakannya demikian.

[[Fondasi]] · [[Sumber Fondasi#H0025|h. 25]]

## DateTime

Tanggal dan jam pada titik waktu tertentu. Sertakan selisih zona waktu sesuai profil.

[[Fondasi]] · [[Sumber Fondasi#H0025|h. 25]]
