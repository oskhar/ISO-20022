---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 1
halaman_akhir: 7
---

# Sumber Panduan sumber

Kembali ke [[Panduan sumber]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0001

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1|PDF 1]] · [[Panduan sumber#Edisi dan batasnya|Edisi dan batasnya]]

**CBPR+ User Handbook SR 2026 Edition**

```text
ISO 20022 Programme
Quality data, quality payments
CBPR+ User Handbook
SR 2026 Edition
March 2026
```

## H0002

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=2|PDF 2]] · [[Panduan sumber#Edisi dan batasnya|Edisi dan batasnya]]

**Preface**

```text
The use cases focus on a
core topics where other
relevant messages may
also be referred to within
the use case, it may also be
necessary to consider other
documented use cases, in
order to capture a wider
variation of scenarios.
Preface
Note:
This document jointly
developed with the CBPR+
group continues to evolve
in line with the Standards
Release as:
• CBPR+ continue to
develop market practice
guidelines for additional
messages.
• Inaccuracies are
identified and corrected.
• Further use cases
and/or explanation
needs are identified
This Cross-Border Payment
Reporting plus (CBPR+) User
Handbook is intended to
document and explain a
variety of ISO 20022 payment
related topics, as well as
provide practical use cases to
ensure a common
understanding and adoption of
ISO 20022 within the payment
industry.
The SWIFT FINplus service
will support CBPR+ messages
on the SWIFT network
traditionally associated with
correspondent banking (many-
to-many). These messages
may be exchanged either
between Agents in the same
country or between Agents in
different countries.
2
```

## H0003

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=3|PDF 3]] · [[Panduan sumber#Riwayat perubahan|Riwayat perubahan]]

**Change log (since last publication)**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
Change log
(since last
publication)
3
U
New slide
since last
iteration
Slide
updated
since last
iteration
U
The
following
icons dignify
changes to
slide from
the previous
itineration.
Updates to
text on a
slide are
captured in
red.
Page Description
Page 5, 452 – 486, Updated – remove pacs.010 Margin Collection, merge pacs.010 Margin Collection contents and use cases into pacs.010
Page 24, 58, 64, 81, 85, 155, 160, 176, 231, 236,
279, 283, 286, 322, 326, 355, 359, 466, 475,
508, 516, 707, 708, 731, 732, 937, 940, 959, 979
Updated – update to remove Unstructured Postal Address in the descriptions
Page 25 Updated – add recommended practices on date offset
Page 33 – 34, 259 Updated – update to Business Service Usage Identifiers for the SR 2026 CBPR+ UG collection
Page 35 Updated – add further explanation on the usage of the Market Practice element
Page 51, 62, 120, 148 Updated – replace ISODateTime with CBPR DateTime
Page 69, 80, 87, 172, 173, 178, 228, 229, 507,
747, 754
Updated – add “Country of Residence (where the party physically lives) should be used only if different from PostalAddress/Country
(country linked to the owner of the account used for contact purposes).”
Page 93, 242 Updated – remove Postal Address information from Related Remittance Information
Page 97 Updated – add new use cases in the index for pain.001
Page 105, 106 New – add batch payment / batch booking use case for pain.001
Page 107 – 111 New – add securities related use cases for pain.001
Page 214, 421, 502 Updated – update (Returned) Instructed Amount to mandatory
Page 217 – 219 Updated – update to include Instructed Amount for all messages
Page 228, 229 Updated – replace the use case for Ultimate Debtor and Ultimate Creditor
Page 239 Updated – editorial change to correct message name id and number of codes
Page 253 New – add restricted currency use case for pacs.008
Page 261, 335 Updated – editorial change to highlight pacs.009 COV for the cover scenario
Page 289, 300 – 304 New – add securities related use cases for pacs.009
Page 564, 566, 613, 615 Updated – update Electronic Sequence Number to mandatory and remove rules
Page 712, 717, 718 New – add securities related use cases for camt.057
Page 747, 754 Updated – editorial change to correct “Residency” to “Residence”
Page 765 – 795 Updated – update to reflect the message flow with Stop and Recall (SRP) for camt.029
Page 798 – 802 Updated – update to reflect the message flow with Stop and Recall (SRP) for camt.055
Page 820 – 847 Updated – update to reflect the message flow with Stop and Recall (SRP) for camt.056 March 2026 – Slide 821 updated to clarify there
is no mandate to send cancellations to SRP for any underlying transaction
Page 782, 784, 834, 836 Updated – remove “NARR” from the code list and related rules, update “INDM” related usage rules
Page 806 Updated – add comment about Assigner and Assignee that has been removed from the UG
Page 812 Updated – remove “In CBPR+ the creator is always expected to be an Agent.” from camt.055
Page 860, 881 Updated - remove incorrect statement “The Charges Account Owner is commonly the Charges Requestor….”
Page 854 Updated – equivalent corrected
Page 867, 886, 909, 933 Updated – add new elements Debtor and Debtor Account for camt.105 / 105 mlp and camt.106 / 106 mlp
Page 900, 933 New – add new slide (or add new element) for Settlement Instruction for camt.106 / 106 mlp March 2026 – Definitions on slide 900
corrected
```

## H0004

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=4|PDF 4]] · [[Panduan sumber#Membaca diagram|Membaca diagram]]

**Legend**

```text
Message type and direction
Optional Message type and direction
Focal Message type and direction
Legend
Agent
Legacy FIN MT message
Payment Initiation (pain)
Payment Clearing and Settlement (pacs)
Cash Management Reporting (camt)
Cash Management Exception &
Investigations (camt)
Focus message
Market Infrastructure
Exceptional circumstance
Statement Authorised Party
Exception & Investigation Case Assignee
Exception & Investigation Case Assigner
pacs.008 Ultimate Debtor
pacs.008 Ultimate Creditor
Use Case variation
MT
pacs Debtor
pacs Creditor
Agent processing legacy format
during a coexistence period
Statement Account Servicer
Extra attention is needed
Initiating party on behalf of the Debtor
New slide since last iteration
U Slide updated since last iteration
Nested Element
Element Hierarchy Path
Element Choice
Nested Element involving a choice
Shortcut to other part of document
Best practice
4
Statement Account Owner
gpi Tracker
```

## H0005

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=5|PDF 5]] · [[Panduan sumber#Peta asli|Peta asli]]

**Table of contents**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
Table of contents
1. Introduction to ISO 20022
2. Business Application Header
3. Payment Initiation (pain) messages
pain.001 – Interbank Customer Credit Transfer Initiation
pain.002 – Interbank Customer Payment Status Report
pain.008 – Customer Direct Debit Initiation
4. Payment, Clearing and Settlement (pacs) messages
pacs.002 – Financial Institution to Financial Institution Payment Status Report
pacs.004 – Payment Return
pacs.003 – Financial Institution to Financial Institution Customer Direct Debit
pacs.008 – Financial Institution to Financial Institution Customer Credit Transfer
pacs.009 (core) – Financial Institution Credit Transfer
pacs.009 (cov) – Financial Institution ‘Cover’ Credit Transfer
pacs.009 (adv) – Financial Institution ‘Advice’ Credit Transfer
pacs.010 – Financial Institution Direct Debit
pacs.010 – Financial Institution Direct Debit – Margin Collection 5
U
```

## H0006

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=6|PDF 6]] · [[Panduan sumber#Peta asli|Peta asli]]

**Table of contents (continued)**

```text
Table of contents (continued)
5. Cash Management Reporting (camt) messages
camt.025 – Receipt
camt.052 – Bank to Customer Account Report
camt.053 – Bank to Customer Statement
camt.054 – Bank to Customer Debit Credit Notification
camt.057 – Notification to Receive
camt.058 – Notification to Receive Cancelation Advice
camt.060 – Account Reporting Request
6. Cash Management Exception & Investigation (camt) messages
camt.029 – Resolution of Investigation
camt.055 – Customer Payment Cancelation Request
camt.056 – FI to FI Cancellation Request
6
```

## H0007

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=7|PDF 7]] · [[Panduan sumber#Peta asli|Peta asli]]

**Table of contents (continued)**

```text
Table of contents (continued)
6. Charges (camt) messages
camt.105 – Charges Payment Notification
camt.105 – Charges Payment Notification (Multiple Charges)
camt.106 – Charges Payment Request
camt.106 – Charges Payment Request (Multiple Charges)
7. Cheques (camt) messages
camt.107 – Cheque Presentment Notification
camt.108 – Cheque Cancellation or Stop Notification
camt.109 – Cheque Cancellation or Stop Report
8. Administration (admi) messages
admi.024 – Notification of Correspondence
7
```
