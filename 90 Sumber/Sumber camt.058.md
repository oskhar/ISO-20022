---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 719
halaman_akhir: 740
msg_def: "camt.058.001.08"
biz_svc: "swift.cbprplus.03"
---

# Sumber camt.058

Kembali ke [[camt.058]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0719

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=719|PDF 719]] · [[camt.058#Sasaran pembatalan|Sasaran pembatalan]]

**camt.058**

```text
camt.058
Notification to Receive
Cancelation Advice
719
```

## H0720

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=720|PDF 720]] · [[camt.058#Sasaran pembatalan|Sasaran pembatalan]]

**Notification to Receive Cancellation Advice**

```text
camt.058
camt.058
Group Header
Original
Notification
Cancellation
Reason
The Notification To Receive Cancellation
Advice message is sent by an account
owner or by a party acting on the account
owner's behalf to one of the account
owner's account servicing institutions. It
is used to advise the account servicing
institution about the cancellation of a
notification sent in a previous Notification
To Receive message.
720
```

## H0721

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=721|PDF 721]] · [[camt.058#Sasaran pembatalan|Sasaran pembatalan]]

**High-Level Notification to Receive Cancellation Advice (camt.058)**

```text
High-Level Notification to Receive Cancellation Advice (camt.058)
Role of the CreditorAgent and Creditor in the payment changes description in the Notification to Receive message
(camt.057). The Account Owner is typically the Creditor and the Account Servicer is typically the CreditorAgent. The
Notification to Receive CancellationAdvice (camt.058) is used to request the cancellation of a previous Notification to
Receive.
camt.058
721
B A
pacs
camt.057
camt.058
```

## H0722

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=722|PDF 722]] · [[camt.058#Identitas|Identitas]]

**Group Header**

```text
Group Header
722
```

## H0723

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=723|PDF 723]] · [[camt.058#Identitas|Identitas]]

**camt.058 Notification to Receive Cancellation Advice - Message Identification**

```text
camt.058 Notification to Receive Cancellation Advice - Message Identification
Each ISO 20022 cash management reporting message has a Message Identification element,
located in the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
The Message Identification in the Cash Management (camt) messages is equivalent to field 20
Transaction Reference Number of the MT 292 in the legacy MT Request for Cancellation.
Group Header Message Identification
723
Min 1 – Max 1
```

## H0724

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=724|PDF 724]] · [[camt.058#Identitas|Identitas]]

**camt.058 Notification to Receive Cancellation Advice – Creation DateTime**

```text
camt.058 Notification to Receive Cancellation Advice – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
724
The camt.058 message Creation Date Time captures the date and time which the message was created.
Min 1 – Max 1
```

## H0725

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=725|PDF 725]] · [[camt.058#Identitas|Identitas]]

**camt.058 Notification to Receive Cancellation Advice – Message Sender**

```text
camt.058 Notification to Receive Cancellation Advice – Message Sender
The Notification to Receive Cancellation Advice Message Sender nested element provides details of the
Party or Agent that is sending the message, where the Message Sender is different from the account
owner.
This element has no equivalent in the legacy MT 292 Request for Cancellation.
Group Header Message Sender
Name
Postal Address
Identification
Contact Details
Min 0 – Max 1
725
Where Message Sender, Party is used the nested:
• Name
• Postal Address
• Identification
• Contact Details
May be used to capture information related to this party.
Where Message Sender, Agent is used the nested Financial Institution:
• BICFI
• Clearing System Member Identification
• LEI
May be used to capture information related to this Agent.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 1 – Max 1
Min 0 – Max 1
```

## H0726

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=726|PDF 726]] · [[camt.058#Identitas|Identitas]]

**Original Notification**

```text
Original Notification
726
```

## H0727

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=727|PDF 727]] · [[camt.058#Identitas|Identitas]]

**camt.058 Notification to Receive Cancellation Advice – Original Notification**

```text
camt.058 Notification to Receive Cancellation Advice – Original Notification
The Notification to Receive Cancellation Advice Original Notification element contains nested elements to
provide further details on the original camt.057 notification to receive. such as the related parties, the expected
amount to be received and value date of the expected receipt.
Original Notification
Min 1 – Max 1
1
The Original Notification nested element enables the ability to reconcile this cancellation advice
against the Notification originally received, so that appropriate action can be take to remove the
advised currency and amount from predicted currency positions at the Account Servicer.
727
ISO
Group Header
➢ Message Identification
➢ Creation Date Time
Notification
➢ Identification
➢ Debtor
Item
➢ Identification
➢ End to End Identification
➢ UETR
➢ Amount
➢ Expected Value Date
➢ Debtor
Camt.057
ISO
Camt.058
Original Notification
➢ Original Message Identification
➢ Original Creation Date Time
➢ Original Notification Identification
➢ Original Notification Reference
➢ Debtor
➢ Original Item
➢ Original Item Identification
➢ Original End to End Identification
➢ UETR
➢ Amount
➢ Expected Value Date
➢ Debtor
```

## H0728

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=728|PDF 728]] · [[camt.058#Identitas|Identitas]]

**camt.058 Notification to Receive Cancellation Advice – Original Message Identification**

```text
camt.058 Notification to Receive Cancellation Advice – Original Message Identification
This 35 character identifier is a point-to-point reference used to unambiguously identify the
Notification to Receive message, capture in its group header.
728
Original Message Identification
Original Notification
The Notification to Receive Cancellation Advice message Original Message Identification provides a
mandatory element to identify the Message Identification from the original camt.057.
Min 1 – Max 1
```

## H0729

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=729|PDF 729]] · [[camt.058#Identitas|Identitas]]

**camt.058 Notification to Receive Cancellation Advice – Original Creation DateTime**

```text
camt.058 Notification to Receive Cancellation Advice – Original Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
729
The camt.058 message Original Creation Date Time captures the date and time which the original
Notification to Receive message was created.
Min 0 – Max 1
Original Creation DateTime
Original Notification
```

## H0730

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=730|PDF 730]] · [[camt.058#Identitas|Identitas]]

**camt.058 Notification to Receive Cancellation Advice – Original Notification Identification**

```text
camt.058 Notification to Receive Cancellation Advice – Original Notification Identification
The Notification to Receive Cancellation Advice message Original Notification Identification provides a
mandatory element to identify the account notification.
Unique reference assigned by the account owner to
unambiguously identify the original account notification.
Min 1 – Max 1
Original Notification Identification
730
Original Notification
```

## H0731

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=731|PDF 731]] · [[camt.058#Menemukan item|Menemukan item]]

**camt.058 Notification to Receive Cancellation Advice – Debtor**

```text
camt.058 Notification to Receive Cancellation Advice – Debtor
The Notification to Receive message describes the Party or Agent
that owes the amount of money as the Debtor. The following
describes the Debtor nested Party elements in greater detail.
Debtor
Name
Mandatory Name (where a BIC
identifier is not provided) by
which the party is known
Identification
Nested element capturing the
various types of identifiers for
the party e.g. BIC, LEI etc.
Country of
Residence
Optional element to
capture the Debtor’s ISO
country code of residence
Postal
Address
Nested element capturing either
structured or hybrid Debtor
address details
731
Original Notification Original Notification Reference Debtor
Party
Debtor is required either within the Original Notification Reference
nested element or within the Original Item nested element
U
```

## H0732

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=732|PDF 732]] · [[camt.058#Menemukan item|Menemukan item]]

**camt.058 Notification to Receive Cancellation Advice – Debtor**

```text
camt.058 Notification to Receive Cancellation Advice – Debtor
The Notification to Receive message describes the Party or Agent that
owes the amount of money as the Debtor. The following describes the
Debtor nested Agent elements in greater detail.
Debtor
Name Name by which the Agent is
known
Postal
Address
Information used to identify a
Debtor by a clearing system
identifier.
BICFI
The BIC which
identifies the Debtor
Clearing
System
Member Id
Nested element capturing either
structured or hybrid Debtor
address details 732
LEI Legal entity identifier of the
financial institution.
Agent
Original Notification Original Notification Reference Debtor
Debtor is required either within the Original Notification Reference
nested element or within the Original Item nested element
U
```

## H0733

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=733|PDF 733]] · [[camt.058#Menemukan item|Menemukan item]]

**camt.058 Notification to Receive Cancellation Advice – Debtor Agent**

```text
camt.058 Notification to Receive Cancellation Advice – Debtor Agent
The Debtor Agent element in the camt.058 Notification to Receive Cancellation Advice
captures the Debtor Agent provided in the original Notification to Receive (camt.057) i.e., the
Financial Institution servicing an account for the Debtor.
Min 0 – Max 1
733
Original Notification Reference
Original Notification Debtor Agent may be provided within the Original Notification
Reference nested element or within the Original Item nested element.
```

## H0734

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=734|PDF 734]] · [[camt.058#Menemukan item|Menemukan item]]

**camt.058 Notification to Receive Cancellation Advice – Original Item Reference**

```text
camt.058 Notification to Receive Cancellation Advice – Original Item Reference
The Notification to Receive Cancellation Advice Original Item Reference nested element captures the
references of the Original Item in the original Notification to Receive message.
Min 1 – Max 1
The Original Item nested element is repetitive as the original Notification to Receive
message has the ability to notify on more than one item i.e. currency and amount expect.
The following elements are nested within Original Item, of which Identification and
Amount are required.
734
Original Notification Reference
Original Notification
Original Item
Min 1 – Max *
Identification
Min 1 – Max 1
UETR
Min 0 – Max 1
Amount
Min 1 – Max 1
Expected
Value
Date
Min 0 – Max *
End to End
Identification
Min 0 – Max 1
Debtor
Min 0 – Max 1
Debtor
Agent
Min 0 – Max 1
Debtor is required either within the Original Notification Reference
nested element or within the Original Item Reference nested element.
```

## H0735

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=735|PDF 735]] · [[camt.058#Alasan|Alasan]]

**Cancelation Reason**

```text
Cancelation Reason
735
```

## H0736

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=736|PDF 736]] · [[camt.058#Alasan|Alasan]]

**camt.058 Notification to Receive Cancellation Advice – Cancellation Reason**

```text
the Originator element helps identify the party who issued the Cancellation request. Typically, this
element would be used to identify the Account Owner as the Originator of the request, where the
Notification to Receive Cancelation Advice message captured a Message Sender acting on the
account owner’s behalf.
the Reason is mandatory and represented by an embedded CBPR+ Cancellation Code choice ( )
The Additional Information element may also be included to provide further details on the
Cancellation reason.
camt.058 Notification to Receive Cancellation Advice – Cancellation Reason
The Notification to Receive Cancellation Advice Cancellation Reason nested element captures information
associated with the reason for the Cancellation request.
Additional Information
Min 1 – Max 1
736
Min 0 – Max 2
Originator
Reason
?
Min 0 – Max 1
Note where Reason code NARR is used additional information must be
provided to describe the reason for the Cancellation request.
Min 1 – Max 1
Cancellation Reason
```

## H0737

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=737|PDF 737]] · [[camt.058#Tiga konteks|Tiga konteks]]

**Index of camt.058 Use Cases**

```text
Index of camt.058 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Notification to Receive multiple receipts
Use Case c.58.1.1 – CancellationAdvice for a Notification to Receive (camt.057) expecting a Customer Credit Transfers (pacs.008)
Use Case c.58.1.2 – CancellationAdvice for a Notification to Receive (camt.057) expecting a FI Credit Transfers (pacs.009)
Use Case c.58.1.3 – CancellationAdvice for a Notification to Receive (camt.057) where the receipt is settled by the cover method.
737
```

## H0738

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=738|PDF 738]] · [[camt.058#Tiga konteks|Tiga konteks]]

**Cancellation Advice for a Notification to Receive (camt.057) expecting a Customer Credit Transfers (pacs.008)**

**Cara membaca kasus** · Jumlah dari pembayaran nasabah tidak lagi diharapkan. NOLE berarti tidak lagi diperkirakan masuk, sehingga pemilik membatalkan pemberitahuan terdahulu.

```text
Cancellation Advice for a Notification to Receive (camt.057) expecting a
Customer Credit Transfers (pacs.008)
Creditor subsequently understand the
payment should no longer be expected
for the given amount. They issue a
cancellation advice to Agent C as
Account Servicer, providing the reason
NOLE (not longer expected).
Creditor is expecting to receive a
payment from the Debtor. As the
Account Owner they send a
Notification to Receive to Agent
C as Account Servicer.
A B
Use Case c.58.1.1
738
camt.057 C
5
2
2 camt.058
1
1
```

## H0739

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=739|PDF 739]] · [[camt.058#Tiga konteks|Tiga konteks]]

**Cancellation Advice for a Notification to Receive (camt.057) expecting a FI Credit Transfers (pacs.009)**

**Cara membaca kasus** · Pemilik membatalkan perkiraan transfer lembaga. Telusuri notifikasi asli sebelum mengubah proyeksi, meskipun identitas pengirim dana dikenal.

```text
Cancellation Advice for a Notification to Receive (camt.057) expecting a FI Credit
Transfers (pacs.009)
A B
Use Case c.58.1.2
739
camt.057 C
Creditor is expecting to receive a
payment from Debtor. As the
Account Owner sends a
Notification to Receive to Agent C
as Account Servicer.
4
Creditor subsequently understand the
payment should no longer be expected
for the given amount. They issue a
cancellation advice to Agent C as
Account Servicer, providing the reason
NOLE (not longer expected).
2
2 camt.058
1
1
```

## H0740

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=740|PDF 740]] · [[camt.058#Tiga konteks|Tiga konteks]]

**Cancellation Advice for a Notification to Receive (camt.057) where the receipt is settled by the cover method.**

**Cara membaca kasus** · Setelah cover gagal, COVR dipakai pada pembatalan instruksi langsung. D menggunakan NOLE untuk membatalkan ekspektasi di C. Kode berbeda karena objek berbeda.

```text
Cancellation Advice for a Notification to Receive (camt.057) where the receipt
is settled by the cover method.
pacs.008 1a
Debtor Agent (A) initiates a payment using
the cover method to the Creditor Agent (D)
1a
In parallel the Debtor Agent (A) initiates a covering
payment to credit the account of Agent (D) who become
the Creditor of the cover payment (pacs.009 cov).
Agent A’s role also changes in the cover payment
where it becomes the Debtor, whereby Agent A’s
account with their correspondent (Agent B) is debited.
Agent B rejects the payment
advising Agent A
Agent D subsequently issue a
cancellation advice to Agent C as
Account Servicer, providing the
reason NOLE (not longer
expected).
A D
B C
Use Case c.58.1.3
740
Upon receipt of the pacs.008
advising settlement will occur
via a cover payment. Agent D
sends a Notification to
Receive to Agent C.
1b
1b
3
3
5
5
camt.056
Rejected
+Reason
4
Agent A send a Request for
Cancellation to Agent D including
the reason COVR to confirm the
cover payment was cancelled.
2
2
4
```
