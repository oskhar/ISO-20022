---
tags:
  - cbpr/backend
edisi: "SR 2026"
---

# Validasi

**Satu pemeriksaan hanya menjawab satu kelompok pertanyaan.** XML yang dapat dibaca masih bisa salah profil. Instruksi yang sah secara format masih bisa tak berwenang. Pisahkan temuan per lapisan supaya petugas tahu tindakan yang tepat.

| Urutan desain lokal | Pemeriksaan | Contoh gagal | Perlakuan awal |
|---|---|---|---|
| 1 | Pengirim, layanan, ukuran dan keutuhan kiriman | Kanal tak sesuai | Tahan sebelum tindakan bisnis |
| 2 | Struktur XML dan ruang nama | Tag tidak ditutup | Catat kesalahan pembacaan |
| 3 | BAH dan jenis isi | MsgDefIdr tidak sama dengan definisi Document | Hentikan pemilihan pengolah |
| 4 | Pasangan MsgDefIdr dan BizSvc | COV dipasangkan dengan definisi pacs.008 | Tahan, periksa [[Matriks profil]] |
| 5 | Skema dan profil | Anak wajib hilang atau urutan salah | Tunjuk jalur dan aturan |
| 6 | Hubungan bidang, teks dan kode | Mata uang berbeda tanpa kurs | Temukan kewajiban terkait |
| 7 | Hak, rekening dan proses | Pemrakarsa tidak berwenang | Ikuti proses operasional bank |
| 8 | Pengolahan ulang dan bukti buku | Referensi sama dengan isi berbeda | Selidiki konflik tanpa debit kedua |

Tahapan ini adalah rancangan aplikasi. Jangan mengirim pacs.002 untuk setiap kegagalan teknis. Jenis respons bergantung lapisan yang menerima, layanan, peran dan status penyelesaian. Lihat [[Sumber Fondasi#H0013|h. 13]]–[[Sumber Fondasi#H0022|h. 22]], [[Sumber head.001#H0031|h. 31]]–[[Sumber head.001#H0038|h. 38]], [[Sumber pacs.008#H0214|h. 214]] dan [[Setelmen]].

## Contoh membaca struktur

Fragmen terpisah untuk mengenali jalur. Ini sengaja menghilangkan tag wajib lain, sehingga belum dapat dikirim. Namespace pada cuplikan Document mengikat nama tag ke versi tertentu.

```xml
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:pacs.008.001.08">
  <FIToFICstmrCdtTrf>
    <GrpHdr>
      <MsgId>MSG-A9</MsgId>
      <CreDtTm>2026-03-20T10:30:00+07:00</CreDtTm>
      <NbOfTxs>1</NbOfTxs>
      <SttlmInf><SttlmMtd>INDA</SttlmMtd></SttlmInf>
    </GrpHdr>
    <CdtTrfTxInf>
      <PmtId>
        <InstrId>IA17</InstrId>
        <EndToEndId>INV7</EndToEndId>
        <UETR>b5e8f289-54bd-4cf0-b6fe-18236cfa2a78</UETR>
      </PmtId>
      <IntrBkSttlmAmt Ccy="USD">83.00</IntrBkSttlmAmt>
      <IntrBkSttlmDt>2026-03-20</IntrBkSttlmDt>
      <InstdAmt Ccy="CAD">100.00</InstdAmt>
      <XchgRate>0.83</XchgRate>
      <ChrgBr>SHAR</ChrgBr>
    </CdtTrfTxInf>
  </FIToFICstmrCdtTrf>
</Document>
```

1. Document memberi jenis melalui namespace. FIToFICstmrCdtTrf adalah isi khusus transfer kredit nasabah antarbank.
2. GrpHdr berisi MsgId untuk dibandingkan dengan BizMsgIdr pada AppHdr. NbOfTxs harus mewakili jumlah transaksi. SttlmInf menyatakan cara penyelesaian.
3. CdtTrfTxInf berisi rincian. PmtId mengelompokkan pengenal. Ccy adalah atribut mata uang. Perhatikan XchgRate dan bedakan tanggal bisnis tanpa jam dari waktu pembuatan.
4. Cari nama lengkap tag memakai [[Glosarium]]. Jika mencari MsgId, gunakan jalur yang diharapkan. Pencarian global atas semua Id berisiko mengambil identitas transaksi asal.

## Syarat kemunculan

- `0..1` boleh hilang atau satu. Blok opsional kosong dapat ditolak, [[Sumber Fondasi#H0015|h. 15]].
- `1..1` harus satu pada induk yang hadir. [[Sumber camt.054#H0684|h. 684]] memberi contoh anak wajib dalam induk opsional.
- `0..*` boleh berulang. Ukuran, jumlah informasi bisnis dan aturan layanan tetap berlaku, [[Sumber pacs.008#H0243|h. 243]].
- Pilihan tunggal berarti tepat satu alternatif ketika pilihan digunakan. Saling meniadakan hanya berarti jangan keduanya. [[Sumber pain.001#H0076|h. 76]] dan [[Sumber pacs.008#H0243|h. 243]] memberi latihan berbeda.
- Catat jalur lengkap, nama aturan, versi profil, jenis kesalahan dan acuan kejadian saat gagal. Hindari menyimpan data pribadi secara bebas dalam log.

## Teks dan waktu

Karakter & di teks XML harus ditulis sebagai `&amp;`. Setelah penguraian, cek karakter aktual terhadap profil bidang. Mengubahnya menjadi entitas XML tidak memperluas karakter yang diizinkan. Lihat [[Sumber Fondasi#H0022|h. 22]]. Contoh waktu 00.30 di Jakarta dengan +07:00 jatuh pada 17.30 UTC hari sebelumnya. Simpan tanggal nilai bisnis tanpa mengubahnya ke hari sebelumnya hanya karena ada offset. Lihat [[Sumber Fondasi#H0025|h. 25]].

Lakukan [[Praktikum backend]]. Periksa [[Versi dan perubahan]] sebelum mengubah aturan.
