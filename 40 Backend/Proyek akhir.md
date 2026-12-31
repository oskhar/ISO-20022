---
tags:
  - cbpr/backend
edisi: "SR 2026"
---

# Proyek akhir

**Proyek latihan** · Rancang layanan yang menjawab “uang saya ada di mana?” untuk satu transaksi tanpa mengandalkan satu kolom status. Gunakan data fiktif di bawah. Kode pendek U1, K1 dan lainnya adalah singkatan latihan.

## Masukan sengaja tidak berurutan

A adalah bank pembayar, D bank toko, C pengelola rekening D. Nilai EUR 125. Tidak ada biaya maupun pertukaran mata uang. Asumsikan penerima sistem internal mempunyai hak membaca semua bukti simulasi ini.

| Urutan tiba | Waktu kejadian lokal yang sama | Bukti |
|---:|---|---|
| 1 | 09.02 | C mengirim camt.054 BOOK CRDT atas rekening D, acuan entri C77, U1 |
| 2 | 09.00 | A mengirim pacs.008 langsung ke D, COVE, InstrId A55, EndToEndId INV42, U1 |
| 3 | 09.01 | D mengirim pacs.002 PDNG dengan G004 ke A |
| 4 | 09.00 | Rekaman jalur pacs.009 COV, EndToEndId A55, U1, pihak dasar cocok |
| 5 | 09.03 | D mencatat kredit toko D84 sebesar EUR 125 |
| 6 | 09.03 | D melaporkan ACCC untuk transaksi nasabah |
| 7 | 09.02 | Salinan bukti pertama untuk C77 masuk lagi |
| 8 | 09.05 | A meminta pembatalan AM09, ID kasus K1, karena nilai seharusnya EUR 100 |
| 9 | 09.06 | D mengirim camt.029 PDCR dengan RQDA |
| 10 | Akhir hari | camt.053 dari C menyebut C77, rekening yang sama dengan baris 1 |

Data dirangkai untuk latihan berdasarkan [[Sumber pacs.009 COV#H0338|h. 338]], [[Sumber pacs.002#H0393|h. 393]], [[Sumber camt.054#H0691|h. 691]] dan [[Sumber camt.029#H0775|h. 775]]. Satu aplikasi bank pada kenyataannya mungkin hanya melihat sebagian jalur. Bedakan fakta yang diberikan dari fakta yang harus diminta.

## Hasil yang harus dibuat

- [ ] Gambarkan satu transaksi nasabah, jalur pendanaan, dua rekening yang dikredit dan satu kasus.
- [ ] Tentukan informasi yang boleh ditampilkan setelah baris 1, 3, 6 dan 10.
- [ ] Pisahkan waktu penerimaan dari waktu kejadian. Buktikan status lama yang terlambat tidak menghilangkan bukti buku.
- [ ] Tentukan tindakan saat baris 7 sama persis atau ketika nilai dengan acuan sama berubah menjadi 130.
- [ ] Tentukan apakah boleh mengembalikan 25, 125 atau belum punya dasar untuk mengeksekusi salah satunya.
- [ ] Tuliskan minimal satu pengujian untuk setiap risiko di atas.

## Periksa hasil sesudah mencoba

> [!success]- Pembahasan tahap awal
> Baris 1 membuktikan kredit rekening bank D di C. Belum ada bukti kredit toko. Baris 2 memberi instruksi langsung. Baris 3 menjelaskan D menunggu dana pada 09.01, sebelum bukti 09.02. Jangan membuat debit baru untuk mengatasi status lama. Baris 4 menghubungkan dua jalur melalui U1, A55 dan data dasar.

> [!success]- Pembahasan kredit
> Baris 5 dan 6 mendukung kredit toko EUR 125. C77 dan D84 adalah entri berbeda karena rekeningnya berbeda. Dari sudut toko ada satu kredit 125. Baris 7 dan 10 memberikan bukti tambahan untuk C77. Jika nominal acuan sama berubah, tahan konflik dan cari koreksi sah. Jangan menebak mana nilai yang benar.

> [!success]- Pembahasan pembatalan
> Pada akhir data, pembayaran telah dikredit, kasus K1 masih menunggu izin debit. Selisih aritmetis 25 belum memberi kewenangan mengembalikan dana. Belum ada keputusan akhir atau bukti pengembalian. Tampilkan transaksi dan status investigasi secara terpisah. Bahkan jika nanti CNCL datang, cari bukti arus balik yang diperlukan sebelum menyatakan saldo pembayar pulih.

## Ubah satu kondisi

1. Jika C77 didenominasi USD, periksa apakah ada skenario mata uang terbatas atau kesalahan. Cari kurs dan instruksi terkait, [[Sumber pacs.008#H0253|h. 253]].
2. Jika D tidak pernah menerima cover dan belum mengkredit toko, bandingkan penarikan jalur langsung pada [[Sumber camt.029#H0794|h. 794]].
3. Jika pelanggan dan penjual sepakat atas pembayaran baru EUR 25, bedakan [[pacs.004]] pada [[Sumber pacs.004#H0441|h. 441]] dari refund pada [[Sumber pacs.004#H0442|h. 442]].
4. Jika kuasa ditolak, simpan RJCR dengan alasan tanpa mengubah transaksi awal menjadi RJCT, lihat [[Status]].

**Rubrik lokal** · Beri dua poin untuk masing-masing dari lima aspek, yaitu peran, identitas, rekonsiliasi nilai, urutan waktu dan kewenangan. Satu poin bila simpulan benar tanpa bukti. Nol bila memproses uang dua kali, menghilangkan bukti, atau menyimpulkan keputusan tanpa dasar pada aspek tersebut. Ulangi hingga bisa menjelaskan setiap keputusan dari data masukan.

Pendukung · [[Kasus cover]] · [[Setelmen]] · [[Rekonsiliasi]] · [[Idempotensi]] · [[Praktikum backend]].
