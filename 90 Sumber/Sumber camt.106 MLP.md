---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 917
halaman_akhir: 936
msg_def: "camt.106.001.03"
biz_svc: "swift.cbprplus.mlp.01"
---

# Sumber camt.106 MLP

Kembali ke [[camt.106 MLP]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0917

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=917|PDF 917]] · [[camt.106 MLP#Permintaan gabungan|Permintaan gabungan]]

**camt.106**

```text
camt.106
Charges Payment Request (Multiple Charges)
917
```

## H0918

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=918|PDF 918]] · [[camt.106 MLP#Permintaan gabungan|Permintaan gabungan]]

**camt.106 Charges Payment Request (Multiple Charges)**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
camt.106 Charges Payment Request (Multiple Charges)
camt.106
Group Header
Charge
The ChargesPaymentRequest message is sent by a
financial institution to another financial institution to
request the payment of charges, interest and/or other
expenses which are previously unknown to the
receiver.
918
The Charges Payment Request (Multiple Charges) allows multiple
transaction charges per InterAct message*, this message must be
bilaterally agreed. For single transactions please refer to the dedicated
camt.106 Usage Guideline for multiple transactions
*note – as the camt.106 Charges Payment Request (Multiple Charges) does not have any form of
pagination, FileAct may be an alternative for a message larger than the Interact message size.
```

## H0919

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=919|PDF 919]] · [[camt.106 MLP#Permintaan gabungan|Permintaan gabungan]]

**High-Level Flows of Charges Payment Request (camt.106)**

```text
High-Level Flows of Charges Payment Request (camt.106)
Agent A sends a Business Message, such as a Customer Credit Transfer (pacs.008) message to Agent B indicating
charge will be born by the Debtor.
Agent B may use the Charges Payment Request message to request an amount of charges related to an underlying
business messages. This request is settled using the Financial Institution Credit Transfer message (pacs.009).
A B
919
Business Message
Instructing
Agent
Instructed
Agent
camt.106
pacs.009
```

## H0920

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=920|PDF 920]] · [[camt.106 MLP#Permintaan gabungan|Permintaan gabungan]]

**High-Level camt.106 equivalents to the legacy MT 191 / MT 291**

```text
High-Level camt.106 equivalents to the legacy MT 191 / MT 291
Group Header / Total Charges
Group Header / Charges Account Agent or Charges / Per Transaction / Record / Debtor Agent
Field 32B Currency Code, Amount
920
Charges / Per Transaction / Underlying Transaction Field 21 Related Reference
Field 52 Ordering Institution
Charges / Per Transaction / Charges Identification Field 20 Transaction Reference Number
Charges / Per Transaction / Record / Charges Breakdown
MT
ISO
ISO 20022 message element MT 191 Field Name & (Tag option)
Field 71B Details of Charge
Field 72 Sender to Receiver Information Charges / Per Transaction / Record / Instruction For Instructed Agent
MT
The Charges Payment Request (Multiple Charges) message allow the bilateral exchange of Charges
Payment Requests which would otherwise be exchange in single Charges Payment Requests. As the legacy
MTn91 did not allow the request for multiple charges many of the elements do not have an equivalent in the
legacy MT message, the below provides a comparison to MT for familiarization only.
```

## H0921

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=921|PDF 921]] · [[camt.106 MLP#Total dan agen|Total dan agen]]

**Group Header**

```text
Group Header
921
```

## H0922

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=922|PDF 922]] · [[camt.106 MLP#Total dan agen|Total dan agen]]

**camt.106 Charges Payment Request (Multiple Charges) – Message Identification**

```text
The Charges Payment Request message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For the Charges Payment Request message, the Message Identification has no exact
equivalent in the legacy MT payment message. However, the Sender’s Reference (Field 20)
could be considered as a similar comparison.
Min 1 – Max 1
Group Header Message Identification
camt.106 Charges Payment Request (Multiple Charges) – Message Identification
922
```

## H0923

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=923|PDF 923]] · [[camt.106 MLP#Total dan agen|Total dan agen]]

**camt.106 Charges Payment Request (Multiple Charges) – Creation Date Time**

```text
The Charges Payment Request message Creation Date Time captures the date and time which the message
was created.
10
camt.106 Charges Payment Request (Multiple Charges) – Creation Date Time
Min 1 – Max 1
Group Header Creation Date Time
It is defined by ISO Date Time with mandatory date and time components expressed
in the following formats:
1.Universal Time Coordinated (UTC) time YYYY-MM-DDThh:mm:ss.sssZ
2.Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
3.Local time format YYYY-MM-DDThh:mm:ss.sss
923
```

## H0924

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=924|PDF 924]] · [[camt.106 MLP#Total dan agen|Total dan agen]]

**camt.106 Charges Payment Request (Multiple Charges) – Total Charges**

```text
The Charges Payment Request message Total Charges captures the Number of Charges Records as a
sum of the number of Charges Breakdown Records. E.g., the number 2 identified that there are 2 occurrences
of the Record element, the Total Charges Amount as a sum of the Total Charges Per Records and the
Credit Debit Indicator.
camt.106 Charges Payment Request (Multiple Charges) – Total Charges
Min 1 – Max 1
Group Header Total Charges
Number of Charges Records
Total Charges Amount
Credit Debit Indicator
Min 1 – Max 1 Number of Charges Records provides a sum of the number of Record element
occurrences.
Total Charges Amount provides a sum of the occurrences of Total Charges Per
Record. The Total Charges Amount is the amount the Charges Requestor is requesting
settlement for.
Credit Debit Indicator is fixed to Debit (DBIT)
Min 1 – Max 1
Min 1 – Max 1
924
```

## H0925

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=925|PDF 925]] · [[camt.106 MLP#Total dan agen|Total dan agen]]

**camt.106 Charges Payment Request (Multiple Charges) – Charges Account Agent**

```text
The Charges Payment Request message optional Charges Account Agent identifies the Agent that services
the account (others known as the Account Servicing Institution in statement messages) from which the
charges are being requested from. The Charges Account Agent should only be used where the Charges being
requested does not relate to an underlying payment for example a charges request related to an investigation.
camt.106 Charges Payment Request (Multiple Charges) – Charges Account Agent
Min 0 – Max 1
Group Header Charges Account Agent
Financial
Institution
Identification
BICFI
Clearing
System
Member Id
Clearing
System Id
LEI
Name
Postal Address Various sub-
element
Commonly the Charges Account Agent performed the role of the Debtor Agent in an underlying payment
transaction, for example when requesting Charge Bearer DEBT charges, where the Debtor Agent should be
used within the Charges > Record information, instead of the Charges Account Agent.
925
```

## H0926

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=926|PDF 926]] · [[camt.106 MLP#Total dan agen|Total dan agen]]

**camt.106 Charges Payment Request (Multiple Charges) – Charges Account Agent Account**

```text
The Charges Payment Request message optional Charges Account Agent Account identifies the Account
the charges is being request from. This account is serviced by the Charges Account Agent. The Charges
Account Agent Account should only be used where the Charges being requested does not relate to an
underlying payment for example a charge request related to an investigation.
camt.106 Charges Payment Request (Multiple Charges) – Charges Account Agent Account
Min 0 – Max 1
Group Header Charges Account Agent Account
Min 1 – Max 1 Identification identifies the account maintained at the Debtor Agent (Account Servicing
Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Account Servicing
Institution
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element
is used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
926
```

## H0927

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=927|PDF 927]] · [[camt.106 MLP#Tagihan individual|Tagihan individual]]

**Charges**

```text
Charges
927
```

## H0928

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=928|PDF 928]] · [[camt.106 MLP#Tagihan individual|Tagihan individual]]

**camt.106 Charges Payment Request (Multiple Charges) – Per Transaction**

```text
The Charges Payment Request message Per Transaction nested element captures the details of charges
being requested, including the underlying transaction the charges relates to and as necessary a breakdown of
the charge being requested.
camt.106 Charges Payment Request (Multiple Charges) – Per Transaction
Min 1– Max 1
Charges Per Transaction
928
```

## H0929

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=929|PDF 929]] · [[camt.106 MLP#Tagihan individual|Tagihan individual]]

**camt.106 Charges Payment Request (Multiple Charges) – Charges Identification**

```text
The Charges Payment Request message Charges Identification element captures the unique reference
associated with the charges request which can be used by the Charges Requestor to reconcile the payment
(settlement) of this charges payment request.
camt.106 Charges Payment Request (Multiple Charges) – Charges Identification
Min 1– Max 1
Charges Per Transaction
Charges Identification
Unique reference assigned by the Charges Requestor to unambiguously
identify the Charges Payment Request.
For Charges messages the Charges Identification can be considered an
equivalent in the legacy MT directly comparable with the Transaction
Reference Number (Field 20) of the legacy MT charge messages.
The Charges Identification would become the End-to-end Identification in
the pacs.009 used to successfully settle the Charges Payment Request.
929
```

## H0930

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=930|PDF 930]] · [[camt.106 MLP#Tagihan individual|Tagihan individual]]

**camt.106 Charges Payment Request (Multiple Charges) – Record**

```text
The Charges Payment Request message Record nested element captures the Charges record details
including, as necessary, any breakdown of charges being requested. The following four mandatory elements
are nested beneath Record
camt.106 Charges Payment Request (Multiple Charges) – Record
Min 1 – Max *
Charges Per Transaction
Record
Record
Nested element used to identify the Charges Requestor who is the Agent
that is requesting the charge.
Min 1 – Max 1
Underlying
Transaction
Min 1 – Max 1
Charge
Breakdown
The Charges Breakdown provides a detailed breakdown of total
charges by the type of charge e.g. DEBT where the pacs.008
Charge Bearer indicated all charges to be borne by the Debtor.
NSTP for non straight through processing charges etc.
Min 1 – Max *
Charges
Requestor
Total Charges
Per Record
Min 1 – Max 1
Used to capture the Total Charges Per Record as a total sum of the
Number of Charges Breakdown Items records. E.g., the number 2
identified that there are 2 occurrences of the Charges Breakdown
element, and the Total Charges Amount as a sum of Charges
Breakdown Amount records.
Nested element used to identify the Underlying Transaction by
providing the ability to capture references from the underlying
business message/transaction the Charges Payment Request
relates to. See the next page for details on the reference available.
930
```

## H0931

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=931|PDF 931]] · [[camt.106 MLP#Tagihan individual|Tagihan individual]]

**camt.106 Charges Payment Request (Multiple Charges) – Underlying Transaction**

```text
The Charges Payment Request message Underlying Transaction nested element identifies details from the
underlying Payment Transaction for which charges are being requested. In addition to the mandated
Message Name Identification element, at least one other identification must be provided, this allows the
receiver to identify from this reference the underlying business transaction the charges related to, which can
be compared to Field 21 ‘Related Reference’ of the legacy MT Charge Advice message.
camt.106 Charges Payment Request (Multiple Charges) – Underlying Transaction
Min 1 – Max 1
Charges Per Transaction
Record
Message
Identification
Min 0 – Max 1
Account
Servicers
Reference
Min 0 – Max 1
Payment
Information
Identification
Min 0 – Max 1
Instruction
Identification
Min 0 – Max 1
Message
Name
Identification
Min 1 – Max 1
End To End
Identification
Min 0 – Max 1
UETR
Min 0 – Max 1
Transaction
Identification
Min 0 – Max 1
Cheque
Number
Min 0 – Max 1
Account
Owner
Transaction Id
Min 0 – Max 1
Mandate
Identification
Min 0 – Max 1
Account
Servicers
Transaction Id
Min 0 – Max 1
Processing
Identification
Min 0 – Max 1
Account Servicers Reference
931
```

## H0932

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=932|PDF 932]] · [[camt.106 MLP#Tagihan individual|Tagihan individual]]

**camt.106 Charges Payment Request (Multiple Charges) – Charges Breakdown**

```text
The Charges Payment Request message Charges Breakdown nested element captures a detailed
breakdown on charges per the type of charge. The following elements are nested within Charges Breakdown.
camt.106 Charges Payment Request (Multiple Charges) – Charges Breakdown
Min 1 – Max *
Charges Per Transaction
Record
Min 1 – Max 1 Amount identifies the charges amount for each Charges
Breakdown Type. Each occurrence of the Charges
Breakdown Amount must collectively equal the sum
represented as a Record / Total Charges Per Record /
Total ChargesAmount
Credit Debit Indicator is fixed to Debit (DBIT)
Type identifies the currency of the account
Min 1 – Max 1
Min 1 – Max 1
Chargse
Breakdown
Amount 10
Credit Debit
Indicator
DBIT
Type DEBT
Charges
Breakdown
Amount 5
Credit Debit
Indicator
DBIT
Type NSTP
Total
Charges
Per Record
Number of Chargse
Breakdown Items
2
Total Charges
Amount
15
Credit Debit
Indicator
DBIT
10 + 5 =15
example of Charges Breakdown information
932
```

## H0933

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=933|PDF 933]] · [[camt.106 MLP#Tagihan individual|Tagihan individual]]

**camt.106 Charges Payment Request (Multiple Charges) – Record (continued)**

```text
The Charges Payment Request message Record nested element captures the Charges record details
including, as necessary, any breakdown of charges being requested. The following seven optional elements
are nested beneath Record.
camt.106 Charges Payment Request (Multiple Charges) – Record (continued)
Min 1 – Max 1
Record
Instruction
For Instructed
Agent
Capture an instruction for the receiver of the Charges Payment Request.
Where the Information is additionally qualified with a Code.
Min 0 – Max 1
Debtor
Agent
Used to identify the Debtor Agent of an underlying payment transaction
where the Charges Payment Request relates to an underlying payment.
Min 0 – Max 1
Debtor
Agent
Account
The Account at the Debtor Agent for which the Charge is being requested
where the Charges Payment Request relates to an underlying payment.
Min 0 – Max 1
Record
Identification
Used to identify the Record Identification for an individual Charges Payment Request
relates to an underlying payment for which there maybe a charges breakdown.
Min 0 – Max 1
Charges Per Transaction
Record
U
Debtor
Used to identify the Debtor of an underlying payment transaction where
the Charges Payment Notification relates to an underlying payment and it
may be useful to understand the original Debtor.
Min 0 – Max 1
Debtor
Account
The Account at the Debtor for which the Charge is being requested where
the Charges Payment Notification relates to an underlying payment and it
may be useful to understand the original Debtor Account.
Min 0 – Max 1
Settlement
Instruction
The Settlement Instruction nested element captures the details on how the settlement
of the subsequent transaction(s) is completed. This agent and party data should be
mapped as-is onto the resulting message for the payment of the charges.
Min 0 – Max 1
933
```

## H0934

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=934|PDF 934]] · [[camt.106 MLP#DEBT atau NSTP|DEBT atau NSTP]]

**Index of camt.106 (Multiple Transaction) Use Cases**

```text
Index of camt.106 (Multiple Transaction) Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Charges Payment Request
Use Case c.106.1.1.a High-Level DEBT Charges Payment Request
Use Case c.106.1.1.b High-Level Non-Straight Through Processing (NSTP) Charges Payment Request
934
```

## H0935

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=935|PDF 935]] · [[camt.106 MLP#DEBT atau NSTP|DEBT atau NSTP]]

**High-Level DEBT Charges Payment Request**

**Cara membaca kasus** · Setelah sejumlah transaksi dengan DEBT, B menagih A secara gabungan. A melunasi dengan pacs.009 memakai Charges Identification sebagai EndToEndId.

```text
High-Level DEBT Charges Payment Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payments (with Charge
Bearer DEBT) towards the
Creditor Agents
Agent B requests that the various
Debtors pay a charge for
processing the payment. Agent B
send this request to the Debtor’s
bank (Debtor Agent)
1a
1
Following successive pacs.008 received over a period (e.g. a day, week) with Charge Bearer DEBT, the
Instructed Agent may request a total charges for these payments using the camt.106.
B A
Use Case c.106.1.1.a
935
1a
pacs.009
Agent A settles the Charges
Payment Request Total Charges
by executing a pacs.009 quoting
the Charges Identification
reference as in the End-to-end
Identifier of the payment
1b
1b
```

## H0936

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=936|PDF 936]] · [[camt.106 MLP#DEBT atau NSTP|DEBT atau NSTP]]

**High-Level Non-Straight Through Processing (NSTP) Charges Payment Request**

**Cara membaca kasus** · Penagihan pemrosesan manual mengikuti perjanjian NSTP. Periksa jenis biaya sebelum menyimpulkan siapa menanggungnya dari data transfer semula.

```text
High-Level Non-Straight Through Processing (NSTP) Charges Payment
Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payments towards the
Creditor Agents
Agent B requests that Agent A
pays NSTP charges for
processing the payment..
1a
1
Following successive pacs.008 received over a period (e.g. a day, week), and in accordance with a bilateral non-
STP agreement, the Instructed Agent may request a total charges for these payments using the camt.106.
B A
Use Case c.106.1.1.b
936
1a
pacs.009
Agent A settles the Charges
Payment Request Total Charges
by executing a pacs.009 quoting
the Charges Identification
reference as in the End-to-end
Identifier of the payment
1b
1b
```
