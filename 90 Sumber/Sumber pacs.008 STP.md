---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 256
halaman_akhir: 259
msg_def: "pacs.008.001.08"
biz_svc: "swift.cbprplus.stp.04"
---

# Sumber pacs.008 STP

Kembali ke [[pacs.008 STP]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0256

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=256|PDF 256]] · [[pacs.008 STP#Profil lebih sempit|Profil lebih sempit]]

**pacs.008 STP**

```text
pacs.008 STP
Financial Institution to
Financial Institution
Customer Credit Transfer
256
```

## H0257

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=257|PDF 257]] · [[pacs.008 STP#Profil lebih sempit|Profil lebih sempit]]

**pacs.008 STP FI to FI Customer Credit Transfer**

```text
pacs.008 STP FI to FI Customer Credit Transfer
pacs.008
Group Header
Credit Transfer
Transaction Information
The pacs.008 STP has two core sets of
nested elements:
• Group Header which contains a
set of characteristics that relates to
all individual transaction
• Credit Transfer Transaction
Information which contains
elements providing information
specific to the individual credit
transfer transaction.
257
Payment messages in a many-to-many payment are considered as a
single transaction. The pacs.008 STP is a message who’s Usage
Guideline has been further restricted by remove elements considered
to inhibit Straight Through Processing (STP)
```

## H0258

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=258|PDF 258]] · [[pacs.008 STP#Profil lebih sempit|Profil lebih sempit]]

**High-Level serial message flow**

```text
High-Level serial message flow
pacs.008 STP
pacs.008 STP
pacs.008 STP
pacs.002
pacs.002
pacs.002
A B C D
pacs.008 STP
258
The Financial Institution To Financial Institution Customer
Credit Transfer message is sent by the Debtor Agent to
the CreditorAgent, directly or through other agents and/or
a payment clearing and settlement system.
It is used to move funds from a Debtor account to a
Creditor, whereby one or both of these Parties should be
a non-Financial Institution.
```

## H0259

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=259|PDF 259]] · [[pacs.008 STP#Perbedaan praktis|Perbedaan praktis]]

**pacs.008 STP versus pacs.008 High-Level comparison**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
pacs.008 STP versus pacs.008 High-Level comparison
259
swift.cbprplus.04 swift.cbprplus.stp.04
Addition Debtor and Creditor
IBAN rules
Account mandatory
Instruction for Next Agent removed
Instruction for Creditor Agent removed
BusinessApplication Header
Business Service
Credit Transfer Transaction Information
Previous Instructing Agent 1
Previous Instructing Agent 2
Previous Instructing Agent 3
IntermediaryAgent 1
IntermediaryAgent 2
IntermediaryAgent 3
Debtor Agent
Creditor Agent
Debtor
Creditor
Creditor Account
Instruction for Next Agent
Instruction for Creditor Agent
Purpose
Remittance information
The pacs.008 STP message has enhance STP feature over and above the pacs.008 and legacy MT 103 STP.
At a High-Level the key difference between the pacs.008 and pacs.008 STP are summarized.
pacs.008 pacs.008
STP
Financial Institution identifiers:
• BIC
• Clearing System Member Id
• LEI
• Name
• Postal Address
Financial Institution identifiers:
• BIC
• Clearing System Member Id
• LEI
Name removed
Postal Address removed
Account optional
Elements optional
ISO Code or Proprietary
Unstructured or Structured Unstructured only (structured removed)
ISO Code or Proprietary removed
U
```
