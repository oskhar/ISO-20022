---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 528
halaman_akhir: 549
msg_def: "camt.025.001.08"
biz_svc: "swift.cbprplus.02"
---

# Sumber camt.025

Kembali ke [[camt.025]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0528

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=528|PDF 528]] · [[camt.025#Penerimaan di tingkat aplikasi|Penerimaan di tingkat aplikasi]]

**Cash Management Reporting (camt) messages**

```text
Cash Management Reporting (camt)
messages
528
```

## H0529

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=529|PDF 529]] · [[camt.025#Penerimaan di tingkat aplikasi|Penerimaan di tingkat aplikasi]]

**Cash Management Reporting - Messages index**

```text
Cash Management Reporting
camt.025 – Receipt
camt.052 - Bank to Customer Account Report
camt.053 - Bank to Customer Statement
camt.054 - Bank to Customer Debit Credit Notification
camt.057 – Notification To Receive
camt.058 – Notification To Receive Cancellation Advice
camt.060 – Account Report Request
Cash Management Reporting - Messages index
529
```

## H0530

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=530|PDF 530]] · [[camt.025#Penerimaan di tingkat aplikasi|Penerimaan di tingkat aplikasi]]

**camt.025**

```text
camt.025
Receipt
530
```

## H0531

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=531|PDF 531]] · [[camt.025#Penerimaan di tingkat aplikasi|Penerimaan di tingkat aplikasi]]

**camt.025 Receipt**

```text
camt.025 Receipt
camt.025
Message Header
Receipt Details
The Receipt message is sent by a
message recipient to the message sender.
It is sent to acknowledge the receipt of a
message sent previously.
The Receipt message is an application
receipt acknowledgement and conveys
information about the processing of the
original message.
531
```

## H0532

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=532|PDF 532]] · [[camt.025#Penerimaan di tingkat aplikasi|Penerimaan di tingkat aplikasi]]

**High-Level Receipt (camt.025) of a Cash Management Notification message**

```text
High-Level Receipt (camt.025) of a Cash Management Notification message
The Account Owner sends a Notification To Receive or Notification To Receive CancelationAdvice message to an Account
Servicing Institution. The Account Servicing Institution may send a Receipt message to inform the Account Owner on the
status (positive or negative) of the received camt message.
camt.025
532
B A
pacs
camt.057
camt.058
camt.025
```

## H0533

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=533|PDF 533]] · [[camt.025#Penerimaan di tingkat aplikasi|Penerimaan di tingkat aplikasi]]

**High-Level Receipt (camt.025) of a Charges Payment Request (camt.106)**

```text
Agent B may use the Charges Payment Request message to request an amount of charges related to an underlying
business message.Agent A may send a Receipt message to inform the Account Owner on the status (positive or
negative) of the received camt message
A B
533
Business Message
Instructing
Agent
Instructed
Agent
camt.106
pacs.009
High-Level Receipt (camt.025) of a Charges Payment Request (camt.106) camt.025
camt.025
```

## H0534

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=534|PDF 534]] · [[camt.025#Mengaitkan tanda terima|Mengaitkan tanda terima]]

**Message Header**

```text
Message Header
534
```

## H0535

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=535|PDF 535]] · [[camt.025#Mengaitkan tanda terima|Mengaitkan tanda terima]]

**camt.025 Receipt - Message Identification**

```text
camt.025 Receipt - Message Identification
Message Header Message Identification
535
The camt.025 message has a Message Identification element, located in the Group Header.
This 35-character identifier is a point-to-point reference used to unambiguously identify the
message.
Min 1 – Max 1
```

## H0536

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=536|PDF 536]] · [[camt.025#Mengaitkan tanda terima|Mengaitkan tanda terima]]

**camt.025 Receipt - DateTime**

```text
camt.025 Receipt - DateTime
CBPR+ Usage Guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Message Header Creation Date Time
536
The camt.025 message Creation Date Time captures the date and time on which the message was created.
Min 1 – Max 1
```

## H0537

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=537|PDF 537]] · [[camt.025#Mengaitkan tanda terima|Mengaitkan tanda terima]]

**Receipt Detail**

```text
Receipt Detail
537
```

## H0538

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=538|PDF 538]] · [[camt.025#Mengaitkan tanda terima|Mengaitkan tanda terima]]

**camt.025 Receipt – Original Message Identification**

```text
camt.025 Receipt – Original Message Identification
Receipt Details
Original Message Identification
The camt.025 nested Original Message Identification captures the original Message Identification and
the original Message Name Identification related to the underlying cash management message being
reported upon.
Note: the xx in the CBPR+ Usage Guideline
represents the message version of the message
received, for example, camt.106.001.02
camt.025
B A Unlike similar Original Message Identification elements used in
some other CBPR+ messages, the Message Name Identification is
restricted to :
camt.106.001.xx
camt.057.001.xx
camt.058.001.xx
i.e. the camt.025 was specifically designed to report the status related
to the above-listed messages only.
Message
Identification
abcd1234
camt.106.001.02
Original Message
Name Identification
Original Message
Identification
abcd1234
Message
Identification
xyz9875
Min 1 – Max 1
Original Message
Identification
Message Header
camt.106
538
```

## H0539

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=539|PDF 539]] · [[camt.025#Membaca keputusan|Membaca keputusan]]

**camt.025 Receipt – Request Handling**

```text
camt.025 Receipt – Request Handling
The camt.025 Receipt Details Request Handling nested element utilizes the externalized Request Status
code list to provide a status update on a camt message previously received. The Request Handling
element is arguably the most significant part of the camt.025 and may optionally be complimented with
Status Reason, which utilizes the externalized Status Reason code list.
Min 1 – Max 1
The nested Status Reason enables the optional inclusion of a code to explain the reason
for the Request Status code
Additional Information – a text element to provide further status reason information,
which is necessary where the Status Reason code is NARR
The next two pages take a look at the code relevant to CBPR+ Request Statuses and Reason Status codes, the
codes description and the High-Level Use Case.
Min 0 – Max 1
Status Reason
Status Code
Request Handling
Note: A Reason code must be provided where the Status RJCT (Reject) code is used.
539
```

## H0540

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=540|PDF 540]] · [[camt.025#Membaca keputusan|Membaca keputusan]]

**camt.025 Receipt – Request Handling Request Status Codes**

```text
camt.025 Receipt – Request Handling Request Status Codes
540 540
Code Name ISO Definition High-Level Use Case
ACPT Accepted Message has been accepted
Sent by an Agent to the sender of a previous camt message to confirm the
receipt and acceptance of the camt message.
RJCT Rejected Message has been rejected.
Sent by an Agent to the camt.106 Charge Requestor to reject a requested
charge.
Sent by an Agent following the receipt of a camt.057 or camt.058 to notify the
receiver that the previous message has not been accepted.
PART PartiallyAccepted Message has been partially accepted
Sent by an Agent to the camt.106 Charge Requestor to principally accept a
requested charge but not for the full amount requested.
PDNG Pending Message is pending further analysis and investigation
Sent by an Agent to the sender of a previous camt message to advise them
further analysis is being conducted before an accepted or rejected Request
Status can be provided.
Definitions and High-Level Use Cases
Should it be necessary to enquiry on a Request Status provided within a camt.025, an Investigation request
should be used.
```

## H0541

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=541|PDF 541]] · [[camt.025#Membaca keputusan|Membaca keputusan]]

**camt.025 Receipt – Request Handling Reason Status Codes**

```text
camt.025 Receipt – Request Handling Reason Status Codes
541 541
Code Name ISO Definition High-Level Use Case
AC01 IncorrectAccountNumber Account number is invalid or missing.
Sent by an Agent, to compliment a Request Status is RJCT, to the camt.057
sender when the Creditor Account Identification provide is invalid.
AM14 AmountExceedsAgreedLimit
Transaction amount exceeds limits agreed between bank and
client
Sent by an Agent to the camt.106 Charge Requestor to principally accept a
requested charge but not for the full amount requested i.e. this code may
complement a Request Status code PART or RJCT
CHCO UnacceptedChargeCodeType
Related to a Charge message to convey that the code in Charge
Breakdown > Type > Code is not accepted by the receiving
party
Sent by an Agent, to compliment a Request Status is RJCT or PART, to the
camt.106 Charge Requestor to advise them the charge request breakdown
contain charge types they do not accepted.
CHRG
UnderlyingChargeBearerNotDE
BT
Related to a Charge message to convey that the charge bearer
code used in the corresponding Payment message was not
DEBT
Sent by an Agent, to compliment a Request Status is RJCT, to the camt.106
Charge Requestor to advise them the DEBT charge request did not relate to a
payment with a Charge Bearer DEBT.
DUPL DuplicatePaymentOrCharge Payment or charge is a duplicate of another payment or charge
Sent by an Agent, to compliment a Request Status is RJCT, to the camt.106
Charge Requestor to advise them the charge request is considered a duplicate
of a previous charge request.
NARR Narrative
Reason is provided as narrative information in the additional
reason information.
Sent by an Agent to provide further information on the Request Status where
no other Reason Status code is appropriate.
Definitions and High-Level Use Cases
The camt.025 Reason Status code uses the same external Status Reason code list as the pain.002 and
pacs.002. The above high-level examples are an extract of the code list for use cases commonly associated
with the camt.025
```

## H0542

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=542|PDF 542]] · [[camt.025#Notifikasi dan pembatalannya|Notifikasi dan pembatalannya]]

**Index of camt.025 Use Cases**

```text
Index of camt.025 Use Cases
Use cases should be considered as a principal example whereby use cases may be cross-referenced e.g. a use case involving a Market
Infrastructure can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution Customer Direct Debit
Use Case c.25.1.1 – High-Level Receipt Acceptance of a Notification to Receive (camt.057)
Use Case c.25.1.2 – High-Level Receipt Rejection of a Notification to Receive (camt.057)
Use Case c.25.2.1 – High-Level Receipt Acceptance of a CancellationAdvice (camt.058)
Use Case c.25.2.2 – High-Level Receipt Rejection of a CancellationAdvice (camt.058)
Use Case c.25.3.1 – High-Level Partial Acceptance of a First IntermediaryAgent Charges Payment Request
Use Case c.25.3.2 – High-Level Receipt Rejection of a First IntermediaryAgent Charges Payment Request
Use Case c.25.3.3 – High-Level Receipt of a multiple Charges Payment Request.
542
```

## H0543

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=543|PDF 543]] · [[camt.025#Notifikasi dan pembatalannya|Notifikasi dan pembatalannya]]

**High-Level Receipt Acceptance of a Notification to Receive (camt.057)**

**Cara membaca kasus** · Pengelola menerima pemberitahuan dana yang diharapkan. ACPT pada camt.025 merekam penerimaan informasi, bukan mutasi aktual.

```text
High-Level Receipt Acceptance of a Notification to Receive (camt.057)
Agent C as the Account Servicer sends a
camt.025 to the Account Owner to Accept
the Notification to Receive
Creditor is expecting to receive a
payment from the Debtor. As the
Account Owner, they send a
Notification to Receive to Agent
C as Account Servicer.
A B
Use Case c.25.1.1
543
camt.057 C
5
2
2 camt.025
1
1
```

## H0544

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=544|PDF 544]] · [[camt.025#Notifikasi dan pembatalannya|Notifikasi dan pembatalannya]]

**High-Level Receipt Rejection of a Notification to Receive (camt.057)**

**Cara membaca kasus** · Rekening penerima pada pemberitahuan dianggap salah. Tanda terima negatif memungkinkan pemilik memperbaiki data proyeksi kas.

```text
High-Level Receipt Rejection of a Notification to Receive (camt.057)
Agent C as the Account Servicer sends a
camt.025 to the Account Owner to Reject
the Notification to Receive as the Creditor
Account ID is considered invalid.
Creditor is expecting to receive a
payment from the Debtor. As the
Account Owner, they send a
Notification to Receive to Agent
C as Account Servicer.
A B
Use Case c.25.1.2
544
camt.057 C
5
2
2 camt.025
1
1
```

## H0545

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=545|PDF 545]] · [[camt.025#Notifikasi dan pembatalannya|Notifikasi dan pembatalannya]]

**High-Level Receipt Acceptance of a Cancellation Advice (camt.058)**

**Cara membaca kasus** · Pengelola menyetujui pembatalan ekspektasi. Ubah proyeksi tanpa menghapus catatan pembayaran yang terpisah.

```text
High-Level Receipt Acceptance of a Cancellation Advice (camt.058)
Creditor subsequently understands the
payment should no longer be expected
for the given amount. They issue a
cancellation advice to Agent C as
Account Servicer, providing the reason
NOLE (No Longer Expected).
Creditor is expecting to receive a
payment from the Debtor. As the
Account Owner, they send a
Notification to Receive to Agent
C as Account Servicer.
A B
Use Case c.25.2.1
545
camt.057 C
5
camt.058
1
1
3 camt.025
2
2
Agent C as the Account Servicer sends a
camt.025 to the Account Owner to Accept
the Cancellation Advice (camt.058)
3
```

## H0546

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=546|PDF 546]] · [[camt.025#Notifikasi dan pembatalannya|Notifikasi dan pembatalannya]]

**High-Level Receipt Rejection of a Cancellation Advice (camt.058)**

**Cara membaca kasus** · Pemberitahuan pembatalan terlambat melewati batas posisi mata uang. Contoh TM01 menunjukkan pentingnya waktu dan aturan layanan.

```text
High-Level Receipt Rejection of a Cancellation Advice (camt.058)
Creditor subsequently understands the
payment should no longer be expected
for the given amount. They issue a
cancellation advice to Agent C as
Account Servicer, providing the reason
NOLE (No Longer Expected).
Creditor is expecting to receive a
payment from the Debtor. As the
Account Owner, they send a
Notification to Receive to Agent
C as Account Servicer.
A B
Use Case c.25.2.2
546
camt.057 C
5
camt.058
1
1
3 camt.025
2
2
Agent C, as the Account Servicer, sends
a camt.025 to the Account Owner to
Reject the Cancellation Advice (camt.058)
as the Cancellation Advice was received
after the agreed currency position cut-off
(TM01)
3
```

## H0547

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=547|PDF 547]] · [[camt.025#Sengketa biaya|Sengketa biaya]]

**High-Level Partial Acceptance of a First Intermediary Agent Charges Payment Request**

**Cara membaca kasus** · Hanya sebagian biaya diterima. Pelunasan parsial menggunakan pacs.009 dan UETR baru dengan Charges Identification sebagai EndToEndId.

```text
High-Level Partial Acceptance of a First Intermediary Agent Charges
Payment Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payment (with Charge
Bearer DEBT) towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B requests that the Debtor
pays a charge for processing the
payment. Agent B send this
request to the Debtor’s bank
(Debtor Agent)
pacs.008 pacs.008
1
B C A D
Use Case c.25.3.1
547
Agent A as the Debtor Agent sends a
camt.025 to the Charge Requestor to
Partially Accept the Charge Request
(camt.106), but not for the full amount
requested.
1a
2 camt.025
1a
2
pacs.009
Agent A partially settles the
Charges Payment Request by
executing a pacs.009 quoting the
Charges Identification reference in
the End-to-End Identification of the
payment, together with a new UETR
3
3
```

## H0548

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=548|PDF 548]] · [[camt.025#Sengketa biaya|Sengketa biaya]]

**High-Level Receipt Rejection of a First Intermediary Agent Charges Payment Request**

**Cara membaca kasus** · Tagihan ditolak karena transaksi dasar tidak memakai DEBT. Bandingkan dengan CHRG di h.541 sebelum memutuskan jenis sengketa.

```text
High-Level Receipt Rejection of a First Intermediary Agent Charges Payment
Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payment (with Charge
Bearer SHAR) towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B requests that the Debtor
pays a charge for processing the
payment. Agent B send this
request to the Debtor’s bank
(Debtor Agent)
pacs.008 pacs.008
1
B C A D
Use Case c.25.3.2
548
Agent A, as the Debtor Agent, sends a
camt.025 to the Charge Requestor to
Reject the Charge Request (camt.106)
as it did not relate to a payment with a
Charge Bearer DEBT.
1a
2 camt.025
1a
2
```

## H0549

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=549|PDF 549]] · [[camt.025#Sengketa biaya|Sengketa biaya]]

**High-Level Receipt of a multiple Charges Payment Request**

**Cara membaca kasus** · Satu permintaan memuat beberapa record. Tanda terima menunjukkan record yang diterima atau ditolak sesuai kesepakatan. Simpan keputusan per record.

```text
High-Level Receipt of a multiple Charges Payment Request
pacs.008
camt.106
1
Debtor Agent (A) initiates
various serial payments, over a
period, using Agent B as
intermediary.
In accordance with a defined
business agreement, Agent B
requests the payment of charges for
processing various payments over a
defined period. Agent B sends this
request (with multiple Charge
Records) to the Debtor Agent.
1
B A
Use Case c.25.3.3
549
Agent A, as the Debtor Agent, sends a
camt.025 to the Charge Requestor to
indicate the Charges Records that have
been Accepted or Rejected from the Charge
Request (camt.106), in accordance with the
defined business agreement.
2
3 camt.025
2
3
pacs.008
pacs.008 pacs.008
Business
Agreement
```
