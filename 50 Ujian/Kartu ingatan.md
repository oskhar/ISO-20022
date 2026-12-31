---
tags:
  - cbpr/ujian
edisi: "SR 2026"
---

# Kartu ingatan

Tutup jawaban saat membaca. Ucapkan alasan dan berikan satu contoh sebelum membuka lipatan. Tautan sumber tersedia pada setiap jawaban. Tandai kartu yang perlu diulang di [[Jurnal belajar]].

## Header dan validasi

**1. Apa perbedaan varian definisi dan versi?**

> [!success]- Buka jawaban
> Pada pacs.008.001.08, 001 adalah varian, 08 versi.
>
> [[Fondasi]] · [[Sumber Fondasi#H0011|h. 11]]

**2. Mengapa induk kosong bermasalah?**

> [!success]- Buka jawaban
> Struktur dasar bisa permisif tetapi MVal memeriksa ketiadaan isi bisnis.
>
> [[Fondasi]] · [[Sumber Fondasi#H0015|h. 15]]

**3. Mana yang diperiksa jaringan, FormalRule atau TextualRule?**

> [!success]- Buka jawaban
> FormalRule. Tetap patuhi TextualRule meskipun tak diperiksa jaringan.
>
> [[Fondasi]] · [[Sumber Fondasi#H0019|h. 19]]

**4. Bagaimana mengenali versi Usage Identifier?**

> [!success]- Buka jawaban
> Segmen dua digit setelah titik terakhir. Total maksimal 35 karakter.
>
> [[Fondasi]] · [[Sumber Fondasi#H0020|h. 20]]

**5. Mengapa menyimpan versi daftar kode?**

> [!success]- Buka jawaban
> Daftar eksternal dapat berubah terpisah dari versi pesan.
>
> [[Fondasi]] · [[Sumber Fondasi#H0021|h. 21]]

**6. Bagaimana menangani selisih zona pada Date pembayaran?**

> [!success]- Buka jawaban
> Menurut anjuran buku abaikan offset tanggal bisnis. Bedakan dari DateTime yang memerlukan offset.
>
> [[Fondasi]] · [[Sumber Fondasi#H0025|h. 25]]

**7. BizMsgIdr cocok dengan apa pada pacs.008?**

> [!success]- Buka jawaban
> MsgId di Group Header.
>
> [[head.001]] · [[Sumber head.001#H0031|h. 31]]

**8. Apa arti MsgDefIdr?**

> [!success]- Buka jawaban
> Nama lengkap jenis dokumen termasuk varian dan versi.
>
> [[head.001]] · [[Sumber head.001#H0032|h. 32]]

**9. Apa layanan COV dan ADV untuk edisi ini?**

> [!success]- Buka jawaban
> swift.cbprplus.cov.04 dan swift.cbprplus.adv.04.
>
> [[head.001]] · [[Sumber head.001#H0034|h. 34]]

**10. Apa perbedaan DUPL dengan CODU pada laporan?**

> [!success]- Buka jawaban
> DUPL mengulang laporan, CODU mengulang salinan.
>
> [[head.001]] · [[Sumber head.001#H0037|h. 37]]

**11. Apakah PssblDplct true membuktikan instruksi sudah diproses?**

> [!success]- Buka jawaban
> Belum. Telusuri catatan sebelumnya.
>
> [[head.001]] · [[Sumber head.001#H0038|h. 38]]

**12. Apa manfaat Related di BAH?**

> [!success]- Buka jawaban
> Memuat konteks header terdahulu, misalnya untuk memilih pengolah return berdasarkan profil asal.
>
> [[head.001]] · [[Sumber head.001#H0040|h. 40]]

## Perjalanan dana

**13. Apakah pemrakarsa selalu Ultimate Debtor?**

> [!success]- Buka jawaban
> Tidak. Pemrakarsa dapat diberi kuasa hanya untuk mengajukan instruksi.
>
> [[pain.001]] · [[Sumber pain.001#H0069|h. 69]]

**14. Referensi apa yang bisa berisi NOTPROVIDED sesuai kondisi?**

> [!success]- Buka jawaban
> EndToEndId. Penanda itu tidak dapat dijadikan kunci unik.
>
> [[pain.001]] · [[Sumber pain.001#H0074|h. 74]]

**15. Kapan Equivalent Amount berguna?**

> [!success]- Buka jawaban
> Ketika nilai dinyatakan dalam mata uang rekening debitur dan mata uang transfer ditentukan tersendiri.
>
> [[pain.001]] · [[Sumber pain.001#H0076|h. 76]]

**16. Mengapa satu debit bisa berkaitan dengan beberapa pain.001?**

> [!success]- Buka jawaban
> Pembukuan gabungan memakai referensi bersama dengan instruksi masing-masing.
>
> [[pain.001]] · [[Sumber pain.001#H0105|h. 105]]

**17. Apa beda mandat dan pemberitahuan awal?**

> [!success]- Buka jawaban
> Mandat mendasari kewenangan debit. Pemberitahuan memberi tahu nominal dan tanggal yang akan ditagih.
>
> [[pain.008]] · [[Sumber pain.008#H0171|h. 171]]

**18. Apa arti COVE pada instruksi langsung nasabah?**

> [!success]- Buka jawaban
> Pendanaannya menggunakan jalur terpisah melalui pacs.009 COV.
>
> [[pacs.008]] · [[Sumber pacs.008#H0199|h. 199]]

**19. A mengirim dan sudah mengkredit rekening B di buku A. Kode apa?**

> [!success]- Buka jawaban
> INGA.
>
> [[pacs.008]] · [[Sumber pacs.008#H0201|h. 201]]

**20. A mengirim dan B akan mendebit rekening A di buku B. Kode apa?**

> [!success]- Buka jawaban
> INDA.
>
> [[pacs.008]] · [[Sumber pacs.008#H0201|h. 201]]

**21. Berapa batas InstrId pada pacs.008 yang dibahas?**

> [!success]- Buka jawaban
> 16 karakter. Jangan mengambil batas MsgId untuk bidang ini.
>
> [[pacs.008]] · [[Sumber pacs.008#H0209|h. 209]]

**22. Siapa memberi TxId?**

> [!success]- Buka jawaban
> Agen penginstruksi pertama.
>
> [[pacs.008]] · [[Sumber pacs.008#H0210|h. 210]]

**23. Apakah prioritas setelmen sama dengan prioritas instruksi?**

> [!success]- Buka jawaban
> Berbeda. Prioritas setelmen menjelaskan proses penyelesaian ruas.
>
> [[pacs.008]] · [[Sumber pacs.008#H0213|h. 213]]

**24. Mengapa Instructed Amount dipertahankan?**

> [!success]- Buka jawaban
> Agar nilai asal dapat ditelusuri meskipun biaya atau kurs mengubah nilai antarbank.
>
> [[pacs.008]] · [[Sumber pacs.008#H0214|h. 214]]

**25. Apa risiko menjumlahkan semua Charges Information setiap ruas?**

> [!success]- Buka jawaban
> Biaya lama dapat muncul lagi sehingga terhitung berulang.
>
> [[pacs.008]] · [[Sumber pacs.008#H0216|h. 216]]

**26. Apa perbedaan Previous dan Intermediary?**

> [!success]- Buka jawaban
> Yang pertama menyimpan riwayat, yang kedua menjelaskan perantara pada jalur tujuan.
>
> [[pacs.008]] · [[Sumber pacs.008#H0224|h. 224]]

**27. Kapan instruksi perlu diteruskan sampai bank penerima?**

> [!success]- Buka jawaban
> Saat ditujukan kepada Creditor Agent, bukan hanya Next Agent.
>
> [[pacs.008]] · [[Sumber pacs.008#H0239|h. 239]]

**28. Berapa batas informasi remittance terstruktur yang dijelaskan di sini?**

> [!success]- Buka jawaban
> 9.000 karakter informasi bisnis tanpa nama elemen XML.
>
> [[pacs.008]] · [[Sumber pacs.008#H0243|h. 243]]

**29. Mana lebih ketat untuk rekening kreditur, STP atau reguler?**

> [!success]- Buka jawaban
> STP mewajibkan rekening pada tabel pembanding.
>
> [[pacs.008 STP]] · [[Sumber pacs.008 STP#H0259|h. 259]]

**30. Apa pembeda ekonomi antara core dan COV?**

> [!success]- Buka jawaban
> Core memindahkan dana lembaga, COV menyediakan dana untuk transfer nasabah dasar.
>
> [[pacs.009 core]] · [[Sumber pacs.009 core#H0261|h. 261]]

**31. ADV memakai COVE, apa pesan pelunasnya?**

> [!success]- Buka jawaban
> pacs.009 core.
>
> [[pacs.009 ADV]] · [[Sumber pacs.009 ADV#H0312|h. 312]]

**32. InstrId pemberitahuan ADV masuk ke mana?**

> [!success]- Buka jawaban
> EndToEndId pembayaran core terkait.
>
> [[pacs.009 ADV]] · [[Sumber pacs.009 ADV#H0315|h. 315]]

**33. InstrId pacs.008 langsung masuk ke mana?**

> [!success]- Buka jawaban
> EndToEndId COV.
>
> [[pacs.009 COV]] · [[Sumber pacs.009 COV#H0346|h. 346]]

**34. Empat pihak apa yang wajib di blok nasabah COV?**

> [!success]- Buka jawaban
> Debtor, Debtor Agent, Creditor Agent dan Creditor.
>
> [[pacs.009 COV]] · [[Sumber pacs.009 COV#H0364|h. 364]]

## Pengecualian dan pelaporan

**35. Bagaimana membedakan ACSP, ACSC, ACCC?**

> [!success]- Buka jawaban
> Masih dalam proses, setelmen ruas selesai, setelmen rekening kreditur selesai.
>
> [[pacs.002]] · [[Sumber pacs.002#H0384|h. 384]]

**36. Apakah setiap status positif wajib dikirim?**

> [!success]- Buka jawaban
> Tidak. Penolakan wajib dikabarkan, pembaruan lain mengikuti perjanjian.
>
> [[pacs.002]] · [[Sumber pacs.002#H0385|h. 385]]

**37. Apa makna G004?**

> [!success]- Buka jawaban
> Kredit masih menunggu dana cover.
>
> [[pacs.002]] · [[Sumber pacs.002#H0393|h. 393]]

**38. Bisakah penolakan dan return terjadi pada transaksi ekonomi sama?**

> [!success]- Buka jawaban
> Bisa pada jalur atau ruas berbeda sesuai status penyelesaian masing-masing.
>
> [[pacs.002]] · [[Sumber pacs.002#H0400|h. 400]]

**39. Apakah Returned Instructed Amount selalu sama dengan pokok awal?**

> [!success]- Buka jawaban
> Tidak, dapat merupakan jumlah pengembalian sebagian sebelum biaya.
>
> [[pacs.004]] · [[Sumber pacs.004#H0421|h. 421]]

**40. Kode penanggung apa yang tersisa pada pacs.004 di tabel?**

> [!success]- Buka jawaban
> CRED dan SHAR.
>
> [[pacs.004]] · [[Sumber pacs.004#H0422|h. 422]]

**41. Di mana mencari pihak awal dan pihak arah balik?**

> [!success]- Buka jawaban
> Original Transaction Reference untuk potret asal, Return Chain untuk arah balik.
>
> [[pacs.004]] · [[Sumber pacs.004#H0437|h. 437]]

**42. Mengapa refund dapat memakai pembayaran baru?**

> [!success]- Buka jawaban
> Penjual bisa membuat perintah komersial baru setelah penjualan dibatalkan.
>
> [[pacs.004]] · [[Sumber pacs.004#H0442|h. 442]]

**43. Apa pasangan inisiasi dan debit antarbank nasabah?**

> [!success]- Buka jawaban
> pain.008 dan pacs.003.
>
> [[pacs.003]] · [[Sumber pacs.003#H0525|h. 525]]

**44. PART menyatakan apa?**

> [!success]- Buka jawaban
> Permintaan diterima sebagian, belum membuktikan pembayaran.
>
> [[camt.025]] · [[Sumber camt.025#H0540|h. 540]]

**45. Apakah halaman berikut satu laporan menaikkan nomor urut elektronik?**

> [!success]- Buka jawaban
> Tidak. Nomor elektronik tetap, nomor halaman berbeda.
>
> [[camt.052]] · [[Sumber camt.052#H0564|h. 564]]

**46. Bagaimana mengecek kesinambungan saldo antarhalaman?**

> [!success]- Buka jawaban
> CLBD INTM halaman sebelumnya sama dengan OPBD INTM halaman selanjutnya.
>
> [[camt.053]] · [[Sumber camt.053#H0610|h. 610]]

**47. Apa beda ITAV dan ITBD?**

> [!success]- Buka jawaban
> Saldo tersedia sementara dan saldo buku sementara.
>
> [[camt.053]] · [[Sumber camt.053#H0625|h. 625]]

**48. Apakah nomor urut elektronik wajib di camt.054?**

> [!success]- Buka jawaban
> Opsional, penggunaan perlu disepakati.
>
> [[camt.054]] · [[Sumber camt.054#H0663|h. 663]]

**49. Mengapa penanda reversal tidak membalik tanda angka kembali?**

> [!success]- Buka jawaban
> Arah debit atau kredit entri pembalikan sudah berlawanan dari yang dibalik.
>
> [[camt.054]] · [[Sumber camt.054#H0676|h. 676]]

**50. Di mana mencari UETR pada rincian notifikasi bila diberikan?**

> [!success]- Buka jawaban
> References di Transaction Details.
>
> [[camt.054]] · [[Sumber camt.054#H0684|h. 684]]

**51. Apa yang dibuktikan notifikasi kredit dari koresponden kepada bank penerima?**

> [!success]- Buka jawaban
> Kredit rekening bank itu di koresponden. Periksa bukti terpisah untuk kredit nasabah.
>
> [[camt.054]] · [[Sumber camt.054#H0691|h. 691]]

**52. Apa target camt.058?**

> [!success]- Buka jawaban
> Pemberitahuan dana diharapkan camt.057.
>
> [[camt.058]] · [[Sumber camt.058#H0720|h. 720]]

**53. Apa tiga laporan yang dapat diminta camt.060?**

> [!success]- Buka jawaban
> camt.052, camt.053 atau camt.054 dengan identitas lengkap.
>
> [[camt.060]] · [[Sumber camt.060#H0751|h. 751]]

**54. CNCL apakah selalu berarti dana diterima kembali?**

> [!success]- Buka jawaban
> Belum tentu. Putusan pembatalan dan arus balik dana perlu bukti masing-masing.
>
> [[camt.029]] · [[Sumber camt.029#H0775|h. 775]]

**55. Bagaimana membedakan camt.055 dari camt.056?**

> [!success]- Buka jawaban
> Yang pertama menargetkan inisiasi, yang kedua instruksi pembayaran antaragen.
>
> [[camt.055]] · [[Sumber camt.055#H0818|h. 818]]

**56. Apakah semua permintaan wajib melalui SRP?**

> [!success]- Buka jawaban
> Tidak menurut catatan perubahan. Ada jalur serial dan jalur layanan.
>
> [[camt.056]] · [[Sumber camt.056#H0821|h. 821]]

**57. Saat dikirim ke Tracker BIC, siapa Assignee?**

> [!success]- Buka jawaban
> BIC SRP Tracker.
>
> [[camt.056]] · [[Sumber camt.056#H0827|h. 827]]

**58. Kapan 105 dan kapan 106?**

> [!success]- Buka jawaban
> 105 memberitahukan biaya. 106 meminta biaya dibayar.
>
> [[camt.105]] · [[Sumber camt.105#H0852|h. 852]]

**59. Apa yang dihitung Number of Charges Records?**

> [!success]- Buka jawaban
> Kemunculan Record, bukan jumlah seluruh item rinciannya.
>
> [[camt.106 MLP]] · [[Sumber camt.106 MLP#H0924|h. 924]]

**60. Bagaimana pembayaran biaya gabungan dikaitkan ke permintaannya?**

> [!success]- Buka jawaban
> Charges Identification menjadi EndToEndId pacs.009 pada contoh.
>
> [[camt.106 MLP]] · [[Sumber camt.106 MLP#H0935|h. 935]]

**61. Urutkan tiga pesan utama siklus cek.**

> [!success]- Buka jawaban
> 107 rincian cek, 108 permintaan penghentian, 109 laporan tindakan.
>
> [[camt.107]] · [[Sumber camt.107#H0939|h. 939]]

**62. Kode penolakan penghentian cek apa?**

> [!success]- Buka jawaban
> REJT disertai informasi tambahan.
>
> [[camt.109]] · [[Sumber camt.109#H0994|h. 994]]

**63. Apakah admi.024 digunakan untuk investigasi?**

> [!success]- Buka jawaban
> Tidak. Gunakan untuk korespondensi satu arah seperti libur mata uang.
>
> [[admi.024]] · [[Sumber admi.024#H1000|h. 1000]]
