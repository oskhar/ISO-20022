---
tags:
  - cbpr/ujian
edisi: "SR 2026"
---

# Simulasi A

**Dasar dan transfer nasabah** · [[Jalur ujian]] · [[Jurnal belajar]]

Pilih satu jawaban terbaik untuk setiap kasus. Catat alasan dan tingkat keyakinan sebelum membuka pembahasan.

## Soal 1

Apa arti 08 terakhir pada pacs.008.001.08?

- A. Nomor layanan FINplus
- B. Versi definisi pesan
- C. Urutan transaksi
- D. Jumlah ruas

## Soal 2

Dua kiriman sama-sama pacs.009.001.08. Bagaimana memilih profil validasi?

- A. Pilih berdasarkan mata uang
- B. Periksa MsgDefIdr bersama BizSvc
- C. Baca dua digit terakhir MsgId
- D. Gunakan waktu tiba

## Soal 3

Pesan lolos pemeriksaan jaringan tetapi melanggar TextualRule. Apa simpulan tepat?

- A. Tetap ada kewajiban yang belum dipenuhi
- B. Semua kewajiban selesai
- C. TextualRule sekadar saran
- D. Ubah aturan menjadi opsional

## Soal 4

BizMsgIdr A01 dan GrpHdr MsgId B02 pada pacs.008. Pemeriksaan apa yang relevan?

- A. Validitas kalender
- B. Kesamaan ID dengan nomor rekening
- C. Kecukupan saldo
- D. Konsistensi identitas header dengan isi

## Soal 5

Perusahaan membayar pemasok melalui dua bank. Keduanya bank, jadi pesan antarbank apa yang membawa perintah transfer nasabah?

- A. pain.002
- B. pacs.009 core
- C. pacs.008
- D. camt.054

## Soal 6

FinInstnId hadir kosong dan struktur dasar permisif. Apa yang perlu diperhitungkan?

- A. Cukup ubah prefix XML
- B. Kolom kosong selalu setara dengan absen
- C. Selalu isi tanda minus
- D. MVal FINplus memeriksa elemen kosong

## Soal 7

Waktu pembuatan berupa 2026-03-20T10:00:00 tanpa penanda zona. Apa yang hilang di konteks CBPR+?

- A. Offset terhadap UTC
- B. Nomor laporan
- C. Milidetik wajib
- D. Tanggal nilai

## Soal 8

Pihak tambahan meminta pengiriman ulang salinan statement yang sudah pernah ia terima. Indikator apa?

- A. CODU
- B. COPY
- C. DUPL
- D. PDNG

## Soal 9

PssblDplct true tiba tetapi instruksi awal belum ditemukan. Apa langkah aman?

- A. Tentukan pembayaran selesai
- B. Selalu tolak
- C. Selalu debit
- D. Periksa riwayat dan bukti sebelum menentukan tindakan

## Soal 10

Referensi mana yang dibuat dengan UUID v4 dan dipertahankan sepanjang transaksi?

- A. UETR
- B. MsgId
- C. Clearing System Reference
- D. Ccy

## Soal 11

Siapa umumnya menyediakan Clearing System Reference?

- A. Petugas pencetak salinan
- B. Toko pemilik faktur
- C. Pemrakarsa pribadi
- D. Infrastruktur pembayaran

## Soal 12

Rute A ke B ke C ke D. Pada kiriman B ke C siapa Instructed Agent?

- A. D
- B. A
- C. B
- D. C

## Soal 13

Induk membayar dari rekeningnya untuk utang anak usaha. Siapa Ultimate Debtor jika syarat peran ini terpenuhi?

- A. Bank induk
- B. Anak usaha
- C. Pemilik rekening penerima
- D. Bank tujuan

## Soal 14

A mengirim ke B. Rekening A di B akan didebit oleh B. Apa metodenya?

- A. INDA
- B. INGA
- C. COVE
- D. CLRG

## Soal 15

Pada INGA, B tidak dapat meneruskan dana yang sudah diselesaikan oleh A dan perlu mengembalikannya. Apa pesannya?

- A. pain.001
- B. pacs.002 RJCT saja
- C. pacs.004
- D. camt.057

## Soal 16

Kode mana dijelaskan untuk profil infrastruktur, di luar pilihan pacs.008 CBPR+ ini?

- A. INDA
- B. CLRG
- C. INGA
- D. COVE

## Soal 17

CAD 100 diinstruksikan. Setelmen USD 83 sebelum biaya. Data apa diperlukan karena mata uang berbeda?

- A. Stale Date
- B. Exchange Rate
- C. Case ID
- D. Copy Duplicate

## Soal 18

Pokok USD 100 dengan biaya dipotong 10 lalu 5. Berapa Instructed Amount pada akhir rantai?

- A. USD 90
- B. USD 85
- C. USD 100
- D. USD 115

## Soal 19

pacs.008 biasa membawa Related Remittance Information sekaligus Remittance Information. Apa masalahnya?

- A. UETR tidak sah
- B. Keduanya selalu wajib
- C. Kedua blok saling meniadakan
- D. Mengharuskan pembayaran cover

## Soal 20

Apa yang perlu diperbaiki pada pacs.008 STP bila rekening penerima absen?

- A. Hapus semua agen
- B. Tambahkan instruksi bebas
- C. Lengkapi Creditor Account dari sumber sah
- D. Gunakan narasi untuk mengganti rekening

[[Pembahasan A]]
