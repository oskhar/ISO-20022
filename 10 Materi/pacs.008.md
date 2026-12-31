---
tags:
  - cbpr/pacs
edisi: "SR 2026"
halaman_awal: 190
halaman_akhir: 255
msg_def: "pacs.008.001.08"
biz_svc: "swift.cbprplus.04"
---

# pacs.008

**Bagaimana bank memindahkan uang nasabah?**

`pacs.008.001.08` · `swift.cbprplus.04` · [[Matriks profil]]

**Pelajari bersama**  [[pain.001]] · [[pacs.008 STP]] · [[pacs.009 COV]] · [[pacs.002]] · [[pacs.004]] · [[Setelmen]] · [[Nominal]]

[[Peta materi]] · [[Glosarium]] · [[Sumber pacs.008|Seluruh halaman 190–255]]

## Kenali kepentingan pembayaran

Dalam transfer kredit nasabah, setidaknya satu pihak ekonomi merupakan pihak nonlembaga keuangan dalam uraian buku. Bank pengirim dan bank penerima bisa sama-sama lembaga keuangan. Karena itu tentukan jenis transfer dari pihak ekonomi. Pada jalur serial setiap agen meneruskan instruksi ke tetangga berikutnya.

[[Sumber pacs.008#H0190|Baca h. 190–194]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=190|PDF 190]]

Istilah · [[Istilah Instruksi dan uang#Serial|Serial]]

## Data bersama

Group Header berisi identitas kiriman, waktu, jumlah transaksi dan cara penyelesaian. Di sini satu transaksi. Dua kiriman dengan UETR sama bisa menunjukkan dua ruas dalam satu rantai. Jangan hilangkan ruas kedua dengan penyaring duplikat global.

[[Sumber pacs.008#H0195|Baca h. 195–198]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=195|PDF 195]]

Istilah · [[Istilah Instruksi dan uang#Group Header|Group Header]] · [[Istilah Instruksi dan uang#UETR|UETR]]

## Siapa melakukan setelmen

Untuk A menginstruksikan B, bila B mengelola rekening A maka INDA. Bila A sudah mengkredit rekening B pada bukunya maka INGA. COVE menandai pendanaan melalui jalur cover. CLRG digambarkan untuk infrastruktur pasar seperti HVPS+, di luar pilihan profil CBPR+ ini.

[[Sumber pacs.008#H0199|Baca h. 199–201]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=199|PDF 199]]

Istilah · [[Istilah Bahasa pembayaran#CBPR+|CBPR+]] · [[Istilah Bahasa pembayaran#HVPS+|HVPS+]] · [[Istilah Instruksi dan uang#Cover|Cover]] · [[Istilah Instruksi dan uang#INDA|INDA]] · [[Istilah Instruksi dan uang#INGA|INGA]]

## Mengapa respons berbeda

Dalam INGA penerima yang tidak dapat meneruskan harus menangani pengembalian karena ruas sudah selesai. Dalam INDA sebelum pembukuan masih mungkin menolak. Pada kliring, sistem dapat menolak sebelum setelmen tetapi peserta penerima setelah setelmen menghadapi pengembalian. Selalu tanyakan titik waktu dan pelakunya.

[[Sumber pacs.008#H0202|Baca h. 202–204]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=202|PDF 202]]

Istilah · [[Istilah Instruksi dan uang#INDA|INDA]] · [[Istilah Instruksi dan uang#INGA|INGA]]

## Rekening penyelesaian

Settlement Account menunjuk rekening yang dipakai untuk menyelesaikan instruksi pada bank pengelola. Untuk COVE, Reimbursement Agents menunjukkan bank pada jalur penyediaan dana. Bedakan bank yang mengganti dana untuk pengirim, bank yang menerima penggantian bagi penerima, dan agen ketiga bila relevan.

[[Sumber pacs.008#H0205|Baca h. 205–207]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=205|PDF 205]]

Istilah · [[Istilah Instruksi dan uang#Settlement Account|Settlement Account]] · [[Istilah Instruksi dan uang#Settlement|Settlement]] · [[Istilah Instruksi dan uang#COVE|COVE]]

## Identitas berlapis

InstrId dibatasi 16 karakter pada profil di sini. EndToEndId harus diteruskan utuh, NOTPROVIDED dapat mewakili ketiadaan referensi debitur sesuai aturan. UETR adalah UUID versi 4 yang ikut sepanjang transaksi. TxId ditetapkan agen penginstruksi pertama, Clearing System Reference diberikan oleh infrastruktur pada ruas kliring. Keduanya opsional di sini.

[[Sumber pacs.008#H0208|Baca h. 208–210]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=208|PDF 208]]

Istilah · [[Istilah Instruksi dan uang#Clearing System Reference|Clearing System Reference]] · [[Istilah Instruksi dan uang#NOTPROVIDED|NOTPROVIDED]] · [[Istilah Instruksi dan uang#EndToEndId|EndToEndId]] · [[Istilah Instruksi dan uang#Clearing|Clearing]] · [[Istilah Instruksi dan uang#InstrId|InstrId]]

## Layanan dan waktu

Service Level menyatakan layanan yang disepakati, misalnya G001 untuk transfer nasabah terlacak. Local Instrument menyatakan instrumen lokal. Interbank Settlement Amount dan Date menjawab berapa dan hari apa antarbank menyelesaikan kewajiban. Bedakan prioritas, indikasi waktu yang terjadi dan permintaan batas waktu. Dalam COVE prioritas setelmen relevan pada jalur pendanaan.

[[Sumber pacs.008#H0211|Baca h. 211–213]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=211|PDF 211]]

Istilah · [[Istilah Instruksi dan uang#Interbank Settlement Amount|Interbank Settlement Amount]] · [[Istilah Instruksi dan uang#Local Instrument|Local Instrument]] · [[Istilah Instruksi dan uang#Service Level|Service Level]] · [[Istilah Instruksi dan uang#Settlement|Settlement]] · [[Istilah Struktur dan aturan#Date|Date]]

## Angka yang tidak boleh berubah

Instructed Amount wajib dalam edisi ini. Simpan jumlah beserta mata uang asal sebelum biaya. Jika mata uang instruksi dan setelmen berbeda, sertakan Exchange Rate. Dengan CAD 1 bernilai USD 0,83, instruksi CAD 100 tanpa biaya menghasilkan USD 83. Periksa arah kurs sebelum mengalikan.

[[Sumber pacs.008#H0214|Baca h. 214]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=214|PDF 214]]

Istilah · [[Istilah Instruksi dan uang#Instructed Amount|Instructed Amount]] · [[Istilah Instruksi dan uang#Exchange Rate|Exchange Rate]]

## Siapa membayar biaya

DEBT membebankan ke debitur, CRED ke kreditur, SHAR berbagi. Jangan mengaktifkan SLEV hanya karena ada pada tabel dasar. Charges Information merinci nominal dan agen. Untuk DEBT, h.216 mengizinkan maksimal satu rincian prabayar opsional dan tidak sesuai untuk potongan dari nilai pokok.

[[Sumber pacs.008#H0215|Baca h. 215–216]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=215|PDF 215]]

Istilah · [[Istilah Instruksi dan uang#Charges Information|Charges Information]] · [[Istilah Instrumen dan singkatan lanjutan#SLEV|SLEV]]

## Menelusuri selisih

Biaya dipotong mengurangi dana yang diteruskan. Prabayar membuat dana ruas tertentu lebih besar dari instruksi. Dalam contoh beberapa agen, biaya terdahulu diambil lalu biaya agen berikut disertakan. Bandingkan per ruas, hindari menjumlah ulang semua biaya historis. Menyatakan biaya dalam mata uang setelmen merupakan anjuran transparansi.

[[Sumber pacs.008#H0217|Baca h. 217–221]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=217|PDF 217]]

## Riwayat dan rencana

Previous Instructing Agent menunjukkan penginstruksi terdahulu. Instructing dan Instructed adalah dua tetangga saat ini. Intermediary Agent menunjukkan perantara yang harus dilalui. Saat melangkah maju, catat perubahan peran, hingga tiga posisi per jenis. H.225 menyarankan agar tidak memakai Intermediary Agent bila ketiga Previous Instructing Agent sudah terisi, gunakan jalur langsung dan cover. Lihat contoh cabang yang diberi kuasa memakai rekening kantor pusat.

[[Sumber pacs.008#H0222|Baca h. 222–226]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=222|PDF 222]]

Istilah · [[Istilah Orang bank dan rekening#Previous Instructing Agent|Previous Instructing Agent]] · [[Istilah Orang bank dan rekening#Intermediary Agent|Intermediary Agent]] · [[Istilah Orang bank dan rekening#Instructing Agent|Instructing Agent]] · [[Istilah Orang bank dan rekening#Agent|Agent]] · [[Istilah Instruksi dan uang#Cover|Cover]]

## Siapa sebenarnya berutang

Anak perusahaan dapat memiliki utang sementara induk membayarnya. Anak menjadi Ultimate Debtor, induk Debtor. Jika pusat penagihan menerima untuk toko, toko bisa menjadi Ultimate Creditor. Initiating Party menjelaskan siapa memulai. Pisahkan negara domisili dari negara alamat kontak sesuai anjuran sumber.

[[Sumber pacs.008#H0227|Baca h. 227–230]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=227|PDF 227]]

Istilah · [[Istilah Orang bank dan rekening#Ultimate Creditor|Ultimate Creditor]] · [[Istilah Orang bank dan rekening#Initiating Party|Initiating Party]] · [[Istilah Orang bank dan rekening#Ultimate Debtor|Ultimate Debtor]] · [[Istilah Orang bank dan rekening#Creditor|Creditor]] · [[Istilah Orang bank dan rekening#Debtor|Debtor]]

## Data nasabah

Pisahkan nama, alamat, identitas pribadi dan rekening. Lihat h.233 untuk risiko nama terpotong ketika kembali ke MT. Rekening agen terkait hubungan antarbank. Pemeriksaan data penerima harus berjalan pada Creditor dan Creditor Account yang sesuai. Ada rujukan pacs.009 dalam teks h.237, baca judul dan cek profil sebelum menyalin aturan.

[[Sumber pacs.008#H0231|Baca h. 231–238]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=231|PDF 231]]

Istilah · [[Istilah Orang bank dan rekening#Creditor Account|Creditor Account]] · [[Istilah Orang bank dan rekening#Creditor|Creditor]] · [[Istilah Bahasa pembayaran#pacs|pacs]] · [[Istilah Bahasa pembayaran#MT|MT]]

## Tiga pembaca

Instruction for Next Agent menyasar tetangga berikut, hingga enam kemunculan teks bebas. Instruction for Creditor Agent menyasar bank penerima, hingga dua kemunculan dan diteruskan sampai tujuan. Purpose menjelaskan alasan pembayaran, Regulatory Reporting untuk informasi regulator. Mengganti satu dengan yang lain membuat perintah terlewat atau salah terbaca.

[[Sumber pacs.008#H0239|Baca h. 239–241]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=239|PDF 239]]

Istilah · [[Istilah Instruksi dan uang#Instruction for Creditor Agent|Instruction for Creditor Agent]] · [[Istilah Instruksi dan uang#Instruction for Next Agent|Instruction for Next Agent]] · [[Istilah Instruksi dan uang#Regulatory Reporting|Regulatory Reporting]] · [[Istilah Orang bank dan rekening#Creditor Agent|Creditor Agent]] · [[Istilah Orang bank dan rekening#Creditor|Creditor]]

## Rincian pembayaran

Pilih Related Remittance Information untuk rujukan terpisah atau Remittance Information untuk isi langsung. Keduanya saling meniadakan. H.243 membatasi bentuk bebas 140 karakter dan bentuk terstruktur berulang 9.000 karakter informasi bisnis tanpa nama elemen XML. Jangan menerapkan batas tersebut ke pesan lain tanpa memeriksa profil.

[[Sumber pacs.008#H0242|Baca h. 242–244]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=242|PDF 242]]

Istilah · [[Istilah Instruksi dan uang#Related Remittance Information|Related Remittance Information]] · [[Istilah Instruksi dan uang#Remittance Information|Remittance Information]] · [[Istilah Struktur dan aturan#Related|Related]] · [[Istilah Struktur dan aturan#XML|XML]]

## Variasi serial

Bandingkan perjalanan melalui infrastruktur, pemecahan jalur dan perintah pihak berkuasa. Beri nomor pada ruas. Pada pemecahan karena batas skema di h.247, tiap bagian mendapat UETR baru. Lihat [[Pecahan koreksi dan transaksi baru]]. Tulis siapa mengelola rekening di setiap batas dan aturan profil yang berlaku di kedua sisinya.

[[Sumber pacs.008#H0245|Baca h. 245–248]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=245|PDF 245]]

Istilah · [[Istilah Instruksi dan uang#UETR|UETR]]

## Serial bertemu cover

Ruas serial bisa terjadi sebelum, sesudah atau di kedua sisi pasangan langsung dan cover. Tentukan titik pasangan dibentuk dan dipertemukan kembali. Menganggap seluruh transaksi hanya punya satu metode akan gagal pada contoh ini.

[[Sumber pacs.008#H0249|Baca h. 249–252]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=249|PDF 249]]

Istilah · [[Istilah Instruksi dan uang#Serial|Serial]] · [[Istilah Instruksi dan uang#Cover|Cover]]

## Mata uang terbatas

Pada contoh ini agen meminta rincian setelmen, kurs dan nilai mata uang yang dapat dikonversi melalui camt.110 dan jawaban camt.111. Kedua jalur dapat berbeda mata uang. Dua halaman selanjutnya menunjukkan penyelesaian kontrak valuta asing. Cocokkan dengan perjanjian kurs dan referensi, jangan menuntut angka mentah identik.

[[Sumber pacs.008#H0253|Baca h. 253–255]] · [[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=253|PDF 253]]

Istilah · [[Istilah Instrumen dan singkatan lanjutan#camt.110|camt.110]] · [[Istilah Instrumen dan singkatan lanjutan#camt.111|camt.111]] · [[Istilah Bahasa pembayaran#camt|camt]]

Lihat [[Indeks skenario#pacs.008|pembahasan kasus per halaman]] untuk bab ini.
