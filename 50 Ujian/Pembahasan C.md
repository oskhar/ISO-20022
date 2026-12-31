---
tags:
  - cbpr/ujian
edisi: "SR 2026"
---

# Pembahasan C

[[Simulasi C]] · [[Jalur ujian]]

**Kunci cepat** · 1D · 2A · 3C · 4C · 5B · 6B · 7B · 8D · 9C · 10D · 11A · 12C · 13C · 14B · 15A · 16D · 17D · 18A · 19A · 20B

## Nomor 1

**D · Payment Information Id**

Referensi gabungan mengaitkan beberapa pesan sambil mempertahankan satu transaksi per kiriman.

[[pain.001]] · [[Sumber pain.001#H0105|h. 105]] · [[Simulasi C#Soal 1|Ulangi soal]]

## Nomor 2

**A · pain.002**

Status inisiasi kembali pada lapisan pain. Pesan antarbank terkait dapat mempunyai status sendiri.

[[pain.002]] · [[Sumber pain.002#H0129|h. 129]] · [[Simulasi C#Soal 2|Ulangi soal]]

## Nomor 3

**C · Mandate**

Pra-notifikasi memberi informasi tagihan. Mandat menjelaskan dasar kuasa.

[[pain.008]] · [[Sumber pain.008#H0171|h. 171]] · [[Simulasi C#Soal 3|Ulangi soal]]

## Nomor 4

**C · pacs.003**

pain.008 menginisiasi, pacs.003 melanjutkan penagihan nasabah antarbank. pacs.010 untuk lembaga.

[[pacs.003]] · [[Sumber pacs.003#H0525|h. 525]] · [[Simulasi C#Soal 4|Ulangi soal]]

## Nomor 5

**B · pacs.009**

Penagihan margin termasuk pacs.010 terpadu dan contoh pembayaran lanjutannya memakai pacs.009.

[[pacs.010]] · [[Sumber pacs.010#H0485|h. 485]] · [[Simulasi C#Soal 5|Ulangi soal]]

## Nomor 6

**B · PART**

PART menyatakan sebagian diterima, belum membuktikan pelunasan.

[[camt.025]] · [[Sumber camt.025#H0540|h. 540]] · [[Simulasi C#Soal 6|Ulangi soal]]

## Nomor 7

**B · camt.052**

Laporan rekening dapat menyertakan entri, saldo atau keduanya pada waktu tertentu.

[[camt.052]] · [[Sumber camt.052#H0551|h. 551]] · [[Simulasi C#Soal 7|Ulangi soal]]

## Nomor 8

**D · Halaman 2 masih harus diperoleh**

Penanda akhir menetapkan batas. Kesinambungan halaman dan saldo INTM masih perlu diverifikasi.

[[camt.053]] · [[Sumber camt.053#H0610|h. 610]] · [[Simulasi C#Soal 8|Ulangi soal]]

## Nomor 9

**C · Electronic Sequence Number**

Nomor elektronik menjaga urutan laporan. Nomor legal memiliki ketentuan sendiri.

[[camt.053]] · [[Sumber camt.053#H0613|h. 613]] · [[Simulasi C#Soal 9|Ulangi soal]]

## Nomor 10

**D · camt.057**

Pemberitahuan ini mendahului penerimaan aktual dan mengarah dari pemilik ke pengelola.

[[camt.057]] · [[Sumber camt.057#H0693|h. 693]] · [[Simulasi C#Soal 10|Ulangi soal]]

## Nomor 11

**A · camt.058**

Perkiraan dan perintah pembayaran merupakan objek berbeda.

[[camt.058]] · [[Sumber camt.058#H0720|h. 720]] · [[Simulasi C#Soal 11|Ulangi soal]]

## Nomor 12

**C · camt.053.001.08**

Gunakan nama lengkap laporan yang diminta beserta versi.

[[camt.060]] · [[Sumber camt.060#H0751|h. 751]] · [[Simulasi C#Soal 12|Ulangi soal]]

## Nomor 13

**C · PDCR dengan RQDA**

RQDA menguraikan penantian kuasa. CNCL menutup pembatalan, RJCR membutuhkan alasan.

[[camt.029]] · [[Sumber camt.029#H0775|h. 775]] · [[Simulasi C#Soal 13|Ulangi soal]]

## Nomor 14

**B · camt.055 lalu camt.056**

Target pertama inisiasi. Target berikutnya instruksi pembayaran antaragen.

[[camt.055]] · [[Sumber camt.055#H0818|h. 818]] · [[Simulasi C#Soal 14|Ulangi soal]]

## Nomor 15

**A · BIC SRP Tracker**

Penugasan mengikuti cara pengiriman melalui Tracker. Ini tidak mewajibkan semua kasus melalui SRP.

[[camt.056]] · [[Sumber camt.056#H0827|h. 827]] · [[Simulasi C#Soal 15|Ulangi soal]]

## Nomor 16

**D · camt.105**

105 memberi notifikasi. 106 meminta pembayaran biaya.

[[camt.105]] · [[Sumber camt.105#H0852|h. 852]] · [[Simulasi C#Soal 16|Ulangi soal]]

## Nomor 17

**D · 2**

Jumlah record berbeda dari jumlah komponen di bawahnya.

[[camt.106 MLP]] · [[Sumber camt.106 MLP#H0924|h. 924]] · [[Simulasi C#Soal 17|Ulangi soal]]

## Nomor 18

**A · Charges Identification**

Referensi ini menghubungkan pembayaran dengan permintaan biaya gabungan.

[[camt.106 MLP]] · [[Sumber camt.106 MLP#H0935|h. 935]] · [[Simulasi C#Soal 18|Ulangi soal]]

## Nomor 19

**A · REJT dengan keterangan tambahan**

Kamus status cek tersendiri. Keterangan tambahan menjelaskan penolakan.

[[camt.109]] · [[Sumber camt.109#H0994|h. 994]] · [[Simulasi C#Soal 19|Ulangi soal]]

## Nomor 20

**B · Memberitahu libur mata uang**

Korespondensi satu arah dapat membawa CUHO. Investigasi memerlukan jalur khusus.

[[admi.024]] · [[Sumber admi.024#H1000|h. 1000]] · [[Simulasi C#Soal 20|Ulangi soal]]
